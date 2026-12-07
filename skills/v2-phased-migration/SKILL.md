---
name: v2-phased-migration
description: >-
  Flujo obligatorio por fases para migrar o implementar vistas complejas V2.1
  (legalizations, loans, invoices, nómina, etc.). Use when starting a new
  module migration or a complex view (legalizations, loans, invoices, etc.).
---

# V2 Phased Migration

Metodología canónica de migración/implementación por fases en `PymesPlus_V2.1_Front`,
validada con `legalizations` y `loans-made`. Evita monolitos: cada fase entrega
código compilable y revisable antes de la siguiente.

## Cuándo aplicar

- Nueva vista de documento / módulo desde Legacy → V2.1.
- Refactor grande de una pantalla existente (cabecera + detalle + persistencia).
- El usuario pide “empezar X” sin plan por fases.

## Cuándo NO aplicar

- Fix puntual / bug pequeño → skills maestras + `v2-safe-audit-exec`.
- Solo QA de código ya migrado → `qa-fix-v2`.
- Solo especificación Legacy sin implementar → `audit-legacy`.

---

## Regla de oro

**No avanzar a la siguiente fase** sin que, desde `PymesPlus_V2.1_Front/`:

```bash
npx tsc -p tsconfig.app.json --noEmit
npx ng build --configuration=development
```

ambos den **exit 0**.

Al iniciar: **propón el plan por fases al usuario** y espera acuerdo antes de escribir código de implementación (Fase 0 sí puede ser READ-ONLY inmediata si el usuario pidió auditoría).

---

## Flujo obligatorio (Fase 0 → 5)

### Fase 0 — Auditoría READ-ONLY

Skill: `v2-safe-audit-exec` (Modo A) + opcional `audit-legacy`.

Entregable (sin escribir app code):

1. Modelos / shape del documento (Legacy + V2 si existe).
2. Endpoints reales (path, query, POST/PUT body) — **sin inventar**.
3. Campos ocultos / condicionales (`ng-if`, radios, `sourcePrefix`, etc.).
4. Modales/shared a reutilizar (cuotas, pagos, consult, watermark, toolbar).
5. Riesgos de paridad (close-day, divisas, blur de comprobantes, `annuled`).

Cierre Fase 0: informe + plan de Fases 1–5. **No editar** `PymesPlus_V2.1_Front` salvo que el usuario apruebe pasar a escritura.

### Fase 1 — Estructura + Cabecera

Skills: `v2-code-architect`, `v2-ui-standards`, `v2-signals-forms-dates`.

- Models + service tipado (endpoints conocidos).
- Ruta / standalone component.
- `FormGroup` cabecera, signals de modo/doc, toolbar stub.
- UI base: radios/tipo, grid 4 columnas, `hr.legacy-red-line`, watermark host.
- Bootstrap nuevo + consecutivos iniciales si aplica.

Cierre: `tsc` + `ng build` exit 0.

### Fase 2 — Campos Condicionales

Skills: `v2-document-lifecycle` (§6), `v2-signals-forms-dates`, `v2-ui-standards`.

- Visibilidad 1:1 (`@if` / labels según tipo).
- Cascadas org / PUC / tercero.
- Limpieza al cambiar tipo: `patchValue(..., { emitEvent: false })` + `currentDoc`.
- Helper dedicado si la lógica es pesada (ej. `*-source-prefix.helper.ts`) — ver `v2-code-architect`.

Cierre: `tsc` + `ng build` exit 0.

### Fase 3 — Modales y Detalles

Skills: `v2-ui-standards`, `v2-code-architect`, `v2-signals-forms-dates`.

- Cablear modales shared (cuotas, pago compra/venta, consult).
- Tablas/listas de detalle; totales (`*.calculator.ts`).
- Validadores de captura parcial (cuotas ≡ subtotal, etc.) si ya aplican en UI.

Cierre: `tsc` + `ng build` exit 0.

### Fase 4 — Persistencia y Ciclo de Vida

Skills: `v2-document-lifecycle`, `v2-code-architect`, `v2-safe-audit-exec`.

- `PayloadBuilder`: POST create; PUT = deep-clone `currentDoc` + overlay.
- `DocumentLoader` + `loadByConsecutive` (blur / search) + `force` post-save.
- Validación pre-save; anulación `annuled` 0↔1 (PUT completo, no DELETE).
- Watermark + bloqueo form/toolbar si anulado.

Cierre: `tsc` + `ng build` exit 0.

### Fase 5 — Detalles de Lógica y Cierre

Skills: `v2-document-lifecycle`, `v2-signals-forms-dates`.

- Sync `formInvalid` / `formRevision` tras mutaciones con `emitEvent: false`.
- Blur de comprobantes (EG/RC u homólogos) + `accountsBackward` si Legacy lo exige.
- Close-day; VR. Divisas / tasa si aplica; contabilización / preview en toolbar.
- Auditoría READ-ONLY opcional de cierre + checklist de paridad.

Cierre: `tsc` + `ng build` exit 0 + resumen listo para pruebas funcionales.

**Prueba de fuego (manual, sesión autenticada):** el agente no puede completar POST/anular/OTR sin login. Checklist en browser con URL `/{NIT}/home/.../treasury/legalizations`: (1) CC/Div/Sec/Dep con datos tras `waitForBranchId`+`getCostCenters`; (2) POST → 201 + `documentDate` ISO + org IDs; (3) anular/restaurar watermark + PUT 200; (4) OTR sin NG0103; (5) consola limpia (CORS/`X-Company-Nit` exento en `legalizations`).

---

## Delegación a skills maestras

| Fase | Skills |
|------|--------|
| 0 | `v2-safe-audit-exec`, `audit-legacy` |
| 1 | `v2-code-architect`, `v2-ui-standards`, `v2-signals-forms-dates` |
| 2 | `v2-document-lifecycle`, `v2-signals-forms-dates`, `v2-ui-standards` |
| 3 | `v2-ui-standards`, `v2-code-architect`, `v2-signals-forms-dates` |
| 4 | `v2-document-lifecycle`, `v2-code-architect`, `v2-safe-audit-exec` |
| 5 | `v2-document-lifecycle`, `v2-signals-forms-dates`, `v2-safe-audit-exec` |

Pipeline existente (`audit-legacy` → `refactor-v2` → `qa-fix-v2`) **sigue vigente**; este skill define **cómo** trocear la implementación dentro de `refactor-v2`.

---

## Anti-patrones

- Implementar payload/anulación en Fase 1 “porque ya está el form”.
- Saltar Fase 0 e inventar endpoints.
- Avanzar de fase con `tsc` rojo o sin `ng build`.
- Meter close-day / divisas / accounting en mitad de Fase 2 sin acuerdo.
- Monolito de 1500+ líneas sin helpers (payload, loader, source-prefix, validators).

---

## Referencias canónicas

| Módulo | Ruta V2.1 |
|--------|-----------|
| Legalizaciones | `.../treasury/petty-cash/legalizations/` |
| Préstamos | `.../treasury/loans/loans-made/` |
| Desembolsos (ciclo vida) | `.../treasury/petty-cash/disbursements/` |

Combinar siempre con `v2-global-standards` (paridad 1:1) y las maestras listadas arriba.
