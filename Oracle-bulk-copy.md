This feature is available in OracleManaged extensions package: [DbFun.OracleManaged](https://www.nuget.org/packages/DbFun.OracleManaged/).

To make it work, implement configuration with `DbFun.OracleManaged` package instead of `DbFun.Core.Builders`, then create bulk copy builder object:

```fsharp
let bulkCopy = BulkCopyBuilder()
```

You can use it to generate bulk copy functions:

```fsharp
let bulkInsertBlogs = bulkCopy.WriteToServer<Blog>()
```

or using param specifiers:

```fsharp
let bulkInsertUsers = bulkCopy.WriteToServer(
    BulkCopyParams.Tuple<string, string, string, byte array>("id", "name", "email", "avatar"), 
    "userprofile")

```