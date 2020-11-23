## 1) Spring Security logout filter

Like for any Spring Security webapp, you can use the default logout filter for application logout:

```xml
<security:logout logout-success-url="/" />
```

### 2) *pac4j* logout filter

But you can also define a logout endpoint using the *pac4j* `LogoutFilter` to handle logout.

**>> Read the [documentation](http://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

You can define it in a Spring context file:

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

#### Specific path logout configuration

You can also apply the `LogoutFilter` only for a specific suffix path using the `setSuffix` method:

```java
    @Configuration
    @Order(15)
    public static class DefaultWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {

        @Autowired
        private Config config;

        protected void configure(final HttpSecurity http) {

            final CallbackFilter callbackFilter = new CallbackFilter(config);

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

The default internal components of the `LogoutFilter` are: `JEESessionStore.INSTANCE`, `JEEHttpActionAdapter.INSTANCE`, `DefaultLogoutLogic.INSTANCE` and `JEEContextFactory.INSTANCE`.
