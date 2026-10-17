# Arquitectura Mobile

Documento técnico descriptivo de la aplicación móvil **LeeConNos**, detallando su patrón arquitectónico, flujo y estructura de navegación declarativa, y las integraciones con servicios y APIs externas.

---

# Estilo Arquitectónico (MVVM)

La aplicación sigue el patrón de arquitectura recomendado por Google para Android: **MVVM (Model-View-ViewModel)** complementado con un **Patrón Repositorio**, estructurado bajo principios de responsabilidad única y separación de capas para garantizar alta cohesión y bajo acoplamiento.

### Organización de Capas y Paquetes

```text
cl.bootcamp.leeconnos/
├── data/                               # Capa de Datos (Fuente de la verdad)
│   ├── api/                            # Conectividad de red, cliente HTTP y contratos
│   │   ├── ApiClient.kt                # Configuración singleton de OkHttp + Retrofit
│   │   ├── LeeconnosApi.kt             # Interface con endpoints y llamadas suspendidas
│   │   └── dto/                        # Data Transfer Objects (LibroDto, LibrosPaginadosDto, ApiErrorDto)
│   ├── local/                          # Persistencia local en dispositivo
│   │   ├── database/                   # Base de datos SQLite gestionada con Room
│   │   │   ├── AppDatabase.kt          # Base de datos principal
│   │   │   ├── LibroDao.kt             # Data Access Object para operaciones CRUD
│   │   │   └── LibroEntity.kt          # Esquema y tabla de persistencia para libros
│   │   └── datastore/                  # Almacenamiento clave-valor reactivo
│   │       └── ThemePreferences.kt     # Preferencias de tema visual (claro / oscuro)
│   ├── mapeadores/                     # Funciones de extensión para transformar DTOs/Entities a Modelos UI
│   │   └── LibroMapeador.kt
│   ├── modelos/                        # Modelos de dominio limpios consumidos por la UI
│   │   └── Libro.kt
│   └── repositorio/                    # Abstracción y mediación de fuentes (Red + Local)
│       ├── LibroRepository.kt          # Sincronización API vs Base de datos Room
│       └── ThemeRepository.kt          # Gestión reactiva de DataStore
├── ui/                                 # Capa de Presentación (UI declarativa en Jetpack Compose)
│   ├── components/                     # Componentes modulares y reutilizables
│   │   ├── botones/                    # Botones de compra, flotantes y acciones rápidas
│   │   ├── bottombar/                  # BottomBar principal y BottomBar contextual de compra
│   │   ├── cards/                      # Tarjetas de libros, recomendaciones y badges
│   │   ├── carruseles/                 # Listas horizontales dinámicas
│   │   ├── desplegables/               # Menús expandibles y acordeones de detalle
│   │   ├── detalles/                   # Bloques visuales de precio, autor, tags y video
│   │   ├── imagenes/                   # Contenedores de portadas e imágenes asíncronas
│   │   └── topbar/                     # Barras superiores por contexto de navegación
│   ├── screens/                        # Vistas o pantallas completas de la app
│   │   ├── CarritoScreen.kt
│   │   ├── CatalogoScreen.kt
│   │   ├── ComunidadScreen.kt
│   │   ├── DescubreScreen.kt
│   │   ├── FichaLibroScreen.kt
│   │   ├── HomeScreen.kt
│   │   ├── ListaDeseadosScreen.kt
│   │   ├── MiCuentaScreen.kt
│   │   └── screendata/                 # Definición de rutas, contratos e interfaces de pantalla
│   │       ├── ScreenData.kt
│   │       ├── ScreenRoutes.kt
│   │       └── SecondaryRoutes.kt
│   ├── theme/                          # Sistema de diseño (Material Design 3)
│   │   ├── Color.kt                    # Paletas para temas claro y oscuro
│   │   ├── Shapes.kt                   # Formas de contenedores y bordes redondeados
│   │   ├── Theme.kt                    # LeeConNosTheme y wrapper global
│   │   └── Type.kt                     # Tipografías personalizadas (Lexend y Bree Serif)
│   └── MainActivity.kt                 # Punto de entrada y host del Scaffold principal
└── viewmodel/                          # Capa de Estado y Lógica de Presentación
    ├── HomeViewModel.kt                # Gestión de carruseles, catálogo y estados de carga
    └── MainViewModel.kt                # Estado global compartido (carrito, deseados, tema, snackbars)
```

### Flujo Unidireccional de Datos (UDF)
1. **View (Compose):** Observa los estados expuestos por el ViewModel (`StateFlow` / `State`) y emite eventos de usuario (clicks, añadir al carrito, filtros de búsqueda).
2. **ViewModel:** Recibe los eventos, ejecuta corrutinas en `viewModelScope` y solicita datos a los Repositorios, gestionando estados como carga, éxito o error.
3. **Repository:** Determina la fuente de datos óptima; realiza llamadas de red asíncronas vía `LeeconnosApi` o consulta la base local con `LibroDao`.
4. **Data Mappers:** Transforman los contratos de transporte (`DTO`) o entidades de persistencia (`Entity`) en modelos inmutables de dominio (`Libro`).

---

# Mapa de Navegación

La navegación está construida íntegramente con **Jetpack Compose Navigation**, implementada dentro de un `Scaffold` global que controla dinámicamente la visibilidad de la barra superior (`AppTopBarDefault`) y la barra inferior (`BottomBar`) según los metadatos de cada ruta mediante la interfaz `ScreenData`.

### Tipos de Rutas

- **Rutas Principales (`ScreenRoutes` - Enum):** Representan los 5 destinos clave asociados al `BottomBar`.
- **Rutas Secundarias y Flotantes (`SecondaryRoutes` - Sealed Class):** Representan pantallas modales, vistas de detalle o flujos anidados que ocultan selectivamente las barras globales para brindar inmersión (como el Carrito o la Ficha de Libro).

### Estructura de Grafos Anidados

El `NavHost` organiza las pantallas a través de grafos temáticos (`navigation(startDestination, route)`):

```text
[NavHost: LeeconnosApp] (startDestination: "graph_home")
│
├── graph_home
│   └── ScreenRoutes.HOME ("inicio") ──► HomeScreen
│
├── graph_catalogo
│   └── ScreenRoutes.CATALOGO ("catalogo") ──► CatalogoScreen
│
├── graph_descubre
│   ├── ScreenRoutes.DESCUBRE ("descubre") ──► DescubreScreen
│   └── SecondaryRoutes.FichaLibrero ("ficha_librero")
│
├── graph_comunidad
│   └── ScreenRoutes.COMUNIDAD ("comunidad") ──► ComunidadScreen
│
├── graph_mi_cuenta
│   ├── ScreenRoutes.MI_CUENTA ("mi_cuenta") ──► MiCuentaScreen
│   ├── SecondaryRoutes.MiPerfil ("mi_perfil")
│   ├── SecondaryRoutes.HistorialCompras ("historial_compras")
│   ├── SecondaryRoutes.MiBiblioteca ("mi_biblioteca")
│   ├── SecondaryRoutes.MisResenas ("mis_resenas")
│   ├── SecondaryRoutes.MisConsultas ("mis_consultas")
│   ├── SecondaryRoutes.Configuracion ("configuracion")
│   └── SecondaryRoutes.Ayuda ("ayuda")
│
├── graph_carrito
│   ├── SecondaryRoutes.Carrito ("carrito") ──► CarritoScreen
│   └── SecondaryRoutes.ConfirmacionCompra ("confirmacion_compra")
│
├── SecondaryRoutes.ListaDeseados ("lista_deseados") ──► ListaDeseadosScreen
│
└── SecondaryRoutes.FichaLibro ("ficha_libro") ──► FichaLibroScreen
    └── SecondaryRoutes.Resenas ("resenas")
```

### Transiciones y Animaciones Direccionales
El `NavHost` implementa transiciones espaciales animadas analizando el índice posicional relativo entre la ruta origen y la de destino:
- **Navegación secuencial:** `slideIntoContainer` y `slideOutOfContainer` hacia la izquierda o derecha en 300 ms (`tween(300)`).
- **Retroceso (Pop):** Transición suave deslizando hacia la derecha (`towards = Right`).

---

# Interoperabilidad

La aplicación móvil opera con servicios externos y APIs dedicadas para la ingesta de datos, renderizado multimedia y persistencia en tiempo real:

### 1. API REST Backend (Catálogo y Productos)
- **Cliente:** Construido sobre **Retrofit 2** con convertidor **Gson** y motor de transporte **OkHttp 3**.
- **Servidor:** Instancia backend desplegada en entorno cloud (AWS EC2): `http://3.131.220.134:3000/`.
- **Inspección y Seguridad:** Se incorpora un `HttpLoggingInterceptor` a nivel `BODY` para trazabilidad de peticiones y respuestas en entorno de desarrollo.
- **Tiempos de Espera:** Configurados con un `connectTimeout` y `readTimeout` de 30 segundos mediante corrutinas de Kotlin (`suspend fun`).
- **Endpoint Principal:**
  - `GET /libros?page={page}&limit={limit}`: Provee el catálogo paginado consumido por los carruseles del `HomeScreen` y el `CatalogoScreen`.

### 2. Carga y Caché Multimedia (Coil)
- **Librería:** **Coil (Coroutine Image Loader)** para Jetpack Compose (`io.coil-kt:coil-compose`).
- **Mecanismo:** Descarga asíncrona no bloqueante de portadas de libros e ilustraciones a través de URLs remotas expuestas por la API.
- **Optimización:** Gestión automática de caché en memoria RAM y disco local, reduciendo el consumo de ancho de banda y garantizando transiciones suaves mediante componentes `AsyncImage`.

# Servicios de Datos

La aplicación móvil implementa una estrategia híbrida de almacenamiento local orientada a garantizar la disponibilidad sin conexión, optimizar el rendimiento y persistir el estado de la configuración de usuario sin bloquear el hilo principal.

### 1. Persistencia de Objetos y Caché Relacional (Room Database)
- **Tecnología:** **Room Persistence Library** (`androidx.room`), capa de abstracción sobre SQLite.
- **Base de Datos:** Implementada a través de `AppDatabase`.
- **Entidades y DAO:** Utiliza `LibroEntity` para modelar el esquema relacional de los libros y `LibroDao` para exponer operaciones asíncronas seguras (CRUD) mediante corrutinas de Kotlin.
- **Estrategia y Propósito:**
  - Almacenar en caché el catálogo de libros y recomendaciones consultadas remotamente.
  - Mitigar la latencia de red y permitir la visualización fluida de datos previamente cargados aun cuando el dispositivo pierda la conexión a internet.
  - Servir como fuente de soporte para la lista de deseados y sincronización de datos offline.

### 2. Almacenamiento de Preferencias Clave-Valor (Jetpack DataStore)
- **Tecnología:** **Preferences DataStore** (`androidx.datastore.preferences`).
- **Implementación:** Centralizada en `ThemePreferences` y consumida a través de `ThemeRepository`.
- **Estrategia y Propósito:**
  - Reemplazo moderno y seguro de `SharedPreferences`, operando bajo flujos reactivos basados en Kotlin `Flow`.
  - Persistir configuraciones ligeras del usuario, específicamente la preferencia visual entre modo claro y modo oscuro.
  - Asegurar consistencia transaccional y ejecución en hilos secundarios (I/O) al momento de guardar y recuperar configuraciones del sistema.

