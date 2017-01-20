Steel offers a PDO-oriented database system which offers easy to use prepared statements. It has 7 methods:

**Legend: == means the variable is required.**

***

`delete(  $table,  $conditions )`

This method is used for deleting rows from a table.
* == The first variable is a string with the name of the table we are accessing.
* == The second variable is an array of your deletion conditions, and is structured the following way:
  * `['column' => 'value', 'column1' => 'value1', ...]`

An example of accessing this method is shown below:

`$this->steel->database->delete('blocked_users', ['block_id' => 51]);`

***

`truncate(  $table )`

This method is used for emptying all rows from a table.
* == The first variable is a string with the name of the table we are accessing.

An example of accessing this method is shown below:

`$this->steel->database->truncate('blocked_users');`

***

`insert(  $table,  $values = [] )`

This method is used for inserting rows into a table.
* == The first variable is a string with the name of the table we are accessing.
* == The second is an an array of your columns and values, structured the following way:
  * `['column' => 'value', 'column1' => 'value1', ...]`

An example of accessing this method is shown below:

`$this->steel->database->insert('blocked_users', ['user_id' => 14, 'blocked_id' => 195, duration => time() + 24*60*60);`

***

`prepared(  $statement,  $values = [],  $giveresults = false )`

This method is used when your desired action is not an existing method, but you want to use prepared statements.
* == The first variable is a string with the statement in a prepared form, an example of which is:
  * `SELECT * FROM your_table WHERE your_column = ? AND your_other_column = ?;`
* The second variable is an array of the prepared values. An example situation of which is:
  * Your $statement is `SELECT * FROM your_table WHERE your_column = ? AND your_other_column = ?;`
  * Your $values is `['your_value', 'your_other_value']`
  * The command will execute in this manner: `SELECT * FROM your_table WHERE your_column = 'your_value' AND your_other_column = 'your_other_value'`
* The third variable is a boolean which tells the method whether or not you are expecting results (rows) back. It is false if left blank.

An example of accessing this method is shown below:

`$this->steel->database->prepared('SELECT * FROM your_table WHERE column = ?;', ['value'], false);`

***

`query(  $query )`

This method is used when you do not want to use the PDO prepared statements (if you are taking user input it is strongly discouraged)
* == The first variable is a string with the query you would like to execute - it is not escaped or sanitized in any way. This is the responsibility of the app developer to do.

An example of accessing this method is shown below:

`$this->steel->database->query("SELECT * FROM your_table WHERE column = 'value';");`

***

`select(  $table,  $conditions = [],  $columns = [] )`

This method is used for selecting rows from a table.
* == The first variable is a string with the name of the table we are accessing.
* The second variable is an array of conditions that we will be using to narrow down our search criteria. If left empty, all rows will be selected. An example of the array structure is:
  * `['your_column' => 'your_value', 'your_other_column' => 'your_other_value']`
* The third variable is an array of columns to select from the rows, instead of just selecting all columns. If left empty, all columns will be selected. An example of the array structure is:
  * `['your_column', 'your_other_column']`

An example of accessing this method is shown below:

`$this->steel->database->select('blocked_users', ['user_id' => 619102], ['blocked_id']);`

***

`update(  $table,  $updates = [],  $conditions = [] )`

This method is used for updating existing rows or columns in a table.
* == The first variable is a string with the name of the table we are accessing.
* == The second variable is an array of columns to update. An example of the array structure is:
  * `['your_column' => 'your_new_value', 'your_other_column' => 'your_other_new_value']`
* == The third variable is an array of the conditions for your update. An example of the array structure is:
  * `['your_column' => 'your_new_value', 'your_other_column' => 'your_other_new_value']`

An example of accessing this method is shown below:

`$this->steel->database->update('blocked_users', ['active' => 0], ['blocked_id' => 619212]);`

***

`update_all(  $table,  $updates = [] )`

This method is used for updating ALL existing rows or columns in a table.
* == The first variable is a string with the name of the table we are accessing.
* == The second variable is an array of columns to update. An example of the array structure is:
  * `['your_column' => 'your_new_value', 'your_other_column' => 'your_other_new_value']`

An example of accessing this method is shown below:

`$this->steel->database->update_all('blocked_users', ['active' => 0]);`

***

`get_pdo( )`

This method is used to get the PDO variable used by the Connection class.