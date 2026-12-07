---
name: refactor-v2
description: >-
  Lee una auditoría completa (API, lógica y maquetación HTML/SCSS) en
  docs/audits/ e implementa el código moderno en PymesPlus_V2.1_Front. Use when
  the user asks to refactor, migrate, or implement a module in V2.1 from an
  existing audit spec.
---

# Refactorización V2.1 (Spec → Código)

## Aislamiento estricto (obligatorio)

- **Solo lee** el contrato en `docs/audits/*.md` (y la estructura existente de `PymesPlus_V2.1_Front/` para consistencia).
- **Solo escribe** código en `PymesPlus_V2.1_Front/`.
- **Prohibido** modificar `PymesPlus_Front/` (legacy es fuente de verdad ya capturada en la auditoría).
- Actualiza el checklist del `.md` de auditoría marcando casillas `[x]` al completar cada regla; no reescribas la especificación salvo corrección factual mínima pedida por el usuario.

## Rutas ancladas (SoftPymes)

| Rol | Ruta |
|-----|------|
| Contrato | `docs/audits/[nombre-modulo]-audit.md` |
| Implementación | `PymesPlus_V2.1_Front/` |
| Convenciones tipicas V2.1 | `src/app/pages/.../components/.../` con `services/`, `models/`, `utils/` |

**1. Lectura del Contrato (3 capas)**
- Lee el archivo especificado dentro de `docs/audits/`.
- Consume **todas** las secciones obligatorias de la auditoría:
  1. Integración API y Lógica
  2. Estructura Visual y Maquetación (HTML/SCSS)
  3. Checklist de Reglas a Implementar
- Inspecciona la estructura de componentes y arquitectura existente en `PymesPlus_V2.1_Front/` para mantener la consistencia de estilos y estado.

**2. Construcción del Código (Estándares 2026)**
- Escribe o actualiza los archivos dentro de `PymesPlus_V2.1_Front/`.
- Crea interfaces TypeScript estrictas para el Payload y Response documentados.
- Desacopla la vista en componentes limpios y abstrae la comunicación con la API mediante hooks o servicios según la convención de `PymesPlus_V2.1_Front/`.
- Replica layout, componentes UI clave y comportamiento CSS/SCSS documentados en la sección 2, adaptándolos a los patrones visuales ya usados en V2.1 (no copies SCSS legacy a ciegas).

**3. Cierre y Validación**
- Marca las casillas del checklist `[x]` en el archivo `.md` dentro de `docs/audits/` a medida que completas la implementación (negocio **y** maquetación/UI).
