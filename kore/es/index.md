Kore 0.3.0 · Kotlin y Compose Multiplatform

# Arquitectura MVI verificada al compilar, para desarrollar con agentes

KSP genera el despacho de intents, los registros de Koin, las implementaciones de RemoteDS y las colas durante el build, fuera del control de versiones. El plugin y el procesador validan capas, nombres y contratos al compilar. La CLI crea la estructura y `kore mcp` le permite al agente consultarla.

[Inicio rápido](https://docs.keltam.com/kore/es/quickstart/) · [Conectar el MCP](https://docs.keltam.com/kore/es/quickstart/#2-conecta-kore-mcp)

Validación

## Una regla escrita también tiene que pasar el build

En `AGENTS.md` puedes indicarle al agente cómo nombrar los casos de uso. Si pasa por alto esa
instrucción, Kore detecta el error al compilar. Toda clase con `@UseCase` debe terminar en `UC`.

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

Cambia el nombre de la clase a `ReadUC`. Consulta la [regla kore-d0166](https://docs.keltam.com/kore/es/reference/errors/#kore-d0166).

Pilares

## Qué hace Kore en el proyecto

Generación con KSP

Define el contrato y las acciones de la pantalla. KSP genera el código que despacha los intents y registra el ViewModel en Koin.

Reglas de compilación

El complemento de Gradle y KSP verifican los nombres, los contratos y las dependencias entre capas.

CLI y MCP

La CLI crea y registra los módulos. Con MCP, el agente consulta la especificación de Kore y el índice del proyecto.

Flujo

## Del pedido al build

1. **Persona**

   Pide agregar un perfil de usuario.
2. **Agente**

   Consulta el proyecto con MCP o usa la CLI directamente.
3. **CLI**

   `kore new feature perfil` crea los módulos y los registra.
4. **Compilador**

   Gradle y KSP comprueban la estructura y los contratos.

[Ejemplo mínimo de un ViewModel](https://docs.keltam.com/kore/es/sample/)

Empezar

## Crea un proyecto y compila tu primera feature

La guía de inicio rápido te muestra cómo configurar el acceso al repositorio privado, guardar tus credenciales y conectar al agente por MCP.

[Ir al inicio rápido](https://docs.keltam.com/kore/es/quickstart/)

```sh
go install github.com/keltam-labs/kore/cli/cmd/kore@v0.3.0
```
