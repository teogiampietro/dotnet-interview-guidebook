# Git & CI/CD

## Level 1 – Prepared

1. What is the difference between `git merge` and `git rebase`? When would you use each?
2. What is a pull request (PR)? What is its purpose beyond just merging code?
3. What is the difference between `git fetch` and `git pull`?
4. What is a CI/CD pipeline? What problem does it solve in a development team?
5. What is the difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?

---

## Level 2 – Skilled

1. What is a Git branching strategy? Can you describe Gitflow or trunk-based development and explain the tradeoffs of each?
2. What should a CI pipeline include for a .NET backend application? Walk through the stages you would define.
3. What is the difference between a blue/green deployment and a canary deployment? When would you use each?
4. How would you handle database migrations in a CI/CD pipeline? What are the risks and how do you mitigate them?
5. What is a rollback strategy in a CD pipeline? What conditions would trigger one and how would you implement it?

---

## Level 3 – Advanced

1. What is trunk-based development? What practices must be in place for it to work safely at scale?
2. How would you design a CI/CD pipeline for a microservices architecture where each service has its own repository and independent deployment cycle?
3. What is a feature flag? How does it enable continuous deployment without exposing unfinished features to all users?
4. What are the security considerations for a CI/CD pipeline? What are the risks of storing secrets in pipeline configuration files and how would you manage them correctly?
5. How would you measure the effectiveness of a CI/CD pipeline? What metrics would you track and what do they tell you about your engineering process?

---

## Practical Case

**Context:** You have just joined a .NET backend team of 8 developers. The current process works like this: developers work on long-lived feature branches (sometimes 2-3 weeks), merge everything into a single `develop` branch at the end of the sprint, manually run tests locally before pushing, and deployments are done manually by a senior developer who copies build artifacts to a server via FTP. Deployments happen once per sprint and frequently cause incidents. There is no automated pipeline of any kind.

**Question:** How would you modernize this team's development and deployment process? Walk through what you would implement, in what order, and how you would manage the transition without disrupting the team's current delivery commitments.

**Expected Answer:**
A strong candidate should cover the following:

- **Immediate priorities (week 1-2):**
  - Set up a basic CI pipeline first — automated build and test on every push. This alone catches integration issues early and removes the "it works on my machine" problem.
  - Use GitHub Actions, Azure DevOps, or GitLab CI depending on the team's existing tooling.
  - The pipeline should: restore dependencies, build, run unit tests, and report results on the PR.

- **Branching strategy:**
  - Move away from long-lived feature branches. Propose **trunk-based development** or at minimum shorter-lived branches (1-3 days max) merged frequently into `main`.
  - Introduce **feature flags** to allow incomplete features to be merged without being exposed to users — this unblocks the move to more frequent integration.
  - Protect the `main` branch: require passing CI and at least one code review before merging.

- **Automated deployment:**
  - Replace FTP with a CD pipeline that deploys to a staging environment automatically on merge to `main`.
  - Production deployment should be a manual approval gate initially, then move to automated once confidence is built.
  - Use Azure App Service deployment slots or a blue/green strategy to enable zero-downtime deployments and easy rollback.

- **Database migrations:**
  - Integrate EF Core migrations into the pipeline — run migrations automatically before the new version starts.
  - Apply backward-compatible migrations first (additive changes), then deploy the new code, then clean up in a subsequent migration.

- **Managing the transition:**
  - Do not change everything at once — start with CI, get buy-in from the team by showing the value quickly.
  - Involve the senior developer who currently does deployments — they need to own the new process, not feel replaced by it.
  - Set a clear goal: reduce deployment incidents and increase deployment frequency as measurable outcomes.

A **Junior** candidate should identify automated testing and a basic CI pipeline as the first steps.
A **Mid** candidate should propose a branching strategy, describe a complete CI/CD pipeline, and address the deployment process.
A **Senior** candidate should cover all of the above plus feature flags, database migration strategy, rollback planning, change management with the team, and how to measure improvement over time.
