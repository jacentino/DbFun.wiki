Query functions, defined with DbFun, return `DbCall<'Result>`, that is function taking `IConnector` parameter (object carrying database connection and optionally transaction) and returning data wrapped in `Async`. 

Such function can be executed by passing it to the run function defined in the [Configuration](Configuration) section:

```fsharp 
    let blog = getBlog id |> run
```
To execute more queries on one open connection the `dbsession` computation expression can be used:

```fsharp 
    dbsession {
        let! postId = insertPost p
        do! insertTags postId p.tags 
    } |> run
```

Queries can also be executed transactionally:

```fsharp 
    dbsession {
        let! postId = insertPost p
        do! insertTags postId p.tags 
    } 
    |> DbCall.InTransaction 
    |> run
```

With a certain isolationlevel:

```fsharp 
    dbsession {
        let! postId = insertPost p
        do! insertTags postId p.tags 
    } 
    |> DbCall.InTransactionWith IsolationLevel.RepeatableRead 
    |> run
```
