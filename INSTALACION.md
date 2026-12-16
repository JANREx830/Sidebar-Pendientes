# Guía General de Instalación — SideTask Pro

Esta guía explica todo lo necesario para instalar y poner en marcha **SideTask Pro** en cualquier computadora con **Windows** o **macOS**.

---

## Elige tu sistema operativo

- **Windows (comandos paso a paso)**: ver [WINDOWS.md](./WINDOWS.md)
- **macOS (comandos paso a paso)**: ver [MACOS.md](./MACOS.md)
- **Documentación completa y funciones**: ver [README.md](./README.md)

---

## 1. Requisitos previos

Antes de empezar, asegúrate de contar con:

1. **Node.js (versión LTS, v18 o superior)** — incluye `npm`, que es el gestor que descarga Electron y las librerías del proyecto.
   - Descarga oficial: [https://nodejs.org](https://nodejs.org)
2. **Conexión a internet**:
   - Necesaria la primera vez para ejecutar `npm install` (descarga Electron).
   - Necesaria al usar la barra, ya que los estilos e iconos (Tailwind CSS, Font Awesome y Google Fonts) se cargan desde CDN.
3. **La carpeta del proyecto (`Sidebar-Pendientes`)**:
   - Ya sea descargada en `.zip` y descomprimida, o clonada con Git.

---

## 2. Resumen rápido del proceso (3 pasos)

El proceso es el mismo en ambos sistemas operativos:

1. **Instalar Node.js LTS** (solo una vez por computadora).
2. **Instalar las librerías del proyecto** dentro de la carpeta `Sidebar-Pendientes`:
   ```bash
   npm install
   ```
3. **Abrir SideTask Pro**:
   - En **Windows**: doble clic en `Iniciar_SideTask_Pro.bat` (o ejecutar `npm start`).
   - En **macOS**: doble clic en `Iniciar_SideTask_Pro.command` (o ejecutar `npm start`).

---

## 3. Cómo verificar que Node.js y npm están instalados

Abre una terminal (PowerShell en Windows o Terminal en macOS) y ejecuta:

```bash
node -v
npm -v
```

Si ambos comandos muestran un número de versión (por ejemplo `v20.18.0` y `10.8.2`), ya estás listo para continuar con `npm install`.

---

## 4. Cómo actualizar el proyecto (si usas Git)

Si descargaste el proyecto con Git y quieres obtener la última versión:

```bash
git pull origin main
npm install
```

> En macOS, el archivo `Iniciar_SideTask_Pro.command` intenta ejecutar `git pull origin main --ff-only` automáticamente cada vez que lo abres.

---

## 5. (Opcional) Generar un instalador para usuarios sin Node.js

Si quieres compartir la barra como una aplicación instalable (`.exe` en Windows o `.dmg` en macOS) para que otras personas no tengan que instalar Node.js:

1. Instala `electron-builder` como dependencia de desarrollo:
   ```bash
   npm install -D electron-builder
   ```
2. Compila según tu sistema operativo:
   - **Windows** (genera instalador NSIS y versión portable):
     ```bash
     npm run build:win
     ```
   - **macOS** (genera `.dmg` y `.zip` para Intel y Apple Silicon):
     ```bash
     npm run build:mac
     ```
3. Los archivos compilados aparecerán dentro de la carpeta `dist/`.

---

## 6. Almacenamiento de datos

Cada computadora guarda sus pendientes y configuración de manera local e independiente en `sidetask-data.json`:

- **Windows**: `%APPDATA%\sidetask-pro\sidetask-data.json`
- **macOS**: `~/Library/Application Support/sidetask-pro/sidetask-data.json`
