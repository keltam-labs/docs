# Instalación

Usa JDK 17 y el wrapper de Gradle del repositorio para ejecutar este proyecto de Compose Desktop.
Kore usa KSP para generar el código que conecta cada intent con su acción.

Si quieres crear tu propia app con las capas y la navegación configuradas, usa [`kore init`](https://docs.keltam.com/kore/es/reference/cli/). La [guía de instalación de la
CLI](https://docs.keltam.com/kore/es/reference/cli/#instalar) explica cómo configurar `GOPRIVATE`, autenticar Git con
GitHub y descargar los binarios privados.

## Configura el proyecto

Aplica el complemento `com.keltam.kore`. En el bloque `kore`, indica con `app()` que este es el
módulo de la aplicación. Con `packageName.set("tutorial")`, el complemento genera `startKore()` en
el paquete `tutorial`. Usa `compose()` para agregar `kore-compose` y `testing()` para incluir
`kore-test` en las dependencias de prueba.

Al inicio de `main`, llama a `startKore()` para iniciar Koin y cargar `koreModules`, la lista de
módulos que genera el procesador de KSP de Kore.

```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.ksp)
    alias(libs.plugins.compose.multiplatform)
    alias(libs.plugins.compose.compiler)
    id("com.keltam.kore")
}
```

```kotlin
kore {
    app()
    packageName.set("tutorial")
    compose()
    testing()
}
```

```kotlin
startKore()
```

## Ejecuta el proyecto

Instala la plataforma del SDK de Android que indica la [tabla de
compatibilidad](https://docs.keltam.com/kore/es/reference/versions/#compatibilidad). Cada paso usa `includeBuild` en
`settings.gradle.kts` para compilar Kore desde el código fuente. Por eso puedes seguir el tutorial
sin configurar las credenciales de GitHub Packages.

Para abrir la ventana, ejecuta este comando desde la raíz de tu copia local del repositorio privado
de Kore. Cuando termines, cierra la ventana y ejecuta la prueba del punto de control desde el mismo
directorio.

```sh
./gradlew -p site/tutorial/01-installation -Pkore.ios=false :app:run
```

## Credenciales de GitHub Packages

Tu suscripción comercial incluye acceso de lectura al repositorio privado `keltam-labs/kore`. Para
descargar el complemento y los artefactos de Maven en tu propio proyecto, crea un *personal access token
(classic)* con el permiso `read:packages`. Usa una cuenta de GitHub con acceso de lectura al
repositorio. El registro de Maven de GitHub Packages exige un token clásico y rechaza los tokens
*fine-grained*.

En tu equipo, guarda `keltam.gpr.user` y `keltam.gpr.token` en `~/.gradle/gradle.properties`. Cuando
`GITHUB_ACTIONS` vale `true`, el proyecto que genera `kore init` lee las variables de entorno
`KORE_PACKAGES_USER` y `KORE_PACKAGES_TOKEN`. Asígnales los valores de `vars.KORE_PACKAGES_USER` y
`secrets.KORE_PACKAGES_TOKEN` como indica la [guía de CI](https://docs.keltam.com/kore/es/reference/versions/#configurar-ci).
Si configuras el proyecto a mano, sigue las
[instrucciones para Gradle](https://docs.keltam.com/kore/es/reference/versions/#resolver-desde-github-packages).

## Pruébalo

Cuando la pantalla entra en la composición por primera vez, `OnInit` despacha `Init`. La acción cambia
`ready` de `false` a `true`. La lista queda vacía. En el paso 2 agregarás las tareas de ejemplo.

EventoInicializa la pantalla · init

Inicializa la pantalla · `init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `initialize`

Nuevo estado

`ready`Modificado

```
true
```

`tasks`

```
[]
```

Estado anterior y cambios

```
{
  "ready": false,
  "tasks": []
}
```

- Modificado · `ready`

  ```
  false → true
  ```

Efectos en orden

Ninguno.

Cambios de subestado

Ninguno.

## Archivos del proyecto

Archivos del proyecto`01-installation/`

- app/

  - src/

    - main/

      - kotlin/

        - Main.ktnuevo
        - TasksViewModel.ktnuevo
    - test/

      - kotlin/

        - TasksTest.ktnuevo
  - build.gradle.ktsnuevo
- gradle.propertiesnuevo
- README.mdnuevo
- settings.gradle.ktsnuevo

Primer paso: todo es nuevo.

## Punto de control

Punto de control

La prueba verifica que `ready` pasa de `false` a `true` al despachar `Init` y que la lista sigue
vacía.

`./gradlew -p site/tutorial/01-installation -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué carga el punto de entrada antes de abrir la ventana?
La lista de módulos generada por KSPLos resultados de JUnitEl catálogo de Gradle

Instalación

0 de 13 completados

[Paso 2ViewModel y accionesCarga tareas de ejemplo con el primer intent y su acción.](https://docs.keltam.com/kore/es/tutorial/02-viewmodel/)
