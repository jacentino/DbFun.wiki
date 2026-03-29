Our models contains sometimes values, that are not directly convertible to database-compatible values. To handle such values, DbFun allows to define custom conversions.

Consider one-case union, adding some business value to primitive type, e.g.:

```fsharp
type EmailAddress = EmailAddress of string
```

The `QueryConfig.AddParameterConverter` method allows to convert value used as a parameter:

```fsharp
let config = config.AddParameterConverter (fun (EmailAddress s) -> s)
```

When reading from database, string column value can be converted back to `EmailAddress` using `QueryConfig.AddRowConverter`:

```fsharp
let config = config.AddRowConverter(fun s -> EmailAddress s)
```
or shorter:
```fsharp
let config = config.AddRowConverter(EmailAddress)
```
The same mechanism can also be used to convert more complex structures, like records or collections.
