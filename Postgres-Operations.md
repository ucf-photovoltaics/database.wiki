<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PostgresDB – PostgreSQL Operations Module</h1>
<p><strong>Author:</strong> Brent<br>
<strong>Created on:</strong> Feb 19, 2025</p>
<p>The <code inline="">PostgresDB</code> class provides a clean, object-oriented interface for interacting with a PostgreSQL database using SQLAlchemy and Pandas. It includes methods to insert and query data, inspect schemas, and fetch photovoltaic EL image pairs.</p>
<hr>
<h2>🛠️ Initialization</h2>
<pre><code class="language-python">db = PostgresDB(
    username="your_username",
    password="your_password",
    host="34.73.180.136",  # optional
    port=5432,              # optional
    database="fsecdatabase" # optional
)
</code></pre>
<h3>Parameters</h3>

Name | Type | Default | Description
-- | -- | -- | --
username | str | required | PostgreSQL username
password | str | required | PostgreSQL password
host | str | "34.73.180.136" | Database host
port | int | 5432 | Database port
database | str | "fsecdatabase" | Database name


<hr>
<h2>📚 Methods</h2>
<h3><code inline="">create_postgres_records_from_dataframe(table_name, dataframe, if_exists='replace')</code></h3>
<p>Write a Pandas DataFrame to a PostgreSQL table.</p>
<pre><code class="language-python">db.create_postgres_records_from_dataframe("table_name", df)
</code></pre>
<hr>
<h3><code inline="">read_records_from_postgres(query, params=None)</code></h3>
<p>Run a SQL query and return the result as a DataFrame.</p>
<pre><code class="language-python">df = db.read_records_from_postgres("SELECT * FROM my_table WHERE id = %s", (123,))
</code></pre>
<hr>
<h3><code inline="">fetch_data_by_date(table_name, start_date, end_date)</code></h3>
<p>Fetch all rows where <code inline="">date BETWEEN start_date AND end_date</code>.</p>
<pre><code class="language-python">df = db.fetch_data_by_date("measurements", "2024-01-01", "2024-01-31")
</code></pre>
<hr>
<h3><code inline="">get_table_names_and_comments()</code></h3>
<p>Returns a list of user-defined tables and their comments (if any).</p>
<pre><code class="language-python">df = db.get_table_names_and_comments()
</code></pre>
<hr>
<h3><code inline="">get_table_schema(table_name)</code></h3>
<p>Returns the schema of a specified table: column names, types, nullability, and defaults.</p>
<pre><code class="language-python">df = db.get_table_schema("el_metadata")
</code></pre>
<hr>
<h3><code inline="">get_el_pairs(module_id)</code></h3>
<p>Returns matched EL image measurement pairs (at ~Isc and ~0.1Isc) per date for a given module.</p>
<p><strong>Logic:</strong></p>
<ul>
<li>
<p>Fetch <code inline="">nameplate_isc</code> from <code inline="">module_metadata</code></p>
</li>
<li>
<p>Fetch EL measurements from <code inline="">el_metadata</code></p>
</li>
<li>
<p>Match first EL image near Isc and 0.1×Isc per date</p>
</li>
<li>
<p>Return a dictionary of date-based pairs</p>
</li>
</ul>
<pre><code class="language-python">pairs = db.get_el_pairs("module_001")
</code></pre>
<p><strong>Return Example:</strong></p>
<pre><code class="language-json">{
  "2024-11-01": {
    "tenth_isc": {"ID": 1, "current": 0.5, ...},
    "one_isc": {"ID": 2, "current": 5.0, ...}
  }
}
</code></pre>
<hr>
<h2>🧪 Example Usage</h2>
<pre><code class="language-python">db = PostgresDB(username="dpv", password="sun")

# Insert data
# db.create_postgres_records_from_dataframe("iv_measurements", df)

# Query schema
# print(db.get_table_schema("iv_measurements"))

# Get EL pairs
# pairs = db.get_el_pairs("module_XYZ")
</code></pre>
<hr>
<h2>📝 Notes</h2>
<ul>
<li>
<p>Schema names like <code inline="">instrument_data.module_metadata</code> are hardcoded; customize as needed.</p>
</li>
<li>
<p>Logs are printed to console—consider replacing with a logging system for production use.</p>
</li>
<li>
<p>Designed for photovoltaic module metadata and EL image workflows.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>