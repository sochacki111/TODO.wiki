## LoginController
`public String showLoginPage(ModelMap modelMap)` - shows login page  
`public String showWelcomePage(ModelMap modelMap, @RequestParam String name, @RequestParam String password)` - shows welcome page

## Todo model:
`public class Todo` - has id and description  



## LoginService
`public boolean validateUser(String userId, String password)`- validates user

## TodoService
`public List<Todo> retrieveTodos(String user)` - lists all todos  
`public void addTodo(String user, String desc)` - adds todo instance  
`public void deleteTodo(int id)` - deletes todo instace by id  
`public Todo retrieveTodo(int id)` - retrieves todo instace by id  
`public void updateTodo(Todo todo)` - updates todo instace by its passed instance
