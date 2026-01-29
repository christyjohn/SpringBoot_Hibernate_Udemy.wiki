[Jakarta Validation](https://beanvalidation.org/)

* Some use case of validations are checking user input for
    * required fields
    * valid numbers in a range
    * valid format (postal code)
    * validate with regular expression
    * custom business rule

#### Main validation annotations ####
* **@NonNull** - Checks the annotated value is not null
* **@Min** - Must be a number >= value
* **@Max** - Must be a number <= value
* **@Size** - Size must match the given size
* **@Pattern** - Must match a regular expression pattern
* **@Future/@Past** - Date must be in future or past of given date

### Validation Examples ###
1️⃣ **Required field**

#### Entity ####
```
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

public class Customer {
    private String firstName;

    @NotNull(message = "is required")
    @Size(min=1, message = "is required")
    private String lastName = “”;

    // getter/setter methods …
}
```
#### template ####
```
<form th:action="@{/processForm}" th:object="${customer}" method="POST">
    First name: <input type="text" th:field="*{firstName}" />

    Last name (*): <input type="text" th:field="*{lastName}" />

    <!-- Show error message (if present) -->
    <span th:if="${#fields.hasErrors('lastName')}" th:errors="*{lastName}" class="error"></span>

    <input type="submit" value="Submit" />
</form>
```

#### Controller class ####
```
@Controller
public class CustomerController {
    @GetMapping("/")
    public String showForm(Model theModel) {
        theModel.addAttribute("customer", new Customer());
        return "customer-form";
     }
    
    @PostMapping("/processForm")
    public String processForm(@Valid @ModelAttribute("customer") Customer theCustomer, 
                                BindingResult theBindingResult) {
    
        if (theBindingResult.hasErrors()) {
            return "customer-form";
        } else {
            return "customer-confirmation";
        }
    }
}
```

2️⃣ **Trim White space**
```
@InitBinder
public void initBinder(WebDataBinder dataBinder) {
    StringTrimmerEditor stringTrimmerEditor =new StringTrimmerEditor(true);
    dataBinder.registerCustomEditor(String.class, stringTrimmerEditor);
}
```
**@InitBinder** 
- The @InitBinder annotation in Spring Boot (and general Spring MVC) identifies methods used to initialize the `WebDataBinder`, which customizes the data binding process for web request parameters. These methods are invoked before request handler methods are called. 
- An @InitBinder method must be declared within a `@Controller` or `@ControllerAdvice` class and has a void return type. It typically accepts a `WebDataBinder` argument, which is used for the customization. 
- It can be used as a preprocessor to modify incoming request data, such as trimming white spaces from all String inputs using `StringTrimmerEditor`. 

**StringTrimmerEditor**
- In Spring Boot, the StringTrimmerEditor is used to automatically trim whitespace from all String fields in data bound from web requests (like form submissions). It can also be configured to convert empty strings (after trimming) to null. 

3️⃣ **Regular Expression**
#### Entity ####
```
@Pattern(regexp = "^[a-zA-Z0-9]{5}", message="only 5 chars/digits")
private String postalCode;
```
4️⃣ **Type Mismatch**
```
@NotNull(message="is required")
@Min(value=0, message="must be greater than or equal to zero")
@Max(value=10, message="must be less than or equal to 10")
private Integer freePasses;
```
Add a messages.properties file. (NB: the names should be exact, even a messages.yml format will also fail)
```
typeMismatch.customer.freePasses=Invalid number
```
5️⃣ **Custom Validation**
**Case Study** - We want to add a custom validation, where the field `courseCode` should startwith a prefix **LUV**.
* Create a custom validation annotation `@CourseCode which is applied to the field 'courseCode`.
```
@CourseCode(value="LUV", message="must start with LUV")
private String courseCode;
```
We can customize the code by giving say "TOPS" instead of "LUV", and the corresponding message; if we don't give any value it will take the default value from the annotation class given below.
**Annotation**
```
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Constraint(validatedBy = CourseCodeConstraintValidator.class)
@Target({ElementType.METHOD, ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
public @interface CourseCode {

    // define default course code
    public String value() default "LUV";

    // define default error message
    public String message() default "must start with LUV";

    // define default groups
    public Class<?>[] groups() default {};

    // define default payloads
    public Class<? extends Payload>[] payload() default {};
}
```
- **`@Constraint`** - The actual class that has the business logic that validates the field or method.
- **`@Target`** - Where can we apply the annotation
- **`@Retention`** - How long should the annotation be retained.

**Validator Class**
```
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class CourseCodeConstraintValidator  implements ConstraintValidator<CourseCode, String> {

    private String coursePrefix;

    @Override
    public void initialize(CourseCode theCourseCode) {
        coursePrefix = theCourseCode.value();
    }

    @Override
    public boolean isValid(String theCode, ConstraintValidatorContext theConstraintValidatorContext) {

        boolean result;

        if (theCode != null) {
            result = theCode.startsWith(coursePrefix);
        }
        else {
            result = true;
        }

        return result;
    }
}
```