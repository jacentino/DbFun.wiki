This feature is available in MySqlCOnnector extensions package: [DbFun.MySqlConnector](https://www.nuget.org/packages/DbFun.MySqlConnector/).

To make it work, implement configuration with `DbFun.MySqlConnector` package instead of `DbFun.Core.Builders`, then create bulk copy builder object:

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