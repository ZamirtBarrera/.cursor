---
name: v2-document-lifecycle
description: >-
  Ciclo de vida de documentos V2.1: toolbar, anular 0↔1, watermark, consecutivos
  en blur, restore, y anexo DIAN/FE (resoluciones, flags). Use when implementing
  save/edit/annul/restore, consecutive lookup, document toolbars, or electronic
  invoicing enablement/resolution behavior in PymesPlus_V2.1_Front.
---

# V2 Document Lifecycle

Paridad del ciclo documental (tesorería y demás módulos) + reglas FE como anexo, sin skill exclusiva.

## Cuándo aplicar

- Acciones de toolbar: Nuevo, Guardar, Editar, Buscar, Anular/Eliminar, Contabilidad.
- Documentos con `documentHeaderId`, `annuled`, consecutivo, watermark.
- Facturación / resoluciones / `fe-enablement` (ver anexo).

---

## Reglas duras (documentos estándar)

### Regla de oro del payload 1:1 (POST y PUT)

**NUNCA** recortes el payload a “solo IDs” ni hagas whitelists que eliminen campos. Paridad ERP = `angular.copy(modelo)` (+ overlay de lo editable).

- **PUT / anular / restaurar:** deep clone de `currentDoc` (GET) + overlay del form. Columnas `NOT NULL` fuera de UI (`quoteNumber`, FKs de `paymentDetails`, etc.) deben viajar intactas.
- **POST create:** también objeto completo como Legacy (`okSave` / `postX(angular.copy(...))`): `costCenter` (árbol), `puc`, terceros (`partner`/`employee`/…), `paymentReceipt` / `paymentReceiptList`. Si V2.1 manda ~2 KB y Legacy ~10 KB, faltan anidados.
- Si el backend responde `IntegrityError` por `null`, verifica que **no** hayas eliminado anidados ni enviado IDs/org/`divisas` en `null` cuando la BD es NOT NULL.

Canónico: `disbursements` payload (create + update) · `loans-made-payload.builder.ts` · `legalization-payload.builder.ts`.

### Fechas hacia API (ISO 8601, no `YYYY-MM-DD`)

El backend Python suele parsear con `%Y-%m-%dT%H:%M:%S.%fZ`. Enviar solo `YYYY-MM-DD` → `time data '…' does not match format`.

- Cabecera (`documentDate`, `dueDate`): parsear día **local** (`YYYY-MM-DDT00:00:00` o `new Date(y, m-1, d)`), aplicar hora local actual si Legacy usa `setToCurrentHour`, y emitir **`.toISOString()`**.
- Anidados en cuotas/pagos (`paymentDetails[].dueDate`, `firstQuota`): también ISO; no dejar date-only.
- UI sigue en `YYYY-MM-DD` local; la conversión ISO es solo en PayloadBuilder / `preparePayload`.

Canónico: `loans-made-payload.builder.ts` → `toApiDocumentDate` · `disbursement-payload.builder.ts` → `toApiDocumentDate`.

### Listas mixtas de pago / cuotas (`paymentReceiptList`)

Si el documento maneja listas de cuotas o pagos mixtos (ej. `paymentReceiptList: [pago, cuotas]`), el `PayloadBuilder` debe asegurar que **ambas** entradas viajen completas (incluidos `paymentDetails` anidados) y se validen antes del POST/PUT (pago ≡ total neto, suma de cuotas ≡ subtotal/valor préstamo, según Legacy). No enviar solo el pago ni solo las cuotas; no recortar el array en update. Canónico: `loans-made` → `loans-made-payload.builder.ts` + `loans-made-save.validators.ts`.

### Modales de pago compartidos (PO vs PR / compra vs venta)

Si una vista usa el mismo modal de pago (o dos hosts distintos) para flujos distintos (ej. `loansMade` PO vs PR), configura `[tabs]` **dinámicamente** según el flujo, sin duplicar el componente. Paridad Legacy `loans-made`: PO → 5 tabs (EF/BN/CH/TR/TC); PR → 3 tabs (EF/CH/TR). Ajusta `canSave` a las reglas de cada flujo (`payment` ≡ `total`, cuotas ≡ subtotal) y no dejes que campos solo-PR (Moneda/Tasa) o un `formInvalid` sticky bloqueen el toolbar; valida estricto en `onSave`.

### IntegrityError `null` en organización (`DivisionId` / `Divisas` / etc.)

Si el backend responde `IntegrityError` / `(1048, "Column 'Divis…' cannot be null")` (u otra columna org):

1. Verifica que el `PayloadBuilder` envíe **IDs numéricos** (`divisionId`, `sectionId`, `dependencyId`, `costCenterId`) y que `divisas` sea siempre número (nunca `null`).
2. Si `levelCost` (D|P|S / P|S / P) los exige — o la columna es `NOT NULL` en BD — **bloquea el guardado en el front** en `onSave` / save-validators **antes** del POST (marcar touched + `required`).
3. Aplicar la **Regla de oro del payload 1:1** y la sección **Fechas hacia API** (arriba): anidados completos + ISO, no date-only.

Canónico: `loans-made` → payload builder + save-validators + `okSave` Legacy.

### 1. Anular = toggle `annuled` 0 ↔ 1

- La acción de toolbar `delete` (etiqueta Anular) **no borra** el documento.
- El servicio envía el **documento completo** (deep clone) con `annuled` objetivo `0|1` (número).
- El builder **debe** copiar `annuled` desde el documento actual; no forzar `0` al guardar.

Canónico:
- `bank-notes.service.ts` `cancelBankNote` ~L285–311
- `bank-note-payload.builder.ts` ~L176 (`annuled` desde `doc`)
- `disbursements` → `onCancelDocument` + `cancelDisbursement` + clone de `currentDoc`

### 2. Watermark + bloqueo si anulado

- Mostrar `app-pymes-annulled-watermark` cuando `isAnnuled()`.
- Toolbar: bloquear `save` / `edit` (y afines) si anulado; permitir restaurar vía la misma acción Anular.
- Formulario en solo lectura mientras `annuled === 1`.

Canónico: `bank-notes.component.html` ~L8; `bank-notes.component.ts` mapa toolbar ~L299–311.

### 3. Consecutivo: editable en Nuevo + blur; bloqueado con header

- Sin `documentHeaderId`: consecutivo habilitado; en `(blur)` consultar último/siguiente según contrato del módulo.
- Con `documentHeaderId`: deshabilitar consecutivo (y suele bloquearse tipo/banco).
- No disparar lookup de consecutivo si ya hay header.

Canónico: `bank-notes.component.html` ~L48 `(blur)="onConsecutiveBlur()"`; `bank-notes.component.ts` `onConsecutiveBlur` ~L389.

### 4. Tras anular / restaurar: recargar documento

- Éxito de `cancelBankNote` / `cancelDisbursement` (o equivalente) → aplicar respuesta normalizada **o** recargar por consecutivo con **`force`** (paridad `fromSubmit` del ERP).
- **No** usar DELETE: anular = `PUT api/v1/{recurso}/{documentHeaderId}` con **body = documento completo** (deep clone) y `annuled` 0↔1.
- Si el lookup de consecutivo bloquea `padded >= lastConsecutive`, **debe** omitirse ese guard en la recarga post-save/anular; si no, no llega el `documentHeaderId` ni el watermark.
- Normalizar `annuled` **y** `annulled` (doble L) desde la API.
- Watermark: `app-pymes-annulled-watermark` con `[show]="isAnnuled()"` dentro de `.dc-scroll-region` con `position: relative`. El host usa `display: contents` → estilizar `.pymes-annulled-watermark` con `z-index` bajo del documento (p.ej. `10`), **nunca** por encima de `.cdk-overlay-container` (modales ~`5000`).
- En `paymentDetails` / filas anidadas: hacer `...row` y normalizar escalares; **no** forzar `null` en FKs/`quoteNumber` que el GET traía (IntegrityError 1048).
- **No** cerrar la vista ni emitir `saved` inventado como si fuera alta nueva.
- Actualizar signals (`currentDoc`, mode, watermark) de inmediato.

Canónico adicional: `disbursements` → deep clone + `loadByConsecutive(..., { force: true })`.

### 5. Toolbar reactivo

- `computed` / mapa `toolbarActionEnabled` según `busy`, `mode`, `hasId`, `annuled`.
- Forzar enable de acciones base solo vía el patrón del módulo (`toolbarForceEnableMap` + `actionEnabled`), no botones huérfanos.

Canónico: `create-bank-note-modal.component.ts` ~L170–180; `bank-notes.component.ts`.

### 5.1 Validación al guardar → Modal de Atención (no toast genérico)

Al guardar, si hay campos obligatorios vacíos, **no** uses un toast genérico (“Complete los campos obligatorios.”). Abre un **modal de atención** que liste los labels faltantes (paridad `MainService.validateForms` del ERP).

- API: `PymesAttentionDialogService.validation({ entityLabel: 'PRÉSTAMOS', fields: ['Cuenta', 'Trabajador', ...] })`.
- Recorre controles `required` inválidos + reglas de negocio (org/`levelCost`, tercero según `sourcePrefix`, Pagaré, Moneda/Tasa en PR, Valor Préstamo).
- Errores de negocio específicos (pago ≠ total, cuotas, plazo) → `attentionDialog.alert(mensaje)`.
- Canónico: `loans-made` → `loans-made-save.validators.ts` (`collectLoansMadeMissingFieldLabels`) + `onSave` en lifecycle; también `deposit-check` → `validateFormBeforeSave`.

### 6. Campos Condicionales y Reactividad

El legacy suele tener campos ocultos que aparecen según la selección de otros (ej. al elegir un tercero, empleado o tipo de documento). Al migrar una vista, debes auditar el código del legacy para identificar estos campos, replicar su condición de visibilidad (usando `@if` o `[hidden]`) y asegurarte de que su valor se limpie (`null`) si la condición deja de cumplirse, para evitar enviar datos fantasma en el payload.

Reglas prácticas:
- Condición 1:1 con el ERP (`showBalance`, flags PUC, etc.); no inventar reglas “más simples”.
- Al ocultar: `setValue(null, { emitEvent: false })` + limpiar el campo en `currentDoc` / signals.
- Controles condicionales: habilitar/deshabilitar y validators solo con `{ emitEvent: false }` (ver `v2-signals-forms-dates`).
- **Cambio de tipo / radio / `sourcePrefix`:** limpiar IDs y objetos dependientes (tercero, PUC, pagaré, catálogos) con `patchValue(..., { emitEvent: false })` y actualizar `currentDoc`; no dejar IDs “fantasma” (ej. `partnerId` al pasar de Socio a Entidad). Canónico: `loans-made` (`onShortWordChange` / `onSourcePrefixChange`).
- Canónico: `legalizations` → fila Saldo Actual / Cuenta al seleccionar Responsable; `loans-made` → Cuenta/Tercero/Pagaré según `sourcePrefix`.

**Regla de Campos en Cascada:** cuando un combobox (ej. Cuenta/PUC) desencadena la aparición o habilitación de otros campos, se debe replicar la lógica del legacy. Nunca ignores un campo que depende de otra selección. Tras `selectAccount` / `getPucById`, recalcular visibilidad (`baseValue`, `quantity`, `value`, `%Dsc`, `%IVA`, `%RTF`, tercero, etc.) según el mismo criterio del ERP (`visibleInputs` / `ng-if` reales).

**`visibleInputs` del PUC (panel de captura):** cuando un PUC trae flags de visibilidad (`third`, `customer`, `provider`, `employee`, `needCashRegister`, `article`/`asset`, `mainDocument`, `dueDate`, `baseValue`, `quantity`, etc.), el panel de captura **debe** mostrar/ocultar los campos correspondientes (`thirdVisible`, `customerVisible`, `providerVisible`, `employeeVisible`, `cashRegisterVisible`, `itemVisible`, `warehouseVisible`, `mainDocumentVisible`, `dueDateVisible`, `baseValueVisible`, `quantityVisible`). Es obligatorio replicar la función `visibleInputs` del legacy en un helper puro (ej. `resolveCaptureVisibleInputs` en `legalization-capture.helper.ts`). `Valor` / `%Dsc` / `%IVA` / `%RTF` van siempre visibles (`valueVisible = true`). Unidad/Bodega solo si el ítem seleccionado tiene `typeItem === 'A'`. Al cambiar de PUC: limpiar catálogos/valores ocultos con `{ emitEvent: false }` para evitar NG0103.
**Legalización LA (Avance Empleado) — Doc. Cruce:** el campo Doc. Cruce es obligatorio cuando `shortWord === 'LA'` y hay responsable. Se carga desde `cash_receipts?employee_id=...&short_word=AP&by_param=accountLegalizationEmployees`. Al seleccionar el cruce, el Saldo Actual se asigna desde el documento (`assignBalance`). Antes de guardar: si no es `LG`, `total` no puede exceder el Saldo Actual; en `LA`, además validar contra el saldo del cruce y bloquear si no hay cruce. Payload: enviar `sourceDocumentHeaderId` / `crossDocumentHeaderId` del cruce; si no hay cruce, `sourceDocumentHeaderId = null`. Errores de saldo/cruce → `PymesAttentionDialogService.alert` (no toast). Canónico: `legalizations` → `legalization-save.validators.ts` + `legalization-cross-document.helper.ts`.

**Legalizaciones — ciclo de documento:** el guardado debe validar saldo, cruce y campos obligatorios; errores → modal de atención (PymesAttentionDialogService). El blur del consecutivo, si no hay documento asociado, confirma uso y aplica `accountsBackward` (0→1, 4→5; al rechazar 1→0 / 5→4). Anular/restaurar = confirm + PUT deep-clone con `annuled` 0↔1 y recarga `force`. Bloquear save/edit/anular si `verifyCloseDay` / periodo cerrado. Canónico: `legalization-lifecycle.facade.ts` + `legalization-accounts-backward.helper.ts`.

**Legalizaciones — OTR / preview / documentos afectados:** el botón OTR (“Ver Detalles”) de cada línea abre el modal de detalles por línea (org: centro de costo/división/sección/dependencia + observaciones; no tercero/vence). Contabilización y Preview del toolbar usan `app-pdf-preview-modal` (modes `accounting` y `transactional`) vía facade de modales; el shortWord LC/LF/LA/LG mapea a resource `legalizations`. Los documentos afectados se muestran con watermark `app-pymes-affected-watermark` + modal `app-pymes-affected-documents-modal` cuando `documentAffecting` tiene elementos (no lista inline bajo la grilla). Canónico: `legalization-otr-modal` + `legalization-modals.facade.ts`.

**Comprobante de egreso (PP) — grilla de pendientes y OTR:** la grilla de pendientes debe permitir seleccionar filas con checkboxes (incl. “seleccionar todos” en el header) y editar el **Valor** solo de las filas seleccionadas (`signal` de filas, no `FormArray`). Al elegir Tercero/Sucursal se cargan pendientes vía `cash_receipts` con `by_param=paymentThirds|foreignPaymentThirds`. El modal OTR es **privado de Tesorería** (`disbursement-voucher-otr-modal`) y debe seguir el diseño de **2 columnas** (CC/División + Sección/Dependencia) **+ observaciones a todo el ancho**. Totales (descuento, intereses, retefuente, ICA ‰, IVA ret., otras ret., AUT. Renta, payment) viven en un calculator puro + `computed`. Canónico: `disbursement-vouchers` + `disbursement-vouchers-totals.calculator.ts` + `disbursement-voucher-otr-modal`.

**Comprobante de egreso (PP) — payload / anulación / preview:** el payload debe incluir solo los detalles seleccionados (`selected: true`) y el `paymentReceipt` con los detalles de pago (`paymentDetails`; tabs EF/BN/CH/TR/TC). Validar pre-save: org según `levelCost`, al menos una fila seleccionada y `paymentReceipt.total` ≡ `payment` del documento (modal de atención si falla). PUT create/update/anulación = deep-clone de `currentDoc` + overlay; anulación/restauración con `annuled` numérico 0↔1 y recarga `loadByConsecutive(..., { force: true })`. Preview/contabilidad vía `app-pdf-preview-modal` (resource `PP→payments`) pasando `show_check` según el checkbox de la cabecera. Canónico: `disbursement-vouchers-payload.builder.ts` + `disbursement-vouchers-lifecycle.facade.ts` + `disbursement-vouchers-save.validators.ts`.

**Comprobante de egreso (PP) — UI/UX detallada (QA UI/paridad Tesorería):** separadores `hr` con `1.5px solid var(--bs-primary)`; "Valor Total" (total final) en la 4.ª columna del grid de totales (`.retention-group--final`); validación pre-save con `PymesAttentionDialogService.validation({ entityLabel: 'COMPROBANTE DE EGRESO', fields })` (lista de campos faltantes) y `alert` para selección vacía o detalle de pago ≠ total. La grilla de pendientes debe seguir el canónico `bank-notes`: panel intermedio (`.dv-grid-panel`) con borde `#e4e4e4` (evita franja gris), thead sticky `#7a1f22`, celdas `0.35rem 0.45rem`, inputs seamless 26px, fila seleccionada `#f7f1f1`. Totales/retenciones en grid de **4 columnas** con controles a tokens (`--pymes-control-h`). OTR = 2 columnas + observaciones full-width (labels encima, 26px). Fechas de API = ISO **local + hora + `Z`** (`toApiDocumentDate`), no `new Date(ymd).toISOString()` (UTC). CORS: `api/v1/payments` exento de `X-Company-Nit`. Canónico: `disbursement-vouchers.component.scss` + `disbursement-voucher-otr-modal`.

**Legalizaciones — UI/UX detalle y payload:** tooltips de `+`/`−` con textos Legacy (`Agregar Registro (Ctrl+alt+'+')` / `Eliminar R. Seleccionado (Ctrl+alt+'-')`). Click en fila → reabre panel de captura con datos de la línea (`loadRow` / update al volver a `+`). Inline editable solo `%Dsc` y `%IVA` (no `%RTF` en grilla). Confirmar con `PymesConfirmDialog` anular/restaurar, eliminar fila (`¿Desea eliminar éste registro?`) y consecutivo libre. Panel de captura: grid 4 cols alineado a cabecera (label fijo `7.2rem`). Payload 1:1: PUT = deep-clone `currentDoc` + overlay; `documentDate` y `dueDate` de detalle en ISO local+hora+`Z` (`toApiDocumentDate`). CORS: exentar `api/v1/legalizations` de `X-Company-Nit` en `auth.interceptor.ts`. Canónico: `legalizations.component` + `legalization-capture.facade.ts` + `legalization-payload.builder.ts`.

**Pago de IVA (IV) — radios, consulta y neto:** `paymentBy` (1=Total / 0=Parcial) y `closingType` (1=Consolidado / 0=Por sucursal) son radios de cabecera; al pasar a Parcial limpiar `paymentNumber`/`controlNumber`/`paymentReceipt` y ocultar Comp. Egreso + PAGO TOTAL. No hay grilla de pendientes: **Consultar** llama `api/v1/taxes/search` (`branch_id` = 0 si consolidado) y llena el panel de impuestos (IVA Cobrado/Pagado/Retenido/a Favor, Ajustes, Valor a Pagar). **Neto a Pagar** = `subtotalOriginal + adjustment + interest + sanction` (floor 0) en calculator puro; Intereses/Sanciones editables recalculan el neto. Si `paymentBy === 1`, pre-save exige `paymentReceipt.total === total` (modal de atención). Canónico: `iva-payment` + `iva-payment-totals.calculator.ts` + `iva-payment-save.validators.ts`.

**Pago de IVA (IV) — ciclo, previews y CORS:** blur IV busca `iva_payments/search`; blur EG usa `consecutives/last/search` (shortWord `EG`) y confirma uso libre con `accountsBackward`. Guardar/anular = POST/PUT deep-clone + `annuled` 0↔1 y reload `force`. Periodo cerrado (`getCloseDay`) y `documentAffecting` bloquean edit/anular (+ watermark). **Detalle de Pago** (botón junto a Consultar) = PDF `payment_details_preview` (blob); **Comprobante de Egreso** = `app-payment-detail-modal` (tabs EF/BN/CH/TR/TC) solo si `paymentBy === 1` y `total > 0`; **Formulario DIAN** (si Total + Consolidado) = PDF `dian_form`; Preview/Contabilidad toolbar = `app-pdf-preview-modal` (`IV→iva_payments`). Payload: `documentDate` ISO local+hora+`Z`; `dateFrom`/`dateTo` día local 00:00+`Z`; `paymentReceipt` solo si `paymentBy === 1` (si no, `{}`). CORS: exentar `api/v1/iva_payments` y `api/v1/taxes` de `X-Company-Nit`. Canónico: `iva-payment-lifecycle.facade.ts` + `iva-payment-payload.builder.ts`.

> **IMPORTANTE:** Nunca intentes ser "más inteligente" que el legacy ocultando campos con condiciones de flags si el legacy los muestra siempre. Si el legacy usa un `ng-if="valueVisible"`, replica exactamente ese mismo comportamiento (mostrar siempre el panel de valor/impuestos al seleccionar la cuenta). Canónico: `legalizations` — Valor / %Dsc / %IVA / %RTF van juntos con `valueVisible = true`.

---

## Checklist documento

- [ ] POST y PUT: payload 1:1 (deep clone / anidados; no “solo IDs”)
- [ ] Fechas API en ISO (`toISOString`), incluidas cuotas/`paymentDetails`
- [ ] Update/anular: deep clone de `currentDoc` + overlay (no whitelist que borre campos)
- [ ] Payload de anulación incluye body completo + `annuled` toggled (número 0|1)
- [ ] Guardar normal preserva `annuled` del doc
- [ ] Si hay `paymentReceiptList` mixto (pago + cuotas): ambas listas completas y validadas pre-save
- [ ] Tabs de pago configuradas por flujo desde el host (`[tabs]`)
- [ ] Watermark visible solo si anulado y bajo los modales (`z-index` ~10)
- [ ] Consecutivo: blur solo en alta
- [ ] Restore deja editar de nuevo y quita watermark
- [ ] Campos condicionales: visibilidad = legacy; valor `null` al ocultar

---

## Anexo FE / DIAN (no crear skill exclusiva)

Facturación electrónica vive en `pages/sales/`. Las skills transversales aplican igual (UI, forms, arquitectura); este anexo solo añade **deltas de negocio**:

| Tema | Qué hacer / no hacer |
|------|----------------------|
| Resoluciones | Numeración y prefijo vienen de `billingResolutionId` / catálogo (`sales-catalog.service.ts`). No inventar consecutivos FE. |
| Flags | Respetar `electronicSoftware`, `environment`, keys `edocs` (`fe-enablement.model.ts`). |
| Moneda / ítems | Validaciones de código DIAN en moneda/productos ya existen en pantallas (ej. `invoice-third-party`); no omitir mensajes de paridad. |
| CUFE / UBL / XML | **El front no los inventa.** No generar XML ni CUFE en cliente. |
| Anular vs DIAN | Anular documento contable (`annuled`) **≠** “enviar/acuse DIAN” ni habilitación FE (`electronic_billing/register`, `enablingTest`). |
| Enablement | Flujos de alta FE: `components/fe-enablement/` + payloads tipados (`FeRegisterPayload`, etc.). |
| Totales | Usar utilidades del módulo (`sales/shared/utils/sales-totals.util.ts`); no reimplementar IVA/rete a ojo. |

Referencias FE:
- `PymesPlus_V2.1_Front/src/app/pages/sales/components/fe-enablement/`
- `.../sales/shared/services/sales-catalog.service.ts` (`billing_resolution_id`)
- `.../sales/shared/utils/sales-totals.util.ts`
- `.../sales/components/invoice-third-party/invoice-third-party.component.ts` (resolución + mensajes DIAN)

---

## Referencias canónicas (tesorería)

| Tema | Archivo |
|------|---------|
| Watermark + blur consecutivo | `.../bank-notes/bank-notes.component.html` |
| Toolbar + anular UI | `.../bank-notes/bank-notes.component.ts` |
| Toggle `annuled` API | `.../bank-notes/services/bank-notes.service.ts` |
| Payload con `annuled` real | `.../create-bank-note-modal/bank-note-payload.builder.ts` |
| Modal doc (toolbar, sin Cancelar) | `.../create-bank-note-modal/create-bank-note-modal.component.ts` |

Combinar con `v2-signals-forms-dates` (enable/disable) y `v2-ui-standards` (modal/toolbar visual).
