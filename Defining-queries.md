## Query builder

The query definition API is exposed as `QueryBuilder` class. 

Set of `Sql` methods allows to generate functions executing arbitrary commands:
```fsharp

member this.Sql<'Params1, 'Params2, ..., 'ParamsN, 'Result> (
        commandText: string, 
        [<Optional>] argName1: string, 
        [<Optional>] argName2: string, 
        ...
        [<Optional>] argNameN: string, 
        [<Optional>] resultName: string)
   : 'Params1 -> 'Params2 -> ... -> 'ParamsN -> DbCall<'Result>

// etc...
```
The signature of query function depends on generic parameters of a given `Sql` method. Leading generic parameters specify generated function curried parameters. Last generic parameter specifies a query function result, wrapped in `DbCall`.

Set of `Proc` mthods allows to generate functions invoking stored procedures:

```fsharp
member this.Proc<'Params1, 'Params2, ..., 'ParamsN, 'OutParams, 'Result> (
        procName: string,
        [<Optional>] name1: string, [<Optional>] name2: string, ..., [<Optional>] nameN: string,
        [<Optional>] outParamName: string, 
        [<Optional>] resultName: string)
    : 'Params1 -> 'Params2 -> ... -> 'ParamsN -> DbCall<'Result * 'OutParams> = 
```
The signature of query function is composed similarly, the difference is an additional generic parameter specify procedure output parameters.

Typically, these functions are used to define variables of modules, responsible for data access:

```fsharp
module Blogging = 
        
    let getBlog = query.Sql<int, Blog>(
        "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
         from Blog 
         where id = @id", 
        "id")
        
    let getAllBlogs = query.Sql<unit, Blog list>(
        "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
         from Blog") 

    let getPosts = query.Sql<int, Post list)>(
        "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
         from post 
         where blogId = @blogId",
        "blogId")
```

## Parameters

Function parameters are mapped to query parameters. Valid parameter types are:
* simple types
* enums
* records
* tuples
* lists/arrays/sequences of compound types (for MsSql extension)
* lists/arrays/sequences of simple types
* options

By simple types we mean types, that can be represented as single columns, that consists of .NET basic types, DateTime and related, string and Guid.

Compound types (records, tuples, discriminated unions and options) can have all types listed above as their field types.

All parameters are matched by name: 
* simple type parameters must be named explicitly 
* records are mapped to multiple parameters with names taken from record fields
* tuples are mapped item by item with names calculated from name assigned to the whole tuple supplemented with item number
* discrimanted union naming is little bit more complex:
  - the parameter representing discriminator is named after union name
  - parameters representing named fields are by default after field names
  - parameters representing unnamed fields are named using union case name supplemented with field number

Such conventions are sometimes not enough. To cover more complex cases, the parameter builder mechanism has been provided, reflected also in `Sql` method signature:
```fsharp
member this.Sql (
        createParamSetter1: BuildParamSetter<'Params1>, 
        createParamSetter2: BuildParamSetter<'Params2>,
        ...
        createParamSetterN: BuildParamSetter<'ParamsN>,
        createResultReader: BuildResultReader<'Result>)
    : string -> 'Params1 -> 'Params2 -> ... -> 'ParamsN -> DbCall<'Result>
```
To avoid explosion of overloaded methods, all parameters mus be specified either by name, or by builder.
Using param builders, we can specify parameters more detailed way, e.g. assign names to tuple items:
```fsharp
let insertTag = query.Sql(    
    "insert into tag (postId, name) values (@postId, @name)",
    Params.Tuple<int, string>("postId", "name"),
    Results.Unit)
```
The `Params` type allows to specify builders for most supported basic types, tuples, records and discriminated unions.

## Results
Query results are mapped to function return types. Valid return types are:

* simple types
* enums
* records
* tuples 
* lists/arrays/sequences (they are ignored)
* discriminated unions
* options

As for parameters by simple types we mean types, that can be represented as single columns, that consists of .NET basic types, DateTime and related, string and Guid.

Compound types (records, tuples, discriminated unions and options) can have all types listed above as their field types.

Results are matched by name: 
* simple type results must be named explicitly, unless the resultset has only one column
* records are mapped to multiple columns with names taken from record fields 
* tuples are mapped item by item with names calculated from name assigned to the whole tuple supplemented with item number
* discrimanted unions are named as follows:
  - the column representing discriminator is named after union name
  - columns representing named fields are by default after field names
  - columns representing unnamed fields are named using union case name supplemented with field number

Similar to parameters, results can be specified using builders, but we have two levels:
* row level specified how single row is mapped, i.e. how columns are mapped in to result objects
* result level, specifying, whether the result is single object, option, collection, or there is more, than one result

The `Sql` and `Proc` methods, allowing to specify explicit result, can also be specified with implicit parameter builders:
```fsharp
member this.Sql<'Params1, 'Params2, ..., 'ParamsN> (
        commandText: string, 
        [<Optional>] argName1: string, 
        [<Optional>] argName2: string, 
        ...
        [<Optional>] argNameN: string, 
        createResultReader: BuildResultReader<'Result>)
    : string -> 'Params1 -> 'Params2 -> ... -> 'ParamsN -> DbCall<'Result>
```
Results can use implicit row builder:
```fsharp
let getBlogsBefore = query.Sql(
    "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy from Blog where createdAt <= @createdTo", 
    Params.Auto<DateTime> "createdTo", 
    Results.List<Blog>()) 
```
or explicit one:
```fsharp
let getTagUsage = query.Sql(
    "select name, count(postId) as cnt from tag group by name",
    Params.Unit,
    Results.List(Rows.Tuple<string, int>("name", "cnt"))
```
Queries can return multiple results. The can be handled only by explicit result builders:
```fsharp
let getOnePostWithTagsAndComments = query.Sql<int, Post>(
    "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
     from post 
     where id = @postId;

     select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt 
     from comment c 
     where c.postId = @postId;

     select t.postId, t.name from tag t where t.postId = @postId",
    "postId",
    Results.Multiple<Post, Comment list, string list>())
```
Function above creates tuple of results. It can be further composed with `DbCall.Map` to created full Post record:
```fsharp
    >> DbCall.Map (fun (post, comments, tags) -> { post with comments = comments; tags = tags })
```
`DbFun` provides set of tools allowing to combine multiple results.
For single master with many detail structures, applicative functor-like constuct can be used:
```fsharp
let getOnePostWithTagsAndComments = query.Sql<int, Post>(
    "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
     from post 
     where id = @postId;

     select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt 
     from comment c 
     where c.postId = @postId

     select t.postId, t.name from tag t where t.postId = @postId",
    "postId",
    Results.Combine(fun post comments tags -> { post with comments = comments; tags = tags })
    <*> Results.Single<Post>()
    <*> Results.List<Comment>()
    <*> Results.List<string> "name")
```
For combining collections of master and detail records, 'Results.Join' can be used:
```fsharp
let getManyPostsWithTagsAndComments = query.Sql<int, Post seq>(
    "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
     from post 
     where blogId = @blogId;

     select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt 
     from comment c join post p on c.postId = p.id 
     where p.blogId = @blogId;

     select t.postId, t.name 
     from tag t join post p on t.postId = p.id 
     where p.blogId = @blogId",
    "blogId", 
    Results.PKeyed<int, Post> "id"
    |> Results.Join (fun (p, cs) -> { p with comments = cs }) (Results.FKeyed "postId")
    |> Results.Join (fun (p, ts) -> { p with tags = ts })  (Results.FKeyed("postId", "name"))
    |> Results.Unkeyed)
```
There is also more concise form utilizing code quotations:
```fsharp
let P = any<Post>
let getManyPostsWithTagsAndComments = query.Sql<int, Post seq>(
    "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
     from post 
     where blogId = @blogId;

     select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt 
     from comment c join post p on c.postId = p.id 
     where p.blogId = @blogId

     select t.postId, t.name 
     from tag t join post p on t.postId = p.id 
     where p.blogId = @blogId",
    "blogId", 
    Results.PKeyed<int, Post> "id"
    |> Results.Join P.comments (Results.FKeyed "postId")
    |> Results.Join P.tags (Results.FKeyed("postId", "name"))
    |> Results.Unkeyed)
```
More detailed documentation on working with multiple results is in the [Result transformations]() topic.

