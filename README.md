# Simulador de Presupuesto

Prueba de concepto de un simulador de presupuesto personal hecho con **HTML, CSS y JavaScript puro**, en un solo archivo (`index.html`), sin librerías.

Permite registrar **ingresos y gastos**, ver los **totales y el saldo** en tiempo real, **filtrar** el historial y conservarlo en el navegador con **localStorage**.

## Funcionalidades

- Alta de movimientos con tipo (ingreso/gasto), descripción, monto y categoría.
- Resumen de ingresos, gastos y saldo (el saldo se pinta en rojo si es negativo).
- Historial con filtro: Todos / Ingresos / Gastos.
- Eliminación individual y borrado completo con confirmación dentro de la página.
- Validación de formulario con mensajes junto a cada campo.
- Persistencia: el historial sigue ahí después de recargar la página.
- Diseño responsivo, glassmorphism y animaciones (respeta `prefers-reduced-motion`).

## Cómo usarlo

- **En línea:** abre la URL de GitHub Pages del repositorio.
- **Local:** abre `index.html` directamente en el navegador.

---

## Guía de temas: dónde está cada uno

Cada tema está marcado en el código con una etiqueta como `[TEMA 1]`. Abre `index.html` y busca la etiqueta con **Ctrl+F**. Los números de línea son aproximados y pueden moverse si el archivo cambia.

| # | Tema | Lenguaje | Dónde está | Línea aprox. |
|---|------|----------|------------|--------------|
| 1 | Variables en `:root` | CSS | Bloque `:root { ... }` | 40 |
| 2 | Flexbox | CSS | `header`, `.formulario`, `.filtros`, `.movimiento` | 176, 268, 358, 387 |
| 3 | CSS Grid | CSS | `.resumen`, `.layout` | 210, 253 |
| 4 | `.map()` | JS | `renderHistorial()` | 739 |
| 5 | `.filter()` | JS | `obtenerFiltrados()` y `eliminarMovimiento()` | 718, 725 |
| 6 | `.reduce()` | JS | `calcularTotales()` | 694 |
| 7 | Validación sin `alert()` | JS + HTML | `validarFormulario()` y `<small class="error">` | 626, 491 |
| 8 | localStorage con JSON | JS | `cargarMovimientos()` y `guardarMovimientos()` | 588, 597 |
| Extra | Glassmorphism | CSS | Clase `.glass` | 139 |
| Extra | Animaciones | CSS + JS | `@keyframes` y `animarNumero()` | 108, 670 |

### 1. Variables en `:root`

`:root` representa al elemento `<html>`. Las variables (custom properties) declaradas ahí con la forma `--nombre: valor` son **globales**, y cualquier regla las lee con `var(--nombre)`.

```css
:root {
  --color-primario: #3f6f6a;
  --radio: 20px;
}
.btn { background: var(--color-primario); border-radius: var(--radio); }
```

**Por qué sirve:** si cambias un valor en un solo lugar, cambia en toda la página. Aquí se usan para la paleta de colores, los radios, las sombras, el desenfoque del vidrio y la duración de las transiciones.

### 2. Flexbox

`display: flex` acomoda a los hijos en **una sola dimensión**, en fila o en columna.

| Dónde | Para qué |
|-------|----------|
| `header` | Logo a la izquierda y botón a la derecha (`justify-content: space-between`, `align-items: center`). |
| `.formulario`, `.campo` | Campos apilados (`flex-direction: column` + `gap`). |
| `.filtros` | Botones en fila; `flex-wrap: wrap` los baja de línea si no caben. |
| `.movimiento` | Cada fila del historial: icono, descripción que crece con `flex: 1`, monto y botón. |

### 3. CSS Grid

`display: grid` acomoda en **dos dimensiones**, filas y columnas.

```css
.resumen {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
}
```

- `.resumen`: las tres tarjetas (ingresos, gastos, saldo). `repeat(auto-fit, minmax(220px, 1fr))` crea tantas columnas como quepan, de mínimo 220px cada una, así que se adapta al ancho sin media queries.
- `.layout`: el formulario y el historial en dos columnas (`1fr 1.6fr`). Con una media query pasa a una sola columna en pantallas de menos de 800px.

**Flexbox vs Grid:** Flexbox sirve para alinear elementos en una línea; Grid, para maquetar una cuadrícula.

### 4. `.map()`

Transforma **cada elemento** de un arreglo y devuelve un **arreglo nuevo del mismo tamaño**. En `renderHistorial()` cada objeto movimiento se convierte en un string de HTML `<li>...</li>`, y `.join('')` los une para insertarlos en la lista.

```js
listaHistorial.innerHTML = lista
  .map(mov => `<li class="movimiento ${mov.tipo}">...</li>`)
  .join('');
```

### 5. `.filter()`

Devuelve un **arreglo nuevo** solo con los elementos que cumplen la condición. No modifica el original. Se usa dos veces:

```js
// Filtrar por tipo (botones Todos / Ingresos / Gastos)
movimientos.filter(mov => mov.tipo === filtroActual);

// Eliminar: quedarse con todos menos el que tiene ese id
movimientos = movimientos.filter(mov => mov.id !== id);
```

### 6. `.reduce()`

Recorre el arreglo **acumulando** un resultado y lo reduce a un solo valor. En `calcularTotales()` el valor inicial es `{ ingresos: 0, gastos: 0 }`, y en cada vuelta se suma el monto donde corresponde según su tipo.

```js
const totales = movimientos.reduce((acumulador, mov) => {
  if (mov.tipo === 'ingreso') acumulador.ingresos += mov.monto;
  else acumulador.gastos += mov.monto;
  return acumulador;
}, { ingresos: 0, gastos: 0 });

const saldo = totales.ingresos - totales.gastos;
```

### 7. Validación sin `alert()`

`alert()` interrumpe al usuario y no le dice qué campo está mal. En su lugar:

1. El `<form>` lleva `novalidate` para desactivar los globos nativos del navegador.
2. Cada campo tiene un `<small class="error">` vacío debajo.
3. `validarFormulario()` revisa las reglas: tipo elegido, descripción de 3 caracteres o más y monto mayor a 0. Si algo falla, escribe el mensaje en ese `<small>` y agrega la clase `.invalido`, que pone el borde en rojo y sacude el campo.
4. El error se limpia en cuanto el usuario corrige el campo.
5. Si todo es válido, aparece "✓ Movimiento agregado" dentro de la página.

El botón "Borrar historial" tampoco usa `confirm()`: el primer clic cambia el texto a "¿Seguro? Clic de nuevo" y el segundo clic borra.

### 8. localStorage con JSON

`localStorage` guarda datos en el navegador que **sobreviven a recargar la página**, pero **solo guarda texto**. Por eso el arreglo se convierte a JSON:

```js
// Guardar: arreglo -> texto
localStorage.setItem(CLAVE_STORAGE, JSON.stringify(movimientos));

// Cargar: texto -> arreglo (o [] si no hay nada)
const texto = localStorage.getItem(CLAVE_STORAGE);
return texto ? JSON.parse(texto) : [];
```

`cargarMovimientos()` va dentro de un `try/catch` por si el texto guardado estuviera dañado. Los datos se guardan después de cada alta y cada eliminación.

### Extra: Glassmorphism y animaciones

- **Glassmorphism (`.glass`)**: fondo semitransparente (`rgba`), `backdrop-filter: blur()` para desenfocar lo que hay detrás, y un borde claro con sombra suave. Detrás hay tres manchas de color difuminadas (`.fondo`) para que el efecto se note.
- **Animaciones (`@keyframes`)**:
  - `aparecer`: entrada escalonada de las tarjetas.
  - `entrar` / `salir`: movimiento que se agrega o se elimina.
  - `sacudir`: campo con error.
  - `flotar`: manchas del fondo.
- **`animarNumero()`**: los totales cuentan hasta su nuevo valor con `requestAnimationFrame`.
- **Accesibilidad**: con `@media (prefers-reduced-motion: reduce)` las animaciones se desactivan para quien lo prefiera.

---

## Estructura

```
├── index.html   # Simulador completo (HTML + CSS + JS)
└── README.md    # Esta guía
```

## Publicación en GitHub Pages

1. Sube `index.html` y `README.md` a la raíz del repositorio.
2. En GitHub ve a **Settings → Pages**.
3. En **Source** elige *Deploy from a branch*, la rama `main` y la carpeta `/ (root)`.
4. Guarda; en uno o dos minutos la página queda en `https://<usuario>.github.io/<repositorio>/`.
