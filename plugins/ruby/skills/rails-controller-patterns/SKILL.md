---
name: rails-controller-patterns
description: Rails 8.1 routes and controllers - resources only/except, route order, namespace vs scope, Turbo 303/422, flash.now, callbacks, _url hosts, Live.
metadata:
  category: backend
  tags: [ruby, rails, routing, controllers, turbo, callbacks, streaming]
user-invocable: false
---

Strong params, scoped lookups, CSRF posture, mount authentication and rate limits are `rails-security-patterns`'; the `rescue_from` ladder and error statuses are `rails-exception-handling`'s; what leaves the controller for a service is `rails-service-objects`'; template markup is `rails-view-templates`'.

## When to Use

- Adding or changing routes in `config/routes.rb`
- Writing or reviewing an action's response - render, redirect, status, flash
- Adding or skipping a `before_action` / `after_action`
- Building a URL outside a request (mailer, job, service)
- Streaming a response with `ActionController::Live`

## Rules

- Every `resources` / `resource` carries `only:` listing the actions its controller defines.
- A route whose action writes is `post`, `patch`, `put` or `delete` - never `get`, never `match ... via: :all`.
- A literal segment is declared before the dynamic segment that would capture it; a glob route is the last line of the file and excludes `/rails/`.
- A segment whose value can hold a dot (slug, email, version, filename) carries a `constraints:` regexp.
- `namespace` is for a controller that lives in that module; a URL prefix alone is `scope "/prefix"`, a module alone is `scope module:`.
- Resources nest one level.
- In a server-rendered app, a redirect answering `PATCH`, `PUT` or `DELETE` carries `status: :see_other`, and a form re-rendered on failure carries `status: :unprocessable_content`.
- `flash.now` accompanies `render`; `flash` / `notice:` / `alert:` accompany `redirect_to`.
- Every path through an action sends exactly one response - a `render` / `redirect_to` / `head`, the implicit render of the action's own template, or a `Live` stream; an early one is written `return redirect_to(...)`.
- A template rendered by a second action (`render :edit` from `update`) reads data loaded by a `before_action` both actions share.
- Every controller method that is not an action is `private`.
- A param from the path, the query string or a form is a String - cast it before comparing or branching.
- `skip_before_action` names its actions with `only:` and never passes `raise: false`.
- A URL built outside a request is a `_url` helper whose host comes from `default_url_options`.
- An `ActionController::Live` action closes its stream in `ensure`, or writes through `send_stream`, which closes it.

## Patterns

### Route Design

```ruby
# Bad
resources :orders                                    # seven routes; the controller defines three
get "orders/:id",        to: "orders#show"
get "orders/export",     to: "orders#export"         # never reached - "export" is captured as :id
get "orders/:id/cancel", to: "orders#cancel"         # a write on GET
match "payments/callback", to: "payments#callback", via: :all
get "*path", to: "pages#app"                         # captures /jobs below and every /rails/active_storage URL
mount MissionControl::Jobs::Engine, at: "/jobs"

# Good
resources :orders, only: %i[index show create] do
  get :export, on: :collection                       # declared in the block, so it precedes /orders/:id
  resource :cancellation, only: :create, module: :orders   # POST /orders/:order_id/cancellation -> Orders::CancellationsController#create
end
post "payments/callback", to: "payments#callback"
mount MissionControl::Jobs::Engine, at: "/jobs"      # auth-gated per rails-security-patterns
get "*path", to: "pages#app", constraints: ->(req) { !req.path.start_with?("/rails/") }
```

The first matching route wins, in declaration order. The app's `config/routes.rb` is drawn before Action Mailbox's and Active Storage's own route files, so an unconstrained glob captures `/rails/active_storage/*` wherever it sits in the file - hence the `/rails/` exclusion. A glob is for a client-routed fallback page; unmatched paths already answer 404 from `public/404.html`.

A GET is never checked for a CSRF token, and link prefetchers and mail scanners follow GET links, so a `get` route that writes runs with no forgery protection and without the user clicking. `via: :all` opens the same action to GET.

A route naming an action its controller lacks answers 404 (`AbstractController::ActionNotFound`) - unless a template of that name exists, which renders (not on an `ActionController::API` controller without `jbuilder`) - and one naming a controller that does not exist answers 500 (`ActionDispatch::MissingController`) - both at request time, never at boot. `bin/rails routes --unused` (7.1+) lists both kinds and exits 1 when it finds any.

`resources :products` reads `GET /products/card.v2` as id `card`, format `v2`. `resources :products, only: :show, constraints: { id: %r{[^/]+} }` keeps `card.v2` as the id. Rails anchors a segment constraint itself; one that starts with `\A` or `^`, or ends with `\z` or `$`, raises `ArgumentError` when the routes are drawn - at boot under `eager_load`, on the first request otherwise.

What a wrapper changes, for `resources :orders` inside it:

| Wrapper                | URL             | Controller                | Helper              |
| ---------------------- | --------------- | ------------------------- | ------------------- |
| `namespace :admin`     | `/admin/orders` | `Admin::OrdersController` | `admin_orders_path` |
| `scope module: :admin` | `/orders`       | `Admin::OrdersController` | `orders_path`       |
| `scope "/admin"`       | `/admin/orders` | `OrdersController`        | `orders_path`       |
| `scope as: :admin`     | `/orders`       | `OrdersController`        | `admin_orders_path` |

The controller file path follows the module (`app/controllers/admin/orders_controller.rb`). A singular `resource :profile` has no `:id` and no `index`, and still routes to the plural `ProfilesController`.

`shallow: true` keeps the parent on collection routes (`/carts/:cart_id/lines`) and drops it from member routes (`/lines/:id`); the member lookup then has no parent in the URL and scopes through the owner per `rails-security-patterns` (IDOR).

A new domain action on a resource (cancel, approve, ship) takes the form the routes file already uses; one that needs more than one route (its own form, an undo) is a noun sub-resource whatever the file uses:

| `config/routes.rb` shows                                                      | The new action is                                                    |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Noun sub-resources (`resource :cancellation`)                                 | Another noun sub-resource                                            |
| `member` / `collection` routes, two or fewer on this resource (both count)    | Another `member` route - `post :cancel, on: :member`                 |
| No custom route yet, or three or more on this resource                        | A noun sub-resource - `resource :cancellation, only: :create`        |

A noun sub-resource keeps each controller on the seven CRUD actions: cancelling is `create`, undoing it is `destroy`, a reason form is `new`.

### URLs Outside a Request

```ruby
# config/environments/production.rb
Rails.application.routes.default_url_options = { host: "shop.example.com", protocol: "https" }

# mailer - order_url(order); a mailer class has no order_path
# job, service, console
Rails.application.routes.url_helpers.order_url(order)
```

A mailer, job or service has no request to take a host from. With none configured, a `_url` helper raises `ArgumentError: Missing host to link to!` - when the mail job runs, not in the request that enqueued it. `routes.default_url_options` serves `routes.url_helpers`, and mailers too while `config.action_mailer.default_url_options` is unset; that mailer option serves mailers only and wins there, so a job that builds a URL still raises when it is the only one set. The generated `production.rb` sets it to `{ host: "example.com" }` - a placeholder that sends every mailed link to example.com until it is deleted or replaced, even with the routes option set.

### Response Contract

```ruby
# Bad
def update
  redirect_to(@order, alert: "Shipped orders are locked") if @order.shipped?   # does not end the action
  if @order.update(order_params)                # still runs for a shipped order
    redirect_to @order, notice: "Saved"         # 302 - and DoubleRenderError (500) after the guard above
  else
    flash[:alert] = "Fix the errors below"      # shown now, and again on the next page
    render :edit                                # 200, and @products is nil - `edit` never ran
  end
end

# Good
before_action :set_order,     only: %i[edit update destroy]
before_action :load_products, only: %i[new edit create update]

def update
  return redirect_to(@order, alert: "Shipped orders are locked", status: :see_other) if @order.shipped?

  if @order.update(order_params)
    redirect_to @order, notice: "Saved", status: :see_other
  else
    flash.now[:alert] = "Fix the errors below"
    render :edit, status: :unprocessable_content
  end
end

def destroy
  @order.destroy!
  redirect_to orders_path, notice: "Deleted", status: :see_other
end

private

def set_order     = @order = current_user.orders.find(params[:id])
def load_products = @products = Product.order(:name)
def order_params  = params.expect(order: [:note, :product_id])
```

Turbo Drive accepts two HTML answers to a non-GET form submission: a redirect, or a 4xx / 5xx whose body it renders. An HTML 200 is neither - the page does not change and the form looks frozen; a Turbo Stream body (`format.turbo_stream`) is applied whatever its status. A 302 is followed with the original verb unless that verb was POST; only a 303 turns `PATCH`, `PUT` and `DELETE` into `GET`. `turbo-rails` sends those verbs as `POST` plus `_method`, so its 302 still lands on `GET /orders`; a client that sends the real verb (`fetch`) follows a 302 after `destroy` with `DELETE /orders`. The Rails 8.1 scaffold emits exactly these statuses.

`render` and `redirect_to` set the response and return; the action keeps running. A guard extracted into a helper cannot end the action from inside - its call site reads `return if performed?`; in a `before_action` the render itself halts the chain. `render :edit` renders the template only: the `edit` action and its callbacks do not run.

An action that reaches its end without a response renders its own template. With no template, a browser `GET` for HTML answers 406 (`ActionController::MissingExactTemplate`) and every other request - JSON, XHR, any non-GET - answers `204 No Content`: an API action that lost its `render` reports success with an empty body. An `ActionController::API` controller with no `jbuilder` in the bundle answers 204 to every such request, template or not. Write `head :no_content` when that is the intent.

### Action Surface and Param Types

```ruby
# Bad - a public helper is an action any route can reach; "0" and "false" are truthy Strings
def apply_discount = @order.update!(discount_cents: 500)

def index
  @orders = @orders.express if params[:express] == true     # never true for a query string or a form
end

# Good
def index
  @orders = @orders.express if ActiveModel::Type::Boolean.new.cast(params[:express])
end

private

def apply_discount = @order.update!(discount_cents: 500)
```

Path, query and form values arrive as Strings; a JSON body keeps its JSON types, so the same action sees `"1"` from a form and `true` from an API client. `OrdersController.action_methods` lists what is routable.

### Callbacks

```ruby
# Bad - opens every action in this controller and its subclasses; silent when the callback is renamed
skip_before_action :authenticate_user!, raise: false

# Good - raises ArgumentError at load when the callback no longer exists
skip_before_action :authenticate_user!, only: :show
```

`before_action` callbacks run in declaration order, the parent class's before the subclass's, and `after_action` callbacks in the reverse order; `prepend_before_action` puts one ahead of the inherited chain (a webhook signature check ahead of authentication). A `before_action` that renders or redirects halts the chain and the action. An `after_action` does not run when the action raises. A callback loads a record, authorizes, or sets request context; a write, an enqueue or an outbound call belongs in the action or its service.

### Streaming

```ruby
class ExportsController < ApplicationController
  include ActionController::Live

  def show
    response.headers["Content-Type"] = "text/csv"     # set before the first write
    current_user.orders.find_each { |order| response.stream.write("#{order.id},#{order.status}\n") }
  ensure
    response.stream.close
  end
end
```

`Live` runs the action in a child thread while the Puma thread serves the body until the stream closes. Rails closes the stream itself when the action raises or answers with `render` / `redirect_to` / `head`; an action that writes to `response.stream` and returns without closing it holds the connection and its Puma thread open. A write after the client has gone raises `ActionController::Live::ClientDisconnected`. A download from a `Live` controller is `send_stream(filename: "orders.csv", type: "text/csv") { |stream| ... }`, which sets `Content-Disposition` and closes the stream itself. Each open stream occupies one Puma thread for its whole life, so `Live` is for a bounded body (an export, a progress feed that ends); open-ended push is Turbo Streams over Action Cable (`rails-actioncable-patterns`).

## Output Format

Authoring: emit the block, then the code for every file it names; `Route Form` lists every applying value, `+`-joined, and `Routes`, `Responses` and `Callbacks` take one line per route, action and callback; an action with several failure paths lists each after `failure ->`, joined with `and`. Reviewing: numbered findings first, each citing the violated rule and `file:line`; the consuming workflow owns the finding envelope (label, severity), and invoked standalone, order `[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss, or a security hole, `[Recommend]` otherwise. Then emit the block as the target state: every field holds the corrected value, and a field the reviewed code violates holds `<observed> - GAP -> <corrected>` (`none - GAP -> <corrected>` when the code has nothing there). A request that names existing code to assess is review mode, and one that reports a symptom or incident in it is diagnosis mode, which follows the review-mode rules; both hold even when the request also asks for the fix. A request to add code, or to change code the request does not ask you to judge, is authoring: every block field holds the corrected value with no GAP marker, and a pre-existing violation the change touches is still a numbered finding, emitted before the block in the review-mode envelope.

`Surface` is read from the base class: `ActionController::API` (or `config.api_only`) is API, `ActionController::Base` is server-rendered. On an API surface the `:see_other`, re-render and flash rules do not apply and its `Responses` statuses come from `rails-exception-handling`. A fact outside the read set - the controller a route names, the routes for a reviewed controller, `default_url_options` - gets one line, `Not in evidence: <fact> - read <file>`, and its field takes `not in evidence`. An observation a sibling skill owns (an unscoped lookup, a permitted ownership key, an unguarded mount) gets one line naming the skill.

```
Surface: {server-rendered | API | both}

Routes:
  {VERB /path -> controller#action (helper name)}

Route Form: {resources with only: | singular resource | noun sub-resource | member / collection | verb + path | glob, last and /rails/ excluded}

Responses:
  {controller#action: success -> <redirect 303 | redirect 302 (answers POST) | render <status> | head <status> | stream 200>; failure -> <render :template 422 + flash.now | guard redirect + alert | raises, answered by the rescue ladder | none - no failure branch | n/a - API (statuses per `rails-exception-handling`)>}

Callbacks:
  {Controller: callback -> <only: actions | all actions> | None}

URL Host: {default_url_options at <file:line> | n/a - no URL built outside a request}

Streaming: {Live on <controller#action>, stream closed in ensure | Live on <controller#action>, send_stream | None}
```

## Avoid

- A glob route as the 404 page
- A controller concern that only splits one controller's actions across files - concerns hold cross-cutting behaviour (authentication, pagination, locale)
- A `before_action` that writes, enqueues or calls out
