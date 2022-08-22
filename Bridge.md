### Installation

In a Spring Security webapp, you must install the following bridge:

```java
@Import(Pac4jSpringSecurityConfig.class)
```

In a Spring Security **reactive** webapp, you must install the following bridge:

```java
@Import(Pac4jSpringSecurityReactiveConfig.class)
```
