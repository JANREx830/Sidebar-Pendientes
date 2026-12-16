# Instalación y Comandos en macOS — SideTask Pro

Guía paso a paso con todos los comandos necesarios para instalar y ejecutar **SideTask Pro** en **macOS** (Apple Silicon M1/M2/M3/M4 e Intel).

---

## Paso 1: Verificar si tienes Node.js instalado

Abre la aplicación **Terminal** (`Cmd ⌘ + Espacio`, escribe `Terminal` y presiona Enter) y ejecuta:

```bash
node -v
npm -v
```

- Si aparecen números de versión (por ejemplo `v20.x.x`), pasa directo al **Paso 3**.
- Si aparece `command not found`, sigue el **Paso 2**.

---

## Paso 2: Instalar Node.js (solo la primera vez)

Elige cualquiera de estas opciones:

### Opción A: Instalador oficial (`.pkg`) — la más sencilla
1. Entra a [https://nodejs.org](https://nodejs.org) y descarga la versión **LTS** para macOS.
2. Abre el archivo `.pkg` y sigue el asistente de instalación.

### Opción B: Con Homebrew
```bash
brew install node
```

### Opción C: Con NVM
```bash
nvm install --lts
nvm use --lts
```

> Al terminar, cierra y vuelve a abrir **Terminal** y verifica con `node -v` y `npm -v`.

---

## Paso 3: Entrar a la carpeta del proyecto y preparar permisos

En **Terminal**, entra a la carpeta donde guardaste `Sidebar-Pendientes` (ajusta la ruta si la pusiste en otro lugar):

```bash
cd ~/Downloads/Sidebar-Pendientes
```

Quita la cuarentena de macOS (Gatekeeper) y da permisos de ejecución al lanzador (solo es necesario la primera vez):

```bash
xattr -cr .
chmod +x Iniciar_SideTask_Pro.command
```

---

## Paso 4: Instalar librerías e iniciar SideTask Pro

### Forma 1 (recomendada): Lanzador automático con doble clic
Haz **doble clic** en el archivo:
```text
Iniciar_SideTask_Pro.command
```

Este archivo realiza todo automáticamente:
- Detecta Node.js (Homebrew, NVM o instalador `.pkg`).
- Cierra instancias anteriores si estaban abiertas.
- Verifica actualizaciones si la carpeta usa Git.
- Ejecuta `npm install` automáticamente si aún no existe `node_modules`.
- Abre **SideTask Pro** en segundo plano y cierra la ventana de Terminal.

### Forma 2: Manual desde Terminal
```bash
npm install
npm start
```

---

## Atajos de teclado en macOS

| Atajo | Acción |
| :--- | :--- |
| `Cmd ⌘ + Shift + D` | Capturar portapapeles desde cualquier aplicación y guardar pendiente |
| `Cmd ⌘ + Shift + V` | Alternativa para capturar portapapeles desde cualquier aplicación |
| `Cmd ⌘ + V` | Pegar y guardar pendiente directamente con la barra enfocada |
| `Cmd ⌘ + Q` | Salir completamente de SideTask Pro (también desde la barra de menú superior) |

---

## Comandos útiles en macOS

### Abrir la carpeta donde se guardan tus pendientes y ajustes
```bash
open "$HOME/Library/Application Support/sidetask-pro"
```
El archivo con tus tareas y configuración es `sidetask-data.json`.

### Actualizar el proyecto (si lo clonaste con Git)
```bash
git pull origin main
npm install
```

### Reinstalar dependencias desde cero (si algo falla)
```bash
rm -rf node_modules
npm install
```

### (Opcional) Generar instalador `.dmg` y `.zip` para Mac
```bash
npm install -D electron-builder
npm run build:mac
```
Los archivos compilados aparecerán en la carpeta `dist/`.

---

## Solución de problemas en macOS

- **Aviso: "No se puede abrir `Iniciar_SideTask_Pro.command` porque proviene de un desarrollador no identificado"**:
  - Haz **clic derecho** (o `Control + clic`) sobre `Iniciar_SideTask_Pro.command` → **Abrir** → **Abrir**.
  - O ejecuta en Terminal dentro de la carpeta del proyecto:
    ```bash
    xattr -cr .
    chmod +x Iniciar_SideTask_Pro.command
    ```
- **Error: `npm: command not found` o `node: command not found`**:
  - Instala Node.js LTS (Paso 2) y vuelve a abrir `Iniciar_SideTask_Pro.command`.
- **La barra no aparece al abrirla**:
  - Revisa el icono de **SideTask Pro** en la barra de menú superior (junto al reloj/Wi-Fi) y haz clic para mostrar la ventana.
