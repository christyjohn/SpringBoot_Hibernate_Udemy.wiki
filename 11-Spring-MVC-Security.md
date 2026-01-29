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
- Create a `@GetMapping("/showMyLoginPage")` which will return a `login-page` template. In the `login-page.html` give the form action as `/authenticateTheUser`
#### Controller ####
``` 
@Controller
public class LoginController {
    @GetMapping("/showMyLoginPage")
    public String showMyLoginPage() {

        return "login-page";
    }
}
```

### Login page ###
```
form action="#" th:action="@{/authenticateTheUser}" method="POST">
    <!-- Check for login error -->
    <div th:if="${param.error}">
        <i class="failed">Sorry! You entered invalid username/password.</i>
    </div>
    <p>
        User name: <input type="text" name="username" />
    </p>
    <p>
        Password: <input type="password" name="password" />
    </p>
    <input type="submit" value="Login" />
</form>
```
**NB** - make sure the names of the input fields are the ones expected by Spring Security as given above.
### Logout ###
- Add the following code to the page where you want logout button, and append the filterchain() in SecurityCofig class with logout logic (`logout(logout -> logout.permitAll());`).
```
<!-- Check for logout -->
<div th:if="${param.logout}">
    <div class="alert alert-success col-xs-offset-1 col-xs-10">
        You have been logged out.
    </div>
</div>
```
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
                        .permitAll()
            ).logout(logout -> logout.permitAll());

    return http.build();
}
```

### Show User Name and User Role ###
- Add the following to the html page.

```
<html lang="en" 
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">

<!-- display user name and role -->
<p>
    User: <span sec:authentication="principal.username"></span>
    <br><br>
    Role(s): <span sec:authentication="principal.authorities"></span>
</p>
```
You can add role restricted pages by adding request matchers to the security config. You can also add custom access-denied pages also by adding exception handling. Add the corresponding controllers and templates too.
```
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(configurer->
                configurer
                        .requestMatchers("/").hasRole("EMPLOYEE")
                        .requestMatchers("/leaders/**").hasRole("MANAGER")
                        .requestMatchers("/systems/**").hasRole("ADMIN")
                        .anyRequest()
                        .authenticated()
            ).formLogin(form ->
                form
                        .loginPage("/showMyLoginPage")
                        .loginProcessingUrl("/authenticateTheUser")
                        .permitAll()
            ).logout(logout -> logout.permitAll()
            )
            .exceptionHandling(configurer ->
                    configurer.accessDeniedPage("/access-denied")
            );

    return http.build();
}
```
### Restrict content based on role ###
```
Only perople with role 'MANAGER' can see the below link
<div sec:authorize="hasRole('MANAGER')">
<!-- Add a link to point to /leaders ... this is for the managers -->
    <p>
        <a th:href="@{/leaders}">Leadership Meeting</a>
        (Only for Manager peeps)
    </p>
</div>
```

### Adding JDBC Support - use DB for credentials and roles ###
- Add the following to the POM file
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
``` 
- Replace the udserDetailsManager()
```
@Bean
public UserDetailsManager userDetailsManager(DataSource dataSource) {
    return new JdbcUserDetailsManager(dataSource);
}
```
- if db has custom tables use query
```
@Bean
public UserDetailsManager userDetailsManager(DataSource dataSource) {
    JdbcUserDetailsManager jdbcUserDetailsManager = new JdbcUserDetailsManager(dataSource);
       
    // define query to retrieve a user by username
    jdbcUserDetailsManager.setUsersByUsernameQuery(
                "select user_id, pw, active from members where user_id=?");

    // define query to retrieve the authorities/roles by username
    jdbcUserDetailsManager.setAuthoritiesByUsernameQuery(
                "select user_id, role from roles where user_id=?");

    return jdbcUserDetailsManager;
}
```