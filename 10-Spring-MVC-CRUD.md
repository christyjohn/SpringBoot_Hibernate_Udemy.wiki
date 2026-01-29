* **NB** - Use `@Controller` instead of `@RestController` for Thymeleaf templates to work correctly.

* **Redirect to a page**
By default the `http://localhost:8080/` will generate a **Whitelabel Error Page**. We can redirect to a a different page by adding an `index.html` page with the following code.
```
<meta http-equiv="refresh" content="0; URL='products/list'">
```
* **Redirect to a view from controller** 
```
return "redirect:/products/list";
```

* **Updating Product**
When updating a product add a hidden id field, otherwise it will create a new product. Explanation for this is given by Chat at [Why hidden id is needed](https://www.udemy.com/course/spring-hibernate-tutorial/learn/lecture/36837762#questions/21583030)
```
!-- Add hidden form field to handle update -->
<input type="hidden" th:field="*{id}" />
```