Welcome to the SpringBoot_Hibernate_Udemy wiki!

# Links
* [Spring 7 Reference Manual](https://docs.spring.io/spring-framework/reference/overview.html)
* [Spring Boot 4 Reference Manual ](https://docs.spring.io/spring-boot/index.html)
* [Lombok HomePage](https://projectlombok.org/features/)
* [Hibernate Documents](https://hibernate.org/orm/documentation/7.2/)


## NOTES

#### Annotations
##### - Meta-Annotations
`@Component`, `@Configuration` - make the bean candidate for auto-detecting

##### - Other annotations
`@Bean` - Make a normal bean a Spring detectable bean, useful when we want to embed 3rd party jars, where we can't add Spring annotations. Encapsulate the logic of that jar in a class annotated with the `@Bean` annotation.

#### Qualifiers
If the class contains consecutive capital letters, we need to add `@Qualifier` at both the class level and at the Controller level.

#### Bean Scopes - Prototype Beans and Destroy Lifecycle
There is a subtle point you need to be aware of with "prototype" scoped beans.
For "prototype" scoped beans, Spring does not call the destroy method.

In contrast to the other scopes, Spring does not manage the complete lifecycle of a prototype bean: the container instantiates, configures, and otherwise assembles a prototype object, and hands it to the client, with no further record of that prototype instance.

Thus, although initialization lifecycle callback methods are called on all objects regardless of scope, in the case of prototypes, configured destruction lifecycle callbacks are not called. The client code must clean up prototype-scoped objects and release expensive resources that the prototype bean(s) are holding.
