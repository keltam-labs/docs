# Multimódulo y plugin

Descubre cómo carga Kore los registros de Koin de las dependencias directas e indirectas.

En este ejemplo, `app` depende de `feature:notes` y `feature:about`. Las dos features declaran
`core:network` como dependencia con `implementation`. Ambas incluyen la misma instancia del
módulo de Koin que Kore genera para `core:network`.

1. Sigue la [guía de instalación](https://docs.keltam.com/kore/es/tutorial/01-installation/) para declarar en Gradle las
   versiones de los complementos de Kore y KSP. Aplica `com.keltam.kore` en cada módulo que aporte
   registros y activa las integraciones que necesite.
2. Configura el complemento en la app y agrega las dos features como dependencias.

   ```kotlin
   group = "com.ejemplo.app"
   
   kore {
       app()
       compose()
   }
   
   dependencies {
       implementation(project(":feature:notes"))
       implementation(project(":feature:about"))
   }
   ```
3. Agrega a `core:network` el motor de Ktor para tu plataforma. Este ejemplo para la JVM usa
   `io.ktor:ktor-client-cio` con la misma versión que las demás dependencias de Ktor. Registra
   el motor y el cliente con `@Single`. Koin inyecta el motor en `httpClient`.

   ```kotlin
   import com.keltam.kore.Single
   import io.ktor.client.HttpClient
   import io.ktor.client.engine.HttpClientEngine
   import io.ktor.client.engine.cio.CIO
   
   @Single
   internal fun engine(): HttpClientEngine = CIO.create {}
   
   @Single
   internal fun httpClient(engine: HttpClientEngine): HttpClient = HttpClient(engine = engine) { expectSuccess = true }
   ```
4. En la app, llama a `startKore()` para cargar los módulos generados.

   ```kotlin
   startKore()
   ```

El ejemplo usa un registro común de Koin. Si usas interfaces HTTP `@RemoteDS`, registra el cliente
con [`@HttpClientInstance`](https://docs.keltam.com/kore/es/guides/networking/) en lugar de `@Single` para que Kore
pueda validarlo al compilar.

En `startKore { … }` puedes configurar el registro de eventos, `allowOverride`, `androidContext`
y las propiedades de Koin. Kore carga primero los módulos que agregues en el bloque y luego
`koreModules`. Si ambos registran la misma clave, prevalece la definición de Kore por defecto.
Con `allowOverride(override = false)`, una clave duplicada impide que la app arranque.
Para reemplazar una definición de Kore, llama a `loadKoinModules(…)` después de `startKore()`
o inicia Koin con `startKoin` y carga el reemplazo al final.

## Cómo se propagan los módulos

El complemento identifica cada módulo por su ruta de Gradle. Kore reúne los registros de las
dependencias directas e indirectas. Así, las features pueden usar el cliente HTTP sin que `app`
tenga que declarar una dependencia directa de `core:network`.

Pasa los identificadores de módulo a `exclude(…)` para elegir qué módulos carga Kore y qué
clientes HTTP valida. Las dependencias de Gradle se mantienen intactas. La compilación falla
si Kore no encuentra un identificador o si otro módulo incluido aporta los registros que quieres
excluir. En ese caso, excluye también ese módulo o vuelve a compilarlo sin esos registros.

## Compartir una capa entre features

Para compartir la interfaz de perfil, marca el módulo que la ofrece.

```kotlin
kore { shared() }
```

```kotlin
dependencies {
    implementation(project(":features:profile:ui"))
}
```

Declara la dependencia en cada consumidor. La misma regla permite compartir `data` entre módulos
`data`. Un `ui` compartido sigue sin poder depender de `data` ni del `ui` privado de otra feature.
Los contratos de `domain` ya se pueden usar desde otras features y admiten también `shared()`.
