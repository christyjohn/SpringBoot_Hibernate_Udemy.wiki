* **NB** - Use `@Controller` instead of `@RestController` for Thymeleaf templates to work correctly.

1️⃣ **Redirect to a page**
By default the `http://localhost:8080/` will generate a **Whitelabel Error Page**. We can redirect to a a different page by adding an `index.html` page with the following code.
```
<meta http-equiv="refresh" content="0; URL='products/list'">
```
2️⃣ **Redirect to a view from controller** 
```
return "redirect:/products/list";
```

3️⃣ **Updating Product**
* In the list product template you need to pass the id of the product too with the request to populate the fields. Either of the following two methods can be used.
```
<!-- Add update button/link -->
<a th:href="@{/products/showFormForUpdate(id=${product.id})}" class="btn btn-info btn-sm">Update</a>
```
or
```
<form action="#" th:action="@{/products/showFormForUpdate}" method="POST">
    <input type="hidden" name="id" th:value="${product.id}" />
    <button type="submit" class="btn btn-info btn-sm">Update</button>
</form>
```
When updating a product add a hidden id field, otherwise it will create a new product. Explanation for this is given by Chad at [Why hidden id is needed](https://www.udemy.com/course/spring-hibernate-tutorial/learn/lecture/36837762#questions/21583030)
```
* In the save product template
!-- Add hidden form field to handle update -->
<input type="hidden" th:field="*{id}" />
```

4️⃣ **Deleting the product**
* In the list product template you need to pass the id of the product too with the request to populate the fields. Either of the following two methods can be used.
```
<!-- Add "delete" button/link -->
<a th:href="@{/products/delete(id=${product.id})}" class="btn btn-danger btn-sm"
        onclick="if (!(confirm('Are you sure you want to delete this products?'))) return false"> Delete </a>
```
or
```
<!-- Add "delete" button/link -->
<form action="#" th:action="@{/products/delete}" method="POST">

    <input type="hidden" name="employeeId" th:value="${tempEmployee.id}" />
    <button type="submit" class="btn btn-danger btn-sm"
		onclick="if (!(confirm('Are you sure you want to delete this product?'))) return false"> Delete </button>

</form>
```