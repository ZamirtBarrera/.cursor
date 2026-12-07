---
name: qa-fix-v2
description: >-
  Inspecciona el código recién refactorizado en PymesPlus_V2.1_Front, ejecuta
  chequeos de TypeScript, audita bugs contra el .md de auditoría y aplica
  correcciones automáticas. Use when the user asks for QA, debugging, parity
  checks, or fixes after a V2.1 refactor.
---

# QA & Depuración Autónoma en V2.1

## Aislamiento Estricto

- **Solo lee:** `docs/audits/[modulo]-audit.md` y archivos modificados en `PymesPlus_V2.1_Front/`.
- **Solo modifica:** Código en `PymesPlus_V2.1_Front/`.
- **Prohibido:** Tocar el repositorio antiguo `PymesPlus_Front/`.

**1. Verificación de Compilación y Tipos**
- Corre en la terminal de `PymesPlus_V2.1_Front/` el comando de verificación de TypeScript (ej. `npx tsc --noEmit`).
- Captura cualquier error de compilación, imports faltantes, desacoples de interfaces o variables no usadas.

**2. Verificación de Paridad y Reglas de Negocio**
- Abre el archivo correspondiente en `docs/audits/[modulo]-audit.md`.
- Verifica que el código implementado cumpla con todos los puntos del checklist, tipos de payload de la API y manejo de errores HTTP.
- Incluye paridad de maquetación/UI si la auditoría tiene sección de HTML/SCSS.

**3. Autocorrección y Limpieza**
- Modifica los archivos necesarios en `PymesPlus_V2.1_Front/` para solucionar todos los errores encontrados.
- Vuelve a ejecutar la verificación de compilación para garantizar un resultado de 0 errores.
- Notifica al usuario un resumen con los errores detectados y corregidos.
