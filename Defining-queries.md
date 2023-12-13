## Query builder

The query definition API is exposed as `QueryBuidler` class. 

Set of `Sql` methods allows to generate functions executing arbitrary commands:
```fsharp

member this.Sql<'Params1, 'Params2, ..., 'ParamsN, 'Result> (
        commandText: string, 
        [<Optional>] argName1: string, 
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
        name1: string, name2: string, ..., nameN: string,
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
        
    let getAllBlogs = query.Sql<unit, Blog seq>(
        "select id, name, title, description, owner, createdAt, modifiedAt, modifiedBy 
         from Blog") 

    let getPostsWithTagsAndComments = query.Sql<int, (Post list * Comment list * Tag list)>(
        "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status 
         from post 
         where blogId = @blogId;

         select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt 
         from comment c join post p on c.postId = p.id 
         where p.blogId = @blogId;

         select t.postId, t.name 
         from tag t join post p on t.postId = p.id 
         where p.blogId = @blogId",
        "blogId")
```

Queries can return multiple results. Corresponding result structures must be tuples with the same number of elements.

## Parameters

Function parameters are mapped to query parameters. Valid parameter types are:
* basic types
* DateTime and related
* string
* Guid
* enums
* records
* tuples
* lists/arrays/sequences of records (for MsSql extension)
* lists/arrays/sequences of basic types
* options

All parameters are matched by name. Basic type parameters must be named explicitly. Records are mapped to multiple parameters with names taken from record fields. Tuples are mapped item by item with names calculated from name assigned to the whole tuple supplemented with item number.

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
Using param builders, we canspecify parameters more detailed way, e.g. assign names to tuple items:
```fsharp
let insertTag = query.Sql(    
    "insert into tag (postId, name) values (@postId, @name)",
    Params.Tuple<int, string>("postId", "name"),
    Results.Unit)
```
The `Params` type allows to specify builders for most supported basic types, tuples, records and discriminated unions.

## Results
