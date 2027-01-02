# Compile-time rules

What the plugin and KSP require from your code.

Use `AGENTS.md` to guide the agent’s choice of project structure. For each project with a declared
or inferred layer, the Kore plugin makes `check` run `koreCheckModules` to validate dependencies
between recognized layers.

Set `moduleCheck` in `kore { ... }` to control how Gradle handles violations. The default,
`KoreModuleCheck.Strict`, fails the build. `KoreModuleCheck.Warn` reports warnings and
`KoreModuleCheck.Off` skips the check. See the [plugin reference](https://docs.keltam.com/kore/reference/plugin/#layers-and-module-checks).

- **Gradle** checks which layers each project can depend on. For example, a `domain` module cannot
  depend on `data` or `ui`, even within the same feature.
- With `kore { shared() }` on the target, `data` can depend on another `data` module and `ui` on
  another `ui` module in any feature. Restrictions on `domain`, `core` and `navigation` still apply.
  Shared modules follow the same rules when declaring their own dependencies.
- **KSP** requires each `@UseCase` class to end in `UC` and declare exactly one public `operator fun invoke`.
- **KSP** checks that exactly one compatible action handles each concrete intent. An action on a sealed
  parent can cover several variants.

See [Multimodule](https://docs.keltam.com/kore/guides/multimodule/) to configure module boundaries and
[Diagnostics](https://docs.keltam.com/kore/reference/errors/) to find the message and its fix.
