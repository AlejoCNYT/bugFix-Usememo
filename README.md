# Bugfix: Memoize Employee Sorting with `useMemo` — ADA Hooks Intermediate  
# Corrección: Memorizar el orden de empleados con `useMemo` — ADA Hooks Intermedio

> **EN**: This repository contains a small React app used in the ADA School *Hooks Intermediate* micro‑course.  
> The goal of this lab is to **prevent unnecessary recomputation** of the employee list ordering when toggling the theme (light/dark) by using **`useMemo`**.  
>
> **ES**: Este repositorio contiene una pequeña app de React usada en el microcurso *Hooks Intermedio* de ADA School.  
> El objetivo del laboratorio es **evitar recomputaciones innecesarias** del orden de la lista de empleados al alternar el tema (claro/oscuro) usando **`useMemo`**.

---

## ✅ Outcome / Resultado
**EN**: After the fix, clicking the theme toggle **must not** re-run the sorting logic. Tests (`npm run ada-test`) should pass.  
**ES**: Tras el arreglo, al alternar el tema **no** debe volver a ejecutarse la lógica de ordenamiento. Las pruebas (`npm run ada-test`) deben pasar.

---

## 📦 Prerequisites / Prerrequisitos
- Node.js (LTS recommended) & npm  
- Git  
- VS Code (recommended)  
- ADA client binary for your OS (`ada-client.exe` on Windows, `./ada-client` on macOS, `./ada-client-linux` on Linux)

---

## 🚀 Setup / Configuración

### 1) Clone the base repo / Clonar el repositorio base
```bash
# Linux / macOS (Terminal) — Windows (Git Bash)
cd "$HOME/Downloads"
git clone https://github.com/ada-school/assignments-micro-course-hooks-intermediate.git
cd assignments-micro-course-hooks-intermediate

# Fix Windows "dubious ownership" if needed / Arreglar "dubious ownership" en Windows si aparece
git config --global --add safe.directory "$PWD"

# Switch to the lab branch / Cambiar a la rama del lab
git checkout useMemo
```

### 2) Install & run the app / Instalar y correr la app
```bash
# Windows (PowerShell) / macOS / Linux
npm install
npm run dev
# Open the URL printed by Vite / Abre la URL que imprime Vite
```

### 3) Start assignment with ADA client / Iniciar asignación con ADA client
```powershell
# Windows (PowerShell)
Unblock-File .\ada-client.exe
.\ada-client.exe start https://eci.learn.ada-school.org/cohorts/6899f26ac3afb25ec7ead6ca/assignments/66bd6e6f20f6021890af1a7b
```

macOS:
```bash
./ada-client start https://eci.learn.ada-school.org/cohorts/6899f26ac3afb25ec7ead6ca/assignments/66bd6e6f20f6021890af1a7b
```
Linux:
```bash
./ada-client-linux start https://eci.learn.ada-school.org/cohorts/6899f26ac3afb25ec7ead6ca/assignments/66bd6e6f20f6021890af1a7b
```

---

## 🛠️ The Fix (useMemo) / El Arreglo (useMemo)

> **EN**: Keep the **same variable name** used to hold the sorted employee list (tests depend on it). Ensure the callback **returns** the array and that dependencies are exactly `[employees, order]`. Avoid mutating state: sort a **copy** of the array.  
>
> **ES**: Mantén el **mismo nombre de la variable** que guarda la lista ordenada (los tests dependen de esto). Asegúrate de que el callback **retorne** el arreglo y que las dependencias sean exactamente `[employees, order]`. Evita mutar el estado: ordena una **copia** del arreglo.

**Before / Antes (`src/App.jsx`):**
```jsx
import { useEffect, useState } from 'react'
// ...
const sortedEmployees = sortEmployeesBySalary(employees, order)
```

**After / Después (`src/App.jsx`):**
```jsx
import { useEffect, useState, useMemo } from 'react'
// ...
const sortedEmployees = useMemo(() => {
  // Important: do not mutate state; create a shallow copy before sorting
  // Importante: no mutar el estado; crea una copia antes de ordenar
  return sortEmployeesBySalary([...employees], order)
}, [employees, order])
```

Common pitfalls / Errores comunes:
- ❌ Missing `return` inside `useMemo` callback / Falta `return` dentro del callback.
- ❌ Changing the variable name used by tests / Cambiar el nombre de la variable que usan los tests.
- ❌ Including theme in dependencies / Incluir el tema en las dependencias.
- ❌ Sorting the original `employees` (mutates state) / Ordenar `employees` original (muta el estado).

---

## 🧪 Run tests / Ejecutar pruebas
```bash
npm run ada-test
```
**Expected / Esperado:** logs “Ordenando empleados...” appear only when `employees` or `order` changes; tests pass ✅.

---

## 📤 Submit to ADA / Enviar a ADA

Windows (PowerShell):
```powershell
.\ada-client.exe submit https://eci.learn.ada-school.org/cohorts/6899f26ac3afb25ec7ead6ca/assignments/66bd6e6f20f6021890af1a7b
```

macOS:
```bash
./ada-client submit https://eci.learn.ada-school.org/cohorts/6899f26ac3afb25ec7ead6ca/assignments/66bd6e6f20f6021890af1a7b
```

Linux:
```bash
./ada-client-linux submit https://eci.learn.ada-school.org/cohorts/6899f26ac3afb25ec7ead6ca/assignments/66bd6e6f20f6021890af1a7b
```

---

## 🌿 Push to your GitHub repo / Subir a tu repo de GitHub

**Option A — Keep branch** / **Opción A — Mantener rama:**
```bash
git checkout -b bugfix/useMemo-memoize-employee-sorting
git add -A
git commit -m "fix(useMemo): memoize employees ordering and avoid in-place sort"
git remote remove origin 2>/dev/null || true
git remote add origin https://github.com/AlejoCNYT/bugFix-Usememo.git
git push -u origin HEAD
```

**Option B — Push to main** / **Opción B — Subir a main:**
```bash
git checkout -B main
git add -A
git commit -m "chore: baseline + useMemo bugfix"
git remote remove origin 2>/dev/null || true
git remote add origin https://github.com/AlejoCNYT/bugFix-Usememo.git
git push -u origin main
```

> If GitHub returns “repository not found”, create it first in your account (public or private).  
> Si GitHub devuelve “repository not found”, créalo primero en tu cuenta (público o privado).

---

## 🩺 Troubleshooting

- **Deprecation warnings**: harmless for the lab; prefer Node LTS.  
  **Advertencias de deprecación**: inofensivas para el lab; usa Node LTS.

- **Node version issues / Problemas con Node**:  
  Windows (nvm-windows):
  ```powershell
  nvm install 20.17.0
  nvm use 20.17.0
  node -v
  ```

- **Vite cache / Caché de Vite**:
  ```powershell
  Remove-Item .\.vite, .\node_modules\.vite -Recurse -Force -ErrorAction SilentlyContinue
  npm run dev
  ```

- **Windows execution policy / Política de ejecución**:
  ```powershell
  Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
  Unblock-File .\ada-client.exe
  ```

- **Git “dubious ownership”**:
  ```bash
  git config --global --add safe.directory "$PWD"
  ```

---

## 📄 License
This work is for educational purposes within ADA School’s micro‑course.  
Este trabajo es para fines educativos dentro del microcurso de ADA School.

---

## 🙌 Credits / Créditos
- ADA School — Hooks Intermediate
- Student solution: bugfix with `useMemo` and non‑mutating sort
