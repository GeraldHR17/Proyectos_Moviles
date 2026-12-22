**English** | [Español](README.es.md)

# Mobile projects (Android)

Academic Android app development projects written in **Kotlin** with **Jetpack Compose**, developed during my Information Systems Engineering degree at the Universidad Nacional de Costa Rica.

## Projects

### 1. Budget tracker (`Proyecto_1_presupuesto`)

An app to keep track of personal budget transactions.

- Transaction logging with a running balance.
- Photo capture with the camera and use of the device location, displayed on a map (Google Maps).
- Data and files in **Firebase** (Realtime Database and Storage).
- **MVVM** architecture: Compose screens, a ViewModel holding the UI state and a data repository.

### 2. WikiBúsqueda (`Proyecto_2_wikibusqueda`)

A search app for Spanish-language Wikipedia articles.

- Queries the Wikipedia REST API with **Retrofit** and **OkHttp**.
- Article detail view, favorites list and search history stored locally with **Room**.
- Navigation with Navigation Compose and a welcome animation with **Lottie**.
- **MVVM** architecture (ViewModel, repository and UI states).

**Demo**

Search, article detail and favorites (interface in Spanish).

<video src="https://github.com/user-attachments/assets/596c3ca6-8562-4cd8-8018-6c27f5fc9e70" width="280" controls muted></video>

## Technologies

| Area | Tools |
| --- | --- |
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose, Coil, Lottie |
| Data | Room (local), Firebase (remote), Retrofit and OkHttp (REST API) |
| Other | Google Maps and location services, Gradle (Kotlin DSL) |

## How to run them

1. Open each project's folder with **Android Studio**.
2. Wait for the Gradle sync and run on an emulator or device with Android 7.0 (API 24) or higher.
3. The Budget project uses Firebase and Google Maps, so you may need to set up your own credentials for those services.

## Author

Gerald Huertas Rodríguez - [LinkedIn](https://www.linkedin.com/in/gerald-huertas-249412344)
