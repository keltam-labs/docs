# Reglas de compilación

Qué comprueban el complemento de Gradle y KSP al compilar tu proyecto.

Usa `AGENTS.md` para orientar al agente al elegir la estructura del proyecto. En cada proyecto con
una capa declarada o inferida, el complemento de Kore hace que `check` ejecute `koreCheckModules`
para validar las dependencias entre capas reconocidas.

Configura `moduleCheck` en `kore { ... }` para decidir cómo responde Gradle ante una infracción.
El valor predeterminado, `KoreModuleCheck.Strict`, detiene la compilación. `KoreModuleCheck.Warn`
emite avisos y `KoreModuleCheck.Off` omite la comprobación. Consulta la
[referencia del complemento](https://docs.keltam.com/kore/es/reference/plugin/#capas-y-comprobaci%C3%B3n-de-m%C3%B3dulos).

- **Gradle** comprueba de qué capas puede depender cada proyecto. Por ejemplo, un módulo `domain`
  no puede depender de `data` ni de `ui`, ni siquiera dentro de la misma feature.
- Con `kore { shared() }` en el destino, `data` puede depender de otro `data` y `ui` de otro `ui`
  de cualquier feature. La marca conserva las restricciones de `domain`, `core` y `navigation`.
  El módulo compartido sigue las mismas reglas al declarar sus dependencias.
- **KSP** exige que el nombre de cada clase con `@UseCase` termine en `UC` y que la clase declare
  un único `operator fun invoke` público.
- **KSP** comprueba que una sola acción compatible maneje cada intent concreto. Una acción que maneja
  un tipo sellado puede cubrir varias de sus variantes.

Consulta [Multimódulo](https://docs.keltam.com/kore/es/guides/multimodule/) para configurar los límites entre módulos y
[Diagnósticos](https://docs.keltam.com/kore/es/reference/errors/) para ubicar el mensaje y su corrección.
