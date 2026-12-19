# Implementation and testing

## Test-first development

- For new behavior and bug fixes, write and run a minimal observable-behavior test before implementing the change. Confirm that it fails for the expected behavioral reason. A compilation error, incorrect setup or unrelated failure does not establish the intended regression.
- Implement the smallest change that satisfies the test. Confirm that the test passes, then simplify the implementation as needed while keeping relevant tests green.
- For behavior-preserving refactoring, use existing tests to protect the current behavior. For hard-to-test code, add characterization tests before introducing minimal dependency seams.
- For changes without meaningful automated behavioral tests, such as documentation, formatting or purely visual adjustments, use the appropriate direct verification instead of creating artificial tests.

## Test quality

- Use the repository's existing test runner, conventions and helpers. Keep tests deterministic, independent and repeatable.
- Cover relevant normal, boundary and failure cases. Control time, randomness and I/O when they affect test determinism.
- Do not introduce interfaces or other production abstractions solely to facilitate mocking.
- Assert observable results and relevant side effects. Avoid assertions tied to implementation details unless those details are part of the contract.
- Use test doubles at real boundaries. Avoid mocking the behavior under test or replacing meaningful integration coverage with mocked assertions.
- Avoid arbitrary delays and dependencies on execution order, shared mutable state or uncontrolled external resources.
- Do not expand production visibility solely to facilitate testing. Prefer exercising behavior through existing contracts.
- Do not delete, skip or weaken valid tests or assertions to obtain a passing result. When requirements change, update affected tests to reflect the new contract.
- Use isolated integration tests for real databases, queues, services and other external systems. Verify configuration, setup, data isolation and cleanup before running them.

## Test naming

- Describe the behavior under test, the specific condition and the observable expected outcome. Follow the naming conventions of the applicable language and test framework.
- Use meaningful descriptions of expected behavior. Avoid vague outcomes such as `Works`, `Succeeds` or `Fails` when a more specific outcome is available.
- Distinguish test variants through meaningful conditions or expected outcomes. Never use numeric suffixes to distinguish test variants.
- Prefer parameterized tests when only input data varies and the expected behavior is the same.
