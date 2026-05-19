# Testing (Unit, Integration, Mocking)

## Level 1 – Prepared

1. What is the difference between a unit test and an integration test?
2. What is the purpose of a mock object? When would you use one in a test?
3. What does the AAA pattern mean in unit testing (Arrange, Act, Assert)?
4. What is code coverage? Is 100% code coverage a good goal? Why or why not?
5. Can you name any testing frameworks you have used in .NET?

---

## Level 2 – Skilled

1. What is the difference between a mock, a stub, and a fake? Can you give a concrete example of each?
2. What makes a unit test fragile or hard to maintain? What are the characteristics of a good unit test?
3. What is the difference between testing behavior and testing implementation details? Why does this distinction matter?
4. How would you test a method that depends on the current date and time? What design change would you make to the production code to make it testable?
5. What is an integration test in the context of a .NET API? How would you use `WebApplicationFactory` to write one?

---

## Level 3 – Advanced

1. What is the Test Pyramid? How does it guide decisions about how many unit, integration, and end-to-end tests to write?
2. What are the challenges of testing code that interacts with a database? How would you approach integration tests that require a real database without making them slow or flaky?
3. What is mutation testing? How does it complement code coverage as a measure of test quality?
4. How would you design a testing strategy for a microservices application? What is contract testing and when would you use it over end-to-end tests?
5. How would you introduce a testing culture into a team that has an existing codebase with no tests? Where would you start and how would you measure progress?

---

## Practical Case

**Context:** You are working on a .NET e-commerce backend. A developer has written the following service method:

```csharp
public class OrderService
{
    private readonly AppDbContext _context;
    private readonly EmailClient _emailClient;

    public async Task PlaceOrder(int userId, List<int> productIds)
    {
        var products = await _context.Products
            .Where(p => productIds.Contains(p.Id))
            .ToListAsync();

        var order = new Order
        {
            UserId = userId,
            Items = products.Select(p => new OrderItem { ProductId = p.Id, Price = p.Price }).ToList(),
            CreatedAt = DateTime.Now
        };

        _context.Orders.Add(order);
        await _context.SaveChangesAsync();

        await _emailClient.SendOrderConfirmationAsync(userId, order.Id);
    }
}
```

The developer says this method is impossible to unit test. You agree — but rather than writing an integration test and calling it done, you want to fix the design.

**Question:** What makes this method untestable as written? What changes would you make to the production code to make it unit testable, and what would a good unit test for this method look like after your changes?

**Expected Answer:**
A strong candidate should identify the following:

- **Why it is untestable as written:**
  - `AppDbContext` is a concrete dependency — it requires a real database to function. It cannot be replaced with a mock without extra infrastructure.
  - `EmailClient` is a concrete class, not an abstraction. There is no way to verify it was called or prevent it from sending real emails in tests.
  - `DateTime.Now` is a non-deterministic dependency — tests that rely on it can behave differently depending on when they run and cannot assert on the exact value.

- **Changes to production code:**
  - Introduce an `IOrderRepository` or use the existing `DbContext` behind an interface or abstract it via a repository pattern, so it can be mocked.
  - Replace `EmailClient` with an `IEmailSender` interface injected via the constructor.
  - Replace `DateTime.Now` with an `IDateTimeProvider` abstraction (or `TimeProvider` in .NET 8+) injected via the constructor, so tests can control the current time.

- **What a good unit test looks like after the changes:**
  - Arrange: create mocks for `IOrderRepository`, `IEmailSender`, and `IDateTimeProvider`. Set up the repository mock to return a known list of products. Fix the date via the provider mock.
  - Act: call `PlaceOrder(userId, productIds)`.
  - Assert: verify the repository's save method was called with the correct order data. Verify `IEmailSender.SendOrderConfirmationAsync` was called once with the correct arguments.
  - The test runs in milliseconds, requires no database, sends no real emails, and produces the same result every time.

A **Junior** candidate should identify that the concrete dependencies are the problem and suggest using interfaces.
A **Mid** candidate should propose the specific interface abstractions, explain how to mock them, and describe what the test assertions should verify.
A **Senior** candidate should cover all of the above, mention `TimeProvider` as the modern .NET 8 approach, discuss testing behavior vs implementation details, and explain why verifying `SaveChangesAsync` was called is less valuable than verifying the order was constructed correctly.
