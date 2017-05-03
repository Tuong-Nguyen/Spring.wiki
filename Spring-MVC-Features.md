* Web framework MVC
* Spring IoC -> Dependency Injection
* Integrate with other Spring objects (Spring core)
* Data binding
   * Parameter's names mapping to Model's properties name
* Error handling & validation
* File upload support
* Spring tag library
   * Configuration
   ```jsp
   <%@ taglib prefix="form" uri="http://www.springframework.org/tags/form"%>
   ```
   * Usage:
   ```jsp
	<form:form method="post" modelAttribute="userForm" action="${userActionUrl}">
		<form:input path="name" type="text" /> <!-- bind to user.name-->
		<form:errors path="name" />
	</form:form>
   ```
* View resolution
View name resolution is configurable through:
   * File extension
   * Accept header content type
   * Bean names
   * A properties file
   * Custom `ViewResolver` implementation