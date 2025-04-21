It's possible to iterate over large result without loading it as a whole into a memory.
When use streaming functinality, the query data reader is moved while iterating a collection and closed when it is finished.
To use it, it's enough to define query function with `FSharp.Control.AsyncSeq` as a result.

```fsharp
let getAllComments = query.Sql<int, AsyncSeq<Comment>>(
    sql "select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt 
         from comment c join post p on c.postId = p.id 
         where p.blogId = @id",
        "id")
```
`dbsession` computation expression allows to iterate over AsyncSeq:
```fsharp
dbsession {
    let! comments = getAllComments blogId 
    for c in comments do
        ...
} |> run
```

Most of `AsyncSeq`-based calculations ends up with some `async` value.
It's important to lift it to `DbCall` using `DbCall.FromAsync`, instead of returning from `dbsession`:
```fsharp
dbsession {
    let! comments = getAllComments blogId
    return! comments |> AsyncSeq.toListAsync |> DbCall.FromAsync
} |> run
```

Another important limitation is, that the sequence can be iterated only once.