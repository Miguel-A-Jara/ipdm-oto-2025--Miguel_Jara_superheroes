# Superheroes 🦸 — Práctica: Compila apps de superhéroes (Jetpack Compose)

App Android de la práctica **Compila apps de superhéroes** del curso oficial
**Android Basics with Compose** (Unidad 3 · Ruta 3: *Compila apps fabulosas*).
Muestra una lista de superhéroes con su nombre, una descripción y su imagen,
aplicando un tema de Material 3 completo y animaciones de entrada.

Es un ejercicio de **práctica**: se construye desde cero (no hay codelab guiado paso
a paso), aplicando lo aprendido en los codelabs previos de la ruta (temas de Material
y animaciones).

---

## ¿Qué hace la app?

- Renderiza una `LazyColumn` con la lista de héroes definida en
  `model/HeroesDataSource.kt`.
- Cada héroe se muestra en un `Card` con su nombre (`displaySmall`), su descripción
  (`bodyLarge`) y su imagen recortada a la derecha.
- Una barra superior (`CenterAlignedTopAppBar`) muestra el nombre de la app.
- Al abrir la app, la lista aparece con una animación: aparición gradual (`fadeIn`)
  y entrada en cascada de cada tarjeta deslizándose desde abajo.
- Soporta tema claro y oscuro y dibuja de borde a borde (`enableEdgeToEdge`).

---

## Qué se implementó (por bloques)

La práctica se construyó de forma incremental, con un commit por bloque lógico:

- **Capa de datos** — `model/Hero.kt` (data class `Hero` con `nameRes`,
  `descriptionRes`, `imageRes`) y `model/HeroesDataSource.kt`
  (objeto `HeroesRepository` con la lista `heroes` de los 6 superhéroes).
- **Tarjeta de héroe** — composable `HeroListItem` en `HeroesScreen.kt`: un `Card`
  con una `Row` que pone a la izquierda el nombre y la descripción en una `Column`
  con `weight(1f)`, y a la derecha la imagen dentro de un `Box` de 72.dp recortado
  con `RoundedCornerShape(8.dp)`.
- **Lista y barra superior** — composable `HeroesList` (`LazyColumn`) y, en
  `MainActivity`, `SuperheroesApp` (`Scaffold`) con `TopAppBar`
  (`CenterAlignedTopAppBar`).
- **Tema de Material** — `ui/theme/Color.kt` (paleta Material 3), `Theme.kt`
  (`SuperheroesTheme`), `Type.kt` (fuente **Cabin** y escala tipográfica) y
  `Shape.kt` (formas redondeadas).
- **Animaciones de entrada** — `HeroesList` se envuelve en `AnimatedVisibility` con
  un `MutableTransitionState` que dispara la animación al entrar: `fadeIn` con
  `spring` para toda la lista y `animateEnterExit` con `slideInVertically` escalonado
  por índice para cada tarjeta.

Composables/clases clave: `HeroesList`, `HeroListItem`, `SuperheroesApp`,
`TopAppBar`, `Hero`, `HeroesRepository`, `SuperheroesTheme`.

---

## Requisitos

- **Android Studio** (versión reciente, p. ej. Ladybug o posterior).
- **JDK 17** o superior.
- **Android Gradle Plugin** 8.7.3 · **Kotlin** 2.1.0 · **Gradle** 8.11.1
  (vía wrapper, no hace falta instalarlo).
- **Jetpack Compose BOM** 2024.11.00.
- SDKs: `compileSdk = 35`, `targetSdk = 35`, `minSdk = 24`.

## Cómo correrlo

1. Cloná el repositorio.
2. Abrilo en Android Studio (`File > Open`) y dejá que sincronice Gradle.
3. Ejecutá en un emulador o dispositivo con Android 7.0 (API 24) o superior con el
   botón **Run ▶**.

Desde la línea de comandos (con el Android SDK configurado):

```bash
./gradlew installDebug    # instala en el dispositivo/emulador conectado
./gradlew assembleDebug   # genera el APK de debug
```

## Estructura del proyecto

```
app/src/main/
├── AndroidManifest.xml
├── java/com/example/superheroes/
│   ├── MainActivity.kt          # SuperheroesApp, TopAppBar, preview
│   ├── HeroesScreen.kt          # HeroesList, HeroListItem, previews
│   ├── model/
│   │   ├── Hero.kt              # data class Hero
│   │   └── HeroesDataSource.kt  # HeroesRepository (lista de héroes)
│   └── ui/theme/
│       ├── Color.kt             # paleta Material 3
│       ├── Theme.kt             # SuperheroesTheme
│       ├── Type.kt              # tipografía (Cabin)
│       └── Shape.kt             # formas
└── res/
    ├── drawable/                # android_superhero1..6, iconos
    ├── font/                    # cabin_regular, cabin_bold
    ├── mipmap-*/                # iconos de launcher
    └── values/                  # strings, themes
```

## Créditos y licencia

Basado en el material del curso oficial **Android Basics with Compose** de Google
(`google-developer-training/basic-android-kotlin-compose-training-superheroes`),
distribuido bajo la licencia **Apache 2.0**. Se conservan las cabeceras de licencia
en cada archivo y el archivo [`LICENSE`](LICENSE). Las imágenes y demás recursos se
rigen por [`ASSETS_LICENSE.txt`](ASSETS_LICENSE.txt).

Entrega académica para la cátedra (curso `ipdm-oto-2025`). Alumno: `__ALUMNO__`.
