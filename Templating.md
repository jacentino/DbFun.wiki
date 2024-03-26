

```fsharp
  member this.TemplatedSql (
        template: 'Params option -> string,
        name: string, 
        resultSpecifier: ResultSpecifier<'Result>,
        [<CallerFilePath; Optional; DefaultParameterValue("")>] sourcePath: string,
        [<CallerLineNumber; Optional; DefaultParameterValue(0)>] sourceLine: int)
        : 'Params -> DbCall<'Result> =         
    this.TemplatedSql(template, Params.Auto<'Params>(name), resultSpecifier)
```

## Criteria

```fsharp
type Criteria = 
    {
        name        : string option
        title       : string option
        content     : string option
        author      : string option
        createdFrom : DateTime option
        createdTo   : DateTime option
        modifiedFrom: DateTime option
        modifiedTo  : DateTime option
        statuses    : PostStatus list
        tags        : string list
        sortOrder   : SortOrder
    }
```
## 