[Spring Security](https://docs.spring.io/spring-security/reference/)

Spring security is implemented using **Servlet filters** in the background. We can achieve security in declarative or programmatic manner.

We use both NoOP {noop} and BCrypt algorithms for encrypting the password. {noop} is a placeholder in Spring Security that signifies no password encoding (plain text), suitable only for testing, while **bcry**pt is a robust, computationally intensive password hashing algorithm designed for secure production environments. 

#### NoOp ####
* **Functionality**: `NoOpPasswordEncoder` does nothing; it simply compares the raw, plain-text password provided by the user with the plain-text password stored in the system.
* **Security**: It offers no security. Storing passwords in plain text is a major security vulnerability, as anyone who gains access to the database can read all passwords.
* **Usage**: It is intended strictly for legacy systems, testing, or development environments to simplify the process, and is explicitly marked as insecure and deprecated for production use in Spring Security. 

#### Bcrypt #### 
* **Functionality**: Bcrypt is a well-established, adaptive, and deliberately slow password hashing function that has been in use since 1999. It uses a salt automatically to protect against rainbow table attacks and an adjustable "cost factor" (number of rounds) to make brute-force attacks computationally expensive.
* **Security**: It is considered highly secure for storing passwords. The adjustable cost factor allows the algorithm to be slowed down over time to keep pace with increases in computational power.
* **Usage**: It is widely recommended for use in production environments for securely storing user passwords.

### InMemoryUserDetailsManager ###
`InMemoryUserDetailsManager` is a core component in Spring Security that provides a non-persistent, in-memory storage mechanism for user details. It is primarily intended for testing and demonstration purposes, not for production applications. 

#### Key Characteristics ####
* **Non-Persistent**: User data (usernames, passwords, roles) is stored in an in-memory map and is lost when the application restarts.
* **Implementation**: It implements both the `UserDetailsService` and `UserDetailsManager` interfaces. This means it can not only load user details by username but also manage users (create, update, delete, change password) programmatically at runtime.
* **Purpose**: It is an excellent tool for quickly setting up security in development environments without the need for a persistent database.

**Configuration Example (Java Config)**

```
@Configuration
public class DemoSecurityConfig {
    @Bean
    public InMemoryUserDetailsManager userDetailsManager() {
        UserDetails john = User.builder()
                .username("john")
                .password("{noop}test123")
                .roles("EMPLOYEE")
                .build();

        UserDetails mary = User.builder()
                .username("mary")
                .password("{noop}test123")
                .roles("EMPLOYEE", "MANAGER")
                .build();

        UserDetails susan = User.builder()
                .username("susan")
                .password("{noop}test123")
                .roles("EMPLOYEE", "MANAGER", "ADMIN")
                .build();

        return new InMemoryUserDetailsManager(john, mary, susan);
    }
}
```
#### Using the DB to store credentials ####
- Add the DB details in `application.yml` file.
```
spring:
  application:
    name: cruddemo
  datasource:
    url: jdbc:mysql://localhost:3306/task_list_application
    username: springstudent
    password: springstudent
  security:
    user:
      name: christy
      password: test123
```
### UserDetailsManager ###
An extension of the [UserDetailsService](https://docs.spring.io/spring-security/site/docs/4.0.x/apidocs/org/springframework/security/core/userdetails/UserDetailsService.html) which provides the ability to create new users and update existing ones.
We use this to get the data from the DB instead of hard coding as above.
```
@Bean
public UserDetailsManager userDetailsManager(DataSource dataSource) {
    return new JdbcUserDetailsManager(dataSource);
}
```
If you are using custom tables we can use queries to check the credentials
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

#### Cross-Site Request Forgery (CSRF) ####
CSRF or XSRF is a web security vulnerability that tricks a logged-in user's browser into executing unwanted actions on a trusted website, such as changing passwords or transferring funds. It exploits the trust a site has in a user's browser, which automatically includes authentication cookies with requests.
##### Key Aspects of CSRF: #####
* **Mechanism** : An attacker creates a malicious, state-changing request (e.g., hidden forms, `<img src="...">` tags) on a different site, which the victim’s browser submits automatically.
* **Requirements**: The attack works if the user has an active session, the site relies only on cookies for authentication, and the request parameters are predictable.
* **Impact**: Attackers can force actions like changing email addresses, modifying passwords, or making purchases.
* **Difference from XSS**: While Cross-Site Scripting (XSS) exploits the trust a user has in a site, CSRF exploits the trust a site has in a user's browser.

##### Common Mitigation Techniques: #####
* **Anti-CSRF Tokens** : Using unique, secret, and unpredictable tokens (nonces) for each state-changing request.
* **SameSite Cookie Attribute**: Setting cookies to `SameSite=Strict` or `SameSite=Lax` ensures browsers do not send cookies with cross-site requests.
* **Referer/Origin Header Validation**: Checking that the HTTP request originated from the expected, trusted domain.
* **Re-authentication**: Requiring users to re-enter passwords or provide additional verification for sensitive actions.

#### Cross-site scripting (XSS) ####
Cross-site scripting (XSS) is a web security vulnerability that allows an attacker to inject malicious client-side scripts (typically JavaScript) into web pages viewed by other users. The user's browser executes the malicious script because it appears to come from a trusted source, enabling the attacker to compromise the user's interaction with the application. 

##### How XSS Attacks Work #####
XSS attacks occur when a web application uses unvalidated or unencoded user input in its output. The malicious script can then: 
* **Steal sensitive data** like cookies, session tokens, and login credentials, allowing the attacker to impersonate the user.
* **Perform actions** on behalf of the user, potentially with elevated privileges if the victim is an administrator.
* **Modify page content** (virtual defacement) or redirect the user to malicious websites.
* **Access sensitive APIs** like geolocation, microphone, and webcam, often through social engineering to gain user permission. 

##### Types of XSS Attacks #####
There are three primary types of XSS attacks:
* **Reflected XSS (Non-Persistent)**: The malicious script is part of the HTTP request and is immediately "reflected" back in the server's response (e.g., in a search result or error message). The attacker typically uses social engineering (like a malicious link in an email) to trick a victim into clicking a URL containing the payload.
* **Stored XSS (Persistent)**: The most damaging type, where the malicious payload is permanently stored on the target server (e.g., in a database, comment field, or forum post). The script is then served to any user who views the compromised page, without the need for an external delivery mechanism.
* **DOM-based XSS**: The vulnerability exists entirely within client-side code that processes data from an untrusted source (like the URL fragment) in an unsafe way, usually by writing it back to the Document Object Model (DOM). The malicious data may never even reach the server, making it difficult to detect with server-side tools like Web Application Firewalls (WAFs). 

##### Prevention and Mitigation #####
Preventing XSS requires a defense-in-depth approach, focusing on treating all user input as untrusted. 
* **Output Encoding**: The most effective defense. Encode all user-controllable data based on the context where it will be placed in the HTML output (e.g., HTML body, attribute, JavaScript, CSS, or URL context) to ensure the browser treats it as data, not executable code.
* **Input Validation**: Filter input as strictly as possible upon arrival, allowing only expected or valid data formats.
* **HTML Sanitization**: If rich HTML content is necessary (e.g., in a comment section), use a reputable library like DOMPurify to safely parse and clean the HTML, removing any unsafe elements or attributes.
* **Content Security Policy (CSP)**: Implement a robust Content Security Policy (CSP) as a final layer of defense. CSP is an HTTP header that restricts the dynamic resources (scripts, styles, etc.) the browser is allowed to load, which can block XSS attacks even if a vulnerability exists.
* **Secure Cookies**: Set the HttpOnly flag on cookies to prevent client-side JavaScript from accessing them, which mitigates the impact of session hijacking.

##### When to use CSRF protection #####
* The Spring Security team recommends 
    - Use CSRF protection for any normal browser web requests.
    - traditional web apps with HTML forms to add/modify data.
* If you are building a REST API for non-browser clients
    - you may want to disable CSRF protection
* In general, not required for stateless REST APIs
    - That use POST, PUT, DELETE and/or PATCH

```
@Bean
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
	http.authorizeHttpRequests(configurer ->
			configurer
					.requestMatchers(HttpMethod.GET, "/api/tasklist").hasRole("EMPLOYEE")
					.requestMatchers(HttpMethod.GET, "/api/tasklist/**").hasRole("EMPLOYEE")
					.requestMatchers(HttpMethod.POST, "/api/tasklist").hasRole("MANAGER")
					.requestMatchers(HttpMethod.PUT, "/api/tasklist").hasRole("MANAGER")
                                        .requestMatchers(HttpMethod.PATCH, "/api/tasklist/**").hasRole("MANAGER")
					.requestMatchers(HttpMethod.DELETE, "/api/tasklist/**").hasRole("ADMIN")
	);

	// use Http Basic authentication
	http.httpBasic(Customizer.withDefaults());

	// disable Cross Site Request Forgery (CSRF)
	http.csrf(csrf -> csrf.disable());

	return http.build();
}
```

