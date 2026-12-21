Kore 0.2.0 · Kotlin and Compose Multiplatform

# Compile-time MVI checks for development with agents

KSP generates intent dispatch, Koin registrations, RemoteDS implementations and queues at build time. The generated code stays out of version control. The plugin and processor check layers, names and contracts at compile time. The CLI creates the project structure. Agents use `kore mcp` to inspect it.

[Quickstart](https://docs.keltam.com/kore/quickstart/) · [Connect MCP](https://docs.keltam.com/kore/quickstart/#2-connect-kore-mcp)

Validation

## Enforce written rules in the build

You can tell an agent how to name use cases in `AGENTS.md`. If the agent misses that instruction,
Kore catches the mistake at compile time. For example, every class annotated with `@UseCase` must end in `UC`.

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

Rename the class to `ReadUC`. See [rule kore-d0166](https://docs.keltam.com/kore/reference/errors/#kore-d0166).

Core features

## What Kore does in your project

Code generation with KSP

Define the screen contract and actions. KSP generates the code to dispatch intents and register the view model in Koin.

Compile-time rules

The Gradle plugin and KSP check names, contracts and dependencies between layers.

CLI and MCP

The CLI creates and registers modules. Agents can query the Kore spec and project index over MCP.

Workflow

## From request to build

1. **User**

   Requests a profile feature.
2. **Agent**

   Inspects the project over MCP or uses the CLI directly.
3. **CLI**

   `kore new feature profile` creates and registers the modules.
4. **Compiler**

   Gradle and KSP check the structure and contracts.

[What a minimal ViewModel looks like](https://docs.keltam.com/kore/sample/)

Get started

## Create a project and build your first feature

Follow the quickstart to set up private repository access, save your credentials and connect your agent over MCP.

[Go to the quickstart](https://docs.keltam.com/kore/quickstart/)

```sh
go install github.com/keltam-labs/kore/cli/cmd/kore@v0.2.0
```
