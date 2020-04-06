### 1) Using the `SecurityFilter`

You can protect (authentication + authorizations) the urls of your Spring Security application by using the `SecurityFilter` and declaring the filter in the appropriate `security:http` section. It has the following behaviour:

1) If the HTTP request matches the `matchers` configuration (or no `matchers` are defined), the security is applied. Otherwise, the user is automatically granted access.

2) First, if the user is not authenticated (no profile) and if some clients have been defined in the `clients` parameter, a login is tried for the direct clients.

3) Then, if the user has a profile, authorizations are checked according to the `authorizers` configuration. If the authorizations are valid, the user is granted access. Otherwise, a 403 error page is displayed.

4) Finally, if the user is still not authenticated (no profile), the user is redirected to the appropriate identity provider if the first defined client is an indirect one in the `clients` configuration. Otherwise, a 401 error page is displayed.


The following parameters are available:

1) `config`: the security configuration previously defined

2) `clients` (optional): the list of client names (separated by commas) used for authentication:
- in all cases, this filter requires the user to be authenticated. Thus, if the `clients` is blank or not defined, the user must have been previously authenticated
- if the `client_name` request parameter is provided, only this client (if it exists in the `clients`) is selected.

3) `authorizers` (optional): the list of authorizer names (separated by commas) used to check authorizations:
- if the `authorizers` is blank or not defined, no authorization is checked and only the `csrfCheck` authorizer is applied
- the following authorizers are available by default (without defining them in the configuration):
  * `isFullyAuthenticated` to check if the user is authenticated but not remembered, `isRemembered` for a remembered user, `isAnonymous` to ensure the user is not authenticated, `isAuthenticated` to ensure the user is authenticated (not necessary by default unless you use the `AnonymousClient`)
  * `csrfCheck` to check that the CSRF token has been sent as the `pac4jCsrfToken` header or parameter in a POST request.

4) `matchers` (optional): the list of matcher names (separated by commas) that the request must satisfy to check authentication/authorizations:
- if the `matchers` is blank or not defined, it is satisfied and the `securityHeaders,csrfToken` matchers are applied
- the following matchers are available by default (without defining them in the configuration):
  * `hsts` to use the `StrictTransportSecurityMatcher` authorizer, `nosniff` for `XContentTypeOptionsMatcher`, `noframe` for `XFrameOptionsMatcher`, `xssprotection` for `XSSProtectionMatcher`, `nocache` for `CacheControlMatcher` or `securityHeaders` for the five previous authorizers
  * `csrfToken` to use the `CsrfTokenGeneratorMatcher` with the `DefaultCsrfTokenGenerator` (it generates a CSRF token and saves it as the `pac4jCsrfToken` request attribute and in the `pac4jCsrfToken` cookie)
  * `allowAjaxRequests` to allow CORS requests
  * `get`, `put`, `post`, `delete` to allow the associated HTTP methods.

5) `multiProfile` (optional): it indicates whether multiple authentications (and thus multiple profiles) must be kept at the same time (`false` by default).

You can define it in the `securityContext.xml` file:

```xml
<security:authentication-manager />
<bean id="noEntryPoint" class="org.pac4j.springframework.security.web.Pac4jEntryPoint" />

<bean id="facebookSecurityFilter" class="org.pac4j.springframework.security.web.SecurityFilter">
    <property name="config" ref="config" />
    <property name="clients" value="FacebookClient" />
</bean>
<security:http create-session="always" pattern="/facebook/**" entry-point-ref="noEntryPoint">
    <security:custom-filter position="BASIC_AUTH_FILTER" ref="facebookSecurityFilter" />
</security:http>
```

Or via Java configuration:

```java
@EnableWebSecurity
public class SecurityConfig {

    ...

    @Autowired
    private Config config;

    protected void configure(final HttpSecurity http) throws Exception {

        final SecurityFilter filter = new SecurityFilter(config, "FacebookClient");
        filter.setMatchers("excludedPath");

        http
               .antMatcher("/facebook/**")
               .addFilterBefore(filter, BasicAuthenticationFilter.class)
               .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.ALWAYS);
    }
        
    ...
```

You don't need any authentication provider (thus the empty authentication manager).

If you use the `SecurityFilter`, it will handle all the login process and authorization checks for you. So the defined entry point (`noEntryPoint`) of the corresponding `security:http` section should never be called.

You can still perform additional authorization checks with Spring Security AFTER the user has been authenticated and authorized by *pac4j*:

```xml
<security:http create-session="always" pattern="/saml2/**" entry-point-ref="noEntryPoint">
    <security:custom-filter position="BASIC_AUTH_FILTER" ref="samlSecurityFilter" />
    <security:intercept-url pattern="/saml2/admin.jsp" access="hasRole('ADMIN')" />
    <security:intercept-url pattern="/saml2/**" access="isAuthenticated()" />
</security:http>
```

or

```java
http
.antMatcher("/saml/**")
    .authorizeRequests()
        .antMatchers("/saml/admin.html").hasRole("ADMIN")
        .antMatchers("/saml/**").authenticated()
    .and()
    .addFilterBefore(new SecurityFilter(config, "Saml2Client"), BasicAuthenticationFilter.class);
```

### 2) Using the `Pac4jEntryPoint`

If you use the *pac4j* `AnonymousClient` or no `SecurityFilter` at all, the user transmitted to Spring Security will be anonymous and the entry point will be called for protected URLs.
So you can use the `Pac4jEntryPoint` with a specific client to start the login process with the corresponding identity provider:

```xml
<bean id="casEntryPoint" class="org.pac4j.springframework.security.web.Pac4jEntryPoint">
    <property name="config" ref="config" />
    <property name="clientName" value="CasClient" />
</bean>
<security:http pattern="/**" entry-point-ref="casEntryPoint">
    <security:custom-filter position="BASIC_AUTH_FILTER" ref="callbackFilter" />
    <security:intercept-url pattern="/cas/**" access="isAuthenticated()" />
</security:http>
```

or

```java
http
.authorizeRequests()
    .antMatchers("/cas/**").authenticated()
    .anyRequest().permitAll()
.and()
.exceptionHandling().authenticationEntryPoint(new Pac4jEntryPoint(config, "CasClient"))
.and()
.addFilterBefore(callbackFilter, BasicAuthenticationFilter.class);
```

## 3) Check the user roles via the `@RequireAnyRole` and the `@RequireAllRoles` annotations (for Spring Boot/MVC with `spring-webmvc-pac4j`)

First, you must register the annotations and the components:

```java
@ComponentScan(basePackages = { "org.pac4j.springframework.annotation", "org.pac4j.springframework.component" })
```

or

```java
@Import({ComponentConfig.class, AnnotationConfig.class})
```

Then, for a web application, you can use the annotations in the `ui` package (for "User Interface"): `org.pac4j.springframework.annotation.ui.RequireAnyRole` or `org.pac4j.springframework.annotation.ui.RequireAllRoles`.

Or for a web service, you can use the annotations in the `ws` package (for "Web Service"): `org.pac4j.springframework.annotation.ws.RequireAnyRole` or `org.pac4j.springframework.annotation.ws.RequireAllRoles`:

```java
@RequestMapping("/facebookadmin/index.html")
@RequireAnyRole("ROLE_ADMIN")
public String facebookadmin(final Map<String, Object> map) {
    return protectedIndex(map);
}
```
