Kore 0.1.0 · Kotlin y Compose Multiplatform

# Arquitectura MVI verificada al compilar, para desarrollar con agentes

KSP genera el despacho de intents, los registros de Koin, las implementaciones de RemoteDS y las colas durante el build, fuera del control de versiones. El plugin y el procesador validan capas, nombres y contratos al compilar. La CLI crea la estructura y `kore mcp` le permite al agente consultarla.

[Inicio rápido](https://gucodero.github.io/kore/inicio-rapido/) · [Conectar el MCP](https://gucodero.github.io/kore/inicio-rapido/#2-conecta-kore-mcp)

Validación

## Una regla escrita también tiene que pasar el build

Un `AGENTS.md` orienta al agente, pero su contenido puede perderse entre cambios y sesiones. Kore comprueba la regla
en cada compilación. Por ejemplo, una clase con `@UseCase` debe llevar el sufijo `UC`.

```kotlin
package app.products

import com.gucodero.kore.UseCase

@UseCase
class Read {
    operator fun invoke() {}
}
```

```text
[Kore] @UseCase app.products.Read debe llamarse <Base>UC
```

Renombra la clase a `ReadUC`. Consulta la [regla kore-e7c78b507995](https://gucodero.github.io/kore/referencia/errores/#kore-e7c78b507995).

Pilares

## Qué hace Kore en el proyecto

Generación con KSP

Declara intents, acciones y contratos. El código repetitivo se genera durante el build y el IDE lo resuelve.

Reglas de compilación

El plugin y KSP comprueban nombres, límites de capas y contratos antes de ejecutar la app.

CLI y MCP

La CLI escribe los módulos en sus carpetas. Con el MCP, el agente consulta el spec y el índice del proyecto.

Flujo

## Del pedido al build

1. **Persona**

   Pide una feature de perfil.
2. **Agente**

   Consulta el proyecto con el MCP o usa la CLI directamente.
3. **CLI**

   `kore new feature perfil` crea los módulos y los registra.
4. **Compilador**

   Gradle y KSP comprueban la estructura y los contratos.

[Cómo se ve un ViewModel mínimo](https://gucodero.github.io/kore/muestra/)

Empezar

## Crea un proyecto y compila tu primera feature

Configura primero el acceso privado. El inicio rápido incluye las credenciales y la conexión al MCP.

[Ir al inicio rápido](https://gucodero.github.io/kore/inicio-rapido/)

```sh
go install github.com/gucodero/kore/cli/cmd/kore@v0.1.0
```
