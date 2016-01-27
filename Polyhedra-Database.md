# RTRDB

RTRDB is Polyhedra's database server, and must be running if you want to use the database.
To start the server run `rtrdb -r data_service=8001 -r verbosity=4 db`. You can add an ampersand at the end of the command if you want to detach it from the terminal and run it in the background (`sqlc -r data_service=8001 -r verbosity=4 db &`).

# pyodbc
**Important** When using pyodbc with Polyhedra you must make sure autocommit is enabled, otherwise you won't have much luck getting it to work. And yes, we found that out the hard way (See https://sites.google.com/site/polyhedradownloadsite/manuals/odbc-api, bottom of page 184).

Example:
```
...
self.conn = pyodbc.connect('DSN=8001', autocommit=True)
...
```

#Testing SQL statements
Run `sqlc -r data_service=8001 -r verbosity=4 db` and an SQL console will start alowing you to execute SQL commands e.g:
```
CREATE TABLE test_table (id int primary key, test_col int);
```

This will output `Transaction Done` if successful.

# Built-in Types

| Keyword          |     Description      |
|------------------|----------------------|
| int              | Integer              |
| primary key      | Primary Key          |
| varchar          | One character        |
| varchar(x)        | String of max length x  |
