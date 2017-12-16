### Syntax:
```jsp
    <%! 
       // Java methods
    %>
```

### Example:
```jsp
    <%! 
       String convertName(String name) {
          return name.toUpperCase();
       }
    %>
```
### Example of simple JSP:
```jsp
<html>
<body>
    <%! 
       String convertName(String name) {
          return name.toUpperCase();
       }
    %>
	
    Course Name: <%= convertName("software engineering") %>
	
</body>
</html>
```

### Output:
> Course Name: SOFTWARE ENGINEERING