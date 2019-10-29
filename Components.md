EJS Partials:
-Partials can be thought of like functions for HTML. They are snippets of HTML that you can re-use.
-EJS partials can be combined with JS.
-Any non-HTML syntax you include in your templates (including JS) is always surrounded by <% %> delimiters.
-Partials are stored in their own files, then that file is inserted in the HTML with <%- include('partial_file_path') %>
-Partial files MUST be stored in a folder named "views" for EJS to work with them correctly.