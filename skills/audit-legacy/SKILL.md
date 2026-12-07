---
name: audit-legacy
description: >-
  Audita exhaustivamente módulos en PymesPlus_Front (API, Lógica, HTML/SCSS)
  mediante un análisis en dos pasadas y genera la especificación en
  docs/audits/. Use when the user asks to audit a legacy module, reverse-engineer
  a screen, or produce a migration spec before refactoring to V2.1.
---

# Auditoría Estricta en 2 Pasadas (Legacy → Spec)

## Aislamiento Estricto

- **Solo lee:** Archivos en `PymesPlus_Front/` (prioriza `.ts`, `.js`, `.html`, `.scss`).
- **Solo escribe:** `docs/audits/[modulo]-audit.md`.
- **Prohibido:** Modificar código en `PymesPlus_V2.1_Front/`.
- **No escribir el `.md` en disco** hasta completar la FASE 2. El borrador vive solo en contexto interno.

## Entrada recomendada

Pasa la ruta/URL del módulo y, si es posible, **adjunta una captura** de la vista legacy. Si hay imagen, úsala junto con HTML/SCSS para no omitir layout ni estados UI.

---

## FASE 1: Análisis Primario (Lectura Completa)

1. **Lógica y Endpoints:** Escanea archivos `.ts`, `.js` o controladores para mapear métodos HTTP, endpoints, payloads y respuestas.
2. **UI y SCSS:** Inspecciona la plantilla `.html` y la hoja `.scss` para identificar el layout (Flex/Grid), modales, tablas y estilos clave.

Mantén un borrador mental/estructurado en contexto; **aún no** crees el archivo en `docs/audits/`.

---

## FASE 2: Bucle de Auto-Verificación (Segunda Pasada Obligatoria)

Antes de redactar el documento final, realiza un **repaso de control de calidad** volviendo a leer el código legacy y confirma:

- [ ] ¿Se capturaron TODAS las validaciones de formulario (campos requeridos, expresiones regulares, formatos)?
- [ ] ¿Existe alguna condición oculta en la UI (ej. `ng-if`, `v-if`, `hidden`) o condicional por roles/flags?
- [ ] ¿Se mapearon las llamadas a la API en casos de error (manejo de errores HTTP 400/500)?
- [ ] ¿Están identificados los estados visuales especiales (skeletons, loaders, mensajes vacíos)?

*Si descubres algún detalle omitido durante esta segunda pasada, incorpóralo inmediatamente al borrador.*

Solo cuando las cuatro casillas estén confirmadas, pasa a la FASE 3.

---

## FASE 3: Generación del Contrato (.md)

Escribe la especificación final en `docs/audits/[modulo]-audit.md` con esta estructura exacta. Las tres secciones son **obligatorias**.

````markdown
# Auditoría: [Nombre del Módulo]
- **Módulo Legacy:** `PymesPlus_Front/...`
- **Ruta Objetivo V2.1:** `PymesPlus_V2.1_Front/...`

## 1. Integración API y Lógica de Negocio
- **Endpoint:** `[MÉTODO] /ruta/endpoint`
- **Payload & Response Shape:**
```json
{ "campo": "tipo" }
```
- **Reglas y Validaciones Ocultas:** [Lista detallada obtenida en la 2da pasada]

## 2. Estructura Visual y Maquetación (HTML/SCSS)
- **Layout y Disposición:** [Flexbox/Grid, distribución de columnas]
- **Componentes y Estados:** [Modales, tablas, botones, estados de carga/error]

## 3. Checklist de Paridad para V2.1
- [ ] Reglas de Negocio / Validaciones completadas...
- [ ] Estructura visual y componentes maquetados...
````

## Notificación

Confirma la creación del archivo en `docs/audits/` e indica brevemente que se completaron FASE 1 + FASE 2 antes de escribir. Sin cambios en `PymesPlus_V2.1_Front/`.
