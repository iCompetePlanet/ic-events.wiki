# Database Initialization

A Python module has been written to initialize the PostgreSQL database.  The following will describe how to utilize this tool.  The module and required data files are found in the directory **ic-events/db**.

## Required Software
Install Python 3 from [www.python.org](www.python.org) and create a new virtual environment.

- Python 3

### Third Party Packages
Install the following packages using pip.

- numpy
- psycopg2

```
$ pip install numpy
$ pip install psycopg2
```

## Data Files
The following files are located in the repository and contain geographical data for every postal code in the United States and all the countries in the world.

- us_postal_codes.csv.gz
- countries.csv.gz

*If new versions of these files are utilized make sure to clean the data or import errors may occur!*

## Module Usage
To import the data files into the database perform the following steps.

### Start PostgreSQL Server
Make sure the PostgreSQL server is up and running with a database named "iCP_events".  (If another database name is desired just change attribute *db_name* before calling the *initiate_db* method below.)

### Start the Python Interpreter
`$ python`

### Initialize Database
Make an instance of the PostgresInitialize class and call the initiate_db method.
```python
>>> import psql_init as pi

>>> data = pi.PostgresInitialize()
>>> data.initiate_db()
```

That's all there is to it! :+1: 


