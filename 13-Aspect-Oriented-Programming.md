### **What problem does AOP solve?** ###
In real applications, some logic is needed everywhere but doesn’t belong to business logic:
* Logging
* Security checks
* Transaction management
* Performance monitoring
* Auditing
* Exception handling
* API Management

If you add these inside every service method, you get:
* Code duplication
* Messy business logic
* Harder maintenance
👉 `**AOP cleanly separates these “cross-cutting concerns” from core business logic.**`

**Core idea of AOP**
`Apply behavior to methods automatically, without modifying their code.`

#### Benefits of AOP ####
* **Code for Aspect is defined in a single class**
    * Much better than being scattered everywhere
    * Promotes code reuse and easier to change
* **Business code in your application is cleaner**
    * Only applies to business functionality
    * Reduces code complexity
* **Configurable**
    * Based on configuration, apply Aspects selectively to different parts of app
    * No need to make changes to main application code … very important!

**AOP: Advantages and disadvantages**
* Advantages
    * Reusable modules
    * Resolve code tangling
    * Resolve code scattering
    * Applied selectively based on configuration
* Disadvantages
    * Too many aspects and app flow is hard to follow
    * Minor performance cost for aspect execution (run-time weaving)

### **AOP Terminology** ###
1. **Aspect** - module or code for cross-cutting concern.
```
@Aspect
@Component
public class LoggingAspect { }
```
2. **Advice** - what action is taken and when it should be applied.

| **Advice Type** | **When it runs** |
| :--- | :--- |
| `@Before` | Before method |
| `@After` | After method (finally) |
| `@AfterReturning` | After successful return |
| `@AfterThrowing` | On exception |
| `@Around` | Wraps method (most powerful) |
3. **Join Point** - When to apply code during program execution.
4. **Point Cut** - A rule (predicate expression) that selects which join points to intercept.
```
@Pointcut("execution(* com.app.service.*.*(..))")
public void serviceMethods() {}
```
5. **Weaving** - The process of linking aspects to target code.
* In Spring:
    * Happens at runtime
    * Uses proxies (JDK or CGLIB)

#### **How Spring Boot AOP Works Internally** ####
![Spring AOP internal working](https://docs.spring.io/spring-framework/docs/4.1.0.RC2/spring-framework-reference/html/images/tx.png)

1. Spring scans beans
2. Detects `@Aspect`
3. Creates a proxy for matching beans
4. Calls go through the proxy
5. Advice executes → target method executes

- Important: Spring AOP works only on Spring-managed beans.

#### **Spring AOP vs AspectJ** ####
| **Feature** | **Spring AOP** | **AspectJ** |
| :--- | :--- | :--- |
| Weaving | Runtime | Compile / Load / Runtime |
| Join points | Methods only | Methods, fields, constructors |
| Complexity | Simple | Powerful |
| Typical use | Enterprise apps | Framework-level needs |

#### **Implementation** ####
* Add the following dependency to the POM file
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aspectj</artifactId>
</dependency>
```
1️⃣ **@BeforeAdvice** 

##### **DAO** #####
```
public interface AccountDAO {
	void addAccount();
}
```
```
@Repository
public class AccountDAOImpl implements AccountDAO {
    @Override
    public void addAccount() {
        System.out.println(getClass() + ": DOING MY DB WORK: ADDING AN ACCOUNT");
    }
}
```
##### **Aspect** #####
```
@Aspect
@Component
public class MyDemoLoggingAspect {
    // this is where we add all of our related advices for logging
    // let's start with an @Before advice
    @Before("execution(public void addAccount())")
    public void beforeAddAccountAdvice() {
        System.out.println("=====>>> Executing @Before advice on addAccount()");
    }
}
```
##### **Main** ####
```
@SpringBootApplication
public class AopdemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(AopdemoApplication.class, args);
	}

	@Bean
	public CommandLineRunner commandLineRunner(AccountDAO theAccountDAO) {
		return runner -> {
			demoTheBeforeAdvice(theAccountDAO);
		};
	}

	private void demoTheBeforeAdvice(AccountDAO theAccountDAO) {
		// call the business method
		theAccountDAO.addAccount();

		// do it again!
		System.out.println("\nlet's call it again!\n");

		// call the business method again
		theAccountDAO.addAccount();
	}
}
```
**NB** : This is just a dummy implementation to show the basics
**Output**
```
=====>>> Executing @Before advice on addAccount()
class com.christyjohn.aopdemo.dao.AccountDAOImpl: DOING MY DB WORK: ADDING AN ACCOUNT

let's call it again!

=====>>> Executing @Before advice on addAccount()
class com.christyjohn.aopdemo.dao.AccountDAOImpl: DOING MY DB WORK: ADDING AN ACCOUNT
```

2️⃣ **Pointcut Expressions**
**Pointcut Expression Language**
- Execution pointcuts
```
execution(modifiers-pattern? return-type-pattern declaring-type-pattern? method-name-pattern(param-pattern) throws-pattern?
```
    - The pattern is optional if it has "?".

1. **Match on method names**

    * Match only `addAccount()` method in `AccountDAO` class
    ```
    @Before("execution(public void com.christyjohn.aopdemo.dao.AccountDAO.addAccount())")
    ```

   * Match any addAccount() method in any class
   ```
   @Before("execution(public void addAccount())")
   ```

    * Match methods starting with add in any class
    ```
    @Before("execution(public void add*())")
    ```

    * Match methods starting with processCreditCard in any class
    ```
    @Before("execution(public VerificationResult processCreditCard*())”)
    ```

    * Use wildcards on return type
    ```
    @Before(“execution(public * processCreditCard*())”)
    ```

    * Modifier is optional … so you don’t have to list it
    ```
    @Before(“execution(* processCreditCard*())”)
    ```
2. **Match on method parameters**

    * Match addAccount methods with no arguments
    ```
    @Before("execution(* addAccount())")
    ```

    * Match addAccount methods that have Account param
    ```
    @Before("execution(* addAccount(com.luv2code.aopdemo.Account))")
    ```

    * Match addAccount methods with any number of arguments
    ```
    @Before("execution(* addAccount(..))”)
    ```

3. **Match on packages**

    * Match any method in our DAO package: com.christyjohn.aopdemo.dao
    ```
    @Before("execution(* com.christyjohn.aopdemo.dao.*.*(..))")
    ```

3️⃣ **Pointcut Declarations**

How can we reuse a pointcut expression to apply to multiple advices? We could copy/paste, but that is a naive solution. Ideal solution is to create a pointcut declaration once and apply it to multiple advices.

##### Create a pontcut decalaration #####
```
@Pointcut("execution(* com.christyjohn.aopdemo.dao.*.*(..))")
private void forDaoPackage() {}
```      
Use it anywhere. Sample impl below
```
@Aspect
@Component
public class MyDemoLoggingAspect {
	@Pointcut("execution(* com.christyjohn.aopdemo.dao.*.*(..))")
	private void forDaoPackage() {}
	
	@Before("forDaoPackage()")
	public void beforeAddAccountAdvice() {
		…
	}
	
	@Before("forDaoPackage()")
	public void performApiAnalytics() {
		…
	}
}
```