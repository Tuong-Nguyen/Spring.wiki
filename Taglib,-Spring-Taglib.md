# import taglib
### Syntax:
**`< %@ taglib prefix="tagname" uri="tag url" %>`**
### With: 
          1. `prefix` is tag name, anyname you wanna use
          2. `uri` is link to library of taglib
### EX:
**`<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>`**
# Using taglib
### Syntax:
**`<tagname:tag propperties></tagname:tag>`**
### With: 
           1. `tagname` is name of taglib is declared above.
           2. `tag` is tag or method which is supported by taglib.
### EX:
`<form:form method="post" action="${urlLogin}" modelAttribute="account">`