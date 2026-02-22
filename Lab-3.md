# Lab 3 - Homework Evaluation & Code Review

## Introduction

Welcome to Lab 3! By now, each team member should have begun implementing new functionality. This lab is dedicated to evaluating your work, learning from each other, and discussing the challenges you encountered.

You'll demonstrate your work, receive feedback, and ensure everyone is on track before Lab 4, where we will do a final evaluation of functionality and move on to the testing phase.

### Objectives

- Demonstrate your implemented features
- Receive feedback on your implementation
- Practice explaining your code and design decisions
- Ensure all team members understand the codebase
- Address any technical blockers before testing phase

---

## Part 1: Team Evaluation Preparation

### Pre-Evaluation Checklist

Before your team's evaluation, ensure:
- [ ] You have your application running (see lab 2).
- [ ] Each team member can explain their code and contributions.
- [ ] Features work and can be demonstrated with test data.
- [ ] README up to date with project description and current API documentation.
- [ ] Pull requests are available to show individual contributions.

**Demo tips:**

- Start with application already running
- Have `requests.http` file (or equivalent) open and ready
- Show both success and error scenarios
- Highlight any unique features or complex logic

---

## Part 2: Evaluation Criteria

### What We're Looking For

Your implementation will be evaluated on the following:

#### 1. Implemented Functionality correctly

- "Walk me through this feature"
- "What happens if...?" (edge cases)

#### 2. Code Quality and Organization

- Clear separation of layers (Controller, Service, Repository)
- Appropriate use of DTOs
- Clean, readable code
- Consistent naming conventions
- No commented-out code
- No debug statements in production code


#### 3. API Design

- RESTful endpoint design
- Appropriate HTTP methods (GET, POST, PUT, DELETE)
- Correct status codes (200, 201, 204, 400, 404, 500)
- Consistent endpoint naming
- Proper request/response formats

#### 4. Individual Contributions

- Each member can explain their code
- Pull requests show individual work
- Code reviews were performed

---
## Part 3: Code Review

The teaching assistant will:
- Browse through your code
- Ask about specific implementations
- Check code organization
- Review pull requests

**Be prepared to:**
- Explain design decisions
- Discuss alternative approaches
- Address code smells if found

**Common code review points:**

1. **Controller layer:**
    - Proper annotations (`@RestController`, `@RequestMapping`)
    - Appropriate HTTP status codes
    - No business logic in controllers

2. **Service layer:**
    - Business logic properly implemented
    - Exceptions handled correctly
    - No direct database access from controllers

3. **Repository layer:**
    - Custom queries if needed
    - Proper use of Spring Data MongoDB (or equivalent for your DB)

4. **DTOs:**
    - Validation annotations present
    - Appropriate for use case
    - Clear naming
---

## Part 4: This Week's Assignments

Before Lab 4:

1. **Address feedback from evaluation**

2. **Complete any missing functionality**
   - All planned endpoints implemented (have a total of 4 endpoints per feature / team member)
   - Error handling complete
   - Validation working

3. **Documentation**
   - Update README with latest changes
   - Document all API endpoints

4. **Team sync**
   - Ensure all members understand the codebase
   - Review each other's code

---

## Useful Resources


### Code Quality
- [Clean Code principles](https://www.baeldung.com/java-clean-code)
- [SOLID principles](https://www.baeldung.com/solid-principles)
- [Code Review Best Practices](https://google.github.io/eng-practices/review/)

### API Design
- [REST API Best Practices](https://restfulapi.net/)
- [HTTP Status Codes](https://httpstatuses.com/)
- [API Design Patterns](https://www.baeldung.com/rest-api-design-best-practices)

### Git and Collaboration
- [Effective Pull Requests](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests)
- [Code Review Etiquette](https://www.alexandra-hill.com/2018/06/25/the-art-of-giving-and-receiving-code-reviews/)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you:
- Demonstrated your implemented features
- Received feedback on your work

</details>

---

**Next lab:** Unit Testing - bringing confidence to your code!