# AGENTS.md: PelvicForce Android

Instrucciones para cualquier agente de IA (Claude Code, Codex, Gemini…) que trabaje en este repositorio.
`CLAUDE.md` solo contiene `@AGENTS.md`: **este fichero es la única fuente de verdad**.

## Qué es este proyecto
App **Android nativa** de entrenamiento del suelo pélvico (Kegel). Tiene programas de 12 semanas, modo libre y un timer guiado con feedback háptico y sonoro. Funciona 100 % offline y sin backend.
Es la reescritura nativa de una app anterior en Vue + Capacitor.

- **Especificación funcional:** `docs/PRD.md`. Los IDs de requisito (`SE-3`, `ML-2`…) se citan en commits, specs y tests.
- **Comportamiento vigente:** `openspec/specs/`. Si el PRD y una spec no coinciden, **manda la spec**.

## Contexto del desarrollador: modo aprendizaje
El dueño del repo **está aprendiendo desarrollo Android** con vibe coding. Por eso:
1. **Explica antes de escribir.** Para cada concepto Android nuevo (ViewModel, Flow, Room, Service…), da 2–4 frases sobre qué es y por qué se usa aquí antes de implementarlo.
2. **Cambios pequeños y verificables.** Una feature o pantalla por iteración. No generes 15 ficheros de golpe.
3. Al terminar una tarea, di **cómo probarla** (qué ejecutar, qué tocar en el emulador y qué debería verse).
4. Prefiere el código idiomático y estándar de Google (las guías oficiales de arquitectura) al código "ingenioso".
5. Si hay varias formas razonables de hacer algo, recomienda una y menciona la alternativa en una línea.

## Stack (fijo: no introducir alternativas sin aprobación)
| Área | Tecnología |
|---|---|
| Lenguaje | Kotlin (sin Java) |
| UI | Jetpack Compose + Material 3 (sin XML layouts ni Fragments) |
| Arquitectura | MVVM + UDF: `ViewModel` expone `StateFlow<UiState>` y recibe eventos |
| Navegación | Navigation Compose con rutas type-safe (`@Serializable`) |
| Persistencia | Room (historial de sesiones) y DataStore Preferences (perfil, ajustes, programa, modo libre) |
| DI | Hilt |
| Asincronía | Coroutines + Flow (sin RxJava ni LiveData) |
| Timer en segundo plano | Foreground Service (`foregroundServiceType="mediaPlayback"` o `specialUse`), con el tiempo medido con `SystemClock.elapsedRealtime()` |
| Tests | JUnit 5, Turbine, kotlinx-coroutines-test y Compose UI Test |
| Build | Gradle Kotlin DSL + version catalog (`gradle/libs.versions.toml`) |
| SDK | minSdk 26 · targetSdk/compileSdk: la última estable |

**Prohibido sin permiso explícito:** añadir dependencias fuera del catálogo, librerías de red, analítica o crash reporting, y el permiso `INTERNET`.

## Estructura de paquetes
Proyecto de **un solo módulo** `:app` (se modularizará solo si hace falta):
```
app/src/main/java/com/keguel/exercises/
├── MainActivity.kt
├── PelvicForceApp.kt           # @HiltAndroidApp
├── domain/                     # Kotlin puro: sin imports de android.*
│   ├── model/                  # Block, ExerciseType, Program, Phase, SessionRecord…
│   ├── program/                # Catálogo estático de programas
│   ├── timer/                  # Máquina de estados del timer (pura, testeable)
│   └── usecase/                # Progresión de semanas, estadísticas, modo libre…
├── data/
│   ├── db/                     # Room: entities, DAOs, Database
│   ├── prefs/                  # DataStore
│   ├── backup/                 # Export/import JSON (compatible con la app anterior)
│   └── repository/
├── service/                    # SessionService (foreground), alarmas, BootReceiver
├── feedback/                   # Haptics y Sound
└── ui/
    ├── theme/                  # Color.kt, Type.kt, Theme.kt
    ├── navigation/
    ├── components/             # Composables reutilizables
    └── <feature>/              # welcome, onboarding, home, programs, session, freemode, summary, profile
        ├── <Feature>Screen.kt
        ├── <Feature>ViewModel.kt
        └── <Feature>UiState.kt
```

## Reglas de arquitectura
- `domain/` **no depende** de Android ni de `data/`. Toda la lógica de negocio (timer, progresión, rachas, duraciones) vive ahí y se testea con JUnit puro.
- Los Composables de pantalla reciben `UiState` y lambdas. Solo el `*Route` o el `*Screen` raíz conoce el ViewModel.
- Los Composables son *stateless* siempre que se pueda. Cada uno tiene su `@Preview` en claro y oscuro.
- Nunca se bloquea el hilo principal. El I/O va en `Dispatchers.IO`, inyectado para poder testearlo.
- El timer **no** se implementa con `delay(1000)` acumulativo. Se calcula a partir del tiempo transcurrido real para que no haya deriva.
- Los textos visibles van en `strings.xml` (`values/` en español por defecto y `values-en/`). No se escriben strings literales en la UI.
- Los colores y tipografías salen de `MaterialTheme`. No se escriben hex literales en las pantallas.

## Comandos
```bash
./gradlew assembleDebug            # Compilar APK debug
./gradlew installDebug             # Instalar en el emulador o dispositivo conectado
./gradlew testDebugUnitTest        # Tests unitarios (domain, data, viewmodels)
./gradlew connectedDebugAndroidTest  # Tests instrumentados y de UI (requiere emulador)
./gradlew lint                     # Android Lint
./gradlew ktlintCheck              # Estilo (si se añade ktlint)
```
**Antes de dar una tarea por terminada:** `assembleDebug` y `testDebugUnitTest` tienen que pasar. Si no pasan, dilo con la salida del error y no afirmes que funciona.

## Testing
- **TDD en `domain/`:** primero el test (a partir de los escenarios de la spec), luego la implementación.
- Los escenarios `WHEN/THEN` de `openspec/specs/**` se convierten en tests con nombres descriptivos en backticks, por ejemplo:
  ``fun `al completar la quinta sesión avanza de semana`()``
- Los ViewModels se testean con fakes de los repositorios, sin mocks pesados.
- Al menos un test de UI por pantalla principal para el flujo feliz.

## Flujo de trabajo con OpenSpec (obligatorio)
Todo cambio de comportamiento pasa por OpenSpec. Los arreglos triviales (typos, estilo) no.
1. **Proponer:** `/opsx:propose <nombre-kebab>`. Genera `openspec/changes/<nombre>/` con `proposal.md`, `design.md`, `tasks.md` y las specs delta.
2. **Revisar:** el humano revisa y aprueba la propuesta antes de escribir código.
3. **Implementar:** `/opsx:apply`. Las tareas de `tasks.md` se completan en orden y se marcan `[x]` al terminar cada una.
4. **Archivar:** `/opsx:archive` cuando todo funciona y los tests pasan. Las specs delta se fusionan en `openspec/specs/`.

Para explorar o pensar antes de proponer, usa `/opsx:explore`.

**Reglas para los artefactos:**
- Cada propuesta cita los IDs del PRD que cubre.
- `tasks.md` va en tareas de, como mucho, 1–2 horas, y cada una termina en algo compilable.
- Las specs usan `MUST`/`MUST NOT` y escenarios `WHEN/THEN`.
- Un change = un hito o una feature coherente, nunca "toda la app".

## Git
- Commits pequeños y en inglés, en imperativo y en minúsculas, como en el repo original: `add timer state machine`.
- Se puede referenciar el change de OpenSpec o el ID del PRD en el cuerpo del commit.
- No hagas commit ni push sin que el humano lo pida.
- No subas nunca `local.properties`, keystores, `*.jks` ni `google-services.json`.

## Dominio: lo que no puedes olvidar
- Tipos de ejercicio: `SLOW` (largas), `FAST` (cortas) y `REVERSE` (empuje: contraer → relajar → empujar → relajar).
- El descanso de transición entre bloques dura **10 s**.
- Una sesión guiada entrena **todos los sets de la fase activa**.
- Se avanza de semana con **5 sesiones guiadas**. El tope es la semana 12. Las sesiones libres no cuentan.
- Las usuarias femeninas ven "Próximamente" en el contenido de ejercicio. Perfil e historial siguen accesibles para todos.
- Las fechas (racha, gráfico semanal) se calculan en la **zona horaria local**, con las semanas de lunes a domingo.
- Privacidad: hay modo discreto en la sesión, no hay red y no se recoge ningún dato.

## Diseño
- Tokens de color y tipografía (Manrope para titulares, Inter para el cuerpo): ver PRD §7. Están en `ui/theme/`.
- Colores de fase: contract = sky, rest = emerald, reverse = orange, transition = violet.
- No hay bottom navigation bar.
- Edge-to-edge activado. Hay que respetar las animaciones reducidas del sistema.
