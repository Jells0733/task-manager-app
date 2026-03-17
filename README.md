# Gestor de Tareas Personales

Proyecto académico Android (UNAD) – Java, 8 Activities, 3 Intents, SQLite.

---

## 1. Nombre del proyecto

**Gestor de Tareas Personales** (nombre en carpeta: `GestorTareasPersonales`).

---

## 2. Estructura de carpetas

```
app-android/
├── app/
│   ├── src/main/
│   │   ├── java/com/unad/gestortareas/
│   │   │   ├── SplashActivity.java
│   │   │   ├── MainActivity.java
│   │   │   ├── CrearTareaActivity.java
│   │   │   ├── ListaTareasActivity.java
│   │   │   ├── DetalleTareaActivity.java
│   │   │   ├── EditarTareaActivity.java
│   │   │   ├── EstadisticasActivity.java
│   │   │   ├── ConfiguracionActivity.java
│   │   │   └── DatabaseHelper.java
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   ├── activity_splash.xml
│   │   │   │   ├── activity_main.xml
│   │   │   │   ├── activity_crear_tarea.xml
│   │   │   │   ├── activity_lista_tareas.xml
│   │   │   │   ├── activity_detalle_tarea.xml
│   │   │   │   ├── activity_editar_tarea.xml
│   │   │   │   ├── activity_estadisticas.xml
│   │   │   │   └── activity_configuracion.xml
│   │   │   ├── values/
│   │   │   │   ├── strings.xml
│   │   │   │   ├── colors.xml
│   │   │   │   ├── themes.xml
│   │   │   │   └── arrays.xml
│   │   │   └── drawable/
│   │   │       ├── ic_launcher.xml
│   │   │       └── ic_launcher_background.xml
│   │   └── AndroidManifest.xml
│   ├── build.gradle
│   └── proguard-rules.pro
├── build.gradle
├── settings.gradle
├── gradle.properties
└── README.md
```

---

## 3. Cómo ejecutar el proyecto

1. Abrir **Android Studio**.
2. **File → Open** y seleccionar la carpeta `app-android` (donde está `settings.gradle`).
3. Esperar a que Gradle sincronice (y descargue dependencias si es la primera vez).
4. Conectar un dispositivo o iniciar un emulador.
5. Pulsar **Run** (▶) o **Shift+F10**.

Si Android Studio pide crear o actualizar el **Gradle Wrapper**, aceptar para que el proyecto compile correctamente.

---

## 4. Cómo sustentar que cumple los requisitos

### 8 Activities

Todas están declaradas en `AndroidManifest.xml` y tienen su clase en `com.unad.gestortareas`:

| # | Activity              | Pantalla / Uso                    |
|---|------------------------|------------------------------------|
| 1 | SplashActivity         | Bienvenida, botón Ingresar         |
| 2 | MainActivity           | Menú principal                     |
| 3 | CrearTareaActivity     | Formulario nueva tarea             |
| 4 | ListaTareasActivity    | Listado con Ver, Editar, Compartir |
| 5 | DetalleTareaActivity   | Detalle de una tarea               |
| 6 | EditarTareaActivity    | Formulario edición                 |
| 7 | EstadisticasActivity   | Resumen (pendientes/completadas/total) |
| 8 | ConfiguracionActivity  | Opciones y botones de intents     |

### 3 Intents

1. **Intent.ACTION_SEND** (compartir texto)  
   - En **ListaTareasActivity**, método `compartirTarea()`.  
   - Botones **Compartir** en cada tarea abren el selector para compartir (WhatsApp, correo, etc.).

2. **Intent.ACTION_VIEW** (abrir enlace)  
   - En **ConfiguracionActivity**, botón **“Abrir documentación (Intent.ACTION_VIEW)”**.  
   - Abre una URL en el navegador (p. ej. documentación de Android).

3. **Intent para cámara**  
   - En **ConfiguracionActivity**, botón **“Abrir cámara (Intent)”**.  
   - Usa `MediaStore.ACTION_IMAGE_CAPTURE` para abrir la cámara.

### SQLite

- Clase **DatabaseHelper** en `DatabaseHelper.java` que extiende `SQLiteOpenHelper`.
- Base de datos: `gestor_tareas.db`.
- Tabla **tareas** con columnas: `id`, `titulo`, `descripcion`, `fecha`, `estado`.
- En **CrearTareaActivity** se instancia `DatabaseHelper` para evidenciar su uso (la inserción real se puede añadir después).

### Navegación

- **Splash** → botón Ingresar → **MainActivity**.
- **Main** → botones a Crear Tarea, Lista de Tareas, Estadísticas, Configuración.
- **Lista** → Ver → Detalle; Editar → EditarTareaActivity; Compartir → ACTION_SEND.
- Todas las pantallas permiten volver con el botón atrás del sistema.

### Parte visual sin funcionalidad real compleja

- Guardar en Crear/Editar solo muestra Toast (no escribe en BD).
- Lista y estadísticas usan datos estáticos o de ejemplo.
- Configuración (switches) no cambian comportamiento real.
- El proyecto está pensado para demostrar estructura, navegación, intents y SQLite en una sustentación en video.

---

## 5. Requisitos técnicos

- **Lenguaje:** Java  
- **UI:** XML (layouts en `res/layout`)  
- **Base:** AppCompatActivity  
- **Mínimo SDK:** 24  
- **Target/Compile:** 34  

Si al abrir el proyecto falta el Gradle Wrapper, usar **File → New → New Project** y copiar desde ahí la carpeta `gradle/wrapper` al proyecto, o dejar que Android Studio lo cree al sincronizar.
# task-manager-app
