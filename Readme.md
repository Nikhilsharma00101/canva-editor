# Canvas Editor

**Pure React (Vite) + Fabric.js + Firebase Firestore**

> lightweight, fast, client-first canvas editor.

---

## Project Summary

This project (`canvas-editor`) is a simple, fast canvas editor built with Vite + React, using **Fabric.js** for canvas manipulation and **Firebase Firestore** as the backend database. Routing will be handled with `react-router-dom` (for routes like `/canvas/:id`) and icons via `react-icons`.


* Use **Vite + React** .
* Use **Fabric.js** for rich canvas features (drawing, objects, export).
* Use **Firebase Firestore** as the primary datastore for saving canvas state.
* Use **react-router-dom** for routing (`/canvas/:id`).

---

## Tech stack

* React (Vite)
* Fabric.js
* Firebase (Firestore)
* react-router-dom
* react-icons

---

## What we’ve done so far

1. Decided on architecture: pure client-side React app (Vite).
2. Created the Vite project scaffold.
3. Installed core dependencies.

---

## Quickstart (PowerShell)

Run these commands in PowerShell — exact steps executed up to this point:

```ps
# 1. Create the project using Vite
npm create vite@latest canvas-editor -- --template react

# When prompted:
# Project name: canvas-editor
# Framework: React
# Variant: JavaScript

# 2. Move into project folder
cd canvas-editor

# 3. Install dependencies
npm install firebase fabric react-router-dom react-icons
```

---

## Why these packages?

* `firebase` → Firestore database to store and sync canvas documents.
* `fabric` → Canvas library that provides object model, selection, transforms, serialization, and export tools.
* `react-router-dom` → SPA routing for canvas pages like `/canvas/:id`.
* `react-icons` → Lightweight icon set for toolbar buttons.

---

## Useful commands

```ps
# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```




