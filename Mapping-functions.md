Function mapping allows to execute some arbitrary code when mapping query result to application data.

It's quite similar to [custom conversions](Custom-type-conversions). The difference is, that we can specify many parameters, and their names identify result columns.

The mapping can be specified in configuration:

```f#
let config = 
    defaultConfig.AddRowFunctionMapper(fun userId name email created -> User(userId, name, email, created))
```
or directly

```f#
let getUser = query.Sql(
    "select userId, name, email, created from User where userId = @userId", 
    Params.Int("userId"), 
    Results.Optional(Rows.Function(fun userId name email created -> User(userId, name, email, created)))
```
**CAUTION**

To preserve parameter names, use curried ones. Tupled parameters will be recognized as one parameter of tuple type without component names.

