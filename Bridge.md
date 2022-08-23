### Installation

In a Spring Security (reactive) Boot webapp, the bridge is automatically installed.

If you don't use Spring Boot, you must explicitly declare it:

```java
@Import(Pac4jSpringSecurityConfig.class)
```
