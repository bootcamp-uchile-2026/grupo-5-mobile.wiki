# LeeConNos - Plataforma Mobile

## Resumen del Proyecto
La aplicación móvil de **LeeConNos** ha sido concebida para trasladar la calidez y el valor diferencial de una librería independiente tradicional al entorno digital. A diferencia de las tiendas online convencionales centradas en precio y volumen, LeeConNos prioriza la **curaduría editorial**, el **factor humano del librero** y el sentido de **comunidad lectora**.

A través de un prototipo interactivo desarrollado en Kotlin y Jetpack Compose bajo arquitectura MVVM, la aplicación móvil ofrece una experiencia fluida e inmersiva que conecta a los lectores con recomendaciones personalizadas, perfiles de libreros con voz propia, clubes de lectura activos y un catálogo enriquecido mediante la integración con la API de Open Library.

----

### Changelog (Registro de cambios)

[19-11-2026] - Resultado de Transacción, Gestión de Direcciones & Ajustes de Feedback
- Evento: Implementación de la pantalla de resultado de transacción (`ResultadoTransaccionScreen`) y plantilla reutilizable (`PlantillaResultadoTransaccion`) para el cierre del flujo de pago.
- Evento: Integración completa de gestión de direcciones de despacho (guardar y listar) conectando API (`DireccionDto`), persistencia local (`DireccionDao`, `DireccionEntity`), `DireccionRepository`, `MapeadorRegiones` y `CheckoutViewModel`.
- Evento: Incorporación de ajustes visuales y funcionales tras revisión de feedback (tipografía, detalles en tarjetas de libro, `BannerComunidad`, `RecomendacionVideo` y estado en `MainViewModel`).
- Commits: [`0ef3257`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/0ef325783dffad930d2bafc95604493b1dedb154), [`44608e2`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/44608e2bb91ad9fc0806f6f4497b153cbf4f7720), [`5076ed2`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/5076ed2d7dccec8f4498e10373d6f3fe616acee5)

[19-11-2026] - Flujo de Autenticación, Registro & Gestión de Sesión (HU-19)
- Evento: Implementación de autenticación de usuarios (Login y Registro) mediante endpoints de red (`AuthRequestDto`, `AuthResponseDto`, `RegistroRequestDto`, `UsuarioDto`) y `AuthRepository`.
- Evento: Persistencia segura de sesión y tokens mediante `AuthPreferences` con Jetpack DataStore.
- Evento: Creación de `LoginViewModel` y componentes interactivos de acceso (`SelectorAutenticacion`, `BotonAccesoRedes`, `MensajeError`, visualización de contraseña) integrados en `LoginScreen`.
- Commits: [`56fbcb2`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/56fbcb2928a8bd512f28efb20f283caf6ffdc896)

[18-11-2026] - Onboarding, Pantalla Login & Flujo de Ingreso de Dirección (HU-17, HU-18)
- Evento: Implementación de pantallas de bienvenida (`BienvenidaScreen`) y acceso (`LoginScreen`) con identidad visual de marca (`logo.xml`, `nombre_app.xml`) y `BottomBarSecundario`.
- Evento: Configuración de inyección de dependencias (`AppModule`, `LeeconnosApplication`) y creación de `CheckoutViewModel` para orquestar el flujo de compra.
- Evento: Implementación de vistas y componentes para ingreso y selección de dirección de envío (`AgregarDireccionScreen`, `DropdownBusquedaDireccion`, `TarjetaOpcionesEntrega`).
- Commits: [`4779503`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/47795033be36bef8d221b4eaf4dd26a6c9870757), [`7426f9d`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/7426f9d2309d91a5c06c1e6703b110dd7ccbd929)

[16-11-2026] - Confirmación de Compra & Checkout Base (HU-16)
- Evento: Implementación de la pantalla de confirmación de compra (`ConfirmacionCompraScreen`) junto con los flujos para agregar dirección (`AgregarDireccionScreen`) y métodos de pago (`AgregarTarjetaScreen`).
- Evento: Creación de componentes de resumen de orden (`DetalleResumenCompra`, `DetalleSubtotalCompra`, `DetalleTotalCompra`, `CampoTextoCupon`) y diálogos modales de selección (`DialogoDirecciones`, `DialogoTarjeta`).
- Evento: Estandarización de nomenclatura de pantallas principales (`ComunidadScreen`, `ListaDeseadosScreen`).
- Commits: [`71e2d0e`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/71e2d0e1d2a0f8575c5dd36e2e1af5d887119fd5)

[04-11-2026] - Sección de Reseñas & Calificaciones en Ficha de Libro
- Evento: Implementación de modelos de dominio (`Resena`, `AutorResena`) y actualización de esquema en Room (`AppDatabase`, `LibroEntity`) para soportar reseñas.
- Evento: Creación de sección de valoraciones (`SeccionResenas`, `CarruselResenas`, `EncabezadoValoracionResena`, `EstrellasValoracion`) y características técnicas en `FichaLibroScreen`.
- Commits: [`1aab2d8`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/1aab2d8d975251c0a09aa07b5d304634bdb9d734)

[16-10-2026] - Persistencia Local (Room & DataStore) + Notificaciones Snackbar
- Evento: Implementación de base de datos local con Room (AppDatabase, LibroDao, LibroEntity) y mapeadores para la persistencia de libros y configuraciones.
- Evento: Integración de ThemePreferences con DataStore para almacenar preferencias de usuario y tema de la app.
- Evento: Implementación de ThemeRepository y soporte para cambio dinámico de tema claro/oscuro en MiCuentaScreen y LeeconnosApp.
- Evento: Configuración de Snackbar global en el contenedor principal con mensajes base de retroalimentación de acciones.
- Evento: Migración y homologación de datos dummy a modelos de datos reales de libro en vistas y componentes del Carrito y Listas de Deseos.
- Evento: Corrección y optimización del buscador en la barra superior (AppTopBarDefault).
- Commits: [`8a8c7a8`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/8a8c7a8d596165bea47e889850d401a7f297ee31), [`a1c2914`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/a1c291410c8d67744efb267f925a07eacd937f57), [`95abe0b`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/95abe0b12d4d4ca3fd394b1c2b8076472dad9e44), [`b406281`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/b4062810d6ba13cfa003a0c5562443bfdc48cd62), [`d082cf2`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/d082cf297b124a00d19564846b5b0fa9ae04cf9b)

[16-10-2026] - Tema Visual, Shapes & Ficha de Producto Avanzada
- Evento: Definición del sistema de formas (Shapes.kt) y aplicación transversal de paletas para temas claro y oscuro en componentes y pantallas.
- Evento: Incorporación del botón de compra y agregar al carrito en la barra inferior de la ficha de libro (BottomBarDetalleCompra).
- Evento: Implementación de la sección de recomendación audiovisual (RecomendacionVideo) en la ficha de libro.
- Evento: Creación de componentes detallados para la ficha de producto (DetalleFichaProducto, DetalleDescripcionFichaLibro, DetalleTituloAutor, ValoracionFichaLibro, DesplegableDetalles, CarruselCategorias).
- Commits: [`7e5bab9`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/7e5bab9c0293236caaf1a840a2eb976c7b73fa43), [`6db1e5b`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/6db1e5bd1b1a34db07c298f3586e9c88cd07a79f), [`9f6726f`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/9f6726fcf2d1d56bbb6661bc9b3a0b773ddb8ebd), [`b95363d`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/b95363db95cc0d37bbc1e3a7f53ee0cd1c0215cf), [`640ebf6`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/640ebf63ed4eb8bfcb9472256431630898c3f2a7)

[15-10-2026] - Reorganización Modular de Componentes, Imágenes Remotas (Coil) & Ficha de Libro Base
- Evento: Refactorización y reorganización de componentes reutilizables en paquetes dedicados (botones, bottombar, cards, carruseles, detalles, imagenes, topbar).
- Evento: Integración de la librería Coil (AsyncImage) para carga asíncrona de portadas en tarjetas y listas.
- Evento: Creación de la pantalla FichaLibroScreen, configuración de navegación por ruta secundaria (SecondaryRoutes) y ajuste de escala de imágenes.
- Evento: Adaptación de modelos y mapeadores de Libro a los contratos y respuestas DTO de la API.
- Commits: [`69fad72`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/69fad72ca618fa58a4bea60c20b5b40c65c4f257), [`8c76ea3`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/8c76ea3f97d15ec6651099247a283d931c70bebe), [`7c41cf7`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/7c41cf7679c7711ff5d7c88e096be616a99ae852), [`e401492`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/e401492c769158bc4b9d533bf7f34ca3d84bfc85), [`4ffb26a`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/4ffb26a3db301f91cf6add6ded02866c5e8c72bc)

[14-10-2026] - Consumo de API, Catálogo Dinámico & Conexión de Datos Reales
- Evento: Configuración de cliente HTTP y DTOs de red (ApiClient, LeeconnosApi, LibroDto, LibrosPaginadosDto, ApiErrorDto).
- Evento: Implementación de repositorio (LibroRepository), mapeadores (LibroMapeador) y HomeViewModel para cargar libros dinámicamente desde la API.
- Evento: Conexión de datos en vivo de la API al catálogo del Home, Carrito y Lista de Deseos, reemplazando fuentes estáticas.
- Commits: [`fe2b4aa`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/fe2b4aa2c9a05f3d838734124f6b83417feb4e54), [`172595e`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/172595e90518ebde1394f220bd3df9063e5f321b), [`66ca352`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/66ca35234d7b97fa874e1071b4e50fd834e46a75)

[13-10-2026] - Flujo de Deseos, Badges Globales & Alertas
- Evento: Implementación del contador badge global reactivo para el carrito de compras y sincronización con el total de la lista de deseos.
- Evento: Creación de tarjeta y componentes específicos para la vista de deseos (ItemListaDeseados, DetalleItemListaDeseados).
- Evento: Creación de componente modal de confirmación (AlertaConfirmacion) para acciones destructivas o de verificación.
- Commits: [`38ff17f`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/38ff17f98668298778a6b4883cdeb53d5276b79e), [`324c130`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/324c130de5d68f4fe9bdd1b6178a6aba470e765a)

[12-10-2026] - Funcionalidades de Carrito de Compras & Limpieza de Repositorio
- Evento: Implementación del resumen de pago, subtotal y cálculo de ahorro con botón de compra en la barra inferior (BottomBarDetalleCompra).
- Evento: Creación del componente ItemCarrito con controles incrementales de cantidad (SelectorCantidad) y soporte para eliminación de ítems.
- Evento: Optimización del repositorio descartando archivos y cachés no versionables de Gradle e IntelliJ/Android Studio en .gitignore.
- Commits: [`1a8deb3`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/1a8deb34ffc0832c713846512468392f68f61708), [`c174282`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/c17428205fb8ecc6ff97df777c47e9cbbff150b1), [`dd1cf42`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/dd1cf42315163a754dfcabb401c1dc93d80af236)

[11-10-2026] - Pantalla Home, Carruseles de Libros & Sistema Tipográfico
- Evento: Creación del banner de bienvenida y sección de promoción comunitaria (BannerComunidad, SeccionBienvenida).
- Evento: Implementación de componentes de tarjetas y carruseles horizontales para libros destacados y recomendados (CarruselLibros, CarruselLibrosRecomendados, TarjetaLibro, TarjetaLibroRecomendado).
- Evento: Incorporación de fuentes personalizadas (Lexend y Bree Serif) y definición tipográfica en Type.kt.
- Evento: Configuración de pantallas base de navegación (CarritoScreen, CatalogoScreen, Comunidad, DescubreScreen, ListaDeseados, MiCuentaScreen).
- Commits: [`0075672`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/0075672d382e22e90d6e8f434aca8058626ef651), [`1680639`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/16806392e9244272941b92aa4d673949044f08f9), [`57d75ff`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/57d75ff8d3450f91b57a3750c1668d8566499eaf), [`74421c2`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/74421c2e1614d685dcfd1d001922b9bc54981576)

[06-10-2026] a [09-10-2026] - Inicialización del Proyecto, Arquitectura Base & Navegación
- Evento: Inicialización del proyecto Android con Kotlin y Jetpack Compose en arquitectura MVVM.
- Evento: Configuración inicial de Gradle, catálogo de versiones (libs.versions.toml) e importación del paquete base de íconos vectoriales.
- Evento: Configuración del contenedor principal (LeeConNosApp), definición de rutas de navegación principales (ScreenRoutes) y secundarias (SecondaryRoutes).
- Evento: Implementación de las barras de navegación (BottomBar y AppTopBar) y estructura base del MainViewModel.
- Commits: [`0dd735d`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/0dd735d3226b36c3fbff0ea98c9e309bedffa5f2), [`215f03b`](https://github.com/bootcamp-uchile-2026/grupo-5-mobile/commit/215f03bea348fd74ca12932ae5efbf103c04d12b)