---
name: spring-security-patterns
description: "Spring Security 7 / Boot 4: SecurityFilterChain, OAuth2/JWT resource server, method security, CORS, CSRF, security headers."
metadata:
  category: backend
  tags: [security, spring-security, oauth2, jwt, cors, csrf, authorization]
user-invocable: false
---

# Spring Security Patterns

> Load `Use skill: stack-detect` first to determine the project stack. Written for Spring Boot 4 / Spring Security 7 (version from the Boot BOM or parent; `unknown` when neither is declared); lines that differ on Security 6 say so. The patterns are servlet (MVC); WebFlux uses `SecurityWebFilterChain` / `ServerHttpSecurity`, `@EnableReactiveMethodSecurity`, the `Server*` CSRF classes, and `@WebFluxTest` + `mockJwt()` - the `/error` dispatch rule is servlet-only.

## When to Use

- Configuring auth for Spring Boot APIs and server-rendered/SPA apps
- OAuth2 / JWT resource server (single or multi-tenant), method-level security, CORS, CSRF, headers, webhooks
- Reviewing existing Spring Security configuration and its tests

## Rules

- One `SecurityFilterChain` bean per `securityMatcher` path scope, ordered with `@Order`. Declaring any chain removes Boot's default, so a path matched by no chain runs with **no security filters at all**. The last chain (largest `@Order`) is matcher-less and closes with `anyRequest()`; permit `/error` there - the ERROR dispatch is filtered too, and denying it replaces every real error response with a 401/403
- A `Filter` declared as a bean (`@Component`, `@Bean`) is registered by Boot in the servlet container, outside every `SecurityFilterChain`: it runs on every request whatever the matchers say, and if it is also `addFilterBefore(...)`'d a plain `Filter` runs twice (a `OncePerRequestFilter` skips the second pass but still runs on paths outside its chain). A security filter is added to its chain as a plain `new` instance, or its servlet registration is disabled with a `FilterRegistrationBean` (`setEnabled(false)`)
- CORS: every browser-facing chain calls `.cors(withDefaults())` explicitly (automatic application fires only when a `UrlBasedCorsConfigurationSource`-typed bean exists, and `.cors(withDefaults())` reads the source only under the bean name `corsConfigurationSource`); without it preflight is rejected before CORS is evaluated. A same-origin SPA needs no CORS configuration at all. Never wildcard origins with credentials
- STATELESS APIs: `csrf(AbstractHttpConfigurer::disable)` and `sessionCreationPolicy(STATELESS)` together
- Stateful sessions: keep CSRF on. SPAs reading the token cookie use `csrf.spa()` (Security 7; Security 6 form in the CSRF pattern); server-rendered forms keep the default session repository + hidden field
- Method security needs `@EnableMethodSecurity` on a `@Configuration`; use `@PreAuthorize`/`@PostAuthorize` with SpEL. `@Secured` is off under it unless `securedEnabled = true` - existing `@Secured` methods are unenforced today; convert them to `@PreAuthorize`
- `hasRole("X")` matches authority `ROLE_X`. The default `JwtGrantedAuthoritiesConverter` maps `scope`/`scp` with prefix `SCOPE_`; for role claims set the claim name and prefix (properties or converter setters); when values already carry `ROLE_`, set the prefix to `""`
- Issuer URIs, audiences, CORS origins, allowed roles: externalize to properties
- Passwords: a `DelegatingPasswordEncoder` (`PasswordEncoderFactories.createDelegatingPasswordEncoder()`, bcrypt default); never plaintext
- JWTs to browsers: HttpOnly cookie or in-memory only - `localStorage` is XSS-exposed
- Boot applies `@EnableWebSecurity` itself; add it only when security auto-configuration is excluded

## Patterns

### Multi-chain SecurityFilterChain

Separate chains per audience (public API, admin, actuator, webhooks) - a new chain when the audience's authentication, CSRF or session policy differs; authorization rules alone stay in one chain. Lower `@Order` wins.

```java
import org.springframework.boot.actuate.info.InfoEndpoint;
import org.springframework.boot.health.actuate.endpoint.HealthEndpoint;
import org.springframework.boot.security.autoconfigure.actuate.web.servlet.EndpointRequest;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.web.SecurityFilterChain;
import static org.springframework.security.config.Customizer.withDefaults;
import static org.springframework.security.config.http.SessionCreationPolicy.STATELESS;

@Configuration
public class SecurityConfig {

    @Bean @Order(1)
    SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
        return http
            .securityMatcher("/api/**")
            .cors(withDefaults())   // browser-facing: the CORS pattern below registers /api/**
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.GET, "/api/invoices/**").hasAuthority("SCOPE_invoices.read")
                .requestMatchers("/api/invoices/**").hasAuthority("SCOPE_invoices.write")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(withDefaults()))
            .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
            .csrf(AbstractHttpConfigurer::disable)
            .build();
    }

    @Bean @Order(2)
    SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
        return http
            .securityMatcher(EndpointRequest.toAnyEndpoint())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
                .anyRequest().hasRole("OPS"))
            .httpBasic(withDefaults())   // needs a UserDetailsService; on a pure JWT app use oauth2ResourceServer here
            .build();
    }

    @Bean @Order(Ordered.LOWEST_PRECEDENCE)
    SecurityFilterChain defaultChain(HttpSecurity http) throws Exception {   // matcher-less catch-all
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/error").permitAll()
                .anyRequest().denyAll())
            .build();
    }
}
```

Prometheus scraping: serve actuator on a separate `management.server.port` that is not exposed outside the cluster/VPC and permit `/actuator/prometheus` in the actuator chain; network placement is the control, so say so in `Cross-cutting`. `management.endpoints.web.exposure.include` lists only what is consumed (`health,prometheus`): `*` publishes `beans`, `conditions`, `configprops`, `env`, `mappings`, `threaddump` and a writable `loggers` (`env`/`configprops` values stay masked while `show-values` keeps its `never` default - changing that default is what leaks secrets; `heapdump` is exposed by `*` on Boot 3.4 and from Boot 3.5 (Boot 4 included) also needs `management.endpoint.heapdump.access`, default `none`), so `include: "*"` beyond local is a `[Must]`.

Role hierarchy (ADMIN implies MANAGER implies USER): `@Bean static RoleHierarchy roleHierarchy() { return RoleHierarchyImpl.withRolePrefix("ROLE_").role("ADMIN").implies("MANAGER").role("MANAGER").implies("USER").build(); }`.

### OAuth2 Resource Server (JWT)

```yaml
spring.security.oauth2.resourceserver.jwt:
  issuer-uri: https://auth.example.com/realms/app
  audiences: my-api                     # aud validation, no code
  authorities-claim-name: roles         # top-level claim -> authorities
  authority-prefix: ROLE_
```

Properties cover top-level claims and audience; Boot 4.1 also maps a nested claim - `authorities-claim-expressions: "[realm_access][roles].![toUpperCase()]"` with `authority-prefix: ROLE_` (SpEL over the claims map; exclusive with `authorities-claim-name` and `authorities-claim-delimiter`; a missing claim yields no authorities). Security 7 validates the JWT `typ` header by default: `JWT` or absent passes, anything else is 401. For an IdP issuing RFC 9068 `at+jwt` tokens, either declare a `JwtTypeValidator` bean (`new JwtTypeValidator("at+jwt", "application/at+jwt")`), which Boot adds to its decoder in place of the default `JWT` check, or use a custom `JwtDecoder` with `decoder.setJwtValidator(JwtValidators.createAtJwtValidator().issuer(issuer).audience(aud).clientId(clientId).build())` - `createAtJwtValidator()` is a builder whose `build()` fails unless `issuer` and `audience` are set (on Security 7.0 `clientId` too), and its result registered as a bean does not help because the default `JWT` check still runs. Security 6.4/6.5 (Boot 3.4/3.5) rejects `at+jwt` inside Nimbus before any validator runs (6.4 has neither `JwtTypeValidator` nor `createAtJwtValidator()`; 6.5 has both, but they see an `at+jwt` token only after `.validateType(false)` on the builder) - on either: `NimbusJwtDecoder.withIssuerLocation(issuer).jwtProcessorCustomizer(p -> p.setJWSTypeVerifier(new DefaultJOSEObjectTypeVerifier<>(new JOSEObjectType("at+jwt"), new JOSEObjectType("application/at+jwt")))).build()`, then `decoder.setJwtValidator(JwtValidators.createDefaultWithIssuer(issuer))` - the Security 6 builder installs no `iss` check. A custom `JwtDecoder` bean makes Boot's decoder auto-configuration back off (including its issuer check and the `audiences` property), and a `JwtAuthenticationConverter` bean makes it ignore `authorities-claim-name` / `authority-prefix` - use the properties or the bean, never both, and inject bean values from properties.

Nested claims (Keycloak `realm_access.roles`) are not resolvable by `JwtGrantedAuthoritiesConverter` - it silently yields zero authorities and every `hasRole` fails. One prefix applies to every claim it maps, so roles *and* scopes need a custom converter; a nested claim alone is, on Boot 4.0 and Boot 3.4/3.5 (Security 6.4+), an `ExpressionJwtGrantedAuthoritiesConverter` - `new ExpressionJwtGrantedAuthoritiesConverter(new SpelExpressionParser().parseExpression("[realm_access][roles].![toUpperCase()]"))` plus `setAuthorityPrefix("ROLE_")` (its default prefix is `SCOPE_`) - inside a `JwtAuthenticationConverter` bean, and below Boot 3.4 a custom converter. Make it a named class so tests can feed it:

```java
import org.springframework.core.convert.converter.Converter;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.oauth2.server.resource.authentication.JwtGrantedAuthoritiesConverter;

public class KeycloakRealmRoleConverter implements Converter<Jwt, Collection<GrantedAuthority>> {
    private final JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter();   // scope/scp -> SCOPE_*

    @Override
    public Collection<GrantedAuthority> convert(Jwt jwt) {
        var realm = jwt.getClaimAsMap("realm_access");
        var roles = realm == null ? List.<String>of() : (List<String>) realm.getOrDefault("roles", List.of());
        var out = new ArrayList<GrantedAuthority>(scopes.convert(jwt));
        // realm roles are lowercase and unprefixed; hasRole("ADMIN") matches ROLE_ADMIN exactly
        roles.forEach(r -> out.add(new SimpleGrantedAuthority("ROLE_" + r.toUpperCase(Locale.ROOT))));
        return out;
    }
}

@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    var c = new JwtAuthenticationConverter();
    c.setJwtGrantedAuthoritiesConverter(new KeycloakRealmRoleConverter());
    return c;   // picked up by .jwt(withDefaults())
}
```

`JwtGrantedAuthoritiesConverter` accepts `scp`/`scope` as a space-delimited string (Entra) or an array (Okta).

### Multi-tenant (issuer allowlist)

A chain is selected by path, never by token: two IdPs serving the same path scope (staff Keycloak and a partner's Entra tenant on `/api/**`) share one chain with an issuer resolver; separate chains only when their path scopes differ (a narrower scope inside a wider one - `/api/partner/**` under `/api/**` - is a different scope: its own chain, ordered first). Stock option: `JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers(Predicate<String>)`, wired with `.oauth2ResourceServer(o -> o.authenticationManagerResolver(resolver))`. It checks the allowlist before any discovery call, builds per-issuer managers lazily and caches them; a predicate backed by a refreshable source (DB table, config server) adds tenants without a restart. It applies no audience validator and ignores the app's `JwtAuthenticationConverter` bean - when you need either, build per-issuer providers yourself:

```java
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationManagerResolver;
import org.springframework.security.oauth2.core.DelegatingOAuth2TokenValidator;
import org.springframework.security.oauth2.jwt.JwtClaimValidator;
import org.springframework.security.oauth2.jwt.JwtDecoders;
import org.springframework.security.oauth2.jwt.JwtValidators;
import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationProvider;
import org.springframework.security.oauth2.server.resource.authentication.JwtIssuerAuthenticationManagerResolver;

@Bean
AuthenticationManagerResolver<HttpServletRequest> tenantResolver(TenantRegistry tenants, JwtAuthenticationConverter converter) {
    Map<String, AuthenticationManager> managers = new ConcurrentHashMap<>();
    return new JwtIssuerAuthenticationManagerResolver(issuer -> {
        if (!tenants.isTrusted(issuer)) return null;   // untrusted -> 401, no outbound discovery call
        return managers.computeIfAbsent(issuer, i -> {
            NimbusJwtDecoder decoder = JwtDecoders.fromIssuerLocation(i);
            decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
                JwtValidators.createDefaultWithIssuer(i),
                new JwtClaimValidator<List<String>>("aud", aud -> aud != null && aud.contains(tenants.audience()))));
            var provider = new JwtAuthenticationProvider(decoder);
            provider.setJwtAuthenticationConverter(converter);
            return provider::authenticate;
        });
    });
}
// TenantRegistry: an issuer allowlist read live from a store; a removed issuer stops matching on the next call.
```

`iss` must match byte-for-byte, trailing slash included. A discovery failure for a trusted-but-down IdP must surface as 5xx, not 401 - a valid token is not an invalid one (test: a registry entry pointing at an unreachable issuer returns 5xx). A registry backed by a DB table, or `@RefreshScope` configuration (Spring Cloud), adds tenants without a restart; removals must take effect on the next request. Keep IdP role values' case as issued and write `hasRole` checks to match (normalise only when an IdP is known to lowercase, as Keycloak realm roles are). Per-IdP claim shapes (Entra `roles`, Okta `groups`) are one converter that reads whichever claim is present; a per-issuer `typ` difference (`at+jwt` from one IdP) is that issuer's `JwtValidators.createAtJwtValidator().issuer(i).audience(aud).clientId(clientId).build()` in place of `createDefaultWithIssuer(i)` in this resolver (`createDefaultWithIssuer` keeps the `JWT`-only check; Security 6.4/6.5 use the `jwtProcessorCustomizer` decoder above).

### Method security

```java
import org.springframework.security.access.prepost.PostAuthorize;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.stereotype.Service;

@Configuration @EnableMethodSecurity
class MethodSecurityConfig {}

@Service
class OrderService {
    @PreAuthorize("hasRole('ADMIN') or #userId == authentication.name")   // #param names need -parameters: set by the
    List<OrderDTO> findByUser(String userId) { ... }                       // Boot Gradle plugin and spring-boot-starter-parent; a BOM-only Maven build adds it (or use @P)

    @PostAuthorize("returnObject.ownerId() == authentication.name or hasRole('ADMIN')")
    OrderDTO findById(Long id) { ... }
}
```

Domain-scoped checks call a bean in SpEL; the principal carries the scope (a custom `UserDetails` with `storeId`, or a JWT claim), and the method takes the ID of the resource it acts on as a parameter (add it when missing) or checks the loaded entity in `@PostAuthorize`. The bean resolves the scope from that resource (the sale's store) - a `storeId` the client sends alongside it proves nothing. A resource ID taken from the path with no ownership or scope check, on a route whose callers are limited to their own resources, is an IDOR - `[Must]`. A URL rule and a `@PreAuthorize` on the same route both apply (AND) - check they agree:

```java
@PreAuthorize("hasAuthority('HEAD_OFFICE') or (#req.amount() <= 500 and @storeAuthz.managesStoreOfSale(authentication, #req.saleId()))")
Refund issue(RefundRequest req) { ... }
```

A catch-all `@ExceptionHandler(Exception.class)` answers a method-security denial 500 unless `AccessDeniedException` has its own handler (`spring-exception-handling`).

When the same domain-object check recurs, centralize it as `hasPermission(...)` via a `PermissionEvaluator`:

```java
import org.aopalliance.intercept.MethodInvocation;
import org.springframework.security.access.PermissionEvaluator;
import org.springframework.security.access.expression.method.DefaultMethodSecurityExpressionHandler;
import org.springframework.security.access.expression.method.MethodSecurityExpressionHandler;
import org.springframework.security.access.hierarchicalroles.RoleHierarchy;
import org.springframework.security.authorization.DefaultAuthorizationManagerFactory;

@Bean
static MethodSecurityExpressionHandler expressionHandler(PermissionEvaluator evaluator, RoleHierarchy roleHierarchy) {
    var handler = new DefaultMethodSecurityExpressionHandler();
    handler.setPermissionEvaluator(evaluator);     // @PreAuthorize("hasPermission(#id, 'Order', 'read')")
    var factory = new DefaultAuthorizationManagerFactory<MethodInvocation>();   // Security 7: setRoleHierarchy on the handler is deprecated
    factory.setRoleHierarchy(roleHierarchy);       // a custom handler replaces the auto-wired one - keep the hierarchy
    handler.setAuthorizationManagerFactory(factory);
    return handler;
}
```

### Passwords, including legacy plaintext rows

```java
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.DelegatingPasswordEncoder;
import org.springframework.security.crypto.password.NoOpPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Bean PasswordEncoder passwordEncoder() {
    var encoder = (DelegatingPasswordEncoder) PasswordEncoderFactories.createDelegatingPasswordEncoder();
    encoder.setDefaultPasswordEncoderForMatches(NoOpPasswordEncoder.getInstance());   // legacy rows have no {id} prefix
    return encoder;
}
```

Implement `UserDetailsPasswordService` so each legacy user is re-hashed with bcrypt on their next successful login; for users who never log in, run a one-off job that hashes the plaintext (prefix `{bcrypt}`), then remove the `NoOp` default. This holds only when the unprefixed rows are plaintext: unprefixed bcrypt hashes (`$2a$...`) take `new BCryptPasswordEncoder()` as that default instead (rows mixing both: delegate by the `$2` prefix) - under `NoOp` the stored hash itself would log in. Old pods cannot verify re-hashed rows, so the encoder ships a release before the re-hash.

### CORS

```java
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

@Bean
UrlBasedCorsConfigurationSource corsConfigurationSource(CorsProperties props) {   // @ConfigurationProperties("app.cors")
    var config = new CorsConfiguration();
    config.setAllowedOrigins(props.allowedOrigins());                         // never "*" with credentials
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-XSRF-TOKEN"));
    config.setAllowCredentials(true);
    config.setMaxAge(3600L);
    var src = new UrlBasedCorsConfigurationSource();
    src.registerCorsConfiguration("/api/**", config);   // cross-origin form login: also /login, /logout
    return src;
}
```

`@Value` cannot bind a YAML sequence - bind lists through `@ConfigurationProperties` (or use a comma-separated string with `@Value`).

### CSRF (stateful SPA)

```java
// JS-readable cookie token (CookieCsrfTokenRepository.withHttpOnlyFalse()), echoed in X-XSRF-TOKEN.
// spa() keeps BREACH (XOR) protection for rendered tokens, accepts the raw cookie value from the header,
// and loads the token on every request so the cookie is written on the first GET. Security 7.0+; on
// Security 6 hand-write the same CsrfTokenRequestHandler (plain + XOR delegates, header decides).
http.csrf(csrf -> csrf.spa());
// SPA on a sibling subdomain cannot read a host-only cookie: csrf.spa().csrfTokenRepository(repo) with
// repo.setCookieCustomizer(c -> c.domain("example.com")); a token from a CsrfToken endpoint is masked - 403 in the header.
```

### Security headers

Every chain already writes `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, cache-control, and HSTS (1 year, includeSubDomains, on HTTPS requests only); browser-facing chains add a CSP - `http.headers(h -> h.contentSecurityPolicy(csp -> csp.policyDirectives("default-src 'self'; script-src 'self'")))`. Behind a TLS-terminating proxy, set `server.forward-headers-strategy` so requests are recognized as secure and HSTS is written.

### Webhook endpoints

External webhooks authenticate by signature, not JWT: a dedicated chain with `permitAll`, verification in the controller or a filter. Verify per the provider's scheme - raw-body HMAC (Stripe, GitHub) takes the body as `@RequestBody byte[]` (a `String` is charset-decoded and a DTO re-serialized, both changing the signed bytes); field-signature schemes (Adyen notifications sign selected fields, carried in the payload) verify over the parsed fields exactly as the provider documents. Compare in constant time (`MessageDigest.isEqual`) - the same rule for API keys checked in a filter. An unverifiable payload is 400 (not a server fault); providers that retry non-2xx will retry it, which is harmless because it keeps failing - alert on verification failures (a rotated secret fails genuine events too). Adyen's Java library ships `HMACValidator` for its notification signatures - use the provider's validator where one exists.

```java
@Bean @Order(0)
SecurityFilterChain webhookChain(HttpSecurity http) throws Exception {
    return http.securityMatcher("/webhooks/**")
        .authorizeHttpRequests(a -> a.anyRequest().permitAll())
        .csrf(AbstractHttpConfigurer::disable)
        .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
        .build();
}
```

### Tests

`@WebMvcTest` does not load custom `SecurityFilterChain` or `@EnableMethodSecurity` configuration - without `@Import` the tests run against Boot's default security and pass for the wrong reason. On Boot 4 the slice gets Spring Security's auto-configuration only from `spring-boot-starter-security-test`. Stub `JwtDecoder` so the imported chain has a decoder bean regardless of test properties and no request reaches the IdP, and mock the controller's collaborators:

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(OrderController.class)
@Import({SecurityConfig.class, MethodSecurityConfig.class})
class OrderControllerSecurityTest {
    @Autowired MockMvc mockMvc;
    @MockitoBean OrderService orderService;
    @MockitoBean JwtDecoder jwtDecoder;

    @Test void unauthenticated_returns_401() throws Exception {
        mockMvc.perform(get("/api/orders")).andExpect(status().isUnauthorized());
    }

    @Test void realm_role_maps_to_authority() throws Exception {
        mockMvc.perform(get("/api/admin/orders")
                // Feed the REAL converter, not literal authorities - .authorities(literal) would
                // pass even when the claim mapping is broken
                .with(jwt().jwt(j -> j.subject("user-123")
                        .claim("realm_access", Map.of("roles", List.of("admin"))))
                    .authorities(new KeycloakRealmRoleConverter())))
            .andExpect(status().isOk());
    }
}
```

A mapping configured through properties has no class to instantiate: `@Autowired JwtAuthenticationConverter` (Boot's bean is in the slice) and pass `converter.convert(jwt).getAuthorities()`. `@MockitoBean` on a service replaces the Spring proxy, so its `@PreAuthorize` does not run - assert method-security rules against the real bean in a `@SpringBootTest`.

## Output Format

In every mode, emit the `**Stack:**` line once, then one block per `SecurityFilterChain` of the target state, in order, listing its endpoints and mapping each method-security rule into the block of the chain that serves it, then the `Cross-cutting:` block. `CSRF` and `Session` state the effective value, defaults included. A request to fix or extend existing configuration is a review: findings, then the target state. When reviewing, the consuming workflow owns the finding envelope; invoked standalone, list findings first - `### [Must|Recommend] file:line` (pasted input: `Class.method`), then `Issue:` and `Fix:` as separate paragraphs, `[Must]` first, `[Must]` when it allows an auth bypass or IDOR, exposes data or endpoints, weakens credential storage or a signature check (a non-constant-time compare included), breaks an auth flow, or lets a security test pass without loading the configuration it asserts, `[Recommend]` otherwise - then the blocks of the target state. A missing matcher-less catch-all is itself a finding. Vulnerabilities outside Spring Security's surface seen in passing (SQL injection, SSRF) get one `Out of scope: {issue} at {file:line}` line each.

```
**Stack:** Spring Security {version | unknown} on {MVC | WebFlux}
```

```
Chain: {securityMatcher pattern | no securityMatcher - catch-all} (order {n})

Auth: {JWT | httpBasic | form | api-key - <header> | signature - <scheme> | none}

CSRF: {enabled - <repository/handler> | enabled - default | disabled - reason}

Session: {STATELESS | IF_REQUIRED}

CORS Origins: {list | N/A - same-origin | N/A - not browser-facing}

JWT Issuer: {URI | allowlist - <source>}{ + aud <value>} {only when Auth is JWT}

Headers: {defaults | CSP + defaults | disabled - reason}

Endpoints:
- {path pattern}: {permitAll | authenticated | denyAll | hasRole(X) | hasAuthority(X) | hasAnyRole(X,...) | hasAnyAuthority(X,...) | access(<manager>)}
- {Class.method}: {@PreAuthorize | @PostAuthorize | @Secured}({expr})
```

```
Cross-cutting:
- Method security: {@EnableMethodSecurity present | missing}; @Secured {enabled | unenforced | none}
- Password encoder: {encoder + legacy-row migration | N/A}
- Authority mapping: {claim -> authority rule | N/A}
- Tenant allowlist: {source + refresh | N/A}
- Outside Spring: {controls enforced by network or infrastructure | none}
```

## Avoid

- `WebSecurityConfigurerAdapter`, `antMatchers()` (removed in Spring Security 6), `and()`, `authorizeRequests()`, `AntPathRequestMatcher` / `MvcRequestMatcher` (removed in 7), `@EnableGlobalMethodSecurity` (deprecated)
- Testing roles with literal `.authorities(...)` instead of the production converter
