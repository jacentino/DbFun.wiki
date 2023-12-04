## Differences between DbFun and SqlFun

Both tools are based on the same idea of generating functions implementing database queries.

Since SqlFun requires a function signature as an input:
```F#
let getBlog = sql<int -> AsyncDb<Blog>> "select * from Blog where id = @id"
```
DbFun allows to compose the function using various parameter and result specification objects:
```F#
let getBlog = builder.Sql("select * from Blog where id = @id", Params.Int "id", Results.Single<Blog>())
```
with carefully chosen simplifications and defaults:
```F#
let getBlog = builder.Sql<int, Blog>("select * from Blog where id = @id", "id")
```
