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