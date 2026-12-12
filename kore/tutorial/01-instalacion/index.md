# Instalación

El proyecto usa JDK 17, Compose Desktop, KSP y el wrapper de Gradle.

Para iniciar tu propia app con las capas y la navegación configuradas, usa
[`kore init`](https://gucodero.github.io/kore/referencia/cli/). La [instalación de la CLI](https://gucodero.github.io/kore/referencia/cli/#instalar)
cubre `GOPRIVATE`, la autenticación de Git y los binarios privados.

## Configura el proyecto

Aplica el plugin `com.gucodero.kore`. En el bloque `kore`, `app()` genera el punto de entrada
`startKore()` y `compose()` habilita la integración con Compose. Llama a `startKore()` al
inicio de `main` para cargar los módulos que descubre KSP.

```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.ksp)
    alias(libs.plugins.compose.multiplatform)
    alias(libs.plugins.compose.compiler)
    id("com.gucodero.kore")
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

El punto de control se ejecuta desde el checkout del repositorio privado incluido en la
suscripción. Su `settings.gradle.kts` usa `includeBuild` para compilar Kore desde ese checkout y
`testing()` habilita las pruebas del proyecto. Instala la plataforma de compilación de Android
indicada en la [referencia](https://gucodero.github.io/kore/referencia/versiones/#compatibilidad).

## Credenciales de GitHub Packages

La suscripción comercial incluye acceso de lectura al repositorio privado `gucodero/kore`.
Para descargar el plugin y los artefactos Maven en tu propio proyecto, usa un *personal access token (classic)* con
`read:packages`, emitido por un usuario con acceso de lectura al repositorio. GitHub Packages
para Maven requiere un token clásico y rechaza los tokens *fine-grained*.

En local, guarda `gucodero.gpr.user` y `gucodero.gpr.token` en `~/.gradle/gradle.properties`.
Cuando `GITHUB_ACTIONS` vale `true`, Gradle toma el par de `KORE_PACKAGES_USER` y
`KORE_PACKAGES_TOKEN`. Pásalos desde `vars.KORE_PACKAGES_USER` y `secrets.KORE_PACKAGES_TOKEN`
como indica la [configuración de CI](https://gucodero.github.io/kore/referencia/versiones/#configurar-ci).
Si configuras el proyecto a mano, sigue la
[configuración de Gradle](https://gucodero.github.io/kore/referencia/versiones/#resolver-desde-github-packages).

## Pruébalo

Al montarse la pantalla, `OnInit` envía `Init`. La acción cambia `ready` de `false` a `true`.
La próxima página agrega las tareas de ejemplo.

EventoInicializar la pantalla · init

Inicializar la pantalla · `init`

Inicialización · `TasksViewModel` · `OnInit`

`Init` → `initialize`

Estado nuevo

`ready`Modificado

```
true
```

`tasks`

```
[]
```

Estado anterior y diferencias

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

Cambios de substates

Ninguno.

## Archivos del proyecto

Archivos del proyecto`01-instalacion/`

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

La prueba comprueba el estado inicial y que el despacho cambia el indicador de inicio.

`./gradlew -p site/tutorial/01-instalacion -Pkore.ios=false :app:test`

Comprueba lo que aprendiste¿Qué carga el punto de entrada antes de abrir la ventana?
La lista de módulos generada por KSPLos resultados de JUnitEl catálogo de Gradle

Instalación

0 de 13 completados

[Paso 2ViewModel y accionesCarga tareas de ejemplo con el primer intent y su acción.](https://gucodero.github.io/kore/tutorial/02-viewmodel/)
