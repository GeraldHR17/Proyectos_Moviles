[English](README.md) | **Español**

# Proyectos móviles (Android)

Proyectos académicos de desarrollo de aplicaciones móviles Android, escritos en **Kotlin** con **Jetpack Compose**, desarrollados durante la carrera de Ingeniería en Sistemas de Información en la Universidad Nacional de Costa Rica.

## Proyectos

### 1. Presupuesto (`Proyecto_1_presupuesto`)

App para llevar el control de movimientos de un presupuesto personal.

- Registro de movimientos con su balance.
- Captura de fotos con la cámara y uso de la ubicación del dispositivo, con visualización en mapa (Google Maps).
- Datos y archivos en **Firebase** (Realtime Database y Storage).
- Arquitectura **MVVM**: pantallas en Compose, ViewModel con estado de UI y repositorio de datos.

### 2. WikiBúsqueda (`Proyecto_2_wikibusqueda`)

Buscador de artículos de la Wikipedia en español.

- Consulta de la API REST de Wikipedia con **Retrofit** y **OkHttp**.
- Vista de detalle del artículo, lista de favoritos e historial de consultas guardados localmente con **Room**.
- Navegación con Navigation Compose y animación de bienvenida con **Lottie**.
- Arquitectura **MVVM** (ViewModel, repositorio y estados de UI).

**Demo**

Búsqueda, detalle de artículo y favoritos.

<video src="https://github.com/user-attachments/assets/596c3ca6-8562-4cd8-8018-6c27f5fc9e70" width="280" controls muted></video>

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Lenguaje | Kotlin |
| Interfaz | Jetpack Compose, Material 3, Navigation Compose, Coil, Lottie |
| Datos | Room (local), Firebase (remoto), Retrofit y OkHttp (API REST) |
| Otros | Google Maps y servicios de ubicación, Gradle (Kotlin DSL) |

## Cómo ejecutarlos

1. Abrir la carpeta de cada proyecto con **Android Studio**.
2. Esperar la sincronización de Gradle y ejecutar en un emulador o dispositivo con Android 7.0 (API 24) o superior.
3. El proyecto de Presupuesto usa Firebase y Google Maps, por lo que puede requerir configurar tus propias credenciales para esos servicios.

## Autor

Gerald Huertas Rodríguez - [LinkedIn](https://www.linkedin.com/in/gerald-huertas-249412344)
