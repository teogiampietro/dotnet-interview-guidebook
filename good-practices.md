# Good Practices (Clean Code & SOLID)

## Level 1 – Prepared

1. What is Clean Code? Can you name three principles that define it?
2. What does the Single Responsibility Principle (SRP) mean? Can you give a simple example of a class that violates it?
3. What is the difference between a code smell and a bug?
4. Why is naming important in code? What makes a variable or method name good or bad?
5. What is the DRY principle? What are the risks of applying it too aggressively?

---

## Level 2 – Skilled

1. What are the five SOLID principles? Can you briefly explain each one?
2. What is the Open/Closed Principle? How does it relate to the use of abstractions and interfaces in .NET?
3. What is the Dependency Inversion Principle? How does it connect to dependency injection in .NET?
4. What is the difference between composition and inheritance? When would you prefer one over the other?
5. What is a code review? What do you look for when reviewing a pull request from a junior developer?

---

## Level 3 – Advanced

1. What is the difference between the Liskov Substitution Principle and the Interface Segregation Principle? Can you give a real-world example where violating each one causes a concrete problem?
2. How do you balance Clean Code principles with delivery pressure? What tradeoffs do you make and how do you manage technical debt intentionally?
3. What is the difference between accidental complexity and essential complexity? How does Clean Code help manage the former without pretending the latter does not exist?
4. How would you introduce Clean Code and SOLID practices into a team that has never applied them? What resistance would you expect and how would you handle it?
5. What are the limits of SOLID? Are there scenarios where strictly following these principles makes code harder to understand or maintain?

---

## Practical Case

**Context:** You are reviewing a pull request from a mid-level developer. The PR adds a new feature: sending a welcome email when a user registers. The implementation looks like this — a single `UserService` class that handles user registration, hashes the password, saves the user to the database, generates a welcome email body, connects to the SMTP server, and sends the email. The class is 300 lines long. All of this logic lives in a single `RegisterUser()` method.

**Question:** Walk through your code review feedback for this PR. Which principles are being violated, what are the concrete risks of merging this as-is, and how would you guide the developer to restructure it without rewriting everything for them?

**Expected Answer:**
A strong candidate should identify the following:

- **Principles violated:**
  - **Single Responsibility Principle (SRP):** `UserService` is doing at least four distinct things — user persistence, password hashing, email composition, and email delivery. Each should be a separate concern owned by a separate class or service.
  - **Dependency Inversion Principle (DIP):** The service is directly instantiating or calling the SMTP connection, instead of depending on an abstraction like `IEmailSender`. This makes it impossible to unit test without a real SMTP server.
  - **Open/Closed Principle (OCP):** If the company switches from SMTP to SendGrid tomorrow, the developer will need to modify `UserService` directly instead of swapping an implementation.

- **Concrete risks of merging as-is:**
  - If the email fails, it may roll back or corrupt the user registration depending on error handling.
  - The method cannot be unit tested — any test will require a real database and SMTP server.
  - Future developers will keep adding responsibilities to this class because it already does everything.
  - A bug in email formatting can break the entire registration flow.

- **How to guide the developer without rewriting for them:**
  - Ask questions in the review rather than providing solutions: "What happens if the SMTP server is unavailable — should that prevent the user from registering?"
  - Suggest extracting an `IEmailSender` interface and an `EmailService` implementation as a first step.
  - Recommend separating password hashing into a dedicated `IPasswordHasher`.
  - Point to a specific existing example in the codebase that already follows SRP as a reference.
  - Acknowledge what is good in the PR before listing issues — this is important for the developer's growth.

A **Junior** candidate should identify that the class is doing too much and mention SRP.
A **Mid** candidate should name the specific SOLID violations, explain the testability problem, and suggest concrete refactoring steps.
A **Senior** candidate should address all of the above, frame the feedback constructively for the developer's growth, and discuss how to prevent this pattern from recurring through team conventions or code review checklists.
