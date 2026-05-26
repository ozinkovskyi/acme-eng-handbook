# Testing

## What we test, in priority order

1. **Integration tests against real dependencies.** Postgres test container, Redis test container. NO mocks at the database layer — we got burned by mock/prod divergence in 2024.
2. **Unit tests for pure logic.** Algorithms, parsers, calculators. These should be fast (< 50ms each) and run on every save.
3. **E2E tests for critical user flows.** ~10 of these total across the platform. Brittle; expensive to maintain. Treat them like a fire alarm — they should rarely go off.

## What we don't test

- Logging output, log lines, log formatting
- Trivial getters / setters
- Configuration-loading boilerplate
- Mocks of mocks ("the function that mocks the API call works correctly")

## Test naming

`describe('thing under test', () => it('does X when Y', ...))`. The test name should read as a sentence describing the behavior. Avoid `it('works')`.

## Coverage targets

- Hot path: 90%+
- Cold path (admin tools, scripts): 50%+
- Generated code (Prisma client, protobuf): 0%, exclude from coverage

We don't enforce coverage in CI. Author + reviewer judgment beats a number.

## Anti-patterns we ban

- **Sleep-based waits in tests.** Use `waitFor` / `eventually` patterns; or refactor the code-under-test to expose deterministic hooks.
- **Tests that depend on other tests.** Each test must be runnable in isolation.
- **Test order-sensitive assertions.** `expect(arr).toEqual([a,b,c])` when order isn't guaranteed → use `toContainAllValuesOf` or sort first.
