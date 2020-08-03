Solve the problem of "When the result comes, here's how to process it" for the Future object. 

# Background
Future allows defining an value that'll be available in the future. However, there's no easy way to use that value once it's available. Caller thread often times calls Future.get() to wait for the value becoming available. Future.get() is a blocking call so it's not truly asynchronous. 

# How it works
You can compose a pipeline that is driven by the availability of the first value. The pipeline allows data to be transformed through many of the supported operations.

# Key points
* The flow is typically initiated through calling supplyAsync() or runAsync().
* The pipeline transformation functions have two version, thenApply() and thenApplyAsync(). thenApply() is executed in the calling thread, and thenApplyAsync() is executed in the forkJoinPool.
* thenCompose() takes a function that returns a CompletableFuture instead the actual T in the case of thenApply(). And the return value won't be wrapped in a CompletableFuture() as in the case of thenApply(). It will just return the CompletableFuture itself instead.
* Using exceptionally() or handle() to handle exceptions. 
* Use thenCombine(), allOf(), anyOf() etc to combine multiple CompletableFutures.


