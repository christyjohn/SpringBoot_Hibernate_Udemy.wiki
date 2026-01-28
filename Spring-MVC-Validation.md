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
* **Required field**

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

[**@ModelAttribute**](https://github.com/christyjohn/SpringBoot_Hibernate_Udemy/wiki/Spring-MVC#model-attribute-anchor)