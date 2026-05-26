# go-thin

Small, focused Go libraries. Each one does one thing well, has minimal dependencies, and works standalone or alongside the others.

## Libraries

| Library | Description | Install |
|---------|-------------|---------|
| [go-auth](https://github.com/go-thin/go-Auth) | JWT authentication, user management, middleware for Gin, Echo, and Fiber | `go get github.com/go-thin/go-Auth` |
| [go-paginate](https://github.com/go-thin/go-paginate) | Offset pagination for SQL queries and in-memory slices | `go get github.com/go-thin/go-paginate` |
| [go-events](https://github.com/go-thin/go-events) | In-process pub/sub event bus with envelope metadata | `go get github.com/go-thin/go-events` |

## Philosophy

**One library, one job.** No mega-framework. Pull in only what you need.

**Interface-driven.** Libraries talk to each other through interfaces, never concrete types. `go-auth` can publish events to `go-events` without either library knowing about the other.

**Tested.** Built test-first. Every public behaviour has a test.
