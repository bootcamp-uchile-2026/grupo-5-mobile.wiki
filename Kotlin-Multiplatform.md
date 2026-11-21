# Migración a Kotlin Multiplatform (KMP)

Documento descriptivo del alcance, decisiones técnicas y arquitectura base definida para la evolución multiplataforma del proyecto **LeeConNos** utilizando **Kotlin Multiplatform (KMP)** y **Compose Multiplatform**.

---

## Alcance y Priorización del Proyecto

Dado que el foco principal de esta etapa estuvo puesto en consolidar la aplicación nativa en Android y completar los flujos críticos de negocio (autenticación, carrito y checkout geolocalizado), a la migración multiplataforma se le asignó una prioridad secundaria como **prueba de concepto arquitectónica y base de escalabilidad**.

En consecuencia, el esfuerzo se centró en migrar la capa compartida fundamental (`commonMain`), dejando sentadas las bases para reutilizar código de negocio y de interfaz sin duplicar esfuerzos entre plataformas.

---

## Plataformas Objetivo

La configuración multiplataforma del proyecto abarca tres entornos de ejecución:
- **Android (`androidMain`):** Plataforma principal de desarrollo y validación funcional.
- **Desktop (`desktopMain` - JVM):** Entorno de escritorio para validación rápida de interfaz compartida.
- **iOS (`iosMain`):** Seleccionado de forma consciente y planificada gracias a la disponibilidad de entorno de desarrollo dedicado (**Apple Mac Mini** con Xcode y simuladores de iOS), lo que garantiza la viabilidad técnica real para compilar, firmar e implementar integraciones específicas del ecosistema Apple a futuro.

---

## Elementos Migrados al Módulo Compartido (`commonMain`)

1. **Gestión de Dependencias Multiplataforma:**
   - Migración del catálogo de versiones y configuración Gradle (`build.gradle.kts`) hacia librerías compatibles con Kotlin Multiplatform y Compose Multiplatform.
2. **Modelos de Dominio:**
   - Traslado de las estructuras de datos puras del negocio (`Libro`, `Direccion`, `Resena`, etc.) al código común, desacoplándolas de dependencias exclusivas del SDK de Android.
3. **Componentes Visuales Reutilizables (Compose Multiplatform):**
   - Migración de componentes atómicos y modulares de interfaz (botones, tarjetas de libro, encabezados, etiquetas y elementos del sistema de diseño Material 3) para compartir la identidad visual de **LeeConNos** entre Android, iOS y Desktop.

---

## Decisiones Tecnológicas de Adaptación Multiplataforma

Para lograr independencia total de librerías acopladas exclusivamente a Android/JVM, se tomaron dos decisiones clave de arquitectura:

| Capa | Implementación Nativa (Android) | Adaptación Multiplataforma (KMP) | Justificación Técnica |
| :--- | :--- | :--- | :--- |
| **Cliente HTTP / Red** | Retrofit 2 + OkHttp | **Ktor Client** | Retrofit depende de reflexión en JVM. **Ktor** es nativo de Kotlin y ofrece motores específicos por plataforma (`OkHttp` en Android, `Darwin` en iOS, `CIO` en Desktop) manteniendo una única capa de red compartida. |
| **Navegación** | Jetpack Compose Navigation | **Voyager** | **Voyager** brinda navegación declarativa multiplataforma pura, gestión sencilla de pilas de pantallas (`Navigator`), transiciones y soporte integrado para `ScreenModel` en Android, iOS y Desktop. |
