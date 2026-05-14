# Entity Framework

## Level 1 – Prepared

1. What is an ORM and what problem does Entity Framework solve?
2. What is the difference between Code First, Database First, and Model First approaches in Entity Framework?
3. What is a migration in Entity Framework and why is it important?
4. What is the difference between `DbContext` and `DbSet<T>`?
5. How do you configure a relationship between two entities in Entity Framework? (e.g., one-to-many)

---

## Level 2 – Skilled

1. What is the difference between eager loading, lazy loading, and explicit loading in Entity Framework? When would you use each?
2. What is the N+1 query problem and how does Entity Framework contribute to it? How would you detect and fix it?
3. What is the difference between `SaveChanges()` and `SaveChangesAsync()`? Are there any scenarios where you would prefer one over the other?
4. How does the Entity Framework change tracker work? What are the different entity states and when does each apply?
5. What is the difference between `AsNoTracking()` and tracked queries? When should you use `AsNoTracking()`?

---

## Level 3 – Advanced

1. How would you handle optimistic concurrency in Entity Framework? What is a concurrency token and how does it work?
2. What are owned entity types in Entity Framework and when would you use them instead of a separate table?
3. How would you implement a soft delete pattern globally in Entity Framework without modifying every query in the application?
4. What are the limitations of Entity Framework when dealing with high-performance or high-volume data scenarios? How would you work around them?
5. How does Entity Framework handle transactions? How would you implement a unit of work that spans multiple repositories?

---

## Practical Case

**Context:** You are working on an e-commerce platform. A developer on your team wrote the following data access code to display an order summary page:

```
var orders = context.Orders
    .ToList()
    .Where(o => o.CustomerId == customerId)
    .Select(o => new {
        o.Id,
        o.CreatedAt,
        Items = o.OrderItems.Count,
        Total = o.OrderItems.Sum(i => i.Price)
    });
```

**Question:** What problems do you see with this code? How would you rewrite the logic to make it correct and performant, without changing the business requirement?

**Expected Answer:**
A strong candidate should identify the following issues and solutions:

- **Problems:**
  - `.ToList()` is called before `.Where()`, which means the entire `Orders` table is loaded into memory first, and filtering happens in C# instead of SQL. This is a critical performance bug — it will load every order in the database regardless of the customer.
  - `o.OrderItems` is accessed after materialization, which will either throw a null reference exception (if lazy loading is disabled) or trigger a separate query per order (N+1 problem).
  - The `.Sum()` and `.Count()` on `OrderItems` are computed in memory instead of being translated to SQL aggregates.

- **How to fix it:**
  - Move `.Where()` before `.ToList()` — or better, remove `.ToList()` entirely and let EF translate the full query to SQL.
  - Use `.Include()` or project directly in `.Select()` without loading the full entity.
  - The correct approach is to keep everything as `IQueryable` until the final `.ToList()` or `.FirstOrDefaultAsync()`:

```
var orders = await context.Orders
    .Where(o => o.CustomerId == customerId)
    .Select(o => new {
        o.Id,
        o.CreatedAt,
        Items = o.OrderItems.Count(),
        Total = o.OrderItems.Sum(i => i.Price)
    })
    .ToListAsync();
```

A **Junior** candidate should notice that `.ToList()` is in the wrong place.
A **Mid** candidate should explain the N+1 risk and the difference between in-memory vs SQL execution.
A **Senior** candidate should explain the full execution pipeline, mention `AsNoTracking()` for read-only queries, and discuss how to detect these issues with EF logging or a tool like MiniProfiler.
