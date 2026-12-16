# q client for DB Service

The DB Service q client provides a thin wrapper over the DB Service APIs, making it easier to connect to a running service and perform client operations from q.
Use this client to create a session, run queries, manage tables, and interact with DB Service from q.

Examples of using the client are included below. For a comprehensive list of parameters and their meanings, refer to the [KDB-X DB Service API spec](https://code.kx.com/kdb-x/services/db-service/api/dbservice.html).

### Requirements

- kdb-x
- A running DB Service instance

### kdb-x installation

`dbservice_client.q` is intended to be installed under the kdb-x module path.
While it can be loaded from any directory, we recommend installing it to `$HOME/.kx/mod/kx`.

```bash
cp dbservice_client.q ~/.kx/mod/kx/
```

Add the `QPATH` export to your `.bashrc` (or equivalent) to persist across sessions.

### Load the client
Start q and load the client:
```q
/ Load module
dbs:use`kx.dbservice_client

/ Default endpoint: http://localhost:8080
session:dbs.createSession[]

/ Explicit endpoint
session1:dbs.createSession([endpoint:"localhost:8080"])

/ Multiple DB Service instances from one q process
session2:dbs.createSession([endpoint:"localhost:8081"])
```

### Examples

This section shows common DB Service q client workflows, including table management, data import, querying, configuration export, and deleting tables.

#### Managing Tables
Use these calls to define and inspect table schemas in DB Service.

```q
// List tables (empty to begin with)
session.listTables[]

// Define columns
quoteCols:(([name:`sym; colType:`symbol; attrMem:`grouped; attrDisk:`parted; attrOrd:`parted]);([name:`time; colType:`timestamp]);([name:`bid; colType:`float]);([name:`ask; colType:`float]);([name:`bsize; colType:`long]);([name:`asize; colType:`long]);([name:`mode; colType:`char]);([name:`ex; colType:`symbol]))

// Create partitioned table ('quote')
session.createTable[`quote; ([tableType:`partitioned; prtnCol:`time; sortColsDisk:enlist`sym; sortColsOrd:enlist`sym; columns:quoteCols])]

// List tables ('quote' table returned)
session.listTables[]

// Describe the 'quote' table
session.describeTable["quote"]
```

#### Importing Data
DB Service supports both `file-based` and `in-memory` ingest.
Any file you want to import must first be copied into the DB Service `imports` staging directory, for example: `~/.kx/db-service/data/imports/`

###### Import CSV
```q
// Import a CSV file into the existing 'quote' table
job:session.importFiles["quote";"quote.csv.gz"]

// Check the status of the above import job
session.getImport[job`jobId]

// Import a parquet file into the existing 'quote' table
session.importFiles["quote";"quote.parquet"]

// Import a CSV file and create the 'master' table automatically if it does not exist.
// 'types' sets the column types; without it, text columns are created as strings, not symbols
job:session.importFiles["master";"master.csv";([createTable:1b;types:"S*SSBCHF"])]
```


###### Import Kdb database
```q
// Import the 'quote' HDB table from the root kdb+ database directory 'quote-hdb'
session.importKDB"quote-hdb"
```

###### Import JSON
Import rows directly from q without file staging.
```q
// Objects payload imported to 'master' table
data:([]sym:("TESTA";"TESTB");description:("Test ETF A";"Test ETF B");cusip:("TESTA0001";"TESTB0001");securityType:("ETF";"ETF");testFlag:11b;ex:"QP";roundLot:100 100;issueprice:25 50f);
session.importData["master";data]

// Rows payload imported to the 'quote' table
data:(("AAPL";"2026-01-21T10:00:00.000";255.4;255.5;60;45;"R";"Q");("AAPL";"2026-01-21T10:00:01.000";255.41;255.52;35;80;"R";"Q"));
session.importData["quote";data;([columnNames:`sym`time`bid`ask`bsize`asize`mode`ex])]

// Note: for rows payload, columnNames are required.
```

#### Querying Tables
Run structured, SQL, or q queries against DB Service.

```q
// Structured query
session.querySimple["quote";([startTS:2026.03.02D;endTS:2026.03.03D;sortCols:enlist"time";limit:5])]

// SQL query
session.querySQL"SELECT * FROM master WHERE securityType LIKE 'ETF'"

// qSQL query
session.queryQ"select o:first bid,h:max bid,l:min bid,c:last bid by dt:time.date,sym from quote"
```

#### User-Defined Functions (UDFs)
`session.udf` calls any user defined function (UDF) registered on the DB Service. The first parameter is the function's REST path (string): a function registered as `.ns.fn` is served at `/api/v1/ns/fn`, so pass `ns/fn`. The optional second parameter is a dictionary of the function's arguments.

> For complete UDF documentation, see [UDFs in KDB-X DB Service](https://code.kx.com/kdb-x/services/db-service/custom-code.html).

```q
// Example UDF: .fsi.getTicks
session.udf["fsi/getTicks";([table:`quote;idList:enlist`AAPL;startTS:2026.03.02D;endTS:2026.03.03D])]

// Example UDF: .fsi.getStats
session.udf["fsi/getStats";([table:`quote;startTS:2026.03.02D;endTS:2026.03.03D;groupBy:enlist`sym;agg:([open:`first`bid;high:`max`bid;low:`min`bid;close:`last`bid]);granularity:1;granularityUnit:`day])]

// Custom UDF registered as .capmkts.spreadStats
session.udf["capmkts/spreadStats";([table:`quote;startTS:2026.03.02D;endTS:2026.03.03D])]
```

As with the query functions, the optional dictionary also accepts `assembly` and `unwrap`.

#### Service Metadata
`session.getMeta` returns the DB Service metadata as a dictionary of tables: `api` lists every callable API, including UDFs (which have `custom` set to true) with their description and parameters; `assembly`, `schema`, `dap`, `agg` and `rc` describe the assemblies, tables and processes.

```q
// Get the metadata for every assembly
m:session.getMeta[]

// List the custom APIs (UDFs) registered on the service
select api, aggFn from m[`api] where custom
```

The optional dictionary accepts `scope` and `labels` to route the request, for example `session.getMeta[([scope:([assembly:"marketdata-emea"])])]`, and `unwrap`.

#### Exporting Configuration
Export the active assembly configuration as YAML, for single-node DB Service deployments.

```q
// Return the assembly YAML as a string
assemblyYaml:session.exportAssembly[]

// Save the assembly YAML to a file
session.exportAssembly[([path:"assembly.yaml"])]
```

#### Deleting Tables

```q
// List tables (expected: 'quote' and 'master')
session.listTables[]
```

```q
// Drop the 'quote' table
session.dropTable["quote"]
```

```q
// Drop the 'master' table
session.dropTable["master"]
```

```q
// List tables (expected: no tables)
session.listTables[]
```
