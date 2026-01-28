[Thymeleaf Documentation](https://www.thymeleaf.org/documentation.html)

Add the following namespace to html pages
```
<html lang="en" xmlns:th="http://www.thymeleaf.org">
```
#### Text fields ####
`<p th:text-"'Time on the server is ' + ${theDate}" />` . `theDate` is an attribute from the `Model` set in the controller.
#### Adding CSS ####
Add the CSS file under resources/static folder. You can add additional folders like css. Link it using 
`<link rel="stylesheet" th:href="@{/css/demo.css}" />`
#### Form ####
* **Action** - `<form th:action='@{/processStudentForm}" th:object="${student}" method="POST">` - `student` is the Model name.
* **Text Field** - <input type="text" th:field="*{firstName}" />` - firstName is the property of student. `*{firstName} is short for `{student.firstName}`. When form is loaded it will read student from model and call `student.getFirstName()`.
