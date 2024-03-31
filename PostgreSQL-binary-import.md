This feature is available in PostgreSQL extensions package: [DbFun.MsSql](https://www.nuget.org/packages/DbFun.NpgSql/).

To make it work, implement configuration with `DbFun.Npgsql.Builders` package instead of `DbFun.Core.Builders`, then, create bulk importer:

```fsharp
let bulkImport = BulkImportBuilder()
```

You can define bulk import functions, using importer `WriteToServer` simple way:

```fsharp
let bulkInsertBlogs = bulkImport.WriteToServer<Blog>()
```

or using dedicated param specifiers:

```fsharp

let bulkInsertUsers = bulkImport.WriteToServer(
    BulkImportParams.Tuple<string, string, string, byte array>("id", "name", "email", "avatar"), 
    "userprofile")
```

