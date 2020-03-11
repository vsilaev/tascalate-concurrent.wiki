Some ideas:
1. Add builder API for `ThreadGroup` (with wrapping?)
2. Add builder API for `ThreadFactory` (with wrapping?)
3. Add builder API for `ThreadPoolExecutorService` and alike
4. `Promises.fromOptional(Optional<T>)` -- to completed (success or failure) future - Done in 0.9.0
5. `Promise.toOptional()` -> `Promise<Optional<T>>` ??? -- Done in 0.9.0
6. Implements `Iterable<T>` for completed promise? Implements Stream<T> for completed promise? -- Done as `Promises.streamCompletions` / `Promises.iterateCompletions`
7. `Promise.thenFilter`