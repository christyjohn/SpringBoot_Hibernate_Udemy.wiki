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