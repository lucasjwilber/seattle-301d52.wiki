EJS is a tool that works with express and is used to create and use html templates with Node.js. It is a view engine, which means it is used to render a web page. It looks particularly useful in refactoring html. It looks very easy to use:
1. Install ejs and import it in your script.
2. Set ejs as the default view engine for express: app.set('view engine', 'ejs');
3. For each route, have your callback function call response.render([.ejs file]);
4. Create a directory called "views" to store your .ejs files.
5. Store your html templates in .ejs files.
6. Wherever you want to insert an html template, add <% include [relative path to .ejs file] %>
