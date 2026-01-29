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
* **Text Field** - <input type="text" th:field="*{firstName}" />` - firstName is the property of student. `*{firstName} is short for `{student.firstName}`. When form is loaded it will read student from model and call `student.getFirstName()`. When form is submitted, Spring MVC will create a new `Student` instance and add to the model, then call `student.setFirstName()`.
* **Drop Down List**   
```

[Creating a form - Tutorial](https://www.thymeleaf.org/doc/tutorials/3.0/thymeleafspring.html#creating-a-form)
<select th:field="*{country}" > 
    <option th:each="tempCountry : ${countries}" th:value="${tempCountry}" th:text="${tempCountry}" />
</select>
```
* **Radio Button**
```
<input type="radio" th:field="*{favoriteLanguage}"
                        th:each="tempLang : ${languages}"
                        th:value="${tempLang}"
                        th:text="${tempLang}" />
```
* **Checkbox**
```
<input type="checkbox" th:field="*{favoriteSystems}"
                           th:each="tempSystem : ${systems}"
                           th:value="${tempSystem}"
                           th:text="${tempSystem}" />
```

[Creating a form - Tutorial](https://www.thymeleaf.org/doc/tutorials/3.0/thymeleafspring.html#creating-a-form)