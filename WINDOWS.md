# Instalación y Comandos en Windows — SideTask Pro

Guía paso a paso con todos los comandos necesarios para instalar y ejecutar **SideTask Pro** en **Windows 10 / 11**.

---

## Paso 1: Verificar si tienes Node.js instalado

Abre **PowerShell** o **Símbolo del sistema (CMD)** y ejecuta:

```powershell
node -v
npm -v
```

- Si aparecen números de versión (por ejemplo `v20.x.x`), pasa directo al **Paso 3**.
- Si aparece un error diciendo que el comando no se reconoce, sigue el **Paso 2**.

---

## Paso 2: Instalar Node.js (solo la primera vez)

Elige una de estas dos opciones:

### Opción A: Con comando (PowerShell)
```powershell
winget install OpenJS.NodeJS.LTS
```

### Opción B: Instalador gráfico
1. Entra a [https://nodejs.org](https://nodejs.org) y descarga la versión **LTS**.
2. Ejecuta el instalador dejando todas las opciones por defecto.

> **Importante**: al terminar de instalar Node.js, **cierra y vuelve a abrir PowerShell/CMD** para que Windows reconozca `node` y `npm`.

---

## Paso 3: Entrar a la carpeta del proyecto e instalar librerías

Abre **PowerShell** o **CMD** y muévete a la carpeta donde guardaste `Sidebar-Pendientes` (ajusta la ruta si la pusiste en otro lugar):

```powershell
cd "$env:USERPROFILE\Downloads\Sidebar-Pendientes"
```

Instala las dependencias del proyecto (descarga **Electron** y crea la carpeta `node_modules`):

```powershell
npm install
```

> Solo necesitas ejecutar `npm install` la primera vez (o cuando se actualice `package.json`).

---

## Paso 4: Iniciar SideTask Pro

Una vez terminado `npm install`, puedes abrir la barra de dos formas:

### Forma 1 (recomendada): Acceso directo
Haz **doble clic** en el archivo:
```text
Iniciar_SideTask_Pro.bat
```

### Forma 2: Desde terminal
```powershell
npm start
```

---

## Atajos de teclado en Windows

| Atajo | Acción |
| :--- | :--- |
| `Ctrl + Shift + D` | Capturar portapapeles desde cualquier aplicación y guardar pendiente |
| `Ctrl + Shift + V` | Alternativa para capturar portapapeles desde cualquier aplicación |
| `Ctrl + V` | Pegar y guardar pendiente directamente con la barra enfocada |
| `Alt + F4` | Cerrar completamente la aplicación (también desde el icono de la bandeja) |

---

## Comandos útiles en Windows

### Ver dónde se guardan tus pendientes y ajustes
Abre la carpeta de datos locales directamente en el Explorador:
```powershell
explorer "$env:APPDATA\sidetask-pro"
```
El archivo con tus tareas y configuración es `sidetask-data.json`.

### Actualizar el proyecto (si lo clonaste con Git)
```powershell
git pull origin main
npm install
```

### Reinstalar dependencias desde cero (si algo falla)
```powershell
Remove-Item -Recurse -Force node_modules
npm install
```

### (Opcional) Generar instalador `.exe` y versión portable
```powershell
npm install -D electron-builder
npm run build:win
```
Los ejecutables se crearán en la carpeta `dist\`.

---

## Solución de problemas en Windows

- **`Iniciar_SideTask_Pro.bat` abre una ventana negra y se cierra sin iniciar la barra**:
  - Significa que aún no se instaló Electron. Abre PowerShell en la carpeta del proyecto y ejecuta `npm install`.
- **Error `npm.ps1 cannot be loaded because running scripts is disabled` en PowerShell**:
  - Ejecuta en PowerShell:
    ```powershell
    Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
    ```
  - O usa **Símbolo del sistema (CMD)** en lugar de PowerShell.
- **`node` o `npm` no se reconoce después de instalar Node.js**:
  - Cierra todas las ventanas de PowerShell/CMD y ábrelas de nuevo (o reinicia sesión en Windows).
