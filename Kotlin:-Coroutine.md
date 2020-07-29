#Background
Thread requires OS level resource. If you run too many threads at the same time, you're going to run out of memory. Coroutine provides an user level construct to create non-blocking concurrent code. Consider it as lightweight thread.

#How it works
The calling thread creates a coroutine which run asynchronously. It can then join to wait for result from the coroutine at some point in the future.