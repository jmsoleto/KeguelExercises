# PRD: PelvicForce para Android nativo

> **Origen:** extraído del proyecto Vue 3 + Capacitor "Keguel Exercises" (v0.1.0) el 2026-11-28.
> **Objetivo del documento:** servir de especificación funcional para reconstruir la app desde cero como app **Android nativa** (Kotlin + Jetpack Compose), con paridad funcional respecto a la versión actual.
> **Fuente de verdad del comportamiento:** `src/stores/*.js`, `src/views/*.vue` y `openspec/specs/*` del proyecto original.

---

## 1. Visión del producto

**PelvicForce** es un entrenador personal de suelo pélvico (ejercicios de Kegel) que guía al usuario repetición a repetición, con un temporizador con feedback visual, háptico y sonoro. Ofrece programas de 12 semanas con progresión automática, un modo libre configurable y seguimiento del progreso (racha, consistencia y esfuerzo).

- **Todo es local:** no hay cuentas, backend ni red. Los datos viven en el dispositivo.
- **Privacidad ante todo:** es un tema íntimo. La app tiene un *modo discreto* durante la sesión y no envía datos a ningún sitio.
- **Idiomas:** español (por defecto) e inglés.

### 1.1 Público objetivo
- **Hombres** que quieren mejorar el control eyaculatorio, la función eréctil o la intensidad del orgasmo. El contenido actual está pensado solo para ellos.
- **Mujeres:** se pueden registrar, pero de momento ven un estado "Próximamente" en lugar del contenido de ejercicio.

### 1.2 Objetivos de la versión nativa
1. Paridad funcional completa con la versión Capacitor.
2. Un temporizador fiable con la pantalla apagada o la app en segundo plano. La versión web no lo garantiza: hoy usa `setInterval` dentro de un WebView.
3. Notificaciones, vibración y sonido nativos.
4. Una base limpia para aprender desarrollo Android moderno.

### 1.3 Fuera de alcance (v1)
- Programas para mujeres (se mantiene "Próximamente").
- Cuentas de usuario, sincronización en la nube o backend.
- iOS.
- Wear OS y widgets (posibles mejoras futuras, ver §10).

---

## 2. Stack técnico propuesto

| Área | Elección |
|---|---|
| Lenguaje | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Arquitectura | MVVM + UDF (ViewModel + `StateFlow`), capas `ui / domain / data` |
| Navegación | Navigation Compose (rutas type-safe) |
| Persistencia | **Room** para el historial de sesiones; **DataStore (Preferences)** para perfil, ajustes, programa activo y configuración del modo libre |
| Inyección de dependencias | Hilt (opcional al principio, recomendable después) |
| Timer | Coroutines + `Flow`, alojado en un **Foreground Service** durante la sesión |
| Notificaciones | `AlarmManager` (alarma exacta diaria) o WorkManager + `NotificationCompat` |
| Háptica | `Vibrator` / `VibratorManager` + `VibrationEffect` |
| Sonido | `SoundPool` con ficheros cortos, o tonos generados con `AudioTrack` |
| i18n | `strings.xml` (`values/` en español y `values-en/`), con plurales |
| Tests | JUnit5 + Turbine (flows) para la lógica de dominio; Compose UI tests |
| SDK | minSdk 26, target/compile la última versión estable |
| Application ID | `com.keguel.exercises` (el mismo que hoy, si se quiere sustituir la app instalada) |

---

## 3. Modelo de dominio

### 3.1 Tipos de ejercicio

| `type` | Nombre corto (libre) | Nombre largo (programa) | Ciclo de una repetición |
|---|---|---|---|
| `SLOW` | Largas | Contracciones lentas | contraer → relajar |
| `FAST` | Cortas | Explosivas (fast-twitch) | contraer → relajar |
| `REVERSE` | Empuje | Reverse Kegel | contraer → relajar → **empujar** → relajar |

### 3.2 Bloque (unidad que ejecuta el timer)
```kotlin
data class Block(
    val type: ExerciseType,
    val reps: Int,
    val contractSeconds: Int,
    val restSeconds: Int,
    val reverseSeconds: Int = 0,   // > 0 solo en REVERSE
)
```
- **Duración de una repetición:** `contract + rest + (si reverse > 0: reverse + rest)`.
- Una **sesión** es una lista ordenada de bloques.
- Entre bloques hay un **descanso de transición fijo de 10 s** (`TRANSITION_REST = 10`).
- **Duración total de la sesión:** `Σ(reps × duraciónRep) + (nBloques − 1) × 10`.
- **Duración estimada en minutos:** `max(1, ceil(total / 60))`.

### 3.3 Programa
```kotlin
data class Program(
    val id: String, val sex: Sex, val name: String, val tagline: String,
    val icon: String, val accentColor: Color, val description: String,
    val durationWeeks: Int = 12, val sessionsPerWeek: Int = 5, val benefit: String,
    val phases: List<Phase>,
)
data class Phase(val weeks: IntRange, val name: String, val description: String,
                 val tip: String, val sets: List<Block>)
```
Los programas son **contenido estático embebido** en la app (en una constante Kotlin o un JSON en `assets/`). El catálogo completo está en el **Anexo A**.

### 3.4 Sesión registrada (historial)
```kotlin
@Entity data class SessionRecord(
    @PrimaryKey val id: Long,      // timestamp ms
    val date: Instant,
    val routine: String,           // p.ej. "Control Total · Semana 3" o "Sesión libre"
    val type: String,              // "free" o el tipo del último bloque ejecutado
    val durationSeconds: Int,      // tiempo transcurrido real
    val reps: Int,                 // repeticiones completadas
    val totalReps: Int,            // repeticiones previstas
    val accuracy: Int,             // round(reps / totalReps × 100)
    val free: Boolean,
    val effort: Int?,              // 1..5 o null
)
```

### 3.5 Perfil y ajustes
| Clave | Tipo | Valor por defecto |
|---|---|---|
| `name` | String (1–30 caracteres, sin espacios al inicio ni al final) | "Usuario" |
| `sex` | `MALE` \| `FEMALE` \| null | null (identidad no creada) |
| `onboarded` | Boolean | false |
| `vibration` | Boolean | true |
| `sound` | Boolean | false |
| `darkMode` | `AUTO` \| `LIGHT` \| `DARK` | AUTO |
| `notifications` | Boolean | true (pero solo se programa si hay permiso) |
| `reminderTime` | hora:minuto | 09:00 |
| `locale` | `es` \| `en` | es |
| `selectedProgramId` | String? | null |
| `currentWeek` | Int 1..12 | 1 |
| `planWeekSessions` | Int | 0 |
| `freeModeItems` | lista de `{type, reps, duration}` | ver §5.6 |

---

## 4. Navegación y pantallas

```
Arranque
  ├─ ¿sin identidad? ─────────▶ Welcome (crear usuario)
  ├─ ¿sin onboarding? ────────▶ Onboarding (4 pasos)
  └─▶ Home (/training)
        ├─▶ Lista de programas ─▶ Detalle de programa
        ├─▶ Modo libre ─────────▶ (vuelve a Home y arranca la cuenta atrás)
        ├─▶ Sesión activa (timer, en la misma Home o en una pantalla propia)
        │       └─▶ Resumen de sesión ─▶ Home
        └─▶ Perfil y ajustes ───▶ Welcome (cambiar de usuario)
```
- **Sin barra de navegación inferior.** Todo se accede desde las tarjetas de la Home y desde el icono de perfil.
- **Gate de arranque:** sin identidad → Welcome. Con identidad pero sin onboarding → Onboarding. En otro caso → Home.

---

## 5. Requisitos funcionales

Cada requisito lleva un ID para poder trazarlo después en tareas y tests.

### 5.1 Identidad (Welcome)
- **ID-1.** En el primer arranque, si no hay sexo definido, se muestra Welcome y no se puede acceder a nada más.
- **ID-2.** Hay dos escenas ilustradas (Hombre / Mujer). Empiezan en **escala de grises**. Al pulsar una, se colorea, reproduce una animación de saludo y una animación ambiental. La otra vuelve a gris.
- **ID-3.** El campo de nombre tiene placeholder "¿Cómo quieres que te llamemos?". El botón "Empezar" está deshabilitado hasta que haya un nombre (tras quitar espacios) y un sexo seleccionado. El nombre admite como máximo 30 caracteres.
- **ID-4.** En arranques posteriores, Welcome no se vuelve a mostrar.
- **ID-5.** Desde Perfil → "Cambiar de usuario" se reutiliza Welcome con el nombre y el sexo actuales precargados.
- **ID-6.** Si el usuario cambia a **mujer** y tenía un programa activo, el programa se desactiva (`resetProgram`). El historial se conserva.
- **ID-7.** Si el sexo es mujer, Home, Programas y Modo libre muestran el estado **"Próximamente"** (título, texto y botón "Cambiar de usuario"). Perfil e historial siguen accesibles.

### 5.2 Onboarding
- **OB-1.** Carrusel de 4 pasos: bienvenida ("Bienvenido a PelvicForce"), ejercicios guiados, programas de 12 semanas y seguimiento de progreso.
- **OB-2.** Botones "Siguiente" y, en el último paso, "Comenzar". Hay un botón "Omitir" en cualquier paso.
- **OB-3.** Al terminar u omitir se guarda `onboarded = true` y se navega a Home (sin poder volver atrás al onboarding).

### 5.3 Home (único dashboard)
- **HO-1.** Saludo personalizado ("Hola, {nombre}") con el **nombre de la fase activa** como titular.
- **HO-2.** Tarjeta **"Hoy"** con plan activo:
  - Texto "Sem. {semana} · Día {planWeekSessions+1}/5".
  - Duración estimada en minutos (suma de todos los bloques de la fase más las transiciones).
  - Repeticiones e **intensidad visual de 1 a 3**, calculada sobre las reps del primer bloque: ≤8 → 1, ≤12 → 2, más → 3.
  - CTA primario "Comenzar sesión" y acceso secundario "Ver programa completo".
  - Un orbe de previsualización que "respira" en bucle.
- **HO-3.** Tarjeta "Hoy" **sin plan**: "Sin plan activo", el texto "Elige un programa de entrenamiento…" y el CTA "Elegir plan", que lleva a la lista de programas.
- **HO-4.** Franja **Modo libre** que lleva a la pantalla de modo libre.
- **HO-5.** Bloque de **Progreso**:
  - Estadísticas: total de sesiones, días con sesión esta semana y racha actual.
  - **Gráfico de consistencia semanal** (ver §5.8) que se puede navegar a semanas anteriores.
  - **Gráfico de tendencia de esfuerzo** (ver §5.9).
  - **Historial:** las 5 sesiones más recientes y un botón "Ver todo"/"Ver menos" que despliega el resto en la misma pantalla. Cada entrada muestra la fecha formateada (día de la semana abreviado, día, mes y hora), el nombre de la rutina, la duración y las reps. Sin sesiones se muestra un estado vacío ("Aún no hay sesiones registradas. ¡Completa tu primera sesión para verla aquí!").
- **HO-6.** Tarjeta de **consejo de recuperación** con texto fijo.
- **HO-7.** Entrada escalonada de las secciones y respiración del orbe, ambas **desactivadas si el sistema tiene las animaciones reducidas** (`Settings.Global.ANIMATOR_DURATION_SCALE == 0` o equivalente de accesibilidad).
- **HO-8.** Paridad completa entre tema claro y oscuro. Ninguna sección se invierte.

### 5.4 Programas
- **PR-1.** La lista muestra solo los programas del sexo del usuario. Cada tarjeta lleva icono, nombre, tagline, beneficio, duración ("12 semanas"), "5x semana" y una marca de "Programa activo" si corresponde.
- **PR-2.** Hay un botón de volver junto al título: vuelve atrás o, si no hay pila, a Home.
- **PR-3.** El **detalle** incluye la descripción, la **hoja de ruta** de fases (rango "Sem. X–Y", nombre, descripción y tip) con el estado de cada fase (*completada*, *activa* o *pendiente*), y los **bloques de la sesión** de la fase, cada uno con su icono por tipo, reps y segundos de contracción y relajación.
- **PR-4.** Las acciones del detalle dependen del estado:
  - Sin programa activo: "Comenzar con este plan" → `selectProgram(id)` y vuelta a Home.
  - Este es el programa activo: muestra "Semana X/12", "N semanas restantes" (o "¡Programa completado!"), "Sesiones esta semana: n/5", el botón **"Avanzar semana"** (manual, solo si semana < 12, con un toast de 3 s "Avanzaste a la semana N") y el botón "Abandonar plan" con un diálogo de confirmación: "Perderás tu progreso de la semana N. Tu historial se mantiene."
  - Hay otro programa activo: "Cambiar a este plan" con el diálogo "Dejarás "{A}" y comenzarás "{B}" desde la semana 1."
- **PR-5.** Reglas de progresión:
  - `selectProgram(id)`: semana = 1, sesiones de la semana = 0.
  - `resetProgram()`: programa = null, semana = 1, sesiones = 0.
  - Cada **sesión guiada completada** (no libre) suma 1 a `planWeekSessions`. Al llegar a **5** y con semana < 12, la semana avanza y el contador vuelve a 0.
  - En la semana 12 no se avanza más, pero las sesiones se siguen contando.
  - **Fase activa:** la fase cuyo rango de semanas contiene `currentWeek`. Si ninguna lo contiene, la última.
  - La cadencia es la misma en toda la interfaz: `sessionsPerWeek` (5) = sesiones necesarias para avanzar (5).

### 5.5 Sesión de entrenamiento (timer)
- **SE-1.** **Cuenta atrás de 5 s** a pantalla completa ("Prepárate") antes de empezar, con un tick sonoro y háptico en cada segundo.
- **SE-2.** Una **sesión guiada** entrena **todos los sets de la fase activa** como bloques encadenados. Si no hay fase, se usa un bloque por defecto: SLOW, 10 reps, 5 s/5 s. El nombre de la sesión es "{Programa} · Semana {N}".
- **SE-3.** **Máquina de estados** (avanza cada segundo):
  ```
  contract ──(t=0)──▶ rest
  rest     ──(t=0)──▶ si hay reverse y aún no se hizo el empuje: reverse
                       en otro caso: siguiente rep
  reverse  ──(t=0)──▶ rest (marcando que ya se hizo el empuje)
  siguiente rep: rep++ ; si rep == reps del bloque:
                       si quedan bloques → transition (10 s), y el índice de bloque ya avanza
                       si no → sesión completada
                 en otro caso → contract
  transition ──(t=0)──▶ contract del nuevo bloque
  ```
  `elapsedTime` sube 1 por segundo y `phaseTimeLeft` baja 1 por segundo. Cuando la sesión está en pausa, ninguno de los dos avanza.
- **SE-4.** **Visualización por fase.** Cada fase tiene un color de "aura": contract = azul cielo, rest = verde esmeralda, reverse = naranja, transition = violeta. Se muestran:
  - Una etiqueta grande (Contrae / Relaja / Empuja / Descanso) y un subtexto (Mantener / Respira / Empuja afuera / Cambio de ejercicio).
  - Los segundos restantes de la fase.
  - Una barra de progreso global (`elapsed / total`).
  - **Barras por repetición:** las reps ya hechas aparecen llenas. La rep actual se llena durante `contract` y se queda llena en `rest` y `reverse`. Las siguientes aparecen vacías.
  - En sesiones de varios bloques, una etiqueta "{Tipo} · Bloque i/n".
- **SE-5.** **Bloques FAST:** se cambia la visualización por un orbe que "late" en contract y rest, sin contador de segundos y con un **contador de repeticiones** en su lugar. Durante la transición no late.
- **SE-6.** **Feedback en cada cambio de fase**, si está activo en ajustes y la sesión no está en pausa:
  - Sonido: contract = tono ascendente (440→660 Hz, 0,3 s). Rest = tono descendente (523→330 Hz, 0,4 s). Reverse = doble beep (587 Hz, 2×80 ms). Final = arpegio C-E-G-C.
  - Vibración: contract = un impacto fuerte. Rest = dos impactos suaves (con 150 ms de separación). Reverse = tres impactos medios (100 ms entre ellos). Final = patrón de éxito.
  - **Tick** (sonido de 880 Hz de 50 ms y vibración ligera) en los **últimos 3 segundos** de cada fase.
- **SE-7.** **Controles:** "Pausar" / "Continuar" y "Abandonar". Abandonar detiene la sesión sin guardarla y vuelve al dashboard.
- **SE-8.** **Modo discreto (privacidad):** un botón con un icono de ojo cubre la pantalla con un overlay oscuro en el que solo se ve un **punto pulsante del color de la fase actual** y el texto apenas visible "Toca para volver". Tocar el overlay lo quita. Se desactiva solo al terminar la sesión.
- **SE-9.** **Al completar la sesión:**
  - Se guarda un `SessionRecord` (ver §3.4) al principio del historial.
  - Si es guiada, se llama a `incrementPlanSession()`.
  - Suena el final, vibra el patrón de éxito y se navega al **Resumen**.
- **SE-10 (nativo, nuevo).** La sesión debe seguir con precisión con **la pantalla apagada o la app en segundo plano**:
  - Foreground Service con una notificación persistente que muestre la fase, el tiempo restante y los botones pausar/continuar.
  - La pantalla se mantiene encendida mientras la sesión esté visible (`FLAG_KEEP_SCREEN_ON`).
  - Calcular el tiempo a partir de un reloj monotónico (`SystemClock.elapsedRealtime`), no sumando "ticks", para que no haya deriva.

### 5.6 Modo libre
- **ML-1.** El usuario construye una **secuencia ordenada de bloques**: puede añadir un bloque de cualquier tipo ("Añadir bloque" → Largas / Cortas / Empuje), eliminarlo y moverlo arriba o abajo.
- **ML-2.** Cada bloque tiene:
  - **Repeticiones** entre 1 y 99 (stepper).
  - **Duración**, a elegir entre niveles fijos según el tipo:
    | Tipo | Opciones (s) | Por defecto | Qué controla |
    |---|---|---|---|
    | Largas (slow) | 5, 8, 10 | 5 | contracción |
    | Cortas (fast) | 1, 2, 3, 4 | 2 | contracción |
    | Empuje (reverse) | 2, 5, 8 | 5 | empuje hacia afuera |
  - Reps por defecto al añadir un bloque: 15 en Cortas y 10 en el resto.
- **ML-3.** Conversión de un bloque libre en un bloque del timer:
  | Tipo | contract | rest | reverse |
  |---|---|---|---|
  | slow | **duración** | 5 | 0 |
  | fast | **duración** | 2 (**1** si la duración es 1) | 0 |
  | reverse | 3 | 3 | **duración** |
- **ML-4.** Secuencia inicial por defecto: Largas 10×5 s, Cortas 15×2 s y Empuje 8×5 s.
- **ML-5.** La configuración **se guarda automáticamente** con cada cambio y se restaura en la siguiente sesión. Al restaurar, si una duración guardada no es válida para su tipo, se sustituye por la de por defecto.
- **ML-6.** El resumen en vivo muestra el total de reps, el número de bloques y la duración estimada en minutos (con la fórmula de §3.2).
- **ML-7.** "Comenzar sesión" está deshabilitado si no hay bloques o si el total de reps es 0. Al pulsarlo se lanza la cuenta atrás y una sesión libre llamada "Sesión libre". Esa sesión **no cuenta** para el avance del plan.

### 5.7 Resumen de sesión
- **RS-1.** Muestra "¡Sesión Completada!", el subtítulo y tres métricas: **duración** (`ceil(seg/60)` min), **repeticiones** y **precisión** (%).
- **RS-2.** **Nivel de esfuerzo** a elegir entre 5 opciones, cada una con icono: 1 Fácil, 2 Leve, 3 Medio, 4 Duro y 5 Intenso.
- **RS-3.** **Progreso semanal:** el gráfico de consistencia y "{n}% Completado", calculado como `round(díasConSesiónEstaSemana / 7 × 100)`.
- **RS-4.** "Finalizar": si se ha elegido esfuerzo, se **actualiza el registro ya guardado** (sin duplicarlo) y se vuelve a Home. El botón de volver regresa a Home sin guardar el esfuerzo.

### 5.8 Gráfico de consistencia semanal
- **GC-1.** Siete barras, de lunes a domingo (L M X J V S D), con el número de sesiones de cada día. La altura de cada barra es 0 → 12 %, 1 → 60 %, 2 → 82 % y ≥3 → 100 %. El día de hoy va resaltado.
- **GC-2.** Se puede navegar a semanas anteriores o siguientes. La etiqueta muestra el rango, p. ej. "24 nov – 30 nov 2026".
- **GC-3.** Las fechas se comparan **en la zona horaria local**, nunca en UTC.

### 5.9 Gráfico de tendencia de esfuerzo
- **GE-1.** Muestra las **últimas 10 sesiones con esfuerzo registrado**, en orden cronológico, con la fecha "d/M" en cada una. La altura es `20 % + (esfuerzo − 1) × 20 %`.
- **GE-2.** Mensaje del *coach* según la media de las 3 últimas sesiones:
  - Sin datos → "Registra el esfuerzo de tus sesiones para recibir recomendaciones."
  - Media ≤ 2,5 → mensaje de esfuerzo bajo.
  - Media ≥ 4 → mensaje de gran intensidad.
  - En otro caso → mensaje de buen nivel.
- **GE-3.** Si no hay ningún punto, se muestra el estado vacío "Valora el esfuerzo al terminar tus sesiones…".

### 5.10 Estadísticas
- **ES-1.** **Total de sesiones:** número de registros del historial.
- **ES-2.** **Esta semana:** número de días distintos con al menos una sesión, entre el lunes y el domingo de la semana actual.
- **ES-3.** **Racha:** días consecutivos con sesión contando hacia atrás desde hoy. Si hoy todavía no hay sesión, se cuenta desde ayer, así que la racha no se rompe hasta que termina el día. El máximo es 365.
- **ES-4.** **Nivel de usuario** (se muestra en Perfil) según el total de sesiones: <10 Principiante, <30 Regular, <75 Consistente, <150 Avanzado y a partir de ahí Experto.

### 5.11 Perfil y ajustes
- **PA-1.** Cabecera con el nombre (que se **puede editar en la misma pantalla**, de 1 a 30 caracteres), el nivel de usuario y el número de sesiones.
- **PA-2.** **Cuenta:** perfil personal y "Cambiar de usuario" (ver ID-5).
- **PA-3.** **Entrenamiento:**
  - Recordatorios diarios (interruptor y selector de hora).
  - Vibración en los ejercicios (interruptor).
  - Feedback sonoro (interruptor; al activarlo suena una muestra del tono de contracción).
- **PA-4.** **Aplicación:**
  - Modo oscuro, que alterna en ciclo Automático → Claro → Oscuro.
  - Idioma, que alterna entre Español e English. Se recomienda usar los *per-app language preferences* de Android 13+ (`AppCompatDelegate.setApplicationLocales`).
- **PA-5.** **Respaldo de datos:**
  - **Exportar:** genera un JSON (`pelvicforce-backup-YYYY-MM-DD.json`) con `{version: 1, exportDate, history, profile: {name}, settings, program: {id, week}}`. Se guarda con el Storage Access Framework (`ACTION_CREATE_DOCUMENT`) y muestra el toast "Datos exportados correctamente".
  - **Importar:** se elige el fichero con `ACTION_OPEN_DOCUMENT` y se valida que `history` sea un array. Antes de aplicar nada se pide confirmación ("Esto reemplazará tu historial actual. ¿Continuar?"). Después se reemplaza el historial, se restaura el nombre y se restauran el programa y la semana. Al terminar se muestra "Datos importados correctamente ({n} sesiones)", o "Error al importar. Verifica el archivo." si algo falla.
  - El formato debe ser **compatible con los backups de la versión actual**, para poder migrar los datos.
- **PA-6.** La versión de la app se muestra al pie.

### 5.12 Recordatorios
- **NO-1.** Al activar los recordatorios se pide el permiso `POST_NOTIFICATIONS` (Android 13+). Si se deniega, el interruptor vuelve a apagado y se muestra "Permiso denegado. Actívalo en Ajustes del sistema."
- **NO-2.** Notificación diaria y repetitiva a la hora elegida (09:00 por defecto). Título "💪 Es hora de tu sesión de Kegel"; cuerpo "5 minutos al día marcan la diferencia. ¡Vamos!". Al tocarla se abre la app en Home.
- **NO-3.** Al cambiar la hora se reprograma. Al desactivarlos se cancelan todos los recordatorios pendientes.
- **NO-4 (nativo).** Reprogramar los recordatorios tras reiniciar el dispositivo (`BOOT_COMPLETED`) y al arrancar la app si estaban activos.
- **NO-5 (nativo).** Usar un canal de notificación propio para los recordatorios y otro distinto para la sesión en curso.

---

## 6. Requisitos no funcionales

| ID | Requisito |
|---|---|
| NF-1 | **Offline al 100 %.** No se declara el permiso `INTERNET`. |
| NF-2 | **Privacidad:** sin analítica ni SDKs de terceros que recojan datos. Activar `android:allowBackup` solo si se excluye o cifra el historial (por decidir). |
| NF-3 | **Precisión del timer:** desviación menor de 100 ms por fase y cero deriva acumulada en una sesión de 15 minutos, también con la pantalla apagada. |
| NF-4 | **Accesibilidad:** contraste AA, `contentDescription` en todos los iconos, áreas táctiles de al menos 48 dp, soporte de tamaño de fuente del sistema y respeto a las animaciones reducidas. |
| NF-5 | **Temas:** claro y oscuro con Material 3. Color dinámico desactivado para conservar la marca. |
| NF-6 | **Rendimiento:** arranque en frío por debajo de 1 s en un dispositivo de gama media y la UI del timer sin *jank* (60 fps). |
| NF-7 | **Calidad:** la lógica de dominio (máquina de estados, progresión, estadísticas y modo libre) cubierta por tests unitarios. Hay que portar los casos de `src/stores/__tests__/*`. |
| NF-8 | **Edge-to-edge** e insets correctos, con soporte para la navegación por gestos. |

---

## 7. Diseño y design system

- **Origen:** las pantallas de Stitch ("Sesión de Hoy", proyecto `554004271063914945`) y el design system "Aeon Health".
- **Tipografía:** **Manrope** para los titulares e **Inter** para el cuerpo y las etiquetas (Google Fonts descargables o incluidas como recurso).
- **Iconos:** Material Symbols (Rounded/Outlined), por ejemplo `tune`, `favorite`, `bolt`, `self_improvement`, `undo`, `timelapse` y `open_in_full`.
- **Radios:** muy contenidos (2 dp / 4 dp / 8 dp / completo).
- **Paleta clara para Material 3** (con estos tokens se construye `lightColorScheme`):

| Token | Hex | Token | Hex |
|---|---|---|---|
| primary | `#114349` | onPrimary | `#FFFFFF` |
| primaryContainer | `#2D5A61` | onPrimaryContainer | `#A2D0D8` |
| secondary | `#48626E` | onSecondary | `#FFFFFF` |
| secondaryContainer | `#CBE7F5` | onSecondaryContainer | `#4E6874` |
| tertiary | `#214337` | onTertiary | `#FFFFFF` |
| tertiaryContainer | `#395A4E` | onTertiaryContainer | `#ABD0C0` |
| error | `#BA1A1A` | errorContainer | `#FFDAD6` |
| background / surface | `#F4FAFF` | onBackground / onSurface | `#111D23` |
| surfaceVariant | `#D7E4EC` | onSurfaceVariant | `#404849` |
| surfaceContainerLowest | `#FFFFFF` | surfaceContainerLow | `#E9F6FD` |
| surfaceContainer | `#E3F0F8` | surfaceContainerHigh | `#DDEAF2` |
| surfaceContainerHighest | `#D7E4EC` | surfaceDim | `#CFDCE4` |
| outline | `#71787A` | outlineVariant | `#C0C8C9` |
| inverseSurface | `#263238` | inversePrimary | `#A1CED6` |

  Colores *fixed* adicionales: primaryFixed `#BCEBF3`, secondaryFixed `#CBE7F5`, tertiaryFixed `#C6EBDB`.
  **Paleta oscura:** hay que derivarla con Material Theme Builder a partir de `#114349` y revisarla frente a los overrides oscuros de `src/assets/main.css`.
- **Colores de fase del timer:** contract = sky (`#38BDF8`/`#0284C7`), rest = emerald (`#34D399`/`#059669`), reverse = orange (`#FB923C`/`#F97316`), transition = violet (`#A78BFA`/`#7C3AED`).
- **Acentos de programa:** Control Total `#214337`, Erección Plena `#114349`, Máxima Intensidad `#48626E`.

---

## 8. Plan de entregas sugerido (orientado al aprendizaje)

Cada hito se puede ejecutar y probar en un dispositivo. Conviene hacer un commit por hito.

| Hito | Contenido | Qué se aprende |
|---|---|---|
| **M0** | Proyecto "Empty Activity (Compose)", tema Material 3 con la paleta, fuentes y `CLAUDE.md` | Estructura de un proyecto Android, Gradle y Compose básico |
| **M1** | Dominio puro en Kotlin: `Block`, `Program` (catálogo), máquina de estados del timer y cálculos de duración. **Solo tests, sin UI.** | Kotlin, tests unitarios y TDD |
| **M2** | Pantalla de timer con datos fijos: fases, colores, barras de reps, pausa y abandono | Estado en Compose, recomposición y animaciones |
| **M3** | Persistencia: DataStore (ajustes y programa) y Room (historial) | Coroutines, Flow y Room |
| **M4** | Home + lista y detalle de programas + progresión de semanas | Navigation Compose, ViewModel y UDF |
| **M5** | Resumen, esfuerzo, gráficos de consistencia y esfuerzo, y estadísticas | `Canvas` en Compose y lógica de fechas |
| **M6** | Modo libre (construir, reordenar y persistir la secuencia) | Listas, estado editable y validaciones |
| **M7** | Welcome con escenas animadas, onboarding y gate de arranque | Animaciones avanzadas y flujo de arranque |
| **M8** | Háptica, sonido y Foreground Service para el timer en segundo plano | Servicios, permisos y APIs del sistema |
| **M9** | Recordatorios, perfil y ajustes, idioma, exportación e importación | Notificaciones, alarmas y Storage Access Framework |
| **M10** | Accesibilidad, modo discreto, pulido y build *release* firmada | Publicación y firma |

---

## 9. Criterios de aceptación globales
1. Todos los requisitos de §5 se cumplen en un dispositivo físico con Android 13 o superior.
2. Los tests portados de `routines.test.js`, `session.test.js` y `profile.test.js` pasan en JUnit.
3. Un backup exportado desde la versión Capacitor se importa sin errores y muestra el mismo historial.
4. Una sesión de unos 15 minutos con la pantalla apagada termina en el segundo previsto y queda registrada correctamente.
5. No hay ninguna pantalla con barra de navegación inferior.

---

## 10. Ideas futuras (no v1)
- Programas femeninos (sustituir "Próximamente").
- Widget de Home con la racha y un botón "Empezar sesión".
- Tile de Ajustes rápidos para empezar una sesión.
- Wear OS: vibración de fases en la muñeca, que encaja muy bien con el modo discreto.
- Health Connect (registrar las sesiones como actividad).

## 11. Preguntas abiertas
1. ¿Se mantiene el nombre de marca **PelvicForce** o se renombra? (El repo se llama "Keguel Exercises".)
2. ¿Se reutiliza el `applicationId` `com.keguel.exercises`, para sustituir la app Capacitor en los dispositivos, o se usa uno nuevo?
3. ¿Se activa el backup automático de Android, sabiendo que es un dato íntimo?
4. Sonidos: ¿tonos sintetizados como hoy o ficheros de audio diseñados?
5. ¿La sesión activa debe ser una pantalla propia, en vez de un estado de la Home como hoy? (Se recomienda que sí en la versión nativa.)

---

## Anexo A: Catálogo de programas (todos `sex = MALE`, 12 semanas, 5 sesiones por semana)

Notación de cada set: `TIPO reps × contract s / rest s (+ reverse s)`.

### A.1 Control Total (`control`): "Domina el momento" · icono `tune` · beneficio: Control eyaculatorio
> Desarrolla el control bidireccional del músculo BC para retrasar la eyaculación y ganar presencia en el momento.

| Semanas | Fase | Sets | Tip |
|---|---|---|---|
| 1–2 | Activación | SLOW 8×3/6 | Si notas que aprietas el culo o aguantas la respiración, lo estás haciendo mal. Respira normal durante todo el ejercicio. |
| 3–4 | Conciencia | SLOW 10×5/5 · FAST 10×1/2 | La relajación es tan importante como la contracción. Asegúrate de soltar completamente entre reps. |
| 5–8 | Control bidireccional | SLOW 10×5/4 · REVERSE 8×3/3 (+5) | El reverse Kegel es el antídoto. Cuando sientas que te acercas al punto de no retorno, empuja hacia afuera en lugar de apretar. |
| 9–12 | Maestría | SLOW 12×6/4 · FAST 15×1/1 · REVERSE 10×3/3 (+6) | En esta fase puedes empezar a practicar el control en situaciones reales. El músculo ya responde con automatismo. |

Descripciones de las fases: *Activación:* "Encuentra el músculo correcto sin compensar con glúteos ni abdomen. Paciencia — esta fase es la más importante." · *Conciencia:* "Aumenta la duración de la contracción y empieza a notar la diferencia entre tensión y relajación completa." · *Control bidireccional:* "Introduces el Reverse Kegel — empujar hacia afuera activamente. Es la clave del control eyaculatorio real." · *Maestría:* "Combinas fuerza, velocidad y relajación activa en una sola sesión. El músculo ya tiene memoria."

### A.2 Erección Plena (`erection`): "Flujo y firmeza" · icono `favorite` · beneficio: Función eréctil
> Contracciones sostenidas para mejorar el flujo sanguíneo y el bloqueo venoso. Efecto visible en 6-8 semanas.

| Semanas | Fase | Sets | Tip |
|---|---|---|---|
| 1–2 | Base vascular | SLOW 10×5/5 | Imagina que intentas cortar el flujo de orina a la mitad. Eso es exactamente el músculo que necesitas. |
| 3–4 | Resistencia | SLOW 12×8/4 | Mantén el nivel máximo de contracción durante todo el hold. Es fácil bajar la intensidad a mitad sin darte cuenta. |
| 5–8 | Volumen | SLOW 15×10/5 · FAST 10×1/2 | Combina esta rutina con 10 minutos de caminata diaria. El ejercicio aeróbico potencia los beneficios vasculares. |
| 9–12 | Consolidación | SLOW 20×10/5 · FAST 15×1/1 | En esta fase los resultados suelen ser más notorios. Mantén la consistencia aunque ya notes mejora. |

Descripciones de las fases: *Base vascular:* "Contracciones moderadas para comenzar a activar la circulación pélvica sin sobrecargar." · *Resistencia:* "Aumentamos la duración de las contracciones. El músculo aprende a mantener presión sostenida." · *Volumen:* "Más repeticiones y mayor duración. El tejido eréctil empieza a responder con mayor consistencia." · *Consolidación:* "Sesiones de alto volumen que consolidan la mejora vascular y muscular conseguida."

### A.3 Máxima Intensidad (`intensity`): "Potencia explosiva" · icono `bolt` · beneficio: Intensidad del orgasmo
> Trabajo de fibras rápidas (fast-twitch) para aumentar la intensidad y duración del orgasmo. El más exigente.

| Semanas | Fase | Sets | Tip |
|---|---|---|---|
| 1–2 | Explosividad base | SLOW 8×5/5 · FAST 10×1/2 | Cada contracción tiene que ser al 100% de intensidad. Diez reps de calidad valen más que veinte a medias. |
| 3–4 | Potencia | SLOW 10×5/4 · FAST 20×1/1 | Descansa 60 segundos entre bloques. Este plan es el más intenso — respeta bien los descansos entre sesiones para que el músculo se recupere. |
| 5–8 | Pliométrico | SLOW 12×8/4 · FAST 25×1/1 | La secuencia slow → fast en la misma sesión es el secreto. El hold previo pre-fatiga el músculo y amplifica el estímulo de las rápidas. |
| 9–12 | Pico | SLOW 15×10/4 · FAST 30×1/1 | En esta fase puedes añadir una tercera sesión semanal opcional si el músculo ya no está cargado al día siguiente. |

Descripciones de las fases: *Explosividad base:* "Contracciones rápidas máximas. El objetivo es velocidad y potencia, no duración." · *Potencia:* "Aumentamos el volumen de contracciones rápidas. El músculo BC empieza a desarrollar potencia real." · *Pliométrico:* "Combinación de holds largos seguidos de explosiones rápidas. Trabaja ambos tipos de fibra musculares." · *Pico:* "Volumen máximo. El músculo está completamente desarrollado y entrenado para responder con máxima potencia."

> ⚠️ **Incoherencias de contenido que conviene revisar al portar:**
> - El tip de *Potencia* dice "Descansa 60 segundos entre bloques", pero la transición real es de 10 s.
> - El tip de *Pico* habla de "una tercera sesión semanal opcional" cuando la cadencia es de 5 por semana. Esto contradice la spec "Los tips no contradicen la cadencia".

---

## Anexo B: Textos (i18n)
Las cadenas completas en español e inglés están en `src/i18n/es.json` y `src/i18n/en.json` del proyecto original (218 líneas cada una, con las mismas claves). Hay que convertirlas a `res/values/strings.xml` y `res/values-en/strings.xml`:
- Las claves anidadas se aplanan con guion bajo (`training.startSession` → `training_start_session`).
- Los plurales con `|` (`daysThisWeek`) pasan a `<plurals>`.
- Las interpolaciones `{n}` pasan a `%1$d` y `{name}` a `%1$s`.

## Anexo C: Claves de almacenamiento heredadas (para la importación)
`keguel_history`, `keguel_profile`, `keguel_settings`, `keguel_notif`, `keguel_program`, `keguel_week`, `keguel_plan_week_sessions`, `keguel_free_config`, `keguel_onboarded`. Solo importan para entender el JSON de backup. En la versión nativa no hay `localStorage`.
