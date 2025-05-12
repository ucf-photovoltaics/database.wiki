PostgresDB Module
Overview
The PostgresDB class provides a streamlined interface for interacting with a PostgreSQL database using SQLAlchemy and Pandas. It includes support for writing and reading records, querying schema information, and retrieving EL image measurement pairs used in photovoltaic analysis.

Author: Brent
Date: Feb 19, 2025

Class: PostgresDB
Constructor
python
Copy
Edit
PostgresDB(username, password, host="34.73.180.136", port=5432, database="fsecdatabase")
Initializes the database connection.

Parameters:

username (str) – PostgreSQL username

password (str) – PostgreSQL password

host (str) – Database host (default: 34.73.180.136)

port (int) – Database port (default: 5432)

database (str) – Database name (default: fsecdatabase)

Methods
create_postgres_records_from_dataframe(table_name, dataframe, if_exists='replace')
Writes a Pandas DataFrame to a PostgreSQL table.

read_records_from_postgres(query, params=None)
Executes a SQL query and returns a DataFrame with the results.

fetch_data_by_date(table_name, start_date, end_date)
Fetches all records from a table where the date is between two specified values.

get_table_names_and_comments()
Returns all table names and their associated comments (if any).

get_table_schema(table_name)
Retrieves schema information for a given table.

get_el_pairs(module_id)
Finds EL image pairs based on the nameplate_isc value:

Retrieves EL measurements for a given module_id.

Filters and matches measurements taken at ~Isc and ~0.1Isc.

Groups by date and returns first match for each category per date.

Returns:
A dictionary of EL image pairs or an error message.

Example Usage
python
Copy
Edit
db = PostgresDB(username="dpv", password="sun")
# Insert a DataFrame
# db.create_postgres_records_from_dataframe("my_table", df)

# Fetch EL pairs
# el_pairs = db.get_el_pairs("module_001")
Notes
Replace print-based logging with a proper logger if deploying in production.

Assumes the presence of a schema named instrument_data for module_metadata and el_metadata.