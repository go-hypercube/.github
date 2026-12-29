<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/go-hypercube/.github/main/profile/assets/go-hypercube-logo.svg">
    <img src="https://raw.githubusercontent.com/go-hypercube/.github/main/profile/assets/go-hypercube-logo-black.svg" alt="Go Hypercube logo" width="144" height="144">
  </picture>
</p>

<h1 align="center">Go Hypercube</h1>

<p align="center"><strong>A shared foundation for your Go backend.</strong></p>

Go Hypercube is a batteries-included framework for developers building APIs,
web applications, and background services in Go. It brings common backend work
into a consistent application structure, so your features can share services
and infrastructure as the application grows.

## Built to work together

- **Connect web and background work.** HTTP routing, validation, sessions,
  queued jobs, scheduled tasks, and database migrations belong to the same
  application, with shared services across them.
- **Give features their own home.** Compose your application from plugins
  with explicit dependencies and lifecycle hooks. Keep related services and
  behavior together while sharing the application's foundation.
- **Choose your infrastructure.** Independent drivers for caching, queues,
  rate limiting, and file storage let you select backends that fit your
  application. Register the components you need explicitly.

## Explore the ecosystem

- **[Core framework](https://github.com/go-hypercube/go-hypercube)** —
  Start here for the application foundation, HTTP tooling, background work,
  and runnable examples.
- **[Authentication](https://github.com/go-hypercube/hypercube-auth) &
  [authorization](https://github.com/go-hypercube/hypercube-authorization)** —
  Optional plugins for sign-in, sessions, and MFA, alongside roles,
  permissions, and resource policies.
- **[Inspect workbench](https://github.com/go-hypercube/go-hypercube/tree/main/inspect)** —
  An opt-in debugging dashboard for correlated requests, jobs, queries, logs,
  and related activity, with redaction and bounded memory or SQL history.
- **[Notifications](https://github.com/go-hypercube/hypercube-notification)** —
  Send through mail, SMS, Slack, database inboxes, and broadcasting, with
  immediate delivery or queued jobs.
- **[Broadcasting](https://github.com/go-hypercube/hypercube-broadcast)** —
  Deliver real-time updates over WebSockets and Server-Sent Events (SSE),
  backed by memory, Redis, Valkey, or NATS.
- **Infrastructure drivers** —
  Explore Redis-backed [caching](https://github.com/go-hypercube/hypercube-cache-redis),
  [queues](https://github.com/go-hypercube/hypercube-queue-redis), and
  [rate limiting](https://github.com/go-hypercube/hypercube-ratelimiter-redis),
  or use [local](https://github.com/go-hypercube/hypercube-storage-local) and
  [S3-compatible](https://github.com/go-hypercube/hypercube-storage-s3) file storage.
  These are selected backends from the wider driver collection.
- **[CLI](https://github.com/go-hypercube/cli)** —
  Scaffold applications and generate handlers, migrations, seeders, jobs, and
  commands. Serve your application, run migrations and seeders, and manage
  workers, commands, and schedules from the terminal.

## Help shape Hypercube

Hypercube is in active development. APIs and project structure may change as
the framework evolves. The source and examples are a place to explore the
current design and see how the pieces fit together.

Bug reports, focused pull requests, and feedback on real application needs
are welcome. [Share feedback or report an issue](https://github.com/go-hypercube/go-hypercube/issues)
to help shape what comes next.
