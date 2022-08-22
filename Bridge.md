### 1) Installation

In a Spring Security Boot webapp, the bridge from pac4j to Spring security will be **automatically installed**.

In a non-Boot Spring Security webapp, you need to import the bridge configuration:

```java
@Import(Pac4jSpringSecurityConfig.class)
```


### 2) OPTIONAL specific usage (`Pac4jEntryPoint`)

If you use the *pac4j* `AnonymousClient` or no `SecurityFilter` at all, the user transmitted to Spring Security will be anonymous and the entry point will be called for protected URLs.
So you can use the `Pac4jEntryPoint` with a specific client to start the login process with the corresponding identity provider:

```xml
<bean id="casEntryPoint" class="org.pac4j.springframework.security.web.Pac4jEntryPoint">
    <property name="config" ref="config" />
    <property name="clientName" value="CasClient" />
</bean>
<security:http pattern="/**" entry-point-ref="casEntryPoint">
    ...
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
...
```
