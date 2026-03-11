# verrors

`verrors` provides structured validation errors for Go applications using
[`go-playground/validator`](https://github.com/go-playground/validator).

It converts validator failures into JSON-aware field errors suitable for APIs.

Instead of returning raw validator errors containing Go struct names and
unstructured messages, `verrors` returns predictable field errors that match the
JSON structure of the request.

Example output:

```json
[
  {
    "field": "user.address.street",
    "message": "field is required"
  }
]
```

---

# Installation

```bash
go get github.com/iamonah/verrors
```

---

# Example

```go
import verrors "github.com/iamonah/verrors"

type CreateUserRequest struct {
	Email    string `json:"email" validate:"required,email"`
	Password string `json:"password" validate:"required,min=8"`
}

req := CreateUserRequest{
	Email:    "",
	Password: "123",
}

err := verrors.Validate(req)
if err != nil {
	return err
}
```

Validation error:

```json
[
  {
    "field": "email",
    "message": "field is required"
  }
]
```

---

# Nested Structures

`verrors` resolves nested validation errors using JSON field paths.

```go
type Address struct {
    Street string `json:"street" validate:"required"`
}

type User struct {
    Email   string  `json:"email" validate:"required,email"`
    Address Address `json:"address"`
}

type CreateUserRequest struct {
    User User `json:"user"`
}
```

Validation result:

```json
[
  {
    "field": "user.email",
    "message": "field is required"
  },
  {
    "field": "user.address.street",
    "message": "field is required"
  }
]
```

---

# Slice Validation

Slice elements include the failing index.

```go
type Item struct {
    ProductID string `json:"product_id" validate:"required"`
}

type CreateOrderRequest struct {
    Items []Item `json:"items" validate:"required,dive"`
}
```

Result:

```json
[
  {
    "field": "items[0].product_id",
    "message": "field is required"
  }
]
```

---

# API

### Validate

```go
func Validate(data any) error
```

Validates a struct using `go-playground/validator`.

This is the main entry point for the package.

### ValidateStruct

```go
func ValidateStruct(data any) error
```

`ValidateStruct` behaves the same as `Validate`.
`Validate` is a small convenience wrapper around it.

Returns:

* `nil` if validation succeeds
* `FieldErrors` if validation fails
* the underlying error if validation cannot be interpreted

---

# Error Types

### FieldError

```go
type FieldError struct {
    Field   string `json:"field"`
    Message string `json:"message"`
}
```

### FieldErrors

```go
type FieldErrors []FieldError
```

`FieldErrors` implements the `error` interface and can be returned directly.

---

# Inspecting Errors

Applications may inspect validation errors using `errors.As`.

```go
import (
	"errors"
	"fmt"

	verrors "github.com/iamonah/verrors"
)

req := CreateUserRequest{
	Email:    "",
	Password: "123",
}

err := verrors.Validate(req)
if err != nil {
	var fields verrors.FieldErrors
	if errors.As(err, &fields) {
		for _, f := range fields {
			fmt.Println(f.Field, f.Message)
		}
	}
}
```

---

# Supported Validation Tags

The package provides formatted messages for common validator tags.

* `required`
* `email`
* `min`
* `max`
* `len`
* `oneof`
* `gt`
* `gte`
* `lt`
* `lte`

Unknown tags fall back to the validator's default message.

---

# Design

`verrors` focuses on one responsibility:

**converting validator failures into structured field errors.**

The package does not enforce any particular API response format.
Applications remain free to wrap validation errors however they choose.

---

# License

MIT

---
