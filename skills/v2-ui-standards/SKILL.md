---
name: v2-ui-standards
description: >-
  Estándares visuales V2.1: vinotinto (--bs-primary #561d1e), icon-v2, modales
  sin Cancelar, inputs planos, alineación de labels y popovers. Use when editing
  HTML/SCSS, modals, toolbars, tables, icons, or layout alignment in
  PymesPlus_V2.1_Front.
---

# V2 UI Standards

Paridad visual con el ERP: color de marca, íconos V2, modales de documento e inputs de tabla sin “inventos” Bootstrap genéricos.

## Cuándo aplicar

- Cualquier cambio en `.html` / `.scss` de `PymesPlus_V2.1_Front/`.
- Modales (`app-pymes-modal-wrapper`), toolbars, tablas editables, botones laterales.
- Alineación de labels (Desde/Hasta, consecutivos, rangos).

La regla global exige **leer esta skill** antes de tocar HTML/SCSS.

---

## Reglas duras

### 1. Color primario vinotinto

Usar token Bootstrap del tema:

```scss
var(--bs-primary, #561d1e)
```

- Thead / tabs activos / bordes de foco / acentos de módulo → ese color.
- No sustituir por grises “bonitos”, marrones genéricos (`#5c4033`) ni paletas AI (púrpura, cream/terracotta).

Canónico: `manual-reconciliation.component.scss` (~L106–194).

### 2. Acciones con `icon-v2-*`

- Altas/bajas laterales en grids: `<i class="icon-v2-plus">` / `icon-v2-delete` (u otros `icon-v2-*` del set).
- Evitar botones Bootstrap con caja/borde solo para “+” / “×” en laterales de tabla.
- Estilos de tamaño/color del ícono en el SCSS del componente si hace falta.

Canónico: `reconciliation-items-modal.component.html` ~L262–271; SCSS ~L425.

### 3. Modales de documento

- `app-pymes-modal-wrapper` con `[showCancelBtn]="false"` y `[showAcceptBtn]="false"` cuando el flujo usa toolbar interna / cierre por `×` (`onDismiss` / `onCancel` → cerrar).
- Footer Accept/Cancel del wrapper solo en confirmaciones puntuales (`save-draft`, `apply-auto-reconciliation`).
- Ancho/alto: preferir `width`/`maxHeight` coherentes con el contenido; no encoger formularios documentales.

Canónico: `create-bank-note-modal.component.html` ~L5–17; `reconciliation-items-modal.component.html` ~L8.

### 4. Labels e inputs alineados

- Rangos de fecha / pares de campos: ancho fijo de label (ej. `.br-field--range` con label `3.5rem`).
- Inputs de tabla: planos (sin look de “card” por celda); números a la derecha cuando aplica.
- No apilar labels de distinto ancho en la misma fila de filtros.

Canónico: `bank-reconciliation.component.scss` `.br-field--range` ~L216–230.

### 4.1 Montos en modales de pago (grid 3 columnas)

En modales de detalle de pago (`app-payment-detail-modal` y afines), los totales por medio (Efectivo, Bonos, Cheques, Transferencias, Tarjeta…) deben ir en **CSS Grid de 3 columnas** (`grid-template-columns: repeat(3, minmax(0, 1fr))`), cada par label+input envuelto en una celda (`.payment-detail-summary-item` / `.total-item`). Labels con ancho fijo a la izquierda; inputs numéricos a la derecha y ancho uniforme. No usar filas `flex` con labels sueltos (se desalinean con textos largos como “Transferencias”).

Canónico: `purchase/shared/.../payment-detail-modal.component.scss` (`.payment-detail-summary`); también `cash-receipt` (`.summary-totals-grid`).

### 5. Sin ruido en marcado

- No agregar comentarios HTML/SCSS con la palabra `legacy`/`Legacy`.
- No JSDoc/comentarios que solo describen lo obvio.
- Reutilizar componentes shared (`app-pymes-datepicker`, `app-pymes-toolbar`, watermark, modal-wrapper) antes de inventar controles.

### 6. Validación visual de formularios

Los campos obligatorios deben pintar su borde de **rojo** cuando están inválidos o vacíos, **azul** en estado de focus, y **gris** cuando son válidos. Si el dato se borra, el borde vuelve a rojo inmediatamente.

> Los campos obligatorios deben mostrar el borde de error (rojo) **desde la carga inicial** de la vista (si están vacíos), no solo al hacer blur o intentar guardar. Esto aplica especialmente para agilizar la digitación. El estado rojo debe persistir hasta que el campo contenga un valor válido (pasando por azul en focus y gris al completarse).

Estados UX:
1. **Carga inicial / documento nuevo** (`creating`): obligatorios vacíos → borde rojo de inmediato (no esperar blur ni Save).
2. Inválido / vacío (cualquier momento) → borde rojo `var(--pymes-control-border-invalid, #c78282)` (o `#dc3545` si el tema lo exige).
3. `:focus` (escribiendo) → borde azul estándar (`#86b7fe` + sombra focus Bootstrap).
4. Válido con dato → borde gris `var(--pymes-control-border-color, #d1d1d1)`.
5. Al borrar el valor → rojo de inmediato (actualizar el `FormControl` en `input`/`valueChanges`, no solo en `blur`).

Implementación obligatoria (no reinventar):
- Controles nativos con `formControlName`: clases Angular `.ng-invalid` (y opcionalmente `[class.is-invalid]`). En vistas de captura rápida, el CSS debe pintar `.ng-invalid` **sin exigir** `.ng-touched`.
- Preferir CSS sobre `.ng-invalid` (sin exigir `.ng-touched`) para el rojo inicial. **No** forzar `markAllAsTouched()` / `updateValueAndValidity()` en bootstrap: eso + `form.reset()` con eventos puede disparar NG0103 con `toSignal(valueChanges)`.
- `form.reset(..., { emitEvent: false })` al crear documento (skill `v2-signals-forms-dates`).
- Mixin/token compartido: `@include` de `_pymes-form.scss` / `var(--pymes-control-border-invalid)`.
- `app-pymes-combobox`: `[required]="true"` + reglas `:host` / `::ng-deep` sobre `.pymes-combobox-input` (patrón canónico en `bank-reconciliation` / `deposit-check` / `disbursements`).
- Inputs de monto **sin** `formControlName` (display formateado): proyectar clases del control (`[class.ng-invalid]`, `[class.is-invalid]`) y sincronizar valor en cada input.
- Focus debe ganar sobre inválido (`:not(:focus)` en la regla roja). Controles `disabled` no pintan error.

Canónico: `disbursements.component.scss` (`:host app-pymes-combobox.ng-invalid…`); mixin `control` en `src/styles/_pymes-form.scss`.

---

## Checklist UI

- [ ] ¿Primario = `var(--bs-primary, #561d1e)`?
- [ ] ¿Acciones de grid usan `icon-v2-*`?
- [ ] ¿Modal documental sin botones Cancel/Accept del wrapper (si aplica)?
- [ ] ¿Labels de la misma fila con ancho consistente?
- [ ] ¿Obligatorios: rojo desde carga si vacíos, azul focus, gris válido (clases/token compartidos)?
- [ ] ¿Se ve bien en desktop; no rompe scroll del modal?

---

## Anti-patrones

- `btn btn-outline-secondary` como único affordance de “agregar fila”.
- Thead gris/marrón distinto al vinotinto del resto del ERP.
- Cards con sombra en el hero de un modal de captura.
- Popovers/dropdowns con z-index que queden detrás del overlay del modal (revisar stacking del wrapper).

---

## Referencias canónicas (repo)

| Tema | Archivo |
|------|---------|
| Tokens controles 26px | `PymesPlus_V2.1_Front/src/styles/_pymes-form-tokens.scss` |
| Layout documentos 112/88 | `.../shared/styles/_pymes-document-layout.scss` |
| Tesorería simple (`fit-content`) | `.../deposit-check/deposit-check.component.scss` |
| Vinotinto thead/tabs | `.../manual-reconciliation/manual-reconciliation.component.scss` |
| Labels rango | `.../bank-reconciliation/bank-reconciliation.component.scss` |
| icon-v2 laterales | `.../reconciliation-items-modal/reconciliation-items-modal.component.html` |
| Modal doc sin Cancel | `.../create-bank-note-modal/create-bank-note-modal.component.html` |
| Toolbar shared | `PymesPlus_V2.1_Front/src/app/shared/components/pymes-toolbar/` |

Lógica de formulario/fechas → skill `v2-signals-forms-dates`. Ciclo anular/toolbar → `v2-document-lifecycle`.

## Anexo Tesorería — maquetación canónica (V2.1)

Referencias: `transfer-funds`, `bank-notes`, `bank-reconciliation` (+ modales de partidas).
Al crear una vista nueva de Tesorería, **copia este layout** antes de inventar CSS.

### Shell de documento

1. Host: `:host { display:flex; flex-direction:column; flex:1; min-height:0; height:100%; overflow:hidden; }`.
2. Raíz: `.*-wrapper.dc-wrapper.fade-in` + `[class.block-while-save]="loading()"`.
3. Orden: `app-pymes-header-title` → `.dc-scroll-region` → cuerpo → `app-pymes-toolbar` → `app-pymes-toast`.
4. Cuerpo: `.dc-body` con **ancho ~90%** y `margin: 1% auto 0`.
5. Separadores de sección: `<hr class="legacy-red-line" />` o borde `1.5px solid var(--bs-primary, #561d1e)` / `#7a1f22`.
6. Watermark anulado: `app-pymes-annulled-watermark` dentro del scroll region (no en el overlay).

### Layout de formularios (cabecera)

1. **Labels a la izquierda del control** (fila horizontal), **no** encima, en cabeceras documentales.
2. Patrón campo:
   - `transfer-funds`: `.tf-field.form-group-inline` → `flex-direction: row; align-items: center; gap: 0.45rem`.
   - `bank-notes`: `.bn-field` → row + label fijo.
   - `bank-reconciliation`: `.br-field` / `.br-field--lead` / `.br-field--range`.
   - Documentos Compra: mixin `pymes-document-layout` (`_pymes-document-layout.scss`).
3. **Dos patrones de label (válidos):**
   - **Documentos (Compras y cabeceras documentales multi-columna):** labels de ancho fijo **112px** (principal) y **88px** (compacto), vía mixin `pymes-document-layout($label-w-main: 112px, $label-w-compact: 88px)`. Canónico: `invoice-purchase-costand-expenses` y familia Compra.
   - **Tesorería simple** (p. ej. `deposit-check`): labels con `min-width: fit-content` (sin forzar 112/88). Rangos Desde/Hasta pueden usar ancho corto fijo (**50px** / **3.5rem**) solo cuando el layout lo exige.
   - Filtros de conciliación: lead **7.5rem**; rangos `.br-field--range` **3.5rem**.
4. El control (input / `app-pymes-combobox` / `app-pymes-datepicker`) ocupa el resto: `flex: 1 1 auto; min-width: 0; width: 100%`.
5. Tipografía label: preferir tokens `--pymes-label-font` / `--pymes-label-weight` (11px / 700); `deposit-check` usa 13px / 600 — no mezclar pesos distintos en la misma fila. Color `#3d3d3d` / `#333`, `white-space: nowrap`.
6. **Nuevas vistas** deben usar tokens globales (`var(--pymes-control-h)`, etc. en `src/styles/_pymes-form-tokens.scss`) en lugar de valores hardcodeados de altura/padding.

### Modales privados de Tesorería (OTR / Ver Detalles)

Los modales privados bajo `treasury/shared/components/` (ej. `legalization-otr-modal`) deben maquetarse como el ERP:
- Grid de **2 columnas** (`grid-template-columns: 1fr 1fr; gap: 1rem`) para pares de campos (CC|División, Sección|Dependencia).
- En OTR/Ver Detalles de legalizaciones: **label encima del control** (columna flex), no inline de cabecera documental.
- Observaciones (u otros textos largos): **una sola columna a todo el ancho**.
- Footer con `icon-v2-accept` / `icon-v2-delete` (sin botones Accept/Cancel del wrapper).
- Montar el modal solo con `@if (isOpen)` y pasar `[options]` con **referencias estables** (`stabilizeComboboxOptions`) para evitar NG0103 en `PymesComboboxComponent.showAllOptions()`.

Canónico: `treasury/shared/components/legalization-otr-modal/`.

### Filas, gaps y grids

1. Filas = **CSS Grid**, no filas Bootstrap `row/col` para cabecera.
2. Gaps típicos de fila: **`0.45rem 0.85rem`** (bank-notes / transfer-funds) o **`12px 16px`** (header conciliación).
3. `margin-bottom` de fila ~**0.45rem** cuando hace falta (transfer-funds).
4. Variantes de columnas:
   - Estructura base de cabecera: `repeat(4, minmax(0, 1fr))` (alineación vertical uniforme).
   - Org 4 campos: las 4 columnas llenas (CC / división / sección / dependencia).
   - Fila con menos campos (ej. consecutivo / comprobante / fecha): ocupar las primeras columnas y **dejar vacías** las restantes.
   - Campos anchos (Responsable / Observaciones): `grid-column: 1 / span 3`; el valor/voucher queda en la 4.ª columna.
5. Radios de tipo centrados en la primera sección (`.tf-type` / `.bn-type`), gap amplio (~1.4–2.5rem).
6. Para distribuir campos en cabeceras, usar CSS Grid con columnas uniformes (ej. `repeat(4, 1fr)`). Si una fila tiene menos campos que la estructura, dejar los espacios restantes vacíos para mantener la alineación vertical con las filas inferiores. Los textareas de observaciones (con label a la izquierda) deben alinearse a la columna del campo de valor/responsable.
7. **Totales (3 parciales + 2 finales):** cuando haya 3 totales parciales (Descuento, IVA, Rete) y dos totales finales (Subtotal, Total), usar Grid de 4 columnas: los 3 parciales en las columnas 1, 2 y 3, y la columna 4 vacía para esos parciales. Los totales finales se alinean a la derecha en la columna 4 (apilados Subtotal → Total). Canónico: `legalizations` (`.lg-totals` / `.lg-totals__final`).
8. **Campos condicionales:** cuando aparezcan campos condicionales (ej. Saldo Actual y Cuenta al seleccionar un Responsable), deben seguir la misma estructura de grid que la fila superior (usualmente `grid-column: span 2` para cada uno) para mantener la alineación vertical simétrica. Canónico: `legalizations` (`.lg-row--balance` + `.lg-field--span-2`).
9. **Panel de captura / impuestos:** Valor / %Dsc / %IVA / %RTF van en **una sola fila horizontal** del grid `repeat(4, minmax(0, 1fr))` (1 campo por columna), alineados con Centro de Costo / División / Sección / Dependencia. Combobox: `min-width: 0` + ellipsis. Canónico: `legalizations` (`.lg-capture`).
10. **6 líneas divisorias documentales:** en maquetas documentales, las 6 líneas (`hr.legacy-red-line`) deben envolver los grupos lógicos: 1) Filtros/Radios → cabecera, 2) Cabecera principal → campos condicionales, 3) Campos condicionales → Org, 4) Org → Tabla de detalle, 5) Tabla → Totales, 6) Totales → Observaciones. Canónico: `legalizations`.

### Tamaños de controles (canónico = tokens)

Fuente de verdad: `src/styles/_pymes-form-tokens.scss` + mixin `@mixin control` en `_pymes-form.scss`.
Referencias: `deposit-check`, `invoice-purchase-costand-expenses` / `pymes-document-layout`.

1. Altura estándar de input/combobox/datepicker: **`var(--pymes-control-h)` → 26px**. No hardcodear 30px.
2. `form-control`: padding **`var(--pymes-control-padding-y/x)` → 2px 7px**, font **`var(--pymes-control-font)` → 12px**, border `#d1d1d1` / `var(--pymes-control-border-color)`, radius **4px**.
3. Botones de formulario: **`var(--pymes-button-h)` → 26px**.
4. Disabled: fondo `#e8e3e3` / `var(--pymes-control-bg-disabled)` (no gris Bootstrap genérico).
5. Focus: borde/outline azul Bootstrap en captura; acentos de módulo vinotinto `#7a1f22` / `var(--bs-primary, #561d1e)`.
6. **Todos los campos numéricos (consecutivos, montos, saldos, valores) deben tener `text-align: right;` para facilitar la lectura.** Aplica a inputs, celdas de tabla (`td`, columnas Cuota / Saldo / Valor / Doc. Nº) y cualquier campo que contenga números (clases tipo `.tf-money` / `.ds-input--money` / `.dv-num`). Solo el input o la celda: los labels y los encabezados de tabla no cambian. Canónico: `disbursement-vouchers` (`.dv-num`, `.dv-table__num`).
7. Consecutivos y números de comprobante: también a la derecha (misma regla del punto 6).
8. **`app-pymes-combobox` / `app-pymes-datepicker` no heredan los estilos del host:** su `<input class="form-control …-input">` vive dentro del componente compartido (encapsulación), así que `.mi-campo .form-control` **no** lo alcanza y toma el `.form-control` de Bootstrap (~38px). Hay que declarar `::ng-deep .pymes-combobox, .pymes-combobox-input { min-height: var(--pymes-control-h); padding-y/x con tokens; font-size: var(--pymes-control-font) }` sobre una clase del host (`.dc-combobox` / `.dv-combobox`). No usar `height`/`max-height`/`!important`: solo `min-height` + padding con tokens. Botones: `min-height: var(--pymes-button-h)`. Labels de Tesorería simple: `min-width: fit-content` (patrón `deposit-check`).
9. **Prohibido** declarar `height/min-height: 30px` o `padding: 4px 8px` como “estándar” en vistas nuevas; migrar vistas legacy de Tesorería a tokens cuando se toquen.

### Tablas / grids de detalle

Ver sección **"Diseño de Tablas de Tesorería"** más abajo (canónico `bank-notes`).

### Diseño de Tablas de Tesorería

Referencia canónica: `cash-and-banks/bank-notes` (`.bn-table` / `.bn-grid-scroll` / `.bn-grid-actions`).

1. Contenedor scroll: borde `#e4e4e4`, radius `4px`, `overflow: auto`.
2. Tabla custom (**no** Bootstrap `table` / `table-sm` / `table-striped`): `font-size: 12px; border-collapse: collapse; table-layout: fixed`.
3. Thead sticky: fondo `#7a1f22`, texto blanco, `font-weight: 700`, centrado.
4. Celdas: padding `0.35rem 0.45rem`; borde inferior `1px solid #ececec`.
5. Inputs/combos en grilla editable: **seamless** (sin borde, fondo transparente, altura `var(--pymes-control-h)`); montos a la derecha.
6. Acciones laterales: columna aparte; `icon-v2-plus` color `#28a745`, `icon-v2-delete` color `#7a1f22`, `font-size: 20px`, sin caja Bootstrap.
7. Fila seleccionada: fondo `#f7f1f1`.
8. Sin paginación nativa; el scroll va en el contenedor.

Nota: las tablas de **selección** (sin edición de celdas) pueden omitir los botones +/X, pero mantienen colores de thead/borde y tipografía. Canónicos adicionales: `deposit-check`, `refund-check`.

En **Conciliación Bancaria**, las filas de estado (`matched` / `annulled` / `ppp`), la zebra de lectura y los CTAs de flujo son **excepciones permitidas**. El resto del shell de tabla (thead `#7a1f22`, contenedor `#e4e4e4`, padding `0.35rem 0.45rem`, borde inferior `#ececec`, +/`X` estándar) debe seguir `bank-notes`.

### Modales (Tesorería)

1. Usar **`app-pymes-modal-wrapper`** (shared). No existe `app-pymes-modal`.
2. Modales de documento / detalle de pago: el componente hijo **ya incluye** el wrapper (ej. `app-payment-detail-modal`). El host solo hace:
   ```html
   <app-payment-detail-modal
     [isVisible]="..."
     [payment]="paymentAmount()"
     [paymentReceipt]="..."
     [tabs]="..."
     [requireExactPayment]="true"
     [disabled]="..."
     [documentDate]="..."
     (saved)="..."
     (closed)="..."
   />
   ```
   Colocar el tag **fuera** del `.dc-wrapper` (sibling), igual que `transfer-funds`.
3. **Nunca** envolver de nuevo en otro `app-pymes-modal-wrapper` (doble modal).
4. Documentales: `[showCancelBtn]="false"` / `[showAcceptBtn]="false"`; cierre por `×` (`onDismiss`/`onCancel`).
5. Confirmaciones puntuales sí pueden mostrar Accept/Cancel.
6. Overlay CDK: centrado vía `global().centerHorizontally().centerVertically()` + panel `.pymes-modal-panel`.
7. Token `--pymes-overlay-min-width: 1000px` alinea el overlay al **canvas** (no al viewport completo). Si se pide centrado viewport, ajustar `styles.scss` (regla del wrapper), no el SCSS de la vista.
8. Bindings estables: no usar `form.getRawValue()` en el template del modal; preferir `computed`/método (`voucherTarget()` / `paymentAmount()`).
9. Comprobante de **egreso** → `app-payment-detail-modal` (purchase / “Pago Realizado”), como `transfer-funds`. No usar el de cash-receipt (“Pago Recibido”) para desembolsos.

### Checklist rápido al crear vista Tesorería

- [ ] Shell `dc-wrapper` + `dc-body` 90% + toolbar shared
- [ ] Labels: patrón Documentos (112/88) o Tesorería simple (`fit-content`), coherente en la fila
- [ ] Filas en CSS Grid + gaps 0.45rem / 0.85rem (o tokens `--pymes-field-gap-*`)
- [ ] Controles altura **26px** vía `--pymes-control-h` (padding 2px 7px); todo campo numérico (consecutivos, montos, saldos, valores, celdas de tabla) con `text-align: right`
- [ ] Totales 3+2: Grid 4 cols (parciales 1–3; Subtotal/Total en col 4)
- [ ] 6 `hr.legacy-red-line` envolviendo grupos lógicos (radios → cabecera → condicionales → org → tabla → totales → obs); radios de tipo centrados
- [ ] Thead sticky `#7a1f22`; inputs seamless; + `#28a745` / X `#7a1f22` (`icon-v2-*`, 20px)
- [ ] Modales: componente shared correcto, sin doble wrapper, sibling del wrapper de página
