### Spring MVC Architecture ###

![Spring MVC Architecture](https://miro.medium.com/v2/resize%3Afit%3A1200/0%2A1iuj1QRg0zBPrAc0.png)

#### Spring MVC Architecture Diagram ####
<img width="600" height="393" alt="spring-mvc-architecture" src="https://github.com/user-attachments/assets/08d45023-6476-4a56-b3f9-b87d84cf8c6b" />

#### Spring MVC – Low-Level Request Lifecycle ####
<img width="690" height="478" alt="spring-mvc-low-level-request-lifecycle" src="https://github.com/user-attachments/assets/9e7696dc-c608-4a32-90ec-4c042ad8f9a9" />

A request first passes through servlet filters, then hits the DispatcherServlet. The Dispatcher uses HandlerMapping to find the controller and HandlerAdapter to invoke it. Interceptors run before and after the controller, arguments are resolved, request bodies are converted via HttpMessageConverters, exceptions are handled centrally, and finally the response is rendered via a ViewResolver or written directly to the response body.

#### Spring MVC Architecture (Request–Response Flow) ####

```
Client (Browser / API Client)
        |
        v
+-------------------+
| DispatcherServlet |   <-- Front Controller
+-------------------+
        |
        v
+-------------------+
| HandlerMapping    |   <-- Finds the right Controller
+-------------------+
        |
        v
+-------------------+
| Controller        |   <-- Handles request, calls Service
+-------------------+
        |
        v
+-------------------+
| Service Layer     |   <-- Business logic
+-------------------+
        |
        v
+-------------------+
| Repository / DAO  |   <-- Database access
+-------------------+
        |
        v
+-------------------+
| Model             |   <-- Data returned to Controller
+-------------------+
        |
        v
+-------------------+
| ViewResolver      |   <-- Resolves logical view name
+-------------------+
        |
        v
+-------------------+
| View              |   <-- JSP / Thymeleaf / JSON
+-------------------+
        |
        v
Client (HTTP Response)
```

#### Core Components Explained ####
1️⃣ DispatcherServlet
* The heart of Spring MVC
* Acts as the Front Controller
* Handles all incoming HTTP requests
💡 Key line:
_“DispatcherServlet centralizes request handling and delegates to appropriate components.”_

2️⃣ HandlerMapping
* Maps request URLs to controller methods
* Uses annotations like:
```
@RequestMapping
@GetMapping
@PostMapping
```
3️⃣ Controller
* Handles HTTP requests
* Calls Service layer
* Returns:
    * ModelAndView (MVC)
    * or data (@ResponseBody / REST)

4️⃣ Service Layer
* Contains business logic
* Transaction boundaries (@Transactional)
* Keeps controllers thin

5️⃣ Repository / DAO
* Database interaction
* Usually implemented using Spring Data JPA
* Talks directly to persistence layer

6️⃣ Model
* Data passed from Controller → View
* Simple POJOs

7️⃣ ViewResolver
* Resolves logical view names
* Examples:
    * JSP
    * Thymeleaf
    * FreeMarker
* Skipped entirely for REST APIs

8️⃣ View
* Final response:
    * HTML page
    * JSON / XML
* Sent back to the client

### Important classes and interfaces ###
1️⃣ **HttpServletRequest**< br>
 HttpServletRequest is a low-level Servlet API object that represents the incoming HTTP request sent by the client.
👉 It comes from Jakarta Servlet (Java EE), not Spring itself.

It holds everything about the request:
* Request parameters (?id=10)
* Headers (Authorization, User-Agent)
* Cookies
* HTTP method (GET, POST)
* URL / URI
* Session data
* Request body (raw input stream)

#### Common Usage ####
```
@GetMapping("/users")
public String getUser(HttpServletRequest request) {
    String userId = request.getParameter("id");
    String token = request.getHeader("Authorization");
    return "user";
}
```
Typical use cases

✅ Accessing headers
✅ Reading request metadata
✅ Working with sessions
✅ Legacy or low-level control

**Why Spring discourages heavy use**
* Tightly couples your code to Servlet API
* Harder to test
* Verbose and imperative
*Breaks clean MVC separation

💡 Spring prefers declarative alternatives like:
```
@RequestParam
@PathVariable
@RequestHeader
@CookieValue
```
2️⃣ **Model** 
 - Model is a Spring MVC abstraction used to pass data from Controller → View.
👉 It is not part of the Servlet API.

**What it contains**
* Key–value pairs
* Data meant only for rendering the response
* No request metadata
#### Common usage ####
```
@GetMapping("/users")
public String getUser(Model model) {
    model.addAttribute("name", "Christy");
    model.addAttribute("role", "Lead Engineer");
    return "profile";
}
```
In the view (Thymeleaf):
```
<p th:text="${name}"></p>
<p th:text="${role}"></p>
```
**Typical use cases**
✅ Sending data to JSP / Thymeleaf
✅ MVC-based web applications
✅ Clean separation of concerns
**What Model is NOT**
❌ It does not read request headers
❌ It does not manage sessions
❌ It does not contain HTTP info

**Key Differences**

| Aspect | HttpServletRequest | Model |
|:--- | :---: | ---:|
| **Layer** | Servlet / Web container | Spring MVC |
| **Purpose** | Read incoming request | Send data to View |
| **Direction** | Client → Server | Controller → View |
| **Contains** | Headers, params, session | View attributes only |
| **Coupling** | Tightly coupled to Servlet API | Framework abstraction |
| **Testability** | Harder | Easy |
| **REST usage** | Common | ❌ Not used |

3️⃣ **ModelMap**
- **What it is**
* A Map-based implementation of model data
* Extends LinkedHashMap<String, Object>
* Allows direct put() access

**Usage**
```
@GetMapping("/profile")
public String profile(ModelMap model) {
    model.put("name", "Christy");
    model.put("role", "Lead Engineer");
    return "profile";
}
```
**Characteristics**
* Same purpose as Model
* Slightly more flexible due to Map behavior
* Ordered attributes
**When to use**
✅ When Map semantics are useful
⚠️ Otherwise, prefer Model

4️⃣ **ModelAndView**
- **What it is**
* A wrapper object that holds:
    * Model data
    * View name (or View object)
* Old-school but still supported

**Usage**
```
@GetMapping("/profile")
public ModelAndView profile() {
    ModelAndView mav = new ModelAndView("profile");
    mav.addObject("name", "Christy");
    mav.addObject("role", "Lead Engineer");
    return mav;
}
```
**Characteristics**
* Combines model + view
* More verbose
* Explicit control
**When to use**
✅ When view and model must be returned together
⚠️ Legacy codebases
⚠️ Rare in modern Spring Boot apps

**Side-by-Side Comparison**
| **Feature** | **Model** | **ModelMap** | **ModelAndView** |
| :--- | :---: | :---: | ---: |
| Type | Interface | Map implementation | Concrete class |
| Holds model data | ✅ | ✅ | ✅ |
| Holds view name | ❌ | ❌ | ✅ |
| Return type | String | String | ModelAndView |
| Verbosity | Low | Low | High |
| Spring recommended | ✅ Yes | ⚠️ Sometimes | ❌ Rare |
|REST controllers | ❌ Not used | ❌ Not used | ❌ Not used |

**Are They Functionally Different?**
👉 No.
Internally: <br>
* Spring converts all three into the same internal model representation.
* Choice is mostly API style, not behavior.
```
Use Model → default
Use ModelMap → if Map behavior is needed
Avoid ModelAndView → unless legacy or special case
```
5️⃣ **@RequestBody**
- The `@RequestBody` annotation in Spring Boot is used to bind the body of an HTTP request to a method parameter in a controller. It enables automatic deserialization of the incoming request data (typically JSON or XML) into a corresponding Java object, which is then used within the controller method. 
**Usage**
```
@PostMapping("/users")
public void createUser(@RequestBody User user) {
    // user is already populated
}
```
🎉 No request parsing. No JSON handling code.

Whereas in `HttpServletRequest`
```
@PostMapping("/users")
public void createUser(HttpServletRequest request) throws IOException {
    String body = request.getReader()
                         .lines()
                         .collect(Collectors.joining());

    ObjectMapper mapper = new ObjectMapper();
    User user = mapper.readValue(body, User.class);
}
```
**Problems**
❌ Manual JSON parsing
❌ Tight coupling to Servlet API
❌ Boilerplate
❌ Hard to test

```
**What @RequestBody Actually Does (Internals)**
HTTP Request
     |
     v
DispatcherServlet
     |
     v
HandlerAdapter
     |
     v
HttpMessageConverter
     |
     v
@RequestBody Object
```
**Under the hood**
1. Spring detects `@RequestBody`
2. It selects an **HttpMessageConverter**
    * MappingJackson2HttpMessageConverter (JSON)
    * StringHttpMessageConverter
3. Reads request InputStream
4. Converts JSON → Java object
5. Injects object into controller method
✅ All without you touching HttpServletRequest

**Validation Becomes Declarative**
```
@PostMapping("/users")
public void createUser(@Valid @RequestBody User user) {
}
```
Spring automatically:
* Validates request body
* Returns 400 Bad Request if invalid
❌ Very hard to do cleanly with HttpServletRequest

**Comparison: HttpServletRequest vs @RequestBody**

| **Aspect** | **HttpServletRequest** | **@RequestBody** |
| :--- | :---: | ---: |
| Level | Low-level | High-level |
| Parsing | Manual | Automatic |
| JSON handling | You do it | Spring does it |
| Coupling | Servlet API | Spring abstraction |
| Validation | Manual | @Valid |
| Testability | Hard | Easy |
| Readability | Poor | Excellent |

` **@RequestBody** ` does not replace
| **Need** | **Use** |
| :--- | ---: |
| Headers | @RequestHeader |
| Query params | @RequestParam |
| Path variables | @PathVariable |
| Cookies | @CookieValue |
| Request metadata | HttpServletRequest |

**When You Still Need HttpServletRequest**
* Rare but valid cases:
    * Reading raw InputStream
    * Accessing request attributes
    * Working with legacy filters
    * Getting client IP, session, or locale

6️⃣ 

