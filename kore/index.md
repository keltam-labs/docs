Kore 0.2.0 · Kotlin and Compose Multiplatform

# Compile-time MVI checks for development with agents

KSP generates intent dispatch, Koin registrations, RemoteDS implementations and queues at build time. The generated code stays out of version control. The plugin and processor check layers, names and contracts at compile time. The CLI creates the project structure. Agents use `kore mcp` to inspect it.

[Quickstart](https://docs.keltam.com/kore/quickstart/) · [Connect MCP](https://docs.keltam.com/kore/quickstart/#2-connect-kore-mcp)

Validation

## Enforce written rules in the build

An `AGENTS.md` file guides the agent, but its instructions can get lost across changes and sessions.
Kore checks the rule on every build. For example, a class with `@UseCase` must have the suffix `UC`.

```kotlin
package app.products

import com.keltam.kore.UseCase

@UseCase
class Read {
    operator fun invoke() {}
}
```

```text
[Kore] @UseCase app.products.Read must be named <Base>UC
```

Rename the class to `ReadUC`. See [rule kore-e7c78b507995](https://docs.keltam.com/kore/reference/errors/#kore-e7c78b507995).

Core features

## What Kore does in your project

Code generation with KSP

Declare intents, actions and contracts. The build generates the boilerplate and the IDE resolves it.

Compile-time rules

The plugin and KSP check names, layer boundaries and contracts before you run the app.

CLI and MCP

The CLI writes modules to their directories. The agent uses MCP to query the spec and project index.

Workflow

## From request to build

1. **User**

   Requests a profile feature.
2. **Agent**

   Queries the project with MCP or uses the CLI directly.
3. **CLI**

   `kore new feature profile` creates and registers the modules.
4. **Compiler**

   Gradle and KSP check the structure and contracts.

[What a minimal ViewModel looks like](https://docs.keltam.com/kore/sample/)

Get started

## Create a project and build your first feature

Set up private access first. The quickstart covers credentials and the MCP connection.

[Go to the quickstart](https://docs.keltam.com/kore/quickstart/)

```sh
go install github.com/keltam-labs/kore/cli/cmd/kore@v0.2.0
```
