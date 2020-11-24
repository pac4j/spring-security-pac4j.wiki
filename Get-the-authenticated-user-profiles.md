### 1) Using the `SecurityContextHolder`

Like for any Spring Security web application, you can get the authenticated user via the `SecurityContextHolder.getContext().getAuthentication()`.
If the user is authenticated or remembered, the appropriate token will be stored in the context: `Pac4jAuthenticationToken` or `Pac4jRememberMeAuthenticationToken`.
As both implement the same interface: `Pac4jAuthentication` you should use it and get the main profile (`getProfile` method) or all profiles (`getProfiles` method) of the authenticated user: 

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
if (auth != null && auth instanceof Pac4jAuthentication) {
    Pac4jAuthentication token = (Pac4jAuthentication) auth;
    UserProfile profile = token.getProfile();
}
```

### 2) Using the `SpringSecurityProfileManager`

You can get the profile(s) of the authenticated user using the `SpringSecurityProfileManager` (extending the `ProfileManager`).

**>> Read the [documentation](http://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Example:

```java
WebContext context = new JEEContext(request, response);
SpringSecurityProfileManager manager = new SpringSecurityProfileManager(context);
Optional<UserProfile> profile = manager.getProfile();
```

### 3) Using the automatically built `ProfileManager` (for Spring Boot/MVC apps using the `spring-webmvc-pac4j` library)

First, you must register the components:

```java
@ComponentScan(basePackages = "org.pac4j.springframework.component")
```

or

```java
@Import(ComponentConfig.class)
```

Then, you can inject the `ProfileManager` (and for other needs the `JEEContext`):

```java
@Autowired
private ProfileManager profileManager;
```

and retrieve the user profile(s).
