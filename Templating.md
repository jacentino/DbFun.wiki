Query template is just functions taking option query parameters and returning string:

```fsharp
  'Params option -> string
```

It takes option of 'Params instead of just 'Params, because it is invoked in two modes:
- when the query is compiled and no actual parameters exist, `None` value is passed
- when the query is executed `Some 'Params` is passed

The query function is passed to `Sql` function:

```fsharp
  member this.Sql (
        template: 'Params option -> string,
        name: string, 
        resultSpecifier: ResultSpecifier<'Result>,
        [<CallerFilePath; Optional; DefaultParameterValue("")>] sourcePath: string,
        [<CallerLineNumber; Optional; DefaultParameterValue(0)>] sourceLine: int)
        : 'Params -> DbCall<'Result> =         
    this.TemplatedSql(template, Params.Auto<'Params>(name), resultSpecifier)
```

The most typical application of templated queries is searching by complex criteria, e.g.:

```fsharp
type SortField = 
    | Name      
    | Title     
    | Author    
    | CreatedAt 
    | Status    

type SortDirection =
    | Asc   
    | Desc  

type SortOrder = 
    {
        field       : SortField
        direction   : SortDirection
    }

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

DbFun provides simple DSL to define query templates. The template string contains placeholders, marked with double braces: {{placeholder-name}}
That can be replaced with actual values with set of functions:
- `expand` adds an item to some clause or creates it, if called for the first time for the placeholder
- `applyWhen` invokes expand on template conditionally, according to a predicate value for given parameters 
- `applyWith` invokes expand on template passing some extract from query parameters (or default value)
- `define` brings string template, template expansion function and parameters together, creating actual template

The `expand` function can be used to define more specific transformations:
```fsharp
let where = Templating.expand "WHERE-CLAUSE" " where " " and "
let join = Templating.expand "JOIN-CLAUSES" " " " "
let orderBy = Templating.expand "ORDER-BY-CLAUSE" " order by " ", "
```

To create  final template expansion function simple function composition is used:

```fsharp
let findPosts = query.Sql ( 
    Templating.define 
        "select p.id, p.blogId, p.name, p.title, p.content, p.author, 
                p.createdAt, p.modifiedAt, p.modifiedBy, p.status 
         from post p
         {{JOIN-CLAUSES}} {{WHERE-CLAUSE}} {{ORDER-BY-CLAUSE}}"
        (Templating.applyWhen (fun c -> c.name.IsSome) 
            (Templating.where "p.name like '%' + @name + '%'")
        >> Templating.applyWhen (fun c -> c.title.IsSome) 
            (Templating.where "p.title like '%' + @title + '%'")
        >> Templating.applyWhen (fun c -> c.content.IsSome) 
            (Templating.where "p.content like '%' + @content + '%'")
        >> Templating.applyWhen (fun c -> c.author.IsSome) 
            (Templating.where "p.author like '%' + @author + '%'")                
        >> Templating.applyWhen (fun c -> c.createdFrom.IsSome) 
            (Templating.where "p.createdAt >= @createdFrom")
        >> Templating.applyWhen (fun c -> c.createdTo.IsSome) 
            (Templating.where "p.createdAt <= @createdTo")
        >> Templating.applyWhen (fun c -> c.modifiedFrom.IsSome) 
            (Templating.where "p.modifiedAt >= @modifiedFrom")
        >> Templating.applyWhen (fun c -> c.modifiedTo.IsSome) 
            (Templating.where "p.modifiedAt <= @modifiedTo")
        >> Templating.applyWhen (fun c -> not c.statuses.IsEmpty) 
            (Templating.where "p.status in (@statuses)")
        >> Templating.applyWhen (fun c -> not c.tags.IsEmpty) 
            (Templating.join "join Tag t on t.postId = p.id" >> Templating.where "t.name in (@tags)")
        >> Templating.applyWith 
            (fun c -> sprintf "%A %A" c.sortOrder.field c.sortOrder.direction) "p.createdAt asc" 
            Templating.orderBy),
    Params.Record<Criteria>(), 
    Results.Seq<Post>()) 
```

Another application can be batch inserts and updates.

DbFun handles collection parameters by creating indexed parameters for subsequent rows, even if the item is of a union or record type, so we can enumerate on the collection and expand the query.

To enable this feature, the `HandleCollectionParams()` method of query builder must be called:

```fsharp
let insertComments = 
    qb.HandleCollectionParams().Sql(
        Templating.define
            "insert into comment (postId, parentId, content, author, createdAt)
             values {{VALUES}}"
            (Templating.applyWith snd [] 
                (Templating.enumerate "VALUES" "(@postId, content{{IDX}}, author{{IDX}}, createdAt{{IDX}})" ", ")),
        Params.Int("postId"), Params.List<Comment>("comments"),
        Results.Unit)
```

The `enumerate` function can be defined like below:

```fsharp
let enumerate placeholder (itemTemplate: string) separator items (template: string) = 
    let values = 
        if not (List.isEmpty items) then
            List.init (List.length items) (fun i -> itemTemplate.Replace("{{IDX}}", i.ToString())) 
            |> String.concat separator
        else
            itemTemplate.Replace("{{IDX}}", "")
    template.Replace(sprintf "{{%s}}" placeholder, values)
```
