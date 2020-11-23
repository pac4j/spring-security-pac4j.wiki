You need to define a callback endpoint using the `CallbackFilter` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

The additional `suffix` property (optional) defines on which endpoint the filter applies (`/callback` by default) and the additional `applicationContext` property (optional), when defined, triggers the remaining Spring Security filters (defined along this filter).

It can be defined in a Spring context file:

```xml
<bean id="callbackFilter" class="org.pac4j.springframework.security.web.CallbackFilter">
    <property name="config" ref="config" />
</bean>
<security:http pattern="/**" entry-point-ref="noEntryPoint">
    ...
    <security:custom-filter position="BASIC_AUTH_FILTER" ref="callbackFilter" />
    ...
</security:http>
```

Or via Java configuration:

```java
@EnableWebSecurity
public class SecurityConfig {

    ...

    @Autowired
    private Config config;

    protected void configure(HttpSecurity http) throws Exception {

        CallbackFilter callbackFilter = new CallbackFilter(config);
        callbackFilter.setMultiProfile(true);

        http
            .antMatcher("/**")
            .addFilterBefore(callbackFilter, BasicAuthenticationFilter.class)
            ...
    }
    
    ...
}
```

The default internal components of the `CallbackFilter` are: `JEESessionStore.INSTANCE`, `JEEHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE` and `JEEContextFactory.INSTANCE`.
