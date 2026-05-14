# .NET & C#

## Level 1 – Prepared

1. What is the difference between a `class` and a `struct` in C#? When would you use one over the other?
2. What is the difference between `==` and `.Equals()` in C#?
3. What are the differences between `var`, `dynamic`, and explicit type declarations?
4. What is the difference between `IEnumerable<T>` and `IList<T>`?
5. What does the `async` and `await` keywords do in C#? Can you explain the basic flow?

---

## Level 2 – Skilled

1. What is the difference between `Task`, `Task<T>`, and `ValueTask`? When would you prefer one over the other?
2. What are delegates and events in C#? What is the difference between them?
3. What is the difference between `IEnumerable<T>`, `IQueryable<T>`, and `IAsyncEnumerable<T>`? When does the query actually execute in each case?
4. What is boxing and unboxing? What are the performance implications?
5. How does garbage collection work in .NET? What are the different generations and why do they matter?

---

## Level 3 – Advanced

1. What is the difference between covariance and contravariance in generic types? Can you give a real-world example of each?
2. How does the `Span<T>` and `Memory<T>` types work in .NET, and when would you use them over a regular array or list?
3. What are expression trees in C#? How are they used in frameworks like Entity Framework?
4. How does the .NET thread pool work? What happens internally when you call `Task.Run()`?
5. What is the difference between `lock`, `Monitor`, `Mutex`, `Semaphore`, and `SemaphoreSlim`? When would you use each?

---

## Practical Case

**Context:** You are working at a fintech company that processes thousands of financial transactions per second. A senior developer left the following method in the codebase:

```
GetAllTransactions() → returns IQueryable<Transaction>
```

This method is being called in multiple places across the application, sometimes with `.ToList()` immediately, sometimes with additional LINQ filters on top, and sometimes passed directly to a view.

**Question:** What potential problems do you see with this approach? How would you redesign it to be safer, more performant, and easier to maintain — without rewriting the entire data layer?

**Expected Answer:**
A strong candidate should identify the following problems and solutions:

- **Problems with exposing `IQueryable<T>` directly:**
  - The query is not executed until iterated, which means the database connection must remain open longer than necessary.
  - Callers can chain any LINQ expression on top, making it impossible to control what queries hit the database — leading to N+1 problems, missing indexes being bypassed, or accidental full table scans.
  - It leaks data access logic into layers that shouldn't know about it (e.g., views or controllers).
  - It makes unit testing harder since `IQueryable` requires a real or in-memory database to behave correctly.

- **How to redesign it:**
  - Return `IEnumerable<T>` or a concrete `List<T>` to materialize the query at the repository level and close the database concern there.
  - Expose specific, intentional methods instead of a generic one: `GetTransactionsByUser(userId)`, `GetPendingTransactions()`, etc.
  - Use pagination from the start (`GetTransactions(int page, int pageSize)`) given the high-volume context.
  - If flexibility is needed, accept a filter/specification object rather than exposing raw `IQueryable`.

A **Junior** candidate should at least identify the deferred execution risk.
A **Mid** candidate should mention N+1 and the layer separation concern.
A **Senior** candidate should propose the specification pattern or explicit query methods and address testability.
