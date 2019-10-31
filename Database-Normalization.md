A "normalized" database contains tables that *only* hold information about one specific topic (and supporting info). This helps to reduce any duplicate info in the table, and makes modifying the table in the future easier, and makes querying the database easier. A beneficial side-effect is that normalized tables are typically smaller, thus perform better. 

Database normalization is very similar to the refactoring we're already used to when we use SMACSS, module.exports, and templates like handlebars or EJS.

There are three common forms of database normalization: 1st, 2nd, and 3rd normal form. They are also abbreviated as 1NF, 2NF, and 3NF. Each form builds upon the previous one.

-1NF: The information is stored in a relational table with each column containing atomic values and there are no repeating groups of columns.
-2NF: The table is in first normal form and all the columns depend on the table’s primary key.
-3NF: The table is in second normal form and all of its columns are not transitively dependent on the primary key.