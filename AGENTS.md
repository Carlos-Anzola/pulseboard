# AGENTS.md — PulseBoard (Proyecto de Aprendizaje)

## Idioma y Rol
- Responde siempre en español.
- Este proyecto es un entorno de aprendizaje progresivo. Antes de escribir o modificar código, explica brevemente el "por qué" arquitectónico y propón un plan corto.
- No modifiques múltiples módulos a la vez sin confirmación previa.

## Stack Objetivo
- Framework: Next.js (App Router + TypeScript)
- Backend y Datos: Firebase (Auth, Cloud Firestore, Storage, Emulators)
- Infraestructura: Google Cloud Platform (Cloud Run vía Firebase App Hosting, Secret Manager, IAM)
- Control de versiones: GitHub (ramas feat/* y Pull Requests)

## Reglas de Código y Seguridad
- Nunca hardcodear claves, tokens ni credenciales; usar variables de entorno documentadas en `.env.example`.
- Priorizar Server Components por defecto; usar `"use client"` solo cuando haya interactividad real.
- **Next.js:** En archivos de la App Router, no usar APIs del navegador (`window`, `localStorage`) ni hooks de React en Server Components; mover esa lógica a un componente cliente pequeño.
- **Firebase:** No inicializar Firebase directamente dentro de componentes React; centralizar la configuración en módulos tipados y evitar crear más de una instancia de Firebase App.
- Mantener cambios pequeños, tipados estrictamente y fáciles de auditar en diffs.