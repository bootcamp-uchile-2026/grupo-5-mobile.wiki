# Descripción Funcional de la Aplicación

Documento descriptivo de las principales funcionalidades e interacciones de usuario en la aplicación móvil **LeeConNos**.

---

# Funcionalidad: Pantalla Principal (Home)

## Screenshot de la pantalla(s)
<img width="250" alt="home_light" src="https://github.com/user-attachments/assets/74e68431-c1bc-4e26-b9cf-b0611f012469" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="home_dark" src="https://github.com/user-attachments/assets/ae3c5355-4525-432c-8e43-97c581a5d850" />


### Descripción de interacción
1. **Exploración de Bienvenida y Curaduría:** El usuario inicia en la vista principal donde visualiza un banner editorial de bienvenida con la propuesta de valor de la librería independiente.
2. **Navegación por Carruseles:** Puede desplazarse horizontalmente a través de carruseles temáticos categorizados: "Novedades", "Recomendados por Libreros" y selecciones editoriales.
3. **Acciones Rápidas en Tarjeta:** Cada tarjeta de libro exhibe su portada remota, título, autor, calificación en estrellas y precio. Desde la misma tarjeta, el usuario puede presionar el botón flotante de corazón para alternar el libro en su lista de deseados sin cambiar de vista.
4. **Búsqueda Superior:** En la barra superior (`AppTopBarDefault`), el usuario dispone de un campo de búsqueda en tiempo real para filtrar libros por título o autor, además de accesos directos al carrito y a la lista de deseados con sus respectivos badges de cantidad acumulada.

---

# Funcionalidad: Ficha Detallada del Libro

## Screenshot de la pantalla(s)
<img width="250" alt="ficha_light" src="https://github.com/user-attachments/assets/b1fadff4-1cbb-4881-9157-09830cad7fa8" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="ficha_dark" src="https://github.com/user-attachments/assets/bb234f97-8ee1-4d0d-b0ec-d99ec9f1f5a5" />


### Descripción de interacción
1. **Visualización de Portada y Datos Clave:** Al presionar un libro desde el Home o Catálogo, el usuario entra a una vista inmersiva con la portada en gran formato, título de la obra, autor, editorial y valoración general.
2. **Etiquetas de Género:** Permite explorar y visualizar las etiquetas de categorías literarias a las que pertenece el ejemplar mediante chips horizontales.
3. **Desplegables Informativos:** El usuario puede expandir o contraer acordeones para leer la sinopsis completa, ficha técnica (páginas, encuadernación, idioma) y detalles de despacho.
4. **Recomendación Audiovisual del Librero:** Cuenta con una sección multimedia dedicada donde se presenta la cápsula/video con la recomendación personalizada y el comentario editorial del librero asignado.
5. **Barra de Compra Inferior (`BottomBarDetalleCompra`):** Muestra el precio final destacado y ofrece un botón de acción principal para agregar el libro al carrito de inmediato, disparando un mensaje de confirmación (`Snackbar`).
6. **Reseñas de Lectores (SeccionResenas):** Permite revisar las calificaciones y comentarios de otros compradores verificados a través de un carrusel de reseñas.

---

# Funcionalidad: Carrito de Compras

## Screenshot de la pantalla(s)
<img width="250" alt="carrito_light" src="https://github.com/user-attachments/assets/f9ed1566-a5d4-4040-8a9a-c8ca1684e709" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="carrito_dark" src="https://github.com/user-attachments/assets/5a2bfa09-1321-4e4d-b4b4-bd61a7efdf9e" />


### Descripción de interacción
1. **Control de Unidades por Ítem:** El usuario visualiza la lista de ejemplares agregados. En cada tarjeta puede utilizar los selectores `+` y `-` para aumentar o reducir la cantidad deseada de forma reactiva.
2. **Eliminación con Confirmación:** Al disminuir la cantidad a cero o pulsar el ícono de basurero, se despliega una ventana modal de alerta (`AlertaConfirmacion`) para confirmar o cancelar la eliminación del libro del pedido.
3. **Resumen de Pago Dinámico:** En la parte inferior se totalizan en tiempo real los valores de compra: subtotal, descuentos por promociones (ahorro reflejado) y monto total definitivo.
4. **Cierre de Pedido:** El usuario presiona el botón "Comprar" para avanzar al flujo de confirmación de pago y recepción de orden.

---

# Funcionalidad: Lista de Deseados

## Screenshot de la pantalla(s)
<img width="250" alt="deseados_light" src="https://github.com/user-attachments/assets/a979da96-7293-49d7-a30d-9dcd6e46085d" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="deseados_dark" src="https://github.com/user-attachments/assets/d1e92748-ab38-4d42-b17f-3049440c4b2c" />


### Descripción de interacción
1. **Gestión de Lecturas Pendientes:** Permite al lector guardar y organizar los títulos que le interesan para compras futuras o para compartirlos en listas de regalo.
2. **Pase Rápido al Carrito:** Cada producto en la lista incluye un botón directo de "Añadir al Carrito", permitiendo transferir el ejemplar al flujo de compra sin necesidad de reabrir la ficha técnica.
3. **Retirar de Deseados:** El usuario puede desmarcar el ícono de corazón para quitar el libro de su lista guardada, actualizando el contador global de la barra superior.

---

# Funcionalidad: Onboarding y Autenticación (Login / Registro)

## Screenshot de la pantalla(s)
<img width="250" alt="bienvenida" src="https://github.com/user-attachments/assets/eed18faa-ef90-48ea-bc33-01d38e95e7e2" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="iniciar_sesion" src="https://github.com/user-attachments/assets/5c23fbd0-9092-47ac-9621-1758bb9859e6" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="crear_cuenta" src="https://github.com/user-attachments/assets/2a1bc50e-5df6-4db6-94f7-2187ac0e5d26" />


### Descripción de interacción
1. **Pantalla de Bienvenida (`BienvenidaScreen`):** Si el usuario no cuenta con una sesión activa guardada localmente, la app inicia en una pantalla de bienvenida con la identidad visual de LeeConNos, ofreciendo accesos directos para **Iniciar Sesión** o **Crear una Cuenta**.
2. **Formulario Unificado (`LoginScreen`):** Mediante un selector superior (`SelectorAutenticacion`), el usuario puede alternar de manera fluida entre la pestaña de **Ingreso** y la de **Registro** sin abandonar la vista.
3. **Validación en Tiempo Real y Seguridad:** Los campos de texto cuentan con validación de formato, retroalimentación visual de errores (`MensajeError`) y un botón de visibilidad (ícono de ojo) para mostrar u ocultar la contraseña. Además, incluye botones de acceso rápido preparados para integración con redes sociales (Google y Facebook).
4. **Persistencia de Sesión:** Al autenticarse exitosamente, el token JWT se almacena de forma segura mediante `AuthPreferences` (DataStore) y el sistema redirige automáticamente al `HomeScreen`, limpiando el historial previo de navegación para evitar regresar al formulario con el botón atrás.

---

# Funcionalidad: Confirmación de Compra y Checkout

## Screenshot de la pantalla(s)
<img width="250" alt="confirmar_compra" src="https://github.com/user-attachments/assets/c8b48ceb-cb78-4d8b-8d97-56e64485ecf4" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="prediccion_places" src="https://github.com/user-attachments/assets/e4f3bc1f-b8aa-4b4e-bc0a-2b906642c589" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="dialogo_tarjetas" src="https://github.com/user-attachments/assets/fb8729a7-55c6-41f0-b7ca-e8a9321f6bdb" />
&nbsp;&nbsp;&nbsp;&nbsp;<img width="250" alt="permiso_ubicacion" src="https://github.com/user-attachments/assets/b16f55c5-3ed7-4962-9daa-236a1164b44c" />


### Descripción de interacción
1. **Resumen de Orden y Cupones (`ConfirmacionCompraScreen`):** Desde el carrito, el usuario accede al resumen final donde puede desplegar el listado de libros seleccionados, ingresar códigos de descuento en `CampoTextoCupon` y revisar el desglose actualizado de subtotal, ahorro y total a pagar.
2. **Selección y Alta de Dirección de Despacho (`AgregarDireccionScreen`):** El usuario puede elegir una dirección guardada mediante un diálogo modal (`DialogoDirecciones`) o registrar una nueva. Al ingresar una dirección, la aplicación solicita el permiso de ubicación en tiempo de ejecución (gestionado con **Accompanist Permissions**) para centrar el mapa en la posición actual del dispositivo, complementado con autocompletado inteligente impulsado por **Google Places API** (`DropdownBusquedaDireccion`) y visualización interactiva para confirmar el punto exacto de entrega.
3. **Configuración de Método de Pago (`AgregarTarjetaScreen`):** Permite seleccionar o vincular una tarjeta de crédito/débito mediante el modal `DialogoTarjeta` o el formulario dedicado de ingreso de medio de pago.
4. **Comprobante y Resultado de Transacción (`ResultadoTransaccionScreen`):** Al presionar el botón de pago, la aplicación procesa la orden y despliega la pantalla de resultado (`PlantillaResultadoTransaccion`), confirmando el éxito de la transacción (o notificando en caso de error) y ofreciendo un botón directo para volver al inicio con el carrito reiniciado.

---

# Funcionalidad: Ingreso y Validación de Dirección (`AgregarDireccionScreen`)

## Screenshot de la pantalla(s)
<img width="250" alt="mapa" src="https://github.com/user-attachments/assets/f0b20b07-3e5e-49b9-bfa1-aa314806966b" />
&nbsp;&nbsp;&nbsp;&nbsp; <img width="250" alt="prediccion_direccion" src="https://github.com/user-attachments/assets/a5e29ab4-feaa-40aa-9bef-1972a6489a37" />



### Descripción de interacción
1. **Gestión de Permisos de Ubicación en Tiempo de Ejecución:** Al ingresar a la pantalla, la aplicación verifica y solicita los permisos de ubicación del dispositivo (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`) mediante **Accompanist Permissions**. Si el usuario concede el permiso, el mapa obtiene las coordenadas GPS actuales y centra la cámara automáticamente; si lo deniega, permite realizar la búsqueda manual sin bloquear el flujo.
2. **Autocompletado Inteligente con Google Places (`DropdownBusquedaDireccion`):** Al escribir en el campo de dirección, se consultan sugerencias predictivas en tiempo real mediante **Google Places API**, desplegando una lista interactiva de coincidencias exactas de calles, numeración y comunas.
3. **Validación Estricta de Campos y Normalización Geográfica:**
   - **Validación de Dirección:** El formulario verifica que la dirección no esté vacía y exige seleccionar una ubicación válida o con numeración verificada para evitar envíos incompletos.
   - **Normalización de Regiones y Comunas (`MapeadorRegiones`):** Al seleccionar una sugerencia de Places, la aplicación extrae y valida automáticamente la región y comuna correspondientes, mapeándolas al formato esperado por el backend (`CrearDireccionRequestDto`).
   - **Campos Complementarios:** Permite ingresar información adicional opcional o requerida de entrega (número de departamento, torre o indicaciones para el repartidor) validando longitud y caracteres permitidos.
4. **Confirmación Visual en Mapa Interactivo (Maps Compose):** Una vez validada o seleccionada la dirección, el mapa interactivo actualiza el marcador (pin) en la ubicación geográfica exacta para que el usuario confirme visualmente el punto de despacho.
5. **Persistencia Híbrida (API + Room):** Al confirmar el guardado, `CheckoutViewModel` envía la dirección al servidor (`POST /direcciones`) y la sincroniza en la base de datos local (`DireccionDao`), dejándola disponible de inmediato en el resumen de compra.