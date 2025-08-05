By default, DbFun compiles code using `LambdaExpression<'T>.Compile()` method. 

This feature has been added mostly to allow to use [FastExpressionCompiler](https://github.com/dadhi/FastExpressionCompiler). It significantly improves startup time (compilation is 10-40x faster) and, in some cases, runtime.

To configure DbFun to use FastExpressionCompiler, add [DbFun.FastExpressionCompiler](https://www.nuget.org/packages/DbFun.FastExpressionCompiler) package from nuget and replace default compiler in config:

```fsharp
let config = QueryConfig.Default(createConnection).UseFastExpressionCompiler()
```