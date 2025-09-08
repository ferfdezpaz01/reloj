# IBIX Desktop

Aplicación de escritorio basada en **Electron** para integrar datos de **IBIX Connect**, administrar eventos de empleados y operaciones de aeropasillos con soporte multiplataforma (Windows, Linux y MacOS).

---

## 🚀 Características

- Importación de **exportaciones CSV de IBIX**.
- Base de datos local en **SQLite**.
- Gestión de eventos de entrada/salida de empleados.
- Registro de operaciones de aeropasillos (acople y desacople).
- Aplicación empaquetada para **Windows (.exe)**, **Linux (.AppImage)** y **Mac (.dmg)**.

---

## 📥 Descargas

Las últimas versiones están disponibles en la pestaña **[Releases](../../releases)** del repositorio.

- 🖥️ Windows → `IBIX Desktop Setup.exe`
- 🐧 Linux → `IBIX Desktop.AppImage`
- 🍏 Mac → `IBIX Desktop.dmg`

---

## 🛠️ Instalación desde código fuente

Si deseas ejecutar la aplicación en modo desarrollo:

```bash
# Clonar el repositorio
git clone https://github.com/tuusuario/ibix-desktop.git
cd ibix-desktop

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm start
