# 📱 Calendario Encuestas App

[![Android Build](https://github.com/Pinonorte-arch/Encuesta-brava/actions/workflows/android-build.yml/badge.svg)](https://github.com/Pinonorte-arch/Encuesta-brava/actions/workflows/android-build.yml)
[![Download APK](https://img.shields.io/github/v/release/Pinonorte-arch/Encuesta-brava?label=Download%20APK&logo=android)](https://github.com/Pinonorte-arch/Encuesta-brava/releases/latest)

Aplicación Android nativa para empresas que combina **calendario de actividades** y **encuestas de satisfacción**.  
Desarrollada en **Kotlin + Android Jetpack (Room, RecyclerView, Material Components)**.

---

## ✨ Funcionalidades principales

- 📅 **Calendario interactivo**
  - Selección de fecha
  - Listado de eventos diarios
  - Agregar, editar y eliminar eventos
  - Validaciones: hora de fin no puede ser anterior a la de inicio

- ⏰ **Gestión de eventos**
  - Horario de inicio y fin con `TimePicker`
  - Persistencia con Room
  - Visualización en lista diaria

- 📤 **Exportar / 📥 Importar**
  - Exportación de eventos a JSON
  - Importación desde archivo JSON
  - Preparado para futuras exportaciones en CSV

- 📝 **Encuestas de satisfacción**
  - Creación de encuestas con preguntas
  - Registro de respuestas de usuarios
  - Datos almacenados en Room

- 🔒 **APK Release firmado**
  - Keystore incluido para pruebas
  - Compatible con GitHub Actions (build en la nube)

---

## 🚀 Instalación

1. Descargá el último APK desde la sección de **Releases** o con el botón:

   [![Download APK](https://img.shields.io/github/v/release/Pinonorte-arch/Encuesta-brava?label=Download%20APK&logo=android)](https://github.com/Pinonorte-arch/Encuesta-brava/releases/latest)

2. Activá en tu dispositivo la opción **Instalar apps de orígenes desconocidos**.
3. Abrí el APK e instalalo.

---

## ⚙️ Compilación local

```bash
# Clonar repositorio
git clone https://github.com/Pinonorte-arch/Encuesta-brava.git
cd Encuesta-brava

# Compilar debug
./gradlew assembleDebug

# Compilar release
./gradlew assembleRelease
```

Los APKs se generan en:
- `app/build/outputs/apk/debug/app-debug.apk`
- `app/build/outputs/apk/release/app-release.apk`

---

## 🛠️ CI/CD en GitHub Actions

Cada push a `main`:
- Compila APK **debug** y **release**.
- Publica automáticamente ambos en la pestaña **Releases**.

Workflow usado: [`.github/workflows/android-build.yml`](.github/workflows/android-build.yml)

---

## 📸 Capturas de ejemplo

Colocá tus capturas reales en `docs/screenshots/` y reemplazá los archivos de ejemplo.

| Calendario | Lista de eventos | Nueva encuesta |
|------------|------------------|----------------|
| ![Calendario](docs/screenshots/calendar.png) | ![Eventos](docs/screenshots/event_list.png) | ![Encuesta](docs/screenshots/survey.png) |

---

## 📄 Licencia

MIT
