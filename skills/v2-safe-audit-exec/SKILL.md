---
name: v2-safe-audit-exec
description: >-
  Protocolo de auditoría READ-ONLY y ejecución segura con cierre tsc en
  PymesPlus_V2.1_Front. Use when the user asks for auditoría, plan before patch,
  READ-ONLY analysis, or when closing any V2.1 fix with TypeScript verification.
---

# V2 Safe Audit + Exec

Protocolo transversal para no romper paridad 1:1 ni inventar contratos Rails.

## Cuándo aplicar

- El usuario pide **auditoría**, **READ-ONLY**, **diagnóstico** o **plan antes de parche**.
- Cualquier fix en `PymesPlus_V2.1_Front/` que deba cerrar con verificación TypeScript.
- Antes de tocar código si el alcance o los endpoints no están claros.

## Cuándo NO aplicar

- Migración Legacy completa → skill `audit-legacy` (escribe `docs/audits/`).
- Implementación desde spec → skill `refactor-v2` (delega en las maestras).
- Solo UI / forms / ciclo documento → skills `v2-ui-standards`, `v2-signals-forms-dates`, `v2-document-lifecycle`.

---

## Modo A — Auditoría (READ-ONLY)

1. **No modifiques ni crees archivos** en este modo.
2. Lee solo código real bajo `PymesPlus_V2.1_Front/src/` (y Legacy solo si el usuario lo pide).
3. **NUNCA inventes** endpoints, query params ni shapes de payload. Si no aparecen en el código o en `docs/audits/`, **pregunta**.
4. Entrega: hallazgos con `archivo:línea`, riesgos de paridad, plan de cambios (sin aplicarlos).
5. Confirma explícitamente al cierre: no se modificó nada.

### Checklist de auditoría

- [ ] Endpoints y payloads citados existen en servicios/helpers reales
- [ ] Se identificó impacto Manual vs Automático / Nuevo vs Edición / Anulado
- [ ] Se listaron archivos a tocar en el turno de ejecución
- [ ] Se indicó qué skills maestras aplican al fix

---

## Modo B — Ejecución (tras plan aprobado)

1. Aplica solo el plan acordado; no “mejoras” de contrato Rails.
2. Usa en paralelo las skills maestras que correspondan (`v2-code-architect`, `v2-signals-forms-dates`, `v2-document-lifecycle`, `v2-ui-standards`).
3. Sin comentarios con la palabra `legacy`/`Legacy` ni JSDoc redundante.
4. **Cierre obligatorio** desde `PymesPlus_V2.1_Front/`:

```bash
npx tsc -p tsconfig.app.json --noEmit
```

Exit code debe ser **0**. Si falla, corrige y vuelve a correr antes de dar por terminado.

---

## Reglas duras

1. READ-ONLY = cero escrituras (ni skills, ni reglas, ni código).
2. No inventar contratos API.
3. Plan y ejecución en turnos separados cuando el usuario pidió auditoría primero.
4. Cierre con `tsc` exit 0 en todo cambio de código V2.1.
5. No dejar comentarios `legacy` ni JSDoc decorativo.
6. **CORS / `net::ERR_FAILED` con `x-company-nit not allowed`:** el Legacy solo manda `Authorization: Bearer`; V2.1 a veces agrega `X-Company-Nit` vía `auth.interceptor.ts`. Si el preflight de staging rechaza esa cabecera, **no** se arregla en el componente ni con “más headers”: **exime la ruta** en `isExemptFromCompanyNit` / listas hermanas del interceptor (patrón ya aplicado: `disbursements`, `bank_notes`, `loans_made`, `legalizations`, …) o usa proxy local. Al auditar un POST fallido con CORS, el primer chequeo es “¿esta API está en la lista de exención?”.
6.1. **Catálogos vacíos (“Sin resultados”) en comboboxes de org:** antes de `getCostCenters()` / búsquedas que dependen de sucursal, **espera `branchId`** (`waitForBranchId().pipe(switchMap(...))`) como en `disbursements` / `loans-made`. Si se llama con `branchId` null, el servicio hace `throwError` y un `catchError(() => of([]))` deja el catálogo vacío para siempre. Verificar también el unwrap de la respuesta (`list` / `data` / árbol) en `TreasuryCommonService` / `unwrapList`.
7. **IntegrityError por `null` en organización** (`divisionId`, `sectionId`, `dependencyId`, `Divisas`, etc.): el PayloadBuilder debe enviar IDs numéricos (y `divisas` numérico, nunca `null`). Si `levelCost` los requiere o la columna es NOT NULL, bloquea el guardado en el front antes del POST. Canónico: `v2-document-lifecycle` § IntegrityError + `loans-made-save.validators.ts`.
8. **NG0103 persistente:** (a) no espejes `FormGroup` → signals; (b) estabiliza `*Options` / toolbar; (c) no busques solo en `effect()` — mira combobox `[options]` y `@Input` de objetos. Detalle: `v2-signals-forms-dates` §9.
9. **POST recortado vs Legacy (`content-length` ~2 KB vs ~10 KB):** no envíes solo IDs. Replica `angular.copy(...)` con anidados + fechas ISO. Detalle: `v2-document-lifecycle` § payload 1:1 y fechas API.
10. **NUNCA modifiques componentes shared/globales** (`purchase/shared`, `sales/shared`, `shared/components`, etc.) para adaptarlos a una vista específica. Si un shared necesita una variación: (a) pasa inputs desde el host si ya existen (`[tabs]`, flags, etc.); (b) crea un **wrapper local** bajo la vista; o (c) usa otra instancia del shared que ya soporte la config. Los shared deben permanecer intactos para el resto del ERP.
11. **Modales de pago PO/PR desde el host (patrón `loans-made`):**
    - **PO:** `app-payment-detail-modal` (compra) con 5 tabs + `[requireExactPayment]="true"` → título nativo “Detalle de Pago Realizado” + columna “Saldo en Caja”.
    - **PR:** wrapper local `app-loans-made-pr-payment-modal` que reusa el modal de compra (tabs EF/CH/TR + “Saldo en Caja”) y corrige el título a “Detalle de Pago Recibido” sin tocar shared. El de ventas no se parchea (título Recibido sí, pero sin `[tabs]` ni “Saldo en Caja” en V2.1).
    - En `(saved)`: actualizar `payment` + `paymentReceipt` + `assignPaymentList`; el toolbar `save` se habilita en creating/editing (validación de cuadre en `onSave`).
    - **Prohibido** agregar `@Input() tabs` / título al shared solo para una pantalla.
12. **403 (Forbidden) en staging:** si el backend responde 403 (Forbidden), verificar primero el perfil del usuario en Estructuración → Usuarios y Perfiles. El token puede ser válido pero el perfil no tener el permiso de Crear/Modificar en ese módulo. Solución: ajustar permisos y cerrar/abrir sesión para refrescar el token. Antes de tocar código, confirmar que URL, método y headers (`Authorization`; `X-Company-Nit` solo si la ruta no está exenta) coinciden con el Legacy, y comparar con la misma operación en el Legacy con el mismo usuario y sucursal. Un 403 no es 400/500: no indica payload inválido.
    - Si el 403 aparece también en endpoints globales de arranque (`api/v1/date_now`, `api_security/.../options`, `close_periods`), no es un permiso de módulo sino de sesión/token: cerrar sesión y volver a entrar, verificar instancia (NIT) y sucursal activas, y comparar con el Legacy en el mismo usuario antes de ajustar perfiles.
    - `auth.interceptor.ts` no bloquea nada en un 403 (solo `console.error` y re-lanza el error); la UI deja de responder por el error que propaga cada servicio, no por el interceptor.

---

## Referencias canónicas (repo)

| Qué | Dónde |
|-----|--------|
| Helpers de payload (no inventar shape) | `PymesPlus_V2.1_Front/src/app/pages/treasury/cash-and-banks/bank-reconciliation/modals/create-bank-note-modal/bank-note-payload.builder.ts` (`annuled` ~L176) |
| Loader de documento | `.../create-bank-note-modal/bank-note-document.loader.ts` |
| Servicio + fechas locales | `.../bank-reconciliation/services/bank-reconciliation.service.ts` (`parseLocalYmd` ~L578, `fetchPeriodMovements` ~L150) |

## Relación con pipeline de migración

- `audit-legacy` → spec en `docs/audits/`
- `refactor-v2` → implementación (invoca maestras)
- `qa-fix-v2` → paridad + este cierre `tsc`
