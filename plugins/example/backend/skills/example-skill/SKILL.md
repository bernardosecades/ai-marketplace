---
name: example-skill
description: >
  Provides contextual knowledge about backend Go microservices.
  Activates when working with Go code, REST APIs, or microservice architecture.
---

# Example Skill — Backend Standards

A skill is contextual knowledge that Claude applies automatically when it detects the relevant context.
Write here whatever domain knowledge you want Claude to have when working in this area.

## When this skill activates

- User is editing Go files in a microservice
- User asks about API design, error handling, or service structure
- User runs commands like `go build`, `go test`, or `golangci-lint`

## Stack

- **Language**: Go
- **Architecture**: microservices, REST APIs
- **Testing**: testify, table-driven tests

## Code standards

### Error handling

Always wrap errors with context. Never ignore errors silently.

```go
// Good
result, err := doSomething()
if err != nil {
    return fmt.Errorf("doSomething: %w", err)
}

// Bad
result, _ := doSomething()
```

### Project structure

```
service-name/
├── cmd/            # Entrypoints (main.go per binary)
├── internal/       # Service-private packages
│   ├── handler/    # HTTP handlers
│   ├── service/    # Business logic
│   └── repository/ # Data access
├── pkg/            # Shared reusable packages
└── Makefile
```

### Testing

- Use table-driven tests for multiple cases
- One assertion per test when possible
- Test names follow `TestFuncName_scenario_expectedResult`

```go
func TestAdd_positiveNumbers_returnsSum(t *testing.T) {
    cases := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"both positive", 1, 2, 3},
        {"zero", 0, 5, 5},
    }
    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            assert.Equal(t, tc.expected, Add(tc.a, tc.b))
        })
    }
}
```

## API design

- Versioned routes: `/api/v1/resource`
- Standard error envelope:
  ```json
  { "error": "human-readable message", "code": "MACHINE_CODE" }
  ```
- Use cursor-based pagination for lists
- Always require an OpenAPI spec in `api/`
