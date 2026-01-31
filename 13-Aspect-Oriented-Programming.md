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
4. **Point Cut** - A rule that selects which join points to intercept.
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