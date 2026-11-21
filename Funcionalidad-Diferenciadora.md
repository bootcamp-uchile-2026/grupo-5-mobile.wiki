# Funcionalidad Diferenciadora: Geolocalización Inteligente y Validación Total de Direcciones

## Propuesta de Valor y Experiencia de Usuario (UX)
A diferencia del flujo tradicional en plataformas web donde ingresar una dirección suele ser un proceso manual propenso a errores de tipeo, **LeeConNos Mobile** incorpora una experiencia geolocalizada de extremo a extremo en el flujo de checkout (`ConfirmacionCompraScreen` → `AgregarDireccionScreen`).

El objetivo principal es **reducir la fricción durante la compra**, brindar **tranquilidad y certeza visual** mediante un mapa interactivo, y ofrecer comodidad nativa para que el lector prefiera completar sus pedidos desde la aplicación móvil. La solución garantiza que toda dirección ingresada sea real y verificable antes de llegar al sistema de despacho, cubriendo todos los escenarios posibles de interacción del usuario.

---

## Capacidades y Escenarios de Interacción Cubiertos

La pantalla `AgregarDireccionScreen` soporta 4 vías sincronizadas para definir y validar el punto de entrega:

1. **Ubicación Actual por GPS:** Al conceder los permisos de ubicación en tiempo de ejecución (gestionados con **Accompanist Permissions**), la app obtiene las coordenadas del dispositivo mediante `FusedLocationProviderClient`, centra el mapa automáticamente y traduce la posición a una dirección legible.
2. **Búsqueda Predictiva con Autocompletado:** A medida que el usuario escribe en `DropdownBusquedaDireccion`, se despliegan sugerencias en tiempo real de calles y numeraciones válidas.
3. **Selección Directa e Interactiva en el Mapa (`GoogleMap`):** El usuario tiene control total sobre el mapa; puede desplazarse libremente y tocar cualquier punto para fijar un marcador (`Marker`), disparando una **geocodificación inversa** que rellena automáticamente el campo de texto con la dirección exacta de esas coordenadas.
4. **Validación por Pérdida de Foco (`onFocusChanged`):** Si el usuario escribe una dirección manualmente pero ignora las sugerencias del autocompletado, al perder el foco del campo de texto la app ejecuta automáticamente una búsqueda geocodificada para intentar ubicarla en el mapa. Si la dirección no existe o es inválida, bloquea el guardado y despliega un mensaje de error claro en pantalla.

---

## Arquitectura Técnica de la Solución

### 1. Integración con Google Places SDK y Geocoder
- **Predicciones en Tiempo Real:** Se utiliza `PlacesClient` junto con `FindAutocompletePredictionsRequest` para consultar sugerencias de direcciones a partir del texto ingresado por el usuario.
- **Resolución de Detalles y Coordenadas:** Al seleccionar una predicción, se ejecuta `FetchPlaceRequest` para obtener los detalles estructurados del lugar (coordenadas exactas `LatLng` y componentes de dirección) y actualizar la cámara y el marcador en **Maps Compose**.
- **Geocodificación Bidireccional (`Geocoder`):**
  - *Inversa (Coordenadas → Dirección):* Utilizada al tocar un punto en el mapa o al obtener la ubicación inicial por GPS para transformar la latitud/longitud en calle, número y comuna.
  - *Directa (Texto → Coordenadas):* Utilizada como respaldo cuando el usuario escribe una dirección libre y abandona el campo de texto, verificando su existencia geográfica real.

### 2. Normalización de Datos (`MapeadorRegiones`)
Dado que los servicios de Google devuelven los nombres administrativos de regiones con distintas variantes textuales, se implementó el helper `MapeadorRegiones` para estandarizar y normalizar el nombre de la región al formato exacto requerido por el contrato del endpoint `POST /direcciones`.

### 3. Persistencia Offline-First y Sincronización en Segundo Plano
El almacenamiento de direcciones opera bajo un enfoque desacoplado orquestado por `CheckoutViewModel` y `DireccionRepository`:
1. **Guardado Inmediato en Local (Room):** Una vez validada la dirección, se persiste de forma instantánea en la base de datos local (`DireccionEntity` / `DireccionDao`), permitiendo que el usuario regrese de inmediato a `ConfirmacionCompraScreen` con su nueva dirección ya seleccionada sin esperas de red.
2. **Sincronización Remota en Segundo Plano:** De forma paralela y asíncrona mediante corrutinas, el repositorio envía la petición `POST /direcciones` al servidor backend para mantener sincronizada la cuenta del usuario en la nube.

---

## Flujo de Datos del Módulo

```text
[Usuario en AgregarDireccionScreen]
       │
       ├──► Escribe texto ──► PlacesClient (FindAutocompletePredictionsRequest) ──► FetchPlaceRequest ──┐
       ├──► Toca el mapa / GPS ──► Geocoder (Coordenadas a Texto) ────────────────────────────────────┼──► Actualiza Mapa + Marker
       └──► Pierde foco sin elegir ──► Geocoder (Texto a Coordenadas) ──► [¿Existe?] ──(No)──► Error UI │
                                                                              │                         │
                                                                             (Sí) ◄─────────────────────┘
                                                                              │
                                                                              ▼
                                                                   [MapeadorRegiones]
                                                                              │
                                                                              ▼
                                                                    [CheckoutViewModel]
                                                                              │
                                                         ┌────────────────────┴────────────────────┐
                                                         ▼                                         ▼
                                            [Room: DireccionDao]                    [API: POST /direcciones]
                                          (Disponibilidad inmediata)              (Sincronización en 2do plano)