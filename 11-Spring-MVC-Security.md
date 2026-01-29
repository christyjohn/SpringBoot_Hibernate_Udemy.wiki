[Spring Security](https://docs.spring.io/spring-security/reference/)

🌱 **What is Spring Security?**

Spring Security is a powerful framework that provides authentication, authorization, and protection against common security attacks for Java & Spring-based applications.

* It is:
    * **Filter-based**
    * **Highly customizable**
    * **Framework-agnostic at the core** (works beyond just Spring MVC)
    * Designed around s**eparation of concern**s

* **Core problems it solves**
    * Who are you? → **Authentication**
    * What are you allowed to do? → **Authorization**
    * How do we protect endpoints? → **Security filters**
    * How do we store identity across requests? → **SecurityContext**

Spring security is implemented using **Servlet filters** in the background.

- Servlet Filters are used to pre-process / post process web requests
- Servlet Filters can route web requests based on security logic.
- Spring provides the bulk of security functionality with servlet filters.

### Spring Security Flow ###
![Spring Security Flow](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Af1NZoTCuXYPzZlVAnmKhbA.png)

At a high level
```
HTTP Request
   ↓
Spring Security Filter Chain
   ↓
Authentication
   ↓
Authorization
   ↓
Controller / Resource

```
### Enable Login ##
```
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(configurer->
                configurer.anyRequest()
                        .authenticated()
            ).formLogin(form ->
                form
                        .loginPage("/showMyLoginPage")
                        .loginProcessingUrl("/authenticateTheUser")
                        .permitAll());

    return http.build();
}
```