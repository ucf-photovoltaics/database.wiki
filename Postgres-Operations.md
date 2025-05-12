<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 3 []"><span>PostgresDB – PostgreSQL Operations Module</span></h1><p><span><strong>Author:</strong></span><span> Brent</span><br><span><strong>Created on:</strong></span><span> Feb 19, 2025</span></p><p><span>The </span><code><span>PostgresDB</span></code><span> class provides a clean, object-oriented interface for interacting with a PostgreSQL database using SQLAlchemy and Pandas. It includes methods to insert and query data, inspect schemas, and fetch photovoltaic EL image pairs.</span></p><div><hr></div><h2><span>🛠️ Initialization</span></h2><pre><code><span>db = PostgresDB(
    username="your_username",
    password="your_password",
    host="34.73.180.136",  # optional
    port=5432,              # optional
    database="fsecdatabase" # optional
)</span></code></pre><h3><span>Parameters</span></h3>
Name | Type | Default | Description
-- | -- | -- | --
username | str | required | PostgreSQL username
password | str | required | PostgreSQL password
host | str | "34.73.180.136" | Database host
port | int | 5432 | Database port
database | str | "fsecdatabase" | Database name

<div><hr></div><h2><span>📚 Methods</span></h2><h3><code><span>create_postgres_records_from_dataframe(table_name, dataframe, if_exists='replace')</span></code></h3><p><span>Write a Pandas DataFrame to a PostgreSQL table.</span></p><pre><code><span>db.create_postgres_records_from_dataframe("table_name", df)</span></code></pre><div><hr></div><h3><code><span>read_records_from_postgres(query, params=None)</span></code></h3><p><span>Run a SQL query and return the result as a DataFrame.</span></p><pre><code><span>df = db.read_records_from_postgres("SELECT * FROM my_table WHERE id = %s", (123,))</span></code></pre><div><hr></div><h3><code><span>fetch_data_by_date(table_name, start_date, end_date)</span></code></h3><p><span>Fetch all rows where </span><code><span>date BETWEEN start_date AND end_date</span></code><span>.</span></p><pre><code><span>df = db.fetch_data_by_date("measurements", "2024-01-01", "2024-01-31")</span></code></pre><div><hr></div><h3><code><span>get_table_names_and_comments()</span></code></h3><p><span>Returns a list of user-defined tables and their comments (if any).</span></p><pre><code><span>df = db.get_table_names_and_comments()</span></code></pre><div><hr></div><h3><code><span>get_table_schema(table_name)</span></code></h3><p><span>Returns the schema of a specified table: column names, types, nullability, and defaults.</span></p><pre><code><span>df = db.get_table_schema("el_metadata")</span></code></pre><div><hr></div><h3><code><span>get_el_pairs(module_id)</span></code></h3><p><span>Returns matched EL image measurement pairs (at ~Isc and ~0.1Isc) per date for a given module.</span></p><p><span><strong>Logic:</strong></span></p><ul data-spread="false"><li><p><span>Fetch </span><code><span>nameplate_isc</span></code><span> from </span><code><span>module_metadata</span></code></p></li><li><p><span>Fetch EL measurements from </span><code><span>el_metadata</span></code></p></li><li><p><span>Match first EL image near Isc and 0.1×Isc per date</span></p></li><li><p><span>Return a dictionary of date-based pairs</span></p></li></ul><pre><code><span>pairs = db.get_el_pairs("module_001")</span></code></pre><p><span><strong>Return Example:</strong></span></p><pre><code><span>{
  "2024-11-01": {
    "tenth_isc": {"ID": 1, "current": 0.5, ...},
    "one_isc": {"ID": 2, "current": 5.0, ...}
  }
}</span></code></pre><div><hr></div><h2><span>🧪 Example Usage</span></h2><pre><code><span>db = PostgresDB(username="dpv", password="sun")

# Insert data
# db.create_postgres_records_from_dataframe("iv_measurements", df)

# Query schema
# print(db.get_table_schema("iv_measurements"))

# Get EL pairs
# pairs = db.get_el_pairs("module_XYZ")</span></code></pre><div><hr></div><h2><span>📝 Notes</span></h2><ul data-spread="false"><li><p><span>Schema names like </span><code><span>instrument_data.module_metadata</span></code><span> are hardcoded; customize as needed.</span></p></li><li><p><span>Logs are printed to console—consider replacing with a logging system for production use.</span></p></li><li><p><span>Designed for photovoltaic module metadata and EL image workflows.</span></p></li></ul><!--EndFragment-->
</body>
</html>