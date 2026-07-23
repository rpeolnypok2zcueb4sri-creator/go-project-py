# go-project-py

A Go-based CLI that scaffolds structured service and module code for Go projects — inspired by the ergonomics of `nest-cli`.

Instead of hand-creating the same `model / repository / service` trio every time you add a domain entity, run one command and get a consistent folder layout with the boilerplate already wired up.

---

## Overview

Most Go backends settle on a layered structure: a model type, a repository that owns database access, and a service that composes repositories into business logic. Re-typing that structure for every entity is repetitive and drifts over time.

`go-project-cli` generates it for you. It ships two commands:

- **`service`** — creates a domain package containing a model, a GORM-backed repository, and a service layer for each entity you name.
- **`module`** — creates a package with an arbitrary set of correctly-packaged Go files, so you can name your own layers.

The tool is built on [Cobra](https://github.com/spf13/cobra), so it comes with generated help, subcommand routing, and standard CLI conventions out of the box.

---

## Features

- **Layered service scaffolding** — one command produces model, repository, and service files for any number of entities.
- **GORM-ready repositories** — generated repositories embed `*gorm.DB` and include a `NewXRepo(db)` constructor.
- **Wired service constructors** — generated services hold their repository and construct it through the repository's constructor.
- **Correct package headers** — every generated file is stamped with the right `package` clause, derived from the target folder name.
- **Flexible module generation** — name your own layers (`model`, `repo`, `handler`, `dto`, …) and get one file per layer.
- **Zero configuration** — no config files, no templates to maintain. Install and run.
- **Cobra-powered UX** — `go-project --help` and `go-project <cmd> --help` work as expected.

---

## Installation

Requires Go 1.18 or newer.

```bash
git clone https://github.com/shariarfaisal/go-project-cli.git
cd go-project-cli
go build
go install
```

`go install` places the `go-project` binary in your `$GOPATH/bin` (or `$GOBIN`). Make sure that directory is on your `PATH`:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
go-project --help
```

---

## Usage

Run the commands from the directory where you want the package generated — for example, your project's `internal/` or `pkg/` directory.

### Generate a service

```bash
go-project service <package-name> <entity> [<entity> ...]
```

```bash
go-project service catalog product category
```

### Generate a module

```bash
go-project module <package-name> <file-suffix> [<file-suffix> ...]
```

```bash
go-project module billing model repo handler
```

Each suffix becomes its own file inside the package, pre-stamped with the correct `package` clause and ready to fill in.

---

## Generated file layout

`go-project service catalog product category` produces:

```
catalog/
├── product.model.go        // package catalog — type product struct {}
├── product.repo.go         // package catalog — ProductRepo{ DB *gorm.DB } + NewProductRepo(db)
├── category.model.go
├── category.repo.go
└── service/
    ├── product.go          // package service — ProductService wired to catalog.NewProductRepo
    └── category.go
```

`go-project module billing model repo handler` produces:

```
billing/
├── billing.model.go        // package billing
├── billing.repo.go         // package billing
└── billing.handler.go      // package billing
```

A generated repository looks like this:

```go
package catalog

import "gorm.io/gorm"

type ProductRepo struct {
	DB *gorm.DB
}

func NewProductRepo(db *gorm.DB) *ProductRepo {
	return &ProductRepo{DB: db}
}
```

And the matching service:

```go
package service

type ProductService struct {
	product *catalog.ProductRepo
}

func NewProductService(db *gorm.DB) *ProductService {
	return &ProductService{
		product: catalog.NewProductRepo(db),
	}
}
```

Fill in the struct fields and methods — the plumbing is already there.

---

## Tech stack

| Concern | Choice |
| --- | --- |
| Language | Go 1.18 |
| CLI framework | [spf13/cobra](https://github.com/spf13/cobra) |
| Flag parsing | [spf13/pflag](https://github.com/spf13/pflag) |
| Target ORM (generated code) | [GORM](https://gorm.io) |
| Codegen approach | Standard library `os` + `fmt` file writing |

---

## Project structure

```
.
├── main.go            // entrypoint — delegates to cmd.Execute()
├── cmd/
│   ├── root.go        // Cobra root command ("go-project")
│   └── service.go     // `service` and `module` subcommands
├── go.mod
└── LICENSE
```

---

## License

See [LICENSE](LICENSE).
