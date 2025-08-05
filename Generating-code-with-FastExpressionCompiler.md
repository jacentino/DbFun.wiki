By default, DbFun compiles code using `LambdaExpression<'T>.Compile()` method. 


You can configure DbFun to use [FastExpressionCompiler](https://github.com/dadhi/FastExpressionCompiler) by adding  [DbFun.FastExpressionCompiler](https://www.nuget.org/packages/DbFun.FastExpressionCompiler) package from nuget and replacing default compiler in config:

```fsharp
let config = QueryConfig.Default(createConnection).UseFastExpressionCompiler()
```
Using  improves startup time (compilation is 10-40x faster) and, in some cases, runtime.
