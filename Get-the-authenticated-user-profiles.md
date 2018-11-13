### 1) Using the `SecurityContextHolder`

Like for any Spring Security web application, you can get the authenticated user via the `SecurityContextHolder.getContext().getAuthentication()`.
If the user is authenticated or remembered, the appropriate token will be stored in the context: `Pac4jAuthenticationToken` or `Pac4jRememberMeAuthenticationToken`.
As both implement the same interface: `Pac4jAuthentication` you should use it and get the main profile (`getProfile` method) or all profiles (`getProfiles` method) of the authenticated user: 

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
if (auth != null && auth instanceof Pac4jAuthentication) {
    Pac4jAuthentication token = (Pac4jAuthentication) auth;
    CommonProfile profile = token.getProfile();
}
```

The retrieved profile is at least a `CommonProfile`, from which you can retrieve the most common attributes that all profiles share. But you can also cast the user profile to the appropriate profile according to the provider used for authentication. For example, after a Facebook authentication:

```java
FacebookProfile facebookProfile = (FacebookProfile) commonProfile;
```

### 2) Using the `ProfileManager`

You can also use the pac4j components: `ProfileManager` and `J2EContext` to get the profile(s) of the authenticated user.

```java
WebContext context = new J2EContext(request, response);
ProfileManager manager = new ProfileManager(context);
List<CommonProfile> profiles = manager.getAll(true);
```

Using the `true` value means that the profiles will be retrieved from the web session (web applications) while `false` means that the profiles will be retrieved from the current HTTP request (web services).


### 3) Using the automatically built `ProfileManager` (for Spring Boot/MVC with `spring-webmvc-pac4j`)

First, you must register the components:

```java
@ComponentScan(basePackages = "org.pac4j.springframework.component")
```

or

```java
@Import(ComponentConfig.class)
```

Then, you can inject the `ProfileManager` (and for other needs the `J2EContext`):

```java
@Autowired
private ProfileManager profileManager;
```

and retrieve the user profile(s) using this component:

- `Optional<CommonProfile> getProfile()`
- `List<CommonProfile>  getProfiles()`.
