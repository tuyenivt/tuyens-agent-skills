---
name: rails-active-storage-patterns
description: "Active Storage Rails 8.1 - direct S3/GCS upload, content_type/size + magic-byte validation, libvips variants, purge_later, CarrierWave migration."
metadata:
  category: backend
  tags: [ruby, rails, active-storage, s3, upload, attachments]
user-invocable: false
---

> Load `Use skill: stack-detect` first. The storage service and image processor are not stack-detect fields - read `config/storage.yml` and `config.active_storage.variant_processor` (`config/application.rb`), unless declared under `## Tech Stack`. The patch-gated rules below (8.1.2.1, 8.1.4, 8.1.4.1) read the locked `rails` version from `Gemfile.lock`; absent, state both behaviours (the `Purge` value does).

## When to Use

- Adding file or image uploads to a model
- Configuring direct upload to avoid proxying through Puma
- Designing variant/preview pipelines
- Purging attachments on parent destroy or scheduling orphan cleanup
- Migrating from CarrierWave / Paperclip / Shrine
- Reviewing upload security (content-type, size, signed URL exposure)

## Rules

- Direct upload (`direct_upload: true`) for files > 1 MB - proxying through Puma blocks a worker for the upload duration
- Leave `dependent:` at its default `:purge_later` (omitting the option is compliant). `:purge` is honoured from 8.1.4 but deletes synchronously inside the destroy's commit callback (blocking the request) and purges nothing before 8.1.4, so it stays a GAP; `false` and any other value purge nothing. The sync `purge` *method* is for admin/rake scripts
- Validate `content_type` and `byte_size` in the model (or via `active_storage_validations`) - Active Storage does no validation itself. `attach` on a persisted record with no unsaved changes calls plain `record.save`, so validations *do* run - but it returns `nil` instead of raising, so a rejected attach looks like success and leaves the blob (already a row and an object, on the direct-upload path) orphaned. Check the return value or `record.errors`, and purge on rejection. The genuinely unvalidated case is the other branch: when the record has unsaved attribute changes, `attach` defers to the next save and validates nothing at attach time
- Re-detect content type via magic bytes for sensitive uploads. Rails already re-identifies on attach (`identify_without_saving` sniffs the first 4 KB with Marcel), so the stored `content_type` is not simply the client's - but Marcel falls back to the client-declared type when the magic bytes are unrecognized, and that fallback is the hole. Run the check in the attach-time background job using `blob.open { |f| Marcel::MimeType.for(f) }` - streaming, not `blob.download` (loads the whole file into memory). Before 8.1.2.1 (CVE-2026-33173) the direct-upload endpoint stored client-sent `metadata` unfiltered; patched releases strip only `analyzed`, `identified` and `composed` - every other key is still client-written. Sniff unconditionally, and gate visibility on state the client cannot write - a per-blob row the sniff job sets (per file, so it works for `has_many_attached`), or for a `has_one_attached` a column on the owning record (`scanned_at`); never a `blob.metadata` key (a client can pre-set it, and `AnalyzeJob`, enqueued by the same attach for image, video and audio blobs, merges a stale copy of `metadata` on `update!`, so one of the two writes is lost); purge on confirmed mismatch
- libvips is already the processor under `load_defaults 7.0`+ (`variant_processor = :vips`) - an app that never sets it is compliant, not a GAP. Only flag a `:mini_magick` processor set with no stated reason (explicitly, or by pre-7.0 defaults, where it is the fallback), `:disabled` (8.1+) while the attachment declares variants, or, when the processor is vips (set or by default), a missing `libvips` or a `Gemfile.lock` without `image_processing` or `ruby-vips`
- Variants are lazy by default; on hot paths declare them `preprocessed: true` per variant (`attachable.variant :thumb, resize_to_fill: [80, 80], preprocessed: true` - `ActiveStorage::TransformJob` is enqueued on attach and never waits for a sniff, so sensitive uploads warm in the attach job instead)
- Signed URLs only (`rails_blob_url` / `url_for` / `blob.url`); never expose raw blob keys. `service_url` was deprecated in 6.1 and is gone from 7.x - a call site still using it raises `NoMethodError`. Note the two knobs differ: `ActiveStorage.urls_expire_in` defaults to `nil` and is app-wide, so `rails_blob_url` signed ids never expire unless you set it or pass `expires_in:` to the helper; the 5-minute default belongs to `service_urls_expire_in` on the redirect target. For a per-viewer window use `blob.url(expires_in: 5.minutes)` at the call site
- One service per environment and purpose in `config/storage.yml` (a private and a public bucket are two services; an attachment picks the non-default with `has_one_attached :logo, service: :amazon_public`); reference by symbol in `config.active_storage.service`; never hardcode bucket names or keys (credentials via `credentials.dig`)

## Patterns

### Direct Upload to S3/GCS

```yaml
# config/storage.yml
amazon:
  service: S3
  access_key_id: <%= Rails.application.credentials.dig(:aws, :access_key_id) %>
  secret_access_key: <%= Rails.application.credentials.dig(:aws, :secret_access_key) %>
  region: ap-northeast-1
  bucket: app-production-uploads
  http_open_timeout: 5
  http_read_timeout: 10
```

```erb
<%= form.file_field :avatar, direct_upload: true %>
```

The form POSTs metadata to `/rails/active_storage/direct_uploads`, receives a signed PUT URL, uploads directly to S3, then submits with the resulting `signed_id`. Puma sees only the small metadata roundtrip. API-only apps drive the same flow from the client (`DirectUpload` in `@rails/activestorage`) through an app subclass of `ActiveStorage::DirectUploadsController` that skips forgery protection and authenticates the caller - the engine controller inherits `ActionController::Base` with forgery protection on - and submit the `signed_id` in the JSON body. The engine endpoint authenticates no one, so a server-rendered app whose uploaders must be signed in routes the engine's own path to the same authenticating subclass, with forgery protection left on (`post "/rails/active_storage/direct_uploads" => "direct_uploads#create"` in `config/routes.rb`, matched before the engine's route); `direct_upload: true` stays as is. A subclass on a second route leaves the engine's endpoint open.

S3 bucket CORS for browser PUT (GCS takes the same rule under `origin` / `method` / `responseHeader` / `maxAgeSeconds`; from 8.1.4.1 its `responseHeader` also lists `x-goog-content-length-range`, or browser uploads fail):

```json
[{ "AllowedOrigins": ["https://app.example.com"], "AllowedMethods": ["PUT"],
   "AllowedHeaders": ["Content-Type", "Content-MD5", "Content-Disposition"], "MaxAgeSeconds": 3600 }]
```

### Validation

```ruby
class User < ApplicationRecord
  has_one_attached :avatar, dependent: :purge_later

  AVATAR_TYPES = %w[image/jpeg image/png image/webp].freeze
  AVATAR_MAX_BYTES = 5.megabytes

  validate :avatar_constraints

  private

  def avatar_constraints
    return unless avatar.attached?
    errors.add(:avatar, "must be JPEG, PNG, or WebP") unless AVATAR_TYPES.include?(avatar.content_type)
    errors.add(:avatar, "must be <= 5 MB")            if avatar.byte_size > AVATAR_MAX_BYTES
  end
end
```

Or via `active_storage_validations`:

```ruby
validates :avatar, content_type: AVATAR_TYPES, size: { less_than_or_equal_to: 5.megabytes }
```

Sensitive uploads (e.g., executables, PDFs): re-detect type via the streaming magic-byte check (Rules) before any human approves or views the file. Serve user content from a separate domain or with `Content-Disposition: attachment` (`blob.url(disposition: :attachment)`).

Blob routes carry **no authorization** - anyone holding a signed URL reads the file for as long as it stays valid, and `ActiveStorage.urls_expire_in` is `nil` by default, so that is forever unless you set it or pass `expires_in:` to the URL helper. For sensitive attachments gate through your own controller (authorize, then redirect to a URL signed per call: `blob.url(expires_in: 5.minutes)`). This applies to a customer reading their own document exactly as it does to an internal reviewer - the gate is ownership, not staff-ness.

### Variants and Warming

```ruby
class User < ApplicationRecord
  has_one_attached :avatar do |attachable|
    attachable.variant :thumb,  resize_to_fill: [80, 80]
    attachable.variant :medium, resize_to_fill: [320, 320]
  end
end
```

```erb
<%# Lazy - first request processes inline %>
<%= image_tag user.avatar.variant(:thumb) %>

<%# Warmed - background job has processed it %>
<%= image_tag user.avatar.variant(:thumb).processed %>
```

An ImageMagick-string option (`variant(resize: "300x300")`) raises under vips (`TypeError: no implicit conversion to float from string` - `Vips::Image#resize` takes a scale); the processor-neutral names (`resize_to_limit: [300, 300]`, `resize_to_fill`) run on both, so a switch to vips rewrites every string option.

Warm on attachment for hot paths:

```ruby
class ProcessUploadJob
  include Sidekiq::Job

  def perform(blob_signed_id, record_global_id)
    record = GlobalID::Locator.locate(record_global_id)
    blob   = ActiveStorage::Blob.find_signed!(blob_signed_id)
    unless record.avatar.attach(blob)   # nil on a validation rejection - never silent
      blob.purge_later
      Rails.error.report(ActiveRecord::RecordInvalid.new(record))   # report and return: a raise would retry against a purged blob
      return
    end
    record.avatar.variant(:thumb).processed
    record.avatar.variant(:medium).processed
  end
end
```

This job is the attach point: the controller passes the direct-upload `signed_id` to it instead of attaching inline, and sensitive uploads run the magic-byte sniff (Rules) here, before the variants. When the controller does attach inline, drop the attach lines and enqueue with the record gid only - the job then just warms.

Non-image previews (PDF first page, video frame): `attachment.preview(resize_to_limit: [320, 320])` requires the system dependency (`poppler`/`mupdf` for PDF, `ffmpeg` for video) and only works when `attachment.previewable?`; guard rendering with `previewable?` and warm previews in the same background job as variants.

### Purge Semantics

Replacing a `has_one_attached` file destroys the old attachment and, under the default `dependent:`, purges its blob via `purge_later` - no manual cleanup on re-attach (`dependent: false` orphans it).

Orphan cleanup - direct uploads abandoned before form submit accumulate as unattached blobs:

```ruby
# hash form: `unattached` LEFT JOINs active_storage_attachments, which also has created_at,
# so a bare string condition is "Column 'created_at' in where clause is ambiguous"
ActiveStorage::Blob.unattached.where(created_at: ..1.day.ago).find_each(&:purge_later)
```

Business retention (purge N days after an event) is its own scheduled job, distinct from orphan cleanup:

```ruby
class LoanApplication < ApplicationRecord; has_many_attached :income_documents; scope :decided, -> { where.not(decided_at: nil) }; end
LoanApplication.decided.where(decided_at: ..90.days.ago)
               .find_each { |app| app.income_documents.each(&:purge_later) }
```

### Migrating from CarrierWave / Paperclip (or disk -> S3)

1. `bin/rails active_storage:install` + migrate; add the service gem (`aws-sdk-s3`, `google-cloud-storage`) and `image_processing` (plus `ruby-vips` on image_processing 2.0+, which no longer depends on it; 1.x pulls it in) - a `Gemfile.lock` with no `ruby-vips` is a finding when the processor is vips (set or by default).
2. Keep the old uploader; add `has_one_attached :new_<name>` on the model. CarrierWave keeps its `<name>` string column and `store_dir` keys, Active Storage keys are random, so a shared bucket cannot collide; each CarrierWave `version` becomes a named variant of the same geometry.
3. Backfill rake: for each record, attach from the old storage. When source and target are the same S3 account (CW on S3), skip download-reupload: S3 server-side copy into the Active Storage key, then create the `ActiveStorage::Blob` row from the object's metadata (`ActiveStorage::Blob.create!(key:, filename:, byte_size:, checksum:, content_type:, service_name:)`; the `checksum` is base64-MD5 - multipart ETags aren't MD5, so compute it once per object or copy single-part), then `attach` that blob to the record - an unattached blob row is an orphan the cleanup rake will purge. Disk or cross-provider sources stream into `attach(io:, filename:)` (`File.open` for disk, the old uploader's download to a tempfile otherwise - a bare `Tempfile` argument raises `ArgumentError`) - no copy shortcut. At millions of records, run as a sharded resumable backfill (`rails-work-splitter-patterns`).
4. Warm variants inside the backfill job (before reads flip), not lazily after.
5. Dual-read during transition (one helper/presenter owns it): `record.new_<name>.attached? ? record.new_<name> : record.<name>`.
6. Switch writes to Active Storage; backfill stragglers.
7. Drop the old column and uploader once legacy read traffic is 0, and rename the attachment rows (`ActiveStorage::Attachment.where(record_type: "<Model>", name: "new_<name>").update_all(name: "<name>")`) so the model can declare `has_one_attached :<name>`.

Keep old data until new attachments are verified - plan the rollback. High-traffic public images: the Rails redirect URL itself is stable (with `urls_expire_in` nil there is no `exp` in it), but the S3 URL it 302s to rotates every `service_urls_expire_in` - 5 minutes by default - so a CDN caching the redirect ends up serving an expired target. Use proxy mode (`rails_storage_proxy_path`, stable URL, bytes through the app) behind the CDN, or a public-bucket service, before flipping reads.

Already on Active Storage and only changing services (disk -> S3, bucket move)? Skip the steps above: configure `ActiveStorage::Service::MirrorService` (primary + mirror in `storage.yml`), let writes hit both, then backfill and flip. Two traps in that backfill:

- `blob.mirror_later` no-ops on exactly the blobs you are targeting. It is guarded by `service.respond_to?(:mirror_later)`, and `Blob#service` resolves from the row's own `service_name`, which still holds the pre-switch service. Enqueue the job directly: `ActiveStorage::MirrorJob.perform_later(blob.key, checksum: blob.checksum)`. Before 8.1.4 `MirrorService#mirror` uploaded without `content_type`, `disposition` and custom metadata: signed redirect URLs still carry the type in the query, but a public service or a CDN reading the bucket serves those objects as `application/octet-stream` - re-set them (S3 `copy_object` with `metadata_directive: "REPLACE"`) before the flip.
- Blobs written while Mirror was configured carry `service_name: "mirror"`. `Blob#service` is `services.fetch(service_name)`, so deleting the `mirror:` entry raises `KeyError` on every one of them. Before dropping it: `ActiveStorage::Blob.where(service_name: "mirror").update_all(service_name: "amazon")`.

No model or dual-read changes are needed beyond those two. Order of the cutover: verify first (count bucket objects against blob rows, by prefix sample above a few hundred thousand blobs), then repoint every row - the pre-switch service name (`local`) as well as `mirror` - with `ActiveStorage::Blob.where(service_name: %w[local mirror]).update_all(service_name: "amazon")`, then flip `config.active_storage.service` to the target, rerun that `update_all` once the deploy has fully rolled out (blobs written meanwhile still carry `mirror`), then drop the `mirror:` entry.

## Output Format

One block per attachment declaration in scope - the ones the request names, adds or changes, plus any other the same fault governs (every declaration on a misconfigured service) - so a model with both a `has_one_attached` and a `has_many_attached` emits two. A symptom the attachment code does not explain (a slow destroy whose purge is already `purge_later`) is one numbered finding naming the sibling skill that owns it (`rails-activerecord-patterns` for a `dependent:` cascade), not a block field.

In review or diagnosis mode, numbered findings precede the blocks, each citing the violated rule or pattern and `file:line`; the consuming workflow owns the finding envelope, and invoked standalone, order `[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss, or a security hole, `[Recommend]` otherwise.

Every block field holds the corrected value, except a field the reviewed code violates: it holds `<observed> - GAP -> <corrected>` (`none - GAP -> <corrected>` when the code has nothing there), and when the enum value that matches already carries a `GAP`, `FIX` or `BLOCKER` marker in any spelling (` - GAP`, `(GAP)`, `(FIX)`, `(BLOCKER)`, a trailing parenthetical included), that value is the observed half and ` -> <corrected>` follows it. The marker applies to every field, whether or not its enum lists a `GAP` value; a field whose value is several named or `+`-joined parts marks only the violated part.

A violation that belongs to no block - process or deploy config, a schema defect, a sibling skill's concern, a bug seen in passing - is a numbered finding with no block, naming the file and, for a sibling's concern, the owning skill. A violation whose block unit the code lacks (no client class, no transaction, no channel class) gets a block for the unit the fix introduces, its name suffixed `(proposed)`, every field the corrected value with no GAP marker (the finding carries the violation). When the request's premise or a document contradicts the code or schema, the code wins: say so in a finding and proceed on what the code shows.

A request to add code, or to change code the request does not ask you to judge, is build mode: every block field holds the corrected value and no GAP marker (an enum value's own marker is dropped), and a pre-existing violation the change touches is still a numbered finding, placed and labelled as in review mode. A request that names existing code to assess is review mode, and one that reports a symptom or incident in it is diagnosis mode, which follows the review-mode rules; both hold even when the request also asks for the fix.

A blob served from an unscoped lookup (`Document.find(params[:id])` with no ownership check) is an `Access` GAP here and its authorization fix belongs to `rails-security-patterns`; a hardcoded key in `storage.yml` is a numbered finding with no block. A migration plan reviews the current declarations the same way, then emits the target blocks.

```
Attachment: <model>.<has_one_attached | has_many_attached :name>

Service: <amazon (any entry whose service: is S3 - name an S3-compatible provider) | google | azure (deprecated 8.0, removed 8.1 - the azure-blob gem's AzureBlob service replaces it) | disk - reason | mirror (service move in progress)>

Direct upload: <Yes (>1 MB expected) | No (small files only) | No - server-side attach from params - GAP when files exceed 1 MB | n/a - server-generated (a job attaches `io:`) | not in evidence>

Validation: <content_type allowlist | size limit | magic-byte sniff | attach return checked + purge on rejection - list all that apply | n/a - server-generated>

Variants: <list with sizes | none | conditional on blob.variable? (image? is true for SVG, on which variant raises InvariableError), previews guarded by previewable? (mixed-type attachment; name the system dependency)>

Variant warming: <lazy | preprocessed: true (7.1+) | background job (the attach point) | n/a - no variants | not in evidence>

Processor: <vips (default, 7.0+) | mini_magick - reason | mini_magick by pre-7.0 defaults - GAP (set :vips, install libvips) | not configured - compliant (load_defaults 7.0+) | vips (set or by default), libvips, ruby-vips or image_processing missing - GAP | pre-7.0 defaults with no backend installed - GAP | disabled (8.1+; every variant returns the original untransformed) - GAP when Variants is not none | not in evidence>

Purge: <purge_later (default) | purge method in a rake/admin script | dependent: :purge - GAP (8.1.4+: synchronous delete inside the destroy; before 8.1.4: purges nothing, the blob orphans) | dependent: false or any other value - GAP (the blob orphans)>

Orphan cleanup: <scheduled task (rake or recurring job) | none - GAP when direct upload is Yes, the `Purge` value orphans blobs, or a backfill creates blob rows (a MirrorService copy creates none) | n/a (none of those) | not in evidence>

Retention: <business rule + the state-transition timestamp it keys on + scheduled job | indefinite - stated in <doc> | undocumented - GAP when the data is regulated (anything a law or contract obliges you to keep or delete: KYC, financial, medical) | undocumented (unregulated) | not in evidence (review) | proposed rule, period marked (assumed) (build)>

Access: <signed URL default | controller-gated + per-call expiry (any private file, staff or customer; quarantined files gated until the sniff passes) | proxy mode behind CDN (high-traffic public assets - the proxy route has no authorization and answers `Cache-Control: public`) | public service (`public: true`, unsigned permanent URLs) - public assets only | public service holding private data - GAP | not in evidence>

Migration: <none | from <uploader> - step N of 7 (the next step to run) | service move via MirrorService>
```

Previews are warmed in the same job as variants, so `Variant warming` has no separate preview value; variants that warm differently take one value each (`thumb: preprocessed: true; archive: lazy`). When the retention rule keys on a state transition the model does not record, say so - the timestamp column is part of the deliverable.

## Avoid

- Forgetting orphan cleanup for abandoned direct uploads
