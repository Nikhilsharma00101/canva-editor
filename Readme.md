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

## Quickstart 

Run these commands in PowerShell — exact steps executed up to this point:

```
# 1. Create the project using Vite
npm create vite@latest canvas-editor -- --template react

# When prompted:
# Project name: canvas-editor
# Framework: React
# Variant: Typescript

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

```
# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```


