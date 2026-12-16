# Sports Center Management System

**English** · [Español](README.es.md)

Java Swing desktop app that manages athletes, coaches and training sessions for a sports center. Its technical focus is a **file-based persistence layer** (`ManejoArchivo.java`) that implements full CRUD over plain-text files instead of a relational database.

## Features

| Module | What it does | Persistence |
|---|---|---|
| Sessions | Schedule training sessions (date, time, coach, specialty) and delete them | `sesiones.txt` |
| Athletes | Add, edit and remove athletes (ID number, name, phone, sport/injury) | `deportistas.txt` |
| Views | Tables of athletes, coaches and scheduled sessions | Read into `JTable` via `DefaultTableModel` |
| Reset | Delete and regenerate the data files to restore the initial state | All `.txt` files |

Records are located by key fields (for example, the ID number) to update or delete specific lines.

## Tech stack

Java · Swing (multiple `JFrame` windows) · `java.io` (`BufferedReader`, `PrintWriter`, `File`) · Apache NetBeans

## Getting started

Clone the repository, open it in Apache NetBeans (main class: `CentroDeportivo.java`), then build and run.

## Project structure

```
CentroDeportivo.java          # main window
ManejoArchivo.java            # file-based CRUD layer
NuevaSesion / EliminarSesion / SesionesProgramadas   # session screens
VerDeportistas / ModificarDeportistas                # athlete screens
Reiniciar.java                # data reset
*.txt                         # data files
```

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- María Fernanda Viloria Zapata
- Katherin Barrera López
