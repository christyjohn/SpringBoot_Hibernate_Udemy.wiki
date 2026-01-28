### Annotations ###

* `@RestController`
* `@RequestMapping(<path>)`
    - _usage  _- `@RequestMapping("/api/v1"` - Added to the Controller class.
* `@GetMapping(<path>)`
    - _usage_ - `@GetMapping("/products")` - Added to methods.
* `@PathVariable`
    - _usage_ - 
        `@GetMapping("/products/{productId}")
        public Product getProduct(@PathVariable int productId) { 
         ... 
        }`
* `@Service` - Apply `@Transactional` on service methods instead of the DAO methods. It is the service layer's responsibility to manage transactional boundaries.

### Exception Handling ###
[ExceptionHandler](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html)
[ControllerAdvice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
[Exception Handling in Spring MVC](https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc)

#### `@ExceptionHandler` #### 
The `@ExceptionHandler` annotation in Spring Boot is used to define methods that handle specific exceptions thrown by controller methods. It provides a flexible mechanism to return custom error responses (e.g., specific HTTP status codes and JSON bodies) instead of the default Spring Boot error page or generic 500 Internal Server Errors. 

##### Usage Scenarios #####
* **Controller-Level**: An `@ExceptionHandler` method defined within a `@Controller` or `@RestController` class will only handle exceptions thrown by request-handling methods within that same class.
* **Global-Level**: When combined with the `@ControllerAdvice` (or `@RestControllerAdvice`) annotation on a separate class, `@ExceptionHandler` methods can handle exceptions thrown by any controller in the entire application. This is the recommended approach for consistent, centralized, and maintainable error handling. 

##### Key Features ##### 
* **Custom Responses** : An `@ExceptionHandler` method can return a `ResponseEntit`y object, allowing full control over the HTTP status code, headers, and response body.
* **Specific Exception Handling**: The annotation takes the exception class as an argument (e.g., `@ExceptionHandler(ResourceNotFoundException.class))` to specify which exception type it handles. A single method can handle multiple exceptions by providing an array of exception classes.
* **Flexible Method Signature**: Handler methods can accept various arguments, such as the exception object itself, `HttpServletRequest`, `WebRequest`, and `Locale`, to access contextual information.
* **Separation of Concerns**: Using `@ExceptionHandler` (especially with `@ControllerAdvice`) separates error-handling logic from core business logic, keeping controller code clean.

#### Key differences between `@ExceptionHandler` and `@ControllerAdvice` ####
| Feature  | `@ExceptionHandler` | `@ControllerAdvice` |
| :--- | :---: | ---: |
| **Purpose** | Marks a method as an exception handler for specific exception types. | Marks a class as a global interceptor for controllers. |
| **Scope** | **Local** to the controller in which it is defined, handling only exceptions thrown by that specific controller's methods. | **Global**, allowing its `@ExceptionHandler` methods to apply across the entire application's controllers. |
| **Usage** | Used within a `@Controller` or `@RestController` class, or within a `@ControllerAdvice` class. | Used at the class level to centralize exception handling logic. |
| **Code Duplication** | Can lead to repeated exception handling code across multiple controllers for the same exception type. | Promotes code reusability by defining a single handler for an exception that applies everywhere. |

#### How they work together ####
The typical and recommended approach in modern Spring applications is to use both annotations together for centralized and consistent exception handling. 
1. You create a class and annotate it with `@ControllerAdvice` (or `@RestControllerAdvice` for REST APIs that automatically adds `@ResponseBody`).
2. Inside this class, you define methods annotated with `@ExceptionHandler` to handle specific exceptions (e.g., `UserNotFoundException`, `IllegalArgumentException`) and return customized `ResponseEntity` objects with appropriate HTTP status codes and messages. 

This combination ensures that when an exception occurs in any controller, Spring's `ExceptionHandlerExceptionResolver` finds the matching global handler method in the `@ControllerAdvice` class and executes it, providing a standardized and clean error response. 
If a local `@ExceptionHandler` exists in the throwing controller, it will take precedence over the global one in the `@ControllerAdvice` class.

### JpaRepository ####
`JpaRepository` is a Java interface provided by the Spring Data JPA library. It acts as a powerful abstraction layer between your Java code and your database.
Instead of writing complex SQL queries by hand (like `SELECT * FROM todo_list`), you simply create an interface that extends JpaRepository, and Spring automatically generates the implementation at runtime.

#### How it Works (The Magic) ####
You only need to define the interface and tell it two things: the **Entity **it manages and the **ID type**.
`public interface TodoRepository extends JpaRepository<Todo, Integer> {
    // You get all CRUD, Paging, and Sorting methods for free!
}`
By doing this, you instantly get access to methods like:
* `findAll()`: Returns a List<Todo> of everything in the table.
* `findById(ID id)`: Finds a specific record.
* `save(Todo entity)`: Handles both Insert and Update (Upsert).
* `deleteById(ID id)`: Removes a record.

#### Key Features Exclusive to JpaRepository ####
While `CrudRepository` handles the basics, `JpaRepository` adds these "power user" features:

1. List Returns: It returns List<T> instead of Iterable<T>. This means you can immediately use methods like .size(), .get(i), or .stream() without extra casting.
2. Flushing: It includes saveAndFlush(). This forces Spring to push changes to the database immediately rather than waiting until the end of a transaction.
3. Batch Operations: It has deleteInBatch(), which is much faster than standard delete because it runs a single "delete all" query instead of hitting the database for every single row.
4. Query Methods: You can derive queries just by naming methods, such as findByIsCompletedTrue().

#### Summary: The "Why" ####
You use JpaRepository because it eliminates "Boilerplate" code. You stop writing repetitive DAO (Data Access Object) implementations and start focusing on your business logic.

### **CrudRepository** vs **JpaRepository**

#### The Hierarchy ####
To understand the difference, you have to look at how they are nested:

* **Repository**: The "Grandparent." It's just a marker interface; it doesn't do much on its own.
* **CrudRepository**: The "Parent." Provides basic Create, Read, Update, and Delete operations.
* **PagingAndSortingRepository**: Adds methods to retrieve entities using pagination and sorting.
* **JpaRepository**: The "Pro" version. It inherits everything above and adds JPA-specific methods (like flushing the persistence context or deleting records in batches).

| **Feature** | **CrudRepository** | **JpaRepository** | 
| :--- | :---: | ---: |
| **Primary Focus** | Basic CRUD operations | JPA-specific tasks + CRUD + Paging |
| **Pagination** | No (requires manual setup) | Yes, built-in support |
| **Flushing** | No. | Yes (saveAndFlush()) |
| **Batch Deletion** | No (deletes one by one) | Yes (deleteInBatch()) |
| **Return Types** | Often returns Iterable | Often returns List (easier to work with) |

**Which one should you use?**
* Use **CrudRepository** if you want to keep your code simple and independent of the persistence technology (e.g., if you might switch from SQL to NoSQL later).
* Use **JpaRepository** (Most Common) if you are working with a relational database and want the full power of Spring Data JPA, including easy list returns and batch processing.

### Spring Data REST ###
[Spring Data Rest](https://spring.io/projects/spring-data-rest)

Add the following dependency to your POM. That's it.
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-rest</artifactId>
</dependency>
```
**Spring Data REST** is a framework that automatically generates hypermedia-driven REST APIs for your application's domain model based on [Spring Data repositories](https://spring.io/projects/spring-data/). It significantly reduces the amount of boilerplate code required to create fully functional CRUD (Create, Read, Update, Delete) web services for various data stores, including JPA, MongoDB, and Cassandra. 

#### Key Features and Benefits ####
* **Automatic Endpoints**: By simply defining a Spring Data repository interface (e.g., one that extends `PagingAndSortingRepository` or `JpaRepository`), Spring Data REST automatically exposes RESTful endpoints for CRUD operations.
* **Hypermedia Support (HATEOAS)**: It implements the HATEOAS principle by including links in the JSON responses (using the HAL (Hypertext Application Language) format by default), allowing clients to discover related resources and functionality without needing a formal contract or interface document.
* **Minimal Code**: Developers can quickly create APIs and focus on business logic rather than writing repetitive controller and service layers.
* **Paging and Sorting**: Built-in support for handling large datasets efficiently with query parameters for pagination (page, size) and sorting (sort).
* **Customization and Integration**: While it offers auto-configuration, it is highly customizable, allowing developers to configure the base URI, adjust JSON output, integrate security, add custom query methods as "search" resources, and hook into request lifecycle events. 

#### Potential Drawbacks ####
A common concern with Spring Data REST is the potential for tight coupling between the database entities and the exposed API resources. In non-trivial applications, the optimal database schema may not align perfectly with the ideal public API design, leading to potential challenges when evolving either layer independently.

** Note ** - If you want to customize the default features exported by Spring Data Rest, use `@RepositoryRestResource`.
For example, to change the endpoint, use `@RepositoryRestResource(name='todolist')`. This now makes the endpoint to `http://localhost:8080/todolist`.

#### PATCH ####
You need Jackson binding to send the changes as a payload and use it to update fields.

```
import tools.jackson.databind.json.JsonMapper;

@RestController
@RequestMapping("/api")
public class TaskListController {

    ...
    private JsonMapper jsonMapper;

    ...
    
    @PatchMapping("tasklist/{taskId}")
    public Task patchTask(@PathVariable int taskId, @RequestBody Map<String, Object> patchPayload) {

        ...

        // Apply the partial updates to the existing task object
        Task patchedTask = jsonMapper.updateValue(task, patchPayload);
        patchedTask = taskService.save(patchedTask);

        ...
    }
}
```