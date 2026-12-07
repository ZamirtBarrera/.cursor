---
name: v2-signals-forms-dates
description: >-
  Patrones Angular V2.1 para Signals, Reactive Forms, NG0103, fechas locales
  YYYY-MM-DD, números es-CO y getRawValue. Use when editing forms, toolbars,
  date math, number formatting, enable/disable cascades, or fixing NG0103 in
  PymesPlus_V2.1_Front.
---

# V2 Signals / Forms / Dates

Evita bucles de valueChanges (NG0103), fechas corridas por UTC y payloads vacíos por controles disabled.

## Cuándo aplicar

- Crear/editar `FormGroup`, cascadas (CC → división → sección), `patchValue`/`enable`/`disable`.
- Toolbar reactivo (`computed` + mapa de acciones).
- Fechas `YYYY-MM-DD`, “día anterior”, rangos Desde/Hasta.
- Totales/moneda en UI (`es-CO`, `number: '1.2-2'`).
- Guardar con parte del formulario deshabilitado.

---

## Reglas duras

### 1. `emitEvent: false` en mutaciones de formulario

Toda cascada o rehidratación que haga `disable` / `enable` / `patchValue` / `setValue` **debe** pasar `{ emitEvent: false }` si existen `valueChanges` que vuelven a mutar el form.

```ts
this.form.enable({ emitEvent: false });
this.form.controls.consecutive.disable({ emitEvent: false });
this.form.patchValue(patch, { emitEvent: false });
```

Canónico: `create-bank-note-modal.component.ts` → `applyFormEnabledState()` (~L820–835).

### 2. Toolbar con Signals + `computed`

- Estado de documento en `signal` (`currentDoc`, `mode`, `loading`).
- Mapa de acciones en `computed` (ej. `toolbarActionEnabled`).
- Template: `[actionEnabled]="toolbarActionEnabled()"`, **no** objeto estático que ignore `annuled`/busy.

Canónico: `create-bank-note-modal.component.ts` ~L173; también `bank-notes.component.ts`, `refund-check.component.ts`.

### 3. Fechas en calendario local (nunca UTC por string)

**Prohibido** para lógica de negocio:

```ts
new Date('YYYY-MM-DD') // interpreta UTC → día anterior en CO
```

**Obligatorio:** parsear `YYYY-MM-DD` a partes locales (`parseLocalYmd`) y construir `new Date(y, m - 1, d)`.

Canónico: `bank-reconciliation.service.ts` `parseLocalYmd` ~L578–598, `minusOneDay` ~L600–611.

### 4. `getRawValue()` al armar payload

Si hay controles `disable`d (fecha, consecutivo, banco con header), usar **`this.form.getRawValue()`**, no `this.form.value`.

Canónico: `create-bank-note-modal.component.ts` ~L428; `bank-notes.component.ts`; `refund-check.component.ts` ~L876.

### 5. Números en UI

- Tablas/totales solo lectura: `{{ value | number: '1.2-2' }}`.
- Inputs editables de dinero: formateo `Intl.NumberFormat('es-CO', …)` en focus/blur o helper dedicado; parsear a `number` antes del payload.

Canónico: `manual-reconciliation.component.ts` `formatCashAmount` ~L149; HTML con `| number: '1.2-2'`.

### 6. Visibilidad condicional sin NG0103

Usa `computed` o `@if` para mostrar/ocultar campos en función de las señales del formulario. No uses `ngIf`/`@if` dentro de FormGroup sin asegurar que los controles condicionales se habiliten/deshabiliten con `{ emitEvent: false }` para evitar NG0103. Al ocultar, limpia el valor (`null`) con `emitEvent: false` para no dejar datos fantasma en `getRawValue()` / payload.

Canónico: `legalizations` → `showBalance` + `pucId` (Saldo Actual / Cuenta).

### 7. Validación condicional de cascadas (levelCost)

Validación condicional de cascadas: Si el ERP exige campos de organización (CC, División, Sección, Dependencia) según el `levelCost`, el formulario debe validarlos en el `onSave` y el `PayloadBuilder` no debe enviar `null` al backend para esos campos requeridos.

Reglas prácticas:
- Leer `mainService.data_company.levelCost` (mismo criterio que `ng-required` del ERP: División = D|P|S, Sección = P|S, Dependencia = P).
- Aplicar `setValidators` **una vez** en init (`emitEvent: false`); no en `effect()` ni en cada CD.
- En `onSave`: validar org + marcar touched de los faltantes; bloquear POST si faltan.
- En PayloadBuilder: resolver ids con `formRaw ?? currentDoc` (`positiveOrgId`); no pisar un id válido del doc con `null` del form si aún aplica; sincronizar `currentDoc` en la cascada al limpiar hijos.
- Enriquecer objetos que el backend espera (`costCenter`, `employee`, `paymentReceipt` + details) sin inventar campos.

Canónico: `disbursements` → `disbursement-org-level.helper.ts`, `disbursement-save.validators.ts`, `disbursement-payload.builder.ts`.

---

## Checklist NG0103 / cascadas

- [ ] ¿Hay `valueChanges` que llaman `patchValue`/`setValue`? → mutaciones internas con `emitEvent: false`
- [ ] ¿Hay flag `suppress*Cascade` o equivalente al cargar documento?
- [ ] ¿`applyFormEnabledState()` se llama tras load/save/mode change?
- [ ] ¿Payload usa `getRawValue()`?
- [ ] ¿Org por `levelCost` validada en `onSave` y sin `null` en ids requeridos del payload?
- [ ] ¿Campos condicionales: enable/disable + clear `null` con `emitEvent: false`?
- [ ] ¿`*Options` / mapas toolbar estabilizan referencia?
- [ ] ¿Modales de detalle montados solo con `@if`?

---

### 8. Nunca `effect()` / espejo form→signals para toolbar (NG0103)

**NUNCA** uses `effect()` ni un puente `statusChanges`/`valueChanges` → `formInvalid`/`formRevision` para sincronizar el form con el toolbar. `untracked()` / `queueMicrotask` **no** salvan ese patrón: reentra en CD.

- Toolbar como `legalizations` / `disbursements`: flags desde `currentDoc` + `mode` + `loading` (sin `canSave` en caliente). Validación estricta en `onSave` leyendo `form.invalid` / save-validators.
- Totales/cabecera: `{ emitEvent: false }` + `totalingBusy`.
- No leas `form.controls.*.value` dentro de `computed()`.

Canónico: `loans-made.component.ts` (sin espejo form↔signals) + `legalizations` toolbar.

### 9. Prevención de NG0103 en componentes Shared

Lección forense de `loansMade`: el bucle **casi nunca** está en un `effect()` del host. Está en la guerra de referencias con shared.

**Cadena típica:**
1. Host `computed` `*Options` / `toolbarActionEnabled` / `*ReceiptForModal` → **array/objeto nuevo** en cada invalidación.
2. `app-pymes-combobox` recibe nueva ref de `[options]` → `ngOnChanges` → `onValidatorChange()` + `filteredOptions.set(...)` (write de signal en el CVA).
3. Revalidación / enable-disable → `valueChanges` de negocio → `currentDoc.update` → de nuevo (1).

**Regla de oro:** Si ves NG0103, **no empieces por `effect()`**. Busca:
- `computed` que alimentan comboboxes (`*Options`) y modales (objetos spread).
- `@Input()` del host que pasan objetos/arrays nuevos cada CD (`[options]`, `[actionEnabled]`, `[paymentReceipt]`).

**Mitigaciones (preferir host; no tocar shared salvo acuerdo):**
- Options: `stabilizeComboboxOptions` — **misma referencia** si ids/labels no cambiaron. Canónico: `loans-made/helpers/loans-made-options-cache.helper.ts`; también `legalizations/helpers/legalization-options-cache.helper.ts` + `legalization-combobox-options.helper.ts`.
- Toolbar: misma ref de flags si no cambian (`sameToolbarFlags`); sin `canSave` reactivo.
- Modales: montar solo con `@if (isOpen())` para no empujar objetos nuevos con el modal cerrado.
- No leas `form.controls.*.value` dentro de `computed()` (usa signals de `currentDoc` / `showBalance`); comboboxes de org deben cargar **después** de `waitForBranchId` o el array vacío dispara “Sin resultados” y cascadas reentrantes.

Checklist extra:
- [ ] ¿Cada `*Options` reutiliza ref estable?
- [ ] ¿Toolbar sin dependencias que oscilen cada keystroke?
- [ ] ¿Modales detrás de `@if`?

---

## Anti-patrones

- `toolbarActions = { save: true }` fijo en la clase.
- Restar un día con `new Date(isoString)` sin parse local.
- Leer `form.value` con consecutivo/banco disabled → `null` en API.
- `valueChanges` sin `distinctUntilChanged` / sin guard de reentrada en cascadas profundas.
- `effect()` o `syncFormValidity()` que siempre hace `formRevision.update` aunque nada cambió → NG0103 + POST cancelado.
- `computed(() => items.map(...))` sin estabilizar → NG0103 vía combobox.
- Buscar NG0103 solo en `effect()` e ignorar `[options]` / CVA.

---

## Referencias canónicas (repo)

| Tema | Archivo |
|------|---------|
| Toolbar `computed` + enable state | `.../create-bank-note-modal/create-bank-note-modal.component.ts` |
| `parseLocalYmd` / `minusOneDay` | `.../bank-reconciliation/services/bank-reconciliation.service.ts` |
| Cash `es-CO` + pipes | `.../components/manual-reconciliation/manual-reconciliation.component.ts` (+ `.html`) |
| Toolbar documento | `.../bank-notes/bank-notes.component.ts` |
| Mismo patrón en otro doc | `.../refund-check/refund-check.component.ts` |
| Options estables / NG0103 shared | `.../loans/loans-made/helpers/loans-made-options-cache.helper.ts` |
| Toolbar sin canSave en caliente | `.../loans/loans-made/helpers/loans-made-toolbar.helper.ts`, `.../legalizations/helpers/legalization-toolbar.helper.ts` |

Tras cambios de lógica: skill `v2-safe-audit-exec` → `npx tsc -p tsconfig.app.json --noEmit`.
