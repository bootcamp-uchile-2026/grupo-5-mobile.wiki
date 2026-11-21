# Arquitectura Mobile

Documento técnico descriptivo de la aplicación móvil **LeeConNos**, detallando su patrón arquitectónico, flujo y estructura de navegación declarativa, y las integraciones con servicios y APIs externas.

---

# Estilo Arquitectónico (MVVM)

La aplicación sigue el patrón de arquitectura recomendado por Google para Android: **MVVM (Model-View-ViewModel)** complementado con un **Patrón Repositorio**, estructurado bajo principios de responsabilidad única y separación de capas para garantizar alta cohesión y bajo acoplamiento.

### Organización de Capas y Paquetes

```text
cl.bootcamp.leeconnos/
├── data/                         # Capa de Datos (Fuente de la verdad)
│   ├── api/                      # Conectividad de red, cliente HTTP y contratos
│   │   └── dto/                  # Data Transfer Objects (Auth, Usuario, Libro, Direccion, Error)
│   ├── local/                    # Persistencia local en dispositivo
│   │   ├── database/             # Base de datos SQLite gestionada con Room (AppDatabase, DAOs, Entities)
│   │   └── datastore/            # Almacenamiento clave-valor reactivo (ThemePreferences, AuthPreferences)
│   ├── mapeadores/               # Funciones de extensión (DTO / Entity -> Modelos de Dominio)
│   ├── modelos/                  # Modelos de dominio limpios consumidos por la UI (Libro, Direccion, Resena)
│   └── repositorio/              # Abstracción y mediación de fuentes (Libro, Direccion, Auth, Theme)
├── di/                           # Inyección de Dependencias (AppModule, proveedores de red y DB)
├── ui/                           # Capa de Presentación (UI declarativa en Jetpack Compose)
│   ├── components/               # Componentes modulares y reutilizables organizados por tipo
│   │   ├── botones/              # Botones principales, secundarios y acciones rápidas
│   │   ├── bottombar/            # BottomBar global, secundario y de detalle de compra
│   │   ├── campostexto/          # Inputs de formulario, buscador y cupones
│   │   ├── cards/                # Tarjetas de libros, recomendaciones, métodos de entrega y login
│   │   ├── carruseles/           # Listas horizontales dinámicas (libros, categorías, reseñas)
│   │   ├── desplegables/         # Acordeones y secciones expandibles de detalle
│   │   ├── detalles/             # Bloques visuales de precios, valoraciones, entrega y video
│   │   ├── dialogos/             # Ventanas modales de selección (direcciones, tarjetas, alertas)
│   │   ├── dropdown/             # Selectores desplegables de búsqueda (ej. direcciones)
│   │   ├── iconbuttons/          # Botones de ícono y acceso rápido (redes sociales, navegación)
│   │   ├── imagenes/             # Contenedores de portadas e imágenes asíncronas
│   │   ├── selectores/           # Controles de selección, checkboxes y tabs de autenticación
│   │   └── topbar/               # Barras superiores contextuales por pantalla
│   ├── screens/                  # Pantallas completas de la aplicación
│   │   └── screendata/           # Definición de rutas, contratos e interfaces de navegación
│   ├── theme/                    # Sistema de diseño Material 3 (Color, Shapes, Theme, Type)
│   └── MainActivity.kt           # Punto de entrada y host del Scaffold principal
├── utils/                        # Utilidades transversales y helpers (ej. MapeadorRegiones)
└── viewmodel/                    # Capa de Estado y Lógica de Presentación
    ├── CheckoutViewModel.kt      # Orquestación del flujo de compra, direcciones y transacciones
    ├── HomeViewModel.kt          # Gestión de carruseles, catálogo y estados de carga
    ├── LoginViewModel.kt         # Validación de formularios, login, registro y sesión
    └── MainViewModel.kt          # Estado global compartido (carrito, deseados, tema, snackbars)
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
[NavHost: LeeconnosApp] (startDestination dinámico: "graph_login" | "graph_home")
│
├── graph_login (Flujo de Acceso y Onboarding)
│   ├── SecondaryRoutes.BienvenidaScreen ("bienvenida") ──► BienvenidaScreen
│   └── SecondaryRoutes.LoginScreen ("login/{tipoAuth}") ──► LoginScreen (args: "login" | "registro")
│
├── graph_home
│   └── ScreenRoutes.HOME ("inicio") ──► HomeScreen
│
├── graph_catalogo
│   └── ScreenRoutes.CATALOGO ("catalogo") ──► CatalogoScreen
│
├── graph_ficha_libro
│   ├── SecondaryRoutes.FichaLibro ("ficha_libro") ──► FichaLibroScreen
│   └── SecondaryRoutes.Resenas ("resenas")
│
├── graph_carrito
│   └── SecondaryRoutes.Carrito ("carrito") ──► CarritoScreen
│
├── graph_checkout (Flujo de Compra y Pago)
│   ├── SecondaryRoutes.ConfirmacionCompra ("confirmacion_compra") ──► ConfirmacionCompraScreen
│   ├── SecondaryRoutes.AgregarDireccion ("agregar_direccion") ──► AgregarDireccionScreen
│   ├── SecondaryRoutes.AgregarTarjeta ("agregar_tarjeta") ──► AgregarTarjetaScreen
│   └── SecondaryRoutes.ResultadoTransaccion ("resultado_transaccion/{esExito}") ──► ResultadoTransaccionScreen
│
├── SecondaryRoutes.ListaDeseados ("lista_deseados") ──► ListaDeseadosScreen
│
├── graph_descubre
│   ├── ScreenRoutes.DESCUBRE ("descubre") ──► DescubreScreen
│   └── SecondaryRoutes.FichaLibrero ("ficha_librero")
│
├── graph_comunidad
│   └── ScreenRoutes.COMUNIDAD ("comunidad") ──► ComunidadScreen
│
└── graph_mi_cuenta
    ├── ScreenRoutes.MI_CUENTA ("mi_cuenta") ──► MiCuentaScreen
    ├── SecondaryRoutes.MiPerfil ("mi_perfil")
    ├── SecondaryRoutes.HistorialCompras ("historial_compras")
    ├── SecondaryRoutes.MiBiblioteca ("mi_biblioteca")
    ├── SecondaryRoutes.MisResenas ("mis_resenas")
    ├── SecondaryRoutes.MisConsultas ("mis_consultas")
    ├── SecondaryRoutes.Configuracion ("configuracion")
    └── SecondaryRoutes.Ayuda ("ayuda")
```

### Transiciones, Paso de Parámetros y Gestion de Pila
- **Argumentos Tipados:** Se utilizan rutas parametrizadas (navArgument) para contextualizar vistas reutilizables: login/{tipoAuth} alterna entre inicio de sesión y registro, mientras que resultado_transaccion/{esExito} renderiza el estado de éxito o fallo de pago.
- **Limpieza de BackStack:** Limpieza de BackStack (popUpTo): Al completar el inicio de sesión o finalizar una compra exitosa hacia graph_home, se limpia la pila de navegación (inclusive = true, launchSingleTop) para evitar que el usuario regrese a formularios cerrados con el botón de retroceso.
- **Animaciones Contextuales:** 
- Entre pestañas del BottomBar: Transición suave de fundido (fadeIn / fadeOut en 300 ms).
- Hacia pantallas secundarias o flujos anidados: Deslizamiento lateral (slideIntoContainer / slideOutOfContainer hacia la izquierda al avanzar, y hacia la derecha al hacer popBackStack).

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

