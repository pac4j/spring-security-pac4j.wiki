## 1) Spring Security logout filter

Like for any Spring Security webapp, you can use the default logout filter (in your Spring context XML file) for application logout:

```xml
<security:logout logout-success-url="/" />
```

### 2) Pac4j logout filter

But you can also use the *pac4j* `LogoutFilter` which can handle:
 
- the local logout by removing the pac4j profiles from the session (it can be used for the front-channel logout from the identity provider in case of a central logout)
- the central logout by calling the identity provider logout endpoint.


It has the following behaviour:

1) If the `localLogout` property is `true`, the pac4j profiles are removed from the web session (and the web session is destroyed if the `destroySession` property is `true`)

2) A post logout action is computed as the redirection to the `url` request parameter if it matches the `logoutUrlPattern` or to the `defaultUrl` if it is defined or as a blank page otherwise

3) If the `centralLogout` property is `true`, the user is redirected to the identity provider for a central logout and
then optionally to the post logout redirection URL (if it's supported by the identity provider and if it's an absolute URL).
If no central logout is defined, the post logout action is performed directly.


The following parameters are available:

1) `defaultUrl` (optional): the default logout url if no `url` request parameter is provided or if the `url` does not match the `logoutUrlPattern` (not defined by default)

2) `logoutUrlPattern` (optional): the logout url pattern that the `url` parameter must match (only relative urls are allowed by default)

3) `localLogout` (optional): whether a local logout must be performed (`true` by default)

4) `destroySession` (optional):  whether we must destroy the web session during the local logout (`false` by default)

5) `centralLogout` (optional): whether a central logout must be performed (`false` by default).


You can define it in the `securityContext.xml` file:

```xml
<bean id="pac4jLogoutFilter" class="org.pac4j.springframework.security.web.LogoutFilter">
    <property name="config" ref="config" />
    <property name="defaultUrl" value="/?defaulturlafterlogout" />
    <property name="destroySession" value="true" />
</bean>
<security:http create-session="never" pattern="/pac4jLogout*" entry-point-ref="noEntryPoint">
    <security:custom-filter position="BASIC_AUTH_FILTER" ref="pac4jLogoutFilter" />
</security:http>

<bean id="pac4jCentralLogoutFilter" class="org.pac4j.springframework.security.web.LogoutFilter">
    <property name="config" ref="config" />
    <property name="defaultUrl" value="http://localhost:8080/?defaulturlafterlogoutafteridp" />
    <property name="localLogout" value="false" />
    <property name="centralLogout" value="true" />
    <property name="logoutUrlPattern" value="http://localhost:8080/.*" />
</bean>
<security:http create-session="never" pattern="/pac4jCentralLogout*" entry-point-ref="noEntryPoint">
    <security:custom-filter position="BASIC_AUTH_FILTER" ref="pac4jCentralLogoutFilter" />
</security:http>
```

Or via Java configuration:

```java
@EnableWebSecurity
public class SecurityConfig {

    ...

    @Configuration
    @Order(13)
    public static class Pac4jLogoutWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {

        @Autowired
        private Config config;

        protected void configure(final HttpSecurity http) throws Exception {

            final LogoutFilter filter = new LogoutFilter(config, "/?defaulturlafterlogout");
            filter.setDestroySession(true);

            http
                    .antMatcher("/pac4jLogout")
                    .addFilterBefore(filter, BasicAuthenticationFilter.class)
                    .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.NEVER);
        }
    }

    @Configuration
    @Order(14)
    public static class Pac4jCentralLogoutWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {

        @Autowired
        private Config config;

        protected void configure(final HttpSecurity http) throws Exception {

            final LogoutFilter filter = new LogoutFilter(config, "http://localhost:8080/?defaulturlafterlogoutafteridp");
            filter.setLocalLogout(false);
            filter.setCentralLogout(true);
            filter.setLogoutUrlPattern("http://localhost:8080/.*");

            http
                    .antMatcher("/pac4jCentralLogout")
                    .addFilterBefore(filter, BasicAuthenticationFilter.class)
                    .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.NEVER);
        }
    }
    
    ...
}
```

### 3) Specific path logout configuration

You can also apply the `LogoutFilter` only for a specific suffix path using the `setSuffix` method:

```java
    @Configuration
    @Order(15)
    public static class DefaultWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {

        @Autowired
        private Config config;

        protected void configure(final HttpSecurity http) {

            final CallbackFilter callbackFilter = new CallbackFilter(config);
            callbackFilter.setMultiProfile(true);

            final LogoutFilter logoutFilter = new LogoutFilter(config, "/?defaulturlafterlogout");
            logoutFilter.setDestroySession(true);
            logoutFilter.setSuffix("/pac4jLogout");

            http
                    .authorizeRequests()
                        .antMatchers("/protected/**").authenticated()
                        .anyRequest().permitAll()
                    .and()
                    .exceptionHandling().authenticationEntryPoint(new Pac4jEntryPoint(config, "CasClient"))
                    .and()
                    .addFilterBefore(callbackFilter, BasicAuthenticationFilter.class)
                    .addFilterBefore(logoutFilter, CallbackFilter.class)
                    .csrf().disable()
                    .logout()
                        .logoutSuccessUrl("/");
        }
    }
```
