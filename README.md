# SideTask Pro — Sidebar de Pendientes

**SideTask Pro** es una barra lateral flotante y translúcida construida con **Electron** para capturar, organizar y dar seguimiento a pendientes (por ejemplo, de WhatsApp, correo o notas rápidas) en **Windows** y **macOS**.

> **Guías rápidas de instalación:**
> - [INSTALACION.md](./INSTALACION.md) — Resumen general de instalación y requisitos
> - [WINDOWS.md](./WINDOWS.md) — Comandos paso a paso para Windows
> - [MACOS.md](./MACOS.md) — Comandos paso a paso para macOS

---

## 1. Requisitos previos

Antes de usar la barra en cualquier computadora (Windows o Mac), necesitas instalar **Node.js** (incluye `npm`).

### En Windows
1. Descarga e instala **Node.js LTS** (v18 o superior) desde [https://nodejs.org](https://nodejs.org).
   - Alternativa desde PowerShell:
     ```powershell
     winget install OpenJS.NodeJS.LTS
     ```
2. Reinicia la terminal y verifica la instalación:
   ```powershell
   node -v
   npm -v
   ```

### En macOS
Elige cualquiera de estas opciones para instalar **Node.js LTS** (v18 o superior):
- **Instalador oficial (`.pkg`)**: descárgalo desde [https://nodejs.org](https://nodejs.org).
- **Con Homebrew**:
  ```bash
  brew install node
  ```
- **Con NVM**:
  ```bash
  nvm install --lts
  ```
> El lanzador `Iniciar_SideTask_Pro.command` detecta automáticamente Node.js instalado por **Homebrew** (Apple Silicon e Intel), **NVM** o el **instalador oficial `.pkg`**.

---

## 2. Instalación de librerías y ejecución

La aplicación utiliza **Electron** (`^33.2.0`) como dependencia principal (`devDependencies` en `package.json`). Además, la interfaz carga estilos e iconos desde CDN (Tailwind CSS, Font Awesome y Google Fonts), por lo que requiere conexión a internet para mostrar correctamente estilos e iconos.

### En Windows
1. Abre **PowerShell** o **Símbolo del sistema (CMD)** dentro de la carpeta del proyecto (`Sidebar-Pendientes`).
2. Instala las dependencias (solo es necesario la primera vez o cuando cambie `package.json`):
   ```powershell
   npm install
   ```
3. Inicia la aplicación de cualquiera de estas formas:
   - **Acceso directo**: haz doble clic en `Iniciar_SideTask_Pro.bat`.
   - **Desde terminal**:
     ```powershell
     npm start
     ```

### En macOS
1. Abre **Terminal** en la carpeta del proyecto y otorga permisos de ejecución al lanzador (solo la primera vez):
   ```bash
   chmod +x Iniciar_SideTask_Pro.command
   ```
2. Haz doble clic en `Iniciar_SideTask_Pro.command`. Este script automáticamente:
   - Quita la cuarentena de Gatekeeper (`xattr -cr .`).
   - Cierra instancias previas en segundo plano.
   - Si la carpeta es un repositorio Git, verifica actualizaciones (`git pull origin main --ff-only`).
   - Si no existe `node_modules`, ejecuta `npm install` automáticamente.
   - Abre **SideTask Pro** en segundo plano y cierra la ventana de Terminal.
3. **Alternativa manual desde Terminal**:
   ```bash
   npm install
   npm start
   ```

---

## 3. Funcionalidades principales

### Captura rápida de pendientes
- **Atajos globales** (funcionan incluso con la barra en segundo plano):
  - **Windows**: `Ctrl + Shift + D` o `Ctrl + Shift + V`
  - **macOS**: `Cmd ⌘ + Shift + D` o `Cmd ⌘ + Shift + V`
- **Pegado directo en la barra**: haz clic en la barra y presiona `Ctrl + V` (Windows) / `Cmd ⌘ + V` (macOS), o pulsa el botón **Pegar**.
- **Arrastrar y soltar (Drag & Drop)**: selecciona un mensaje desde WhatsApp Desktop/Web, navegador u otra app y arrástralo directamente sobre la barra.
- **Captura manual (`+`)**: abre el formulario para escribir autor, área/opción, mensaje y urgencia.

### Clasificación automática y regla de las 6:00 PM
- **Detección de formato WhatsApp**: extrae automáticamente **fecha/hora**, **autor** y **mensaje** de formatos como `[hora, fecha] Autor: mensaje`, `dd/mm/aaaa, hora - Autor: mensaje` o `Autor: mensaje`.
- **Clasificación por área**: asigna automáticamente el área según palabras clave (por ejemplo `Sistemas`, `Clientes` o cualquier área personalizada que hayas creado).
- **Regla de las 6:00 PM (18:00 hrs)**:
  - Los pendientes nuevos inician con indicador **Amarillo (Normal / Media)**.
  - Si un pendiente no resuelto supera las **6:00 PM (18:00 hrs)** (por hora del mensaje, hora actual o cambio de día), escala automáticamente a **Urgente / Rojo (Alta)**.

### Movimiento, orientación y tamaño
- **Modo expandido y modo cápsula colapsada**: puedes encoger la barra a un riel compacto con contadores y accesos rápidos.
- **Orientación adaptativa**:
  - Arrastra la barra hacia el borde **superior o inferior** para cambiarla automáticamente a modo **Horizontal**.
  - Arrástrala hacia la **izquierda o derecha** para cambiarla a modo **Vertical**.
  - También puedes alternar manualmente con el botón de giro.
- **Redimensionable**: arrastra los bordes/esquinas en modo expandido o el tirador final en modo colapsado. La posición y el tamaño se guardan automáticamente.
- **Flotante sobre otras ventanas**: permanece visible encima de tus aplicaciones (en macOS también se muestra en todos los escritorios y pantallas completas).

### Gestión de tareas, personalización y exportación
- **Estados con 1 clic**: `Pendiente` → `En Proceso` → `Resuelto`.
- **Edición y notas**: cada tarjeta permite editar texto, autor, fecha/hora, área y urgencia, además de agregar notas de seguimiento (`+Nota`).
- **Áreas / Opciones personalizadas**: agrega, renombra o elimina categorías desde el botón de etiquetas o desde Ajustes (por defecto incluye `Refacciones` y `Sistemas`).
- **Personalización visual**: cambia el color de acento (presets o selector libre), la opacidad del fondo (`15%`–`98%`) y el efecto blur (`0px`–`32px`).
- **Exportar a Excel**: el botón **Exportar Excel** genera un archivo `.csv` compatible con Excel (`Reporte_SideTask_AAAA-MM-DD.csv`).
- **Bandeja del sistema (Tray / Barra de menú)**: al pulsar `×` la barra se oculta sin cerrarse. Haz clic en el icono de la bandeja para mostrarla/ocultarla o haz clic derecho para capturar el portapapeles o salir (`Alt + F4` en Windows / `Cmd + Q` en macOS).

---

## 4. Dónde se guardan los datos

Cada computadora guarda sus pendientes y configuración de forma independiente en un archivo JSON local (`sidetask-data.json`):

- **Windows**:
  ```text
  %APPDATA%\sidetask-pro\sidetask-data.json
  ```
- **macOS**:
  ```text
  ~/Library/Application Support/sidetask-pro/sidetask-data.json
  ```

> **Opcional (IA con Gemini)**: el parser (`src/renderer/js/parser.js`) soporta el campo `geminiApiKey` dentro de `settings` en `sidetask-data.json` para mejorar la extracción de autor, mensaje y área usando la API de Gemini. Si se deja vacío, funciona 100% con el parser local.

---

## 5. Scripts disponibles (`package.json`)

| Comando | Descripción |
| :--- | :--- |
| `npm start` | Inicia SideTask Pro en modo desarrollo/local con Electron. |
| `npm run pack` | Empaqueta la app sin generar instalador (`electron-builder --dir`). |
| `npm run dist` | Genera los paquetes de distribución para la plataforma actual. |
| `npm run build:win` | Genera instalador NSIS y versión portable para Windows. |
| `npm run build:mac` | Genera `.dmg` y `.zip` para macOS (`x64` y `arm64`). |

> **Nota**: los archivos generados (`Setup .exe`, portable `.exe`, `.dmg`, `.zip`) se guardan en la carpeta `dist/` (ignorada en Git).

---

## 6. Estructura del proyecto

```text
Sidebar-Pendientes/
├── assets/
│   ├── icon.png                     # Icono principal de la app
│   └── tray-icon.png                # Icono de la bandeja del sistema
├── src/
│   ├── main/
│   │   ├── index.js                 # Punto de entrada de Electron y menú macOS
│   │   ├── window.js                # Ventana flotante, arrastre, orientación y tamaño
│   │   ├── tray.js                  # Icono y menú en bandeja del sistema
│   │   ├── shortcuts.js             # Atajos globales de captura del portapapeles
│   │   ├── ipc.js                   # Comunicación IPC entre Main y Renderer
│   │   └── storage.js               # Lectura/escritura de sidetask-data.json
│   ├── preload/
│   │   └── index.js                 # Puente seguro (contextBridge -> window.electronAPI)
│   └── renderer/
│       ├── index.html               # Interfaz principal (modo riel y expandido)
│       ├── css/style.css            # Estilos y variables de opacidad/blur/acento
│       └── js/
│           ├── state.js             # Estado global en memoria
│           ├── parser.js            # Parser de WhatsApp, regla 6 PM y soporte Gemini
│           ├── taskManager.js       # Renderizado, edición, filtros y exportación CSV
│           ├── settingsUI.js        # Colores, opacidad, blur, orientación y áreas
│           └── app.js               # Orquestador de eventos, pegado y Drag & Drop
├── Iniciar_SideTask_Pro.bat         # Lanzador rápido para Windows
├── Iniciar_SideTask_Pro.command     # Lanzador rápido para macOS
├── package.json                     # Configuración y dependencias del proyecto
└── README.md                        # Esta documentación
```

---

## 7. Solución de problemas frecuentes

- **En Windows, `Iniciar_SideTask_Pro.bat` se cierra sin abrir nada**:
  - Asegúrate de haber ejecutado `npm install` dentro de la carpeta del proyecto para que exista `node_modules\electron\dist\electron.exe`.
- **En macOS aparece "No se puede abrir porque proviene de un desarrollador no identificado"**:
  - Haz clic derecho sobre `Iniciar_SideTask_Pro.command` → **Abrir**, o ejecuta en Terminal:
    ```bash
    xattr -cr .
    chmod +x Iniciar_SideTask_Pro.command
    ```
- **En macOS el script dice que `npm` o `node` no se encuentra**:
  - Instala Node.js LTS (desde nodejs.org o `brew install node`) y vuelve a abrir `Iniciar_SideTask_Pro.command`.
- **Los estilos o iconos no se ven bien**:
  - Verifica tu conexión a internet, ya que la interfaz carga Tailwind CSS, Font Awesome y Google Fonts desde CDN.
