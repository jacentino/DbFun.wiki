## Differences between DbFun and SqlFun

Both tools are based on the same idea of generating functions implementing database queries.

Since SqlFun requires a function signature as an input:
```F#
let getBlog = sql<int -> AsyncDb<Blog>> "select * from Blog where id = @id"
```
DbFun expects specification, that is less explicit, but more handful:
```F#
let getBlog = builder.Sql<int, Blog>("select * from Blog where id = @id", "id")
```

