ADO.NET allows to execute many SQL commands at once, potentially retrieving multiple results. Such functionality allows to load data belonging to aribtrary complex in-memory structure (e.g. DDD Aggregate). 

Raw results are flat, tabular sets, but DbFun allows to combine them, to reflect parent-child or other relationships.

## Basic transformations

Simplest transformation on multiple results is just making a tuple from them:

```fsharp
let getOnePostWithTagsAndComments = query.Sql<int, Post>(
    "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status
     from post
     where id = @postId;
     select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt
     from comment c
     where c.postId = @postId
     select t.postId, t.name
     from tag t
     where t.postId = @postId",
    "postId",
    Results.Multiple(Results.Single<Post>(), Results.List<Comment>(), Results.List<string> "name")
```

Usually It's not very useful to implement domain logic, but can be input for another basic transformation, applying some function on the result:

```fsharp
   |> Results.Map(fun (post, comments, tags) -> { post with comments = comments; tags = tags })
```

There's also applicative functor-like transformation, that  allows to apply some function on multiple results in one step:

```fsharp
let getOnePostWithTagsAndComments = query.Sql<int, Post>(
    "select id, blogId, name, title, content, author, createdAt, modifiedAt, modifiedBy, status
     from post
     where id = @postId;
     select c.id, c.postId, c.parentId, c.content, c.author, c.createdAt
     from comment c
     where c.postId = @postId
     select t.postId, t.name
     from tag t
     where t.postId = @postId",
    "postId",
    Results.Combine(fun post comments tags -> { post with comments = comments; tags = tags })
    <*> Results.Single<Post>()
    <*> Results.List<Comment>()
    <*> Results.List<string> "name")
```

## Advanced transformations: joins

```fsharp
let p = any<Post>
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
    |> Results.Join p.comments (Results.FKeyed "postId")
    |> Results.Join p.tags (Results.FKeyed("postId", "name"))
    |> Results.Unkeyed)
```