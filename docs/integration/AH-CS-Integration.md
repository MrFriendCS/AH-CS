# Integration


## Connect to Database

The following example provides a template for connecting to a database.
Insert the required database operations where indicated, before closing the connection.

``` python
# Get extra code
import sqlite3

# Create a connection to a database
# Creates a new database file, if it doesn’t exist
connection = sqlite3.connect('example.db')

# Create a database cursor
cursor = connection.cursor()

#
# SQL goes here
#

# Close the connection to the database
connection.close()
```


## Create a Table

``` python
# Create a table in the database.

# SQL to create a table - if it does not exist
new_table = '''
CREATE TABLE IF NOT EXISTS Manufacturer (
    manufacturerID INTEGER NOT NULL,
    name VARCHAR(20),
    address VARCHAR(40),
    telephone VARCHAR(11) 
        CHECK (LENGTH(telephone) = 11),
    PRIMARY KEY (manufacturerID)
);
'''

# Create the new table
cursor.execute(new_table)
```


## Insert Data

``` python
new_data = '''
INSERT INTO Manufacturer
    VALUES
        (441,'Craft Supplies','Wishaw Industrial Estate','01415437212'),
        (531,'Metal and Wood','Tyne Way Newcastle','01542123485'),
        (627,'Tool Makers','231 London Walk Bristol','01347234987');
'''

# Insert new data
cursor.execute(new_data)

# Commit the new change
connection.commit()
```


## Modify Data

``` python
update_data = '''
UPDATE Manufacturer
    SET telephone = '01415437213'
    WHERE manufacturerID = 441;
'''

# Run query to update the data
cursor.execute(update_data)

# Commit the change
connection.commit()
```


## Delete Data

``` python
# SQL to delete data
delete_data = '''
DELETE FROM Manufacturer
    WHERE name LIKE '%and%';
'''

# Run query to delete the data
cursor.execute(delete_data)

# Commit the change
connection.commit()
```


## Query the Database - Unformatted

``` python
query = '''
SELECT *
    FROM Manufacturer;
'''

# Run query and store result
result = cursor.execute(query)

# Display each row
for row in result:
    
    # Display row
    print(row)
```


## Query the Database - Parameterised

A parameterised query uses placeholders for values in an SQL statement.
The values are supplied separately when the query is executed.
This helps prevent SQL injection.

``` python
manufacturer_id = 441

query = '''
SELECT *
    FROM Manufacturer
    WHERE manufacturerID = ?;
'''

# Run query and store result
result = cursor.execute(query, (manufacturer_id,))

# Display each row
for row in result:

    # Display row
    print(row)
```


## Query the Database - Formatted

``` python
query = '''
SELECT name, telephone
    FROM Manufacturer;
'''

# Run query and store result
result = cursor.execute(query)

# Display headings
print(f'{"Manufacturer":<25} Telephone')
print('-' * 38)

# Display formatted results
for row in result:

    print(f'{row[0]:<25} {row[1]}')
```


## Drop a Table

``` python
# SQL to drop a table - if it exists
drop_table = '''
DROP TABLE IF EXISTS Manufacturer;
'''

# Run query to delete the table
cursor.execute(drop_table)

# Commit the new change
connection.commit()
```
