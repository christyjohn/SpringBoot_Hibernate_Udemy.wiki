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
**Benefits**

* Easily reuse pointcut expressions
* Update pointcut in one location
* Can also share and combine pointcut expressions

4️⃣ **Combining Pointcuts**

* How to apply multiple pointcut expressions to single advice?
    * Execute an advice only if certain conditions are met
    * For example - All methods in a package EXCEPT getter/setter methods
    * Combine pointcut expressions using logic operators - AND (&&), OR (||), NOT (!)
    * e.g. 
        ```
        @Before(“expressionOne() && expressionTwo()”)
        @Before(“expressionOne() || expressionTwo()”)
        @Before(“expressionOne() && !expressionTwo()”)
        ```

**Implementation**
```
@Pointcut("execution(* com.christyjohn.aopdemo.dao.*.*(..))")
private void forDaoPackage() {}

// create pointcut for getter methods
@Pointcut("execution(* ccom.christyjohn.aopdemo.dao.*.get*(..))")
private void getter() {}

// create pointcut for setter methods
@Pointcut("execution(* com.christyjohn.aopdemo.dao.*.set*(..))")
private void setter() {}

// combine pointcut: include package ... exclude getter/setter
@Pointcut("forDaoPackage() && !(getter() || setter())")
private void forDaoPackageNoGetterSetter() {}

// combine pointcut: include package ... exclude getter/setter
@Pointcut("forDaoPackage() && !(getter() || setter())")
private void forDaoPackageNoGetterSetter() {}

@Before("forDaoPackageNoGetterSetter()")
public void beforeAddAccountAdvice() {
    …
}
```

5️⃣ **Control Aspect Order**

Currently the order in which the advices being applied are random and not ordered. How will we make sure one advice run after another?

To control order
* Refactor: Place advices in separate aspects.
* Control order on Aspects using the @Order annotation
* Guarantees order of when Aspects are applied
* e.g., Currently `MyLoggingDemoAspect` contains `beforeAddAccountAdvice`, `performApiAnalyticsAdvice`, and say another one `logToCloudAdvice`. Refactor this to `MyLoggingDemoAdvice` to have `MyLoggingDemoAspect`, `MyApiAnalyticsAspect` to have `performApiAnalyticsAdvice`, and `MyCloudLogAspect` to have `logToCloudAdvice`.
* Control order on Aspects using the `@Order` annotation
* Guarantees order of when Aspects are applied
* Lower number have higher precedence
    * Range: Integer.MIN_VALUE to Integer.MAX_VALUE
    * Negative numbers are allowed 
    * Does not have to be consecutive
* If two aspects have same number the order isn't guaranteed

Let's say we want the following order
We want the following order:
1. MyCloudLogAspect
2. MyLoggingDemoAspect
3. MyApiAnalyticsAspect

Code like the following

```
@Aspect
@Component
@Order(1)
public class MyCloudLogAspect {
	…
}

@Aspect
@Component
@Order(2)
public class MyLoggingDemoAspect{
	…
}

@Aspect
@Component
@Order(3)
public class MyApiAnalyticsAspect{
	…
}
```

6️⃣ **Access Method signature and arguments**

```
@Before("...")
public void beforeAddAccountAdvice(JoinPoint theJoinPoint) {
    // display the method signature
    MethodSignature methodSig = (MethodSignature) theJoinPoint.getSignature();
    System.out.println("Method: " + methodSig);
}

Output: Method: void com.christyjohn.aopdemo.dao.AccountDAOImpl.addAccount(Account,boolean)
```
```
@Before("...")
public void beforeAddAccountAdvice(JoinPoint theJoinPoint) {
    // display method arguments
    // get args
    Object[] args = theJoinPoint.getArgs();
	
    // loop thru args
    for (Object tempArg : args) {
        System.out.println(tempArg);
    }
}

Output: Account(name=null, level=null) true
```

7️⃣ **@AfterReturning**

run after the method (success execution)

#### MyDemoLoggingAspect ####

```
@AfterReturning(pointcut="execution(* com.christyjohn.aopdemo.dao.AccountDAO.findAccounts(..))",
                                       returning="result")
public void afterReturningFindAccountsAdvice(JoinPoint theJoinPoint, List<Account> result) {

    // print out the results of the method call
    System.out.println("\n=====>>> result is: " + result);
}
```

`returning=result` means it returns result variable.

#### AccountDAOImpl ####

```
@Override
    public List<Account> findAccounts() {
        List<Account> myAccounts = new ArrayList<>();

        // create sample accounts
        Account temp1 = new Account("John", "Silver");
        Account temp2 = new Account("Madhu", "Platinum");
        Account temp3 = new Account("Luca", "Gold");

        // add them to our accounts list
        myAccounts.add(temp1);
        myAccounts.add(temp2);
        myAccounts.add(temp3);

        return myAccounts;
    }
```

#### Main ####

```
@SpringBootApplication
public class AopdemoApplication {

    public static void main(String[] args) {
	SpringApplication.run(AopdemoApplication.class, args);
    }
	
    ...
	
    private void demoTheAfterReturningAdvice(AccountDAO theAccountDAO) {

	// call method to find the accounts
	List<Account> theAccounts = theAccountDAO.findAccounts();

	// display the accounts
	System.out.println("\n\nMain Program: demoTheAfterReturningAdvice");
	System.out.println("----");

	System.out.println(theAccounts);

	System.out.println("\n");
    }
	
    ...
	
}
```

We can modify the results too.

8️⃣ **@AfterThrowing Advice**

run after method (if exception thrown)

* **Use Cases**
    * Log the exception
    * Perform auditing on the exception
    * Notify DevOps team via email or SMS
    * Encapsulate this functionality in AOP aspect for easy reuse

#### MyDemoLoggingAspect ####

```
@AfterThrowing(
pointcut="execution(* com.christyjohn.aopdemo.dao.AccountDAO.findAccounts(..))",
									throwing="theExc")
public void afterThrowingFindAccountsAdvice(JoinPoint theJoinPoint, Throwable theExc) {
	// log the exception
	System.out.println("\n=====>>> The exception is: " + theExc);
}
```

#### AccountDAOImpl ####

```
@Override
    public List<Account> findAccounts(boolean tripWire) {

        // for academic purposes ... simulate an exception
        if (tripWire) {
            throw new RuntimeException("No soup for you!!!");
        }

        List<Account> myAccounts = new ArrayList<>();

        // create sample accounts
        Account temp1 = new Account("John", "Silver");
        Account temp2 = new Account("Madhu", "Platinum");
        Account temp3 = new Account("Luca", "Gold");

        // add them to our accounts list
        myAccounts.add(temp1);
        myAccounts.add(temp2);
        myAccounts.add(temp3);

        return myAccounts;
    }

```

#### Main ####

```
@SpringBootApplication
public class AopdemoApplication {

    public static void main(String[] args) {
	SpringApplication.run(AopdemoApplication.class, args);
    }
	
    ...
	
    private void demoTheAfterThrowingAdvice(AccountDAO theAccountDAO) {

		// call method to find the accounts
		List<Account> theAccounts = null;

		try {
			// add a boolean flag to simulate exceptions
			boolean tripWire = true;
			theAccounts = theAccountDAO.findAccounts(tripWire);
		}
		catch (Exception exc) {
			System.out.println("\n\nMain Program: ... caught exception: " + exc);
		} 

                ...
	}
	
    ...
	
}
```

9️⃣ **@After Advice**

run after the method (finally)

* **Use Cases**
    * Log the exception and/or perform auditing
    * Code to run regardless of method outcome
    * Encapsulate this functionality in AOP aspect for easy reuse

* **Tips**
    * The @After advice does not have access to the exception
        * If you need exception, then use @AfterThrowing advice
        * The @After advice should be able to run in the case of success or error
        * Your code should not depend on happy path or an exception
        * Logging / auditing is the easiest case here

#### MyDemoLoggingAspect ####

```
@After("execution(* com.christyjohn.aopdemo.dao.AccountDAO.findAccounts(..))")
public void afterFinallyFindAccountsAdvice(JoinPoint theJoinPoint) {

	// print out which method we are advising on
	String method = theJoinPoint.getSignature().toShortString();
	System.out.println("\n=====>>> Executing @After (finally) on method: " + method);
}

```

🔟 **@Around Advice**

run before and after method

* **Use Cases**
   * Most common: logging, auditing, security
   * Pre-processing and post-processing data
   * Instrumentation / profiling code
       * How long does it take for a section of code to run?
   * Managing exceptions
       * Swallow / handle / stop exceptions

**ProceedingJoinPoint**

When using @Around advice you will get a reference to a “proceeding join point”. This is a handle to the target method. Your code can use the proceeding join point to execute target method.

#### Service ###

```
@Service
public class TrafficFortuneServiceImpl implements TrafficFortuneService {

    @Override
    public String getFortune() {

        // simulate a delay

        try {
            TimeUnit.SECONDS.sleep(5);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }

        // return a fortune
        return "Expect heavy traffic this morning";
    }
}

```

### MyDemoLoggingAspect ###

```
@Around("execution(* com.christyjohn.aopdemo.service.*.getFortune(..))")
public Object aroundGetFortune(ProceedingJoinPoint theProceedingJoinPoint) throws Throwable {

   // print out method we are advising on
   String method = theProceedingJoinPoint.getSignature().toShortString();
   System.out.println("\n=====>>> Executing @Around on method: " + method);

   // get begin timestamp
   long begin = System.currentTimeMillis();

   // now, let's execute the method
   Object result = theProceedingJoinPoint.proceed();

   // get end timestamp
   long end = System.currentTimeMillis();

   // compute duration and display it
   long duration = end - begin;
   System.out.println("\n=====> Duration: " + duration / 1000.0 + " seconds");

   return result;
}

```

### Main ###

```
private void demoTheAroundAdvice(TrafficFortuneService theTrafficFortuneService) {
    System.out.println("\nMain Program: demoTheAroundAdvice");
    System.out.println("Calling getFortune()");
    String data = theTrafficFortuneService.getFortune();
    System.out.println("\nMy fortune is: " + data);
    System.out.println("Finished");
}

```

**Throwing an exception**
### MyDemoLoggingAspect ##

```
    ...

    Object result = null;

    try {
        result = theProceedingJoinPoint.proceed();
    }
    catch (Exception exc) {
       // log the exception
       System.out.println(exc.getMessage());

       // give user a custom message
       result = "Major accident! But no worries, your private AOP helicopter is on the way!";
    }
    
    ...

```
### Service ###

```
@Override
public String getFortune(boolean tripWire) {

    if (tripWire) {
        throw new RuntimeException("Major accident! Highway is closed!");
    }

    return getFortune();
}

```

**Rethrow the exception**
### MyDemoLoggingAspect ###

```
try {
    result = theProceedingJoinPoint.proceed();
} catch (Exception exc) {     
    // log the exception
    System.out.println(exc.getMessage());

    // rethrow exception
    throw exc;
}

```