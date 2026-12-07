---
name: v2-code-architect
description: >-
  Modulariza pantallas V2.1: PayloadBuilder, DocumentLoader, helpers puros,
  facades y servicios tipados sin inventar contratos Rails. Use when
  refactoring components, extracting helpers, structuring services, or
  separating Manual/Auto document flows in PymesPlus_V2.1_Front.
---

# V2 Code Architect

Arquitectura modular transversal (Tesorería, Nómina, FE, etc.) con paridad 1:1.

## Cuándo aplicar

- El componente host crece (> lógica de payload, carga, cascadas, grids).
- Hay que extraer helpers, builders, loaders o facades.
- Se separan flujos Manual vs Automático / Nuevo vs Edición.
- Se tipan modelos de request/response sin inventar campos.

## Principio

**El host orquesta; la lógica pura vive fuera.**  
El `.component.ts` cablea signals/forms/HTTP; no embebe el shape completo del payload ni parsers largos.

---

## Patrones obligatorios

### 1. PayloadBuilder

Función pura: `formRaw + doc + catálogos + totales → payload API`.

- Tipar input (`*PayloadFormRaw`, `*PayloadBuildInput`) y output (`*Payload`).
- Preservar campos de estado del documento (ej. `annuled` desde `doc`, no hardcode `0`).
- Los `PayloadBuilders` deben tener métodos diferenciados o lógica condicional para **`create` (POST)** y **`update` (PUT)**. En `update`, el builder debe partir del documento original (`currentDoc`) con **deep clone** y aplicar un **merge/overlay** con los valores del formulario (`getRawValue()`), preservando campos anidados y arrays que no se editan en la UI (metadatos, `paymentDetails`/`documentDetails` completos, FKs `NOT NULL`). En `create` sí puede armarse un body más acotado.
- Referencia: `bank-note-payload.builder.ts`; update canónico: `disbursement-payload.builder.ts` (rama con `documentHeaderId`).

### 2. DocumentLoader

Función pura: `doc API → patch de formulario + filas detalle + flags`.

- Referencia: `bank-note-document.loader.ts` (`toFormPatchFromDocument`).

### 3. Helpers / resolvers / calculators

| Tipo | Responsabilidad | Ejemplo |
|------|-----------------|--------|
| `*.mapper.ts` | API ↔ filas UI | `bank-note-movements.mapper.ts` |
| `*.calculator.ts` | Totales / bases | `bank-note-totals.calculator.ts` |
| `*.validators.ts` | Reglas de guardado | `bank-note-save.validators.ts` |
| `*.helper.ts` / `*.resolver.ts` | Cascadas, matching | `bank-note-org-cascade.helper.ts`, `linked-movement.resolver.ts` |
| `*-source-prefix.helper.ts` (o equivalente) | Catálogos / labels / validaciones por tipo condicional | `loans-made-source-prefix.helper.ts` |
| `*.facade.ts` | Catálogos / bootstrap | `bank-note-catalog.facade.ts` |
| `*.ui-helpers.ts` | Texto/flags UI puros | `bank-note-modal.ui-helpers.ts` |

**Lógica condicional pesada (tipos / radios / `sourcePrefix`):** para vistas con muchos ramos (ej. `sourcePrefix` en préstamos: opciones, label de tercero, `by_param` PUC, limpieza de IDs), crear un helper específico (`*-source-prefix.helper.ts` o nombre del dominio) que centralice catálogos, labels y reglas de cada tipo. **No** llenar el componente principal de `if/else` / `switch` repetidos. Canónico: `loans-made/helpers/loans-made-source-prefix.helper.ts`.

### 4. Servicio HTTP

- Un método = un contrato conocido (path + params + body ya usados en Legacy/V2.1).
- Normalizar respuesta en el servicio si Legacy es inconsistente; no en la plantilla.
- Referencia: `bank-reconciliation.service.ts`, `bank-notes.service.ts`.

### 5. Host component

- Signals/`computed` para modo, toolbar, doc actual.
- Delega build/load/validate a helpers.
- No duplicar lógica Manual dentro de Automática (ni viceversa).

---

## Reglas duras

1. **Host orquesta; helpers calculan.** Si una función no necesita `inject()`/`this`, sácala a `.ts` puro.
2. **No inventar campos** en payload/modelos. Copiar nombres del servicio Legacy/V2.1 o de `docs/audits/`.
3. **Separar flujos** Manual/Auto o documento A/B sin compartir estado mutable frágil.
4. **Tipar** inputs/outputs de builders; evitar `any` en el borde del API.
5. **Un helper = una responsabilidad** (payload ≠ totales ≠ validación ≠ grid).
6. **Condicionales de tipo/dominio** → helper dedicado (no `if/else` masivo en el host).
7. **Higiene de comentarios** → ver sección siguiente.
8. **Límite de líneas** → ver sección siguiente.

---

## Límite de Líneas y Modularización

Ningún archivo debe crecer sin control. Si se acerca al techo, **extrae antes** de seguir agregando lógica.

### TypeScript (`.ts`)

- **Techo duro:** ningún archivo `.ts` debe superar **900 líneas**.
- **Meta:** mantener archivos entre **600 y 800 líneas**.
- Si el host (`.component.ts`) se acerca al límite: extrae a helpers (`*-payload.builder.ts`, `*-document.loader.ts`, `*-validators.ts`, `*-totals.calculator.ts`, `*-options.helper.ts`, `*-form-state.helper.ts`, `*.facade.ts`) o divide en subcomponentes.
- Preferir funciones puras testeables sin TestBed; el host solo cablea signals/forms/HTTP.

### HTML (`.html`)

- **Techo:** si una plantilla supera **~400 líneas**, dividir en subcomponentes (header, org, detalle, totales, etc.) en lugar de un monolito de template.
- Los subcomponentes reciben inputs/outputs claros; no reimplementar contratos API en el hijo.

### Anti-patrón

- Seguir pegando métodos en el host “porque ya está ahí” cuando el archivo ya supera ~800 líneas.

---

## Política de Comentarios (Higiene de Código)

El código debe hablar por sí solo. Los comentarios son la excepción, no la norma.

### Prohibido

- Narrar lo obvio (`// suma los valores`, `// cierra el modal`, `// asigna el id`).
- Palabras de contexto de migración en el **código fuente**: `Legacy`, `legacy`, `V2.1`, `V2`, `Antiguo`, `Nuevo` (como etiqueta de versión). Esas palabras son solo para la conversación / docs / skills, **no** para `.ts`/`.html`/`.scss`.
- JSDoc redundante en cada método/función que solo repite el nombre o los tipos ya tipados (salvo API pública de librería o convención explícita del repo).
- Bloques largos de comentario “tutorial” encima de lógica trivial.

### Permitido

- 1–2 líneas que expliquen el **por qué** (workaround, invariante de negocio, contrato del backend no obvio).
- Ejemplos válidos: `// Evita NG0103: misma ref si ids/labels no cambian` · `// Backend exige ISO; date-only provoca 500`.

### Mal vs Bien

```ts
// MAL
// Suma el subtotal menos el interés
const total = subtotal - interest;

// Cierra el modal de pago
this.isPaymentModalOpen.set(false);

/** Obtiene el centro de costo por id */
function findCostCenter(id: number) { ... }

// Bien: copia del modelo legacy para el POST
const body = deepClone(doc);
```

```ts
// BIEN
// DivisionId NOT NULL en BD: bloquear save si falta
if (positiveOrgId(divisionId) == null) return;

// Evita NG0103: reusa el array de options si el contenido no cambió
return stabilizeComboboxOptions(cache, items, mapItem, keyFn);

const body = deepClone(doc); // sin comentario si el nombre ya basta
```

---

## Anti-patrones

- Payload armado inline en `save()` con 80 líneas.
- Modal hijo llamando Rails “a ciegas” sin pasar por el servicio del módulo.
- Copiar/pegar matching Manual ↔ Auto en el component.
- Comentarios narrativos, JSDoc decorativo o menciones `Legacy`/`V2.1` en fuente (ver Política de Comentarios).
- Host o helper `.ts` > 900 líneas / plantilla `.html` > ~400 sin dividir (ver Límite de Líneas).

---

## Checklist al extraer

- [ ] ¿El builder/loader es testeable sin TestBed?
- [ ] ¿El payload incluye estado real del doc (`annuled`, ids, shortWord)?
- [ ] ¿En update/PUT el builder parte de deep clone de `currentDoc` (no whitelist vacía)?
- [ ] ¿Manual y Auto siguen funcionando tras el extract?
- [ ] ¿Sin comentarios prohibidos (narrativos / Legacy / JSDoc vacío)?
- [ ] ¿Cada `.ts` ≤ 900 líneas (meta 600–800)? ¿HTML ≤ ~400 o ya partido en subcomponentes?
- [ ] ¿`npx tsc -p tsconfig.app.json --noEmit` pasa? (skill `v2-safe-audit-exec`)

---

## Referencias canónicas (repo)

Base modal nota:

`PymesPlus_V2.1_Front/src/app/pages/treasury/cash-and-banks/bank-reconciliation/modals/create-bank-note-modal/`

| Archivo | Rol |
|---------|-----|
| `bank-note-payload.builder.ts` | Payload + `annuled` desde doc (~L176) |
| `.../disbursements/helpers/disbursement-payload.builder.ts` | Update = deep clone `currentDoc` + overlay form |
| `bank-note-document.loader.ts` | Doc → form patch |
| `bank-note-totals.calculator.ts` | Totales |
| `bank-note-save.validators.ts` | Validación pre-save |
| `bank-note-org-cascade.helper.ts` | Cascada CC/división |
| `bank-note-catalog.facade.ts` | Catálogos |

Otras:

- `.../bank-reconciliation/helpers/linked-movement.resolver.ts` — matching puro
- `.../bank-reconciliation/services/bank-reconciliation.service.ts` — HTTP + fechas
- `.../bank-notes/services/bank-notes.service.ts` — CRUD + `cancelBankNote`
