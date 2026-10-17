# Descripción Funcional de la Aplicación

Documento descriptivo de las principales funcionalidades e interacciones de usuario en la aplicación móvil **LeeConNos**.

---

# Funcionalidad: Pantalla Principal (Home)

## Screenshot de la pantalla(s)
![Home Screen]("https://github.com/user-attachments/assets/74e68431-c1bc-4e26-b9cf-b0611f012469")

### Descripción de interacción
1. **Exploración de Bienvenida y Curaduría:** El usuario inicia en la vista principal donde visualiza un banner editorial de bienvenida con la propuesta de valor de la librería independiente.
2. **Navegación por Carruseles:** Puede desplazarse horizontalmente a través de carruseles temáticos categorizados: "Novedades", "Recomendados por Libreros" y selecciones editoriales.
3. **Acciones Rápidas en Tarjeta:** Cada tarjeta de libro exhibe su portada remota, título, autor, calificación en estrellas y precio. Desde la misma tarjeta, el usuario puede presionar el botón flotante de corazón para alternar el libro en su lista de deseados sin cambiar de vista.
4. **Búsqueda Superior:** En la barra superior (`AppTopBarDefault`), el usuario dispone de un campo de búsqueda en tiempo real para filtrar libros por título o autor, además de accesos directos al carrito y a la lista de deseados con sus respectivos badges de cantidad acumulada.

---

# Funcionalidad: Ficha Detallada del Libro

## Screenshot de la pantalla(s)
![Ficha Libro]()

### Descripción de interacción
1. **Visualización de Portada y Datos Clave:** Al presionar un libro desde el Home o Catálogo, el usuario entra a una vista inmersiva con la portada en gran formato, título de la obra, autor, editorial y valoración general.
2. **Etiquetas de Género:** Permite explorar y visualizar las etiquetas de categorías literarias a las que pertenece el ejemplar mediante chips horizontales.
3. **Desplegables Informativos:** El usuario puede expandir o contraer acordeones para leer la sinopsis completa, ficha técnica (páginas, encuadernación, idioma) y detalles de despacho.
4. **Recomendación Audiovisual del Librero:** Cuenta con una sección multimedia dedicada donde se presenta la cápsula/video con la recomendación personalizada y el comentario editorial del librero asignado.
5. **Barra de Compra Inferior (`BottomBarDetalleCompra`):** Muestra el precio final destacado y ofrece un botón de acción principal para agregar el libro al carrito de inmediato, disparando un mensaje de confirmación (`Snackbar`).

---

# Funcionalidad: Carrito de Compras

## Screenshot de la pantalla(s)
![Carrito Screen]()

### Descripción de interacción
1. **Control de Unidades por Ítem:** El usuario visualiza la lista de ejemplares agregados. En cada tarjeta puede utilizar los selectores `+` y `-` para aumentar o reducir la cantidad deseada de forma reactiva.
2. **Eliminación con Confirmación:** Al disminuir la cantidad a cero o pulsar el ícono de basurero, se despliega una ventana modal de alerta (`AlertaConfirmacion`) para confirmar o cancelar la eliminación del libro del pedido.
3. **Resumen de Pago Dinámico:** En la parte inferior se totalizan en tiempo real los valores de compra: subtotal, descuentos por promociones (ahorro reflejado) y monto total definitivo.
4. **Cierre de Pedido:** El usuario presiona el botón "Comprar" para avanzar al flujo de confirmación de pago y recepción de orden.

---

# Funcionalidad: Lista de Deseados

## Screenshot de la pantalla(s)
![Lista de Deseados]()

### Descripción de interacción
1. **Gestión de Lecturas Pendientes:** Permite al lector guardar y organizar los títulos que le interesan para compras futuras o para compartirlos en listas de regalo.
2. **Pase Rápido al Carrito:** Cada producto en la lista incluye un botón directo de "Añadir al Carrito", permitiendo transferir el ejemplar al flujo de compra sin necesidad de reabrir la ficha técnica.
3. **Retirar de Deseados:** El usuario puede desmarcar el ícono de corazón para quitar el libro de su lista guardada, actualizando el contador global de la barra superior.

---

# Funcionalidad: Mi Cuenta y Preferencias de Tema

## Screenshot de la pantalla(s)
![Mi Cuenta Screen]()

### Descripción de interacción
1. **Acceso al Menú de Usuario:** Vista centralizada para acceder al perfil del lector, historial de compras, biblioteca digital y consultas a libreros.
2. **Alternancia de Modo Oscuro / Claro:** Mediante un control toggle en pantalla, el usuario puede alternar la paleta de colores de toda la aplicación entre modo claro y modo oscuro. El cambio se persiste de forma transparente mediante DataStore, conservando la preferencia para los siguientes inicios de sesión.Descripción funcional del uso de la aplicación.

# Funcionalidad: Carrito

## Screenshot de la pantalla(s)
D
# Funcionalidad: Carrito