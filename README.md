# Cartera Supervisores · Distrosol (SPV)

App web de uso interno para el jefe de ventas y los supervisores de Distrosol. Sirve como apoyo en las visitas a clientes y en los coachings: muestra, del distribuidor al cliente, el **volumen de cerveza y de UNG año contra año** y el **share de CMQ en cerveza del censo Thomas**.

**Link de la app:** https://analistaventas-distrosol.github.io/SPV_DISTROSOL/index_SPV.html

## Cómo se usa
1. La primera vez pide la contraseña. Después queda guardada en el celular.
2. Cada usuario elige su nombre:
   - **Jefe de ventas (Maximiliano Campellone):** ve el avance de todo Distrosol y entra a cada supervisor.
   - **Supervisor:** ve el avance de su equipo y a sus promotores.
   - Debajo del avance está **★ Clientes TOP** (ver más abajo).
   - El avance tiene 3 filas: volumen cerveza, volumen UNG y share CMQ cerveza del censo (ponderado por volumen).
3. Entra a un promotor y elige una ruta (LUJU, MAVI, MISA, DOM) o toda la cartera.
4. En la lista de clientes (código · razón social, con el nombre de fantasía debajo) puede buscar, filtrar (★ TOP, caen más de 10 %, crecen, nuevos, sin venta, sin censo) y ordenar (razón social, volumen, caída, menor share).
5. En la ficha del cliente ve:
   - **Volumen cerveza (HL):** acumulado del año contra el mismo período del año anterior, o mes a mes.
   - **Share CMQ cerveza del censo Thomas:** total, por segmento y por calibre, censo actual contra censo anterior.

## Clientes TOP
- **Selector Total / Cerveza / UNG:** arriba de la lista y en la ficha. Cada opción tiene su propio ranking, peso, meses con compra, alerta y productos.
- **Criterio:** los clientes con más HL (total, solo cerveza o solo UNG, según el selector) en los últimos 12 meses cerrados, entre los que compraron al menos la cantidad mínima de meses que se carga en el generador (propuesto: 8 de 12). Son 20 por mesa y 10 por canal (solo canales con 10 clientes o más en la mesa). Los tres números se cambian en el generador.
- **Peso:** HL del cliente ÷ HL de toda la mesa (o del canal) en esos 12 meses.
- **Alerta:** no compró en el último mes cerrado, o en los últimos 3 meses cerrados cayó más de 10 % contra los mismos 3 del año anterior.
- **En la ficha:** puesto, peso, HL por mes con compra, meses con compra, HL de la competencia según el censo, otros códigos con la misma razón social, los 8 productos que más compra y los que dejó de comprar.
- **Dejó de comprar:** compró 0,25 HL o más en los mismos 3 meses del año anterior y nada en los últimos 3. No se listan productos que en el último mes vendieron menos de 0,5 HL en todo Distrosol (discontinuados o sin stock).
- Si un cliente tiene mucho volumen pero compró menos meses que el mínimo, aparece aparte, al final de la lista.

## Archivos del repositorio
| Archivo | Qué es |
|---|---|
| `index_SPV.html` | La app. |
| `datos_SPV.enc.json` | La base de datos **cifrada** con la contraseña. Sin la clave no se puede leer. |
| `generador_SPV.html` | Herramienta para armar `datos_SPV.enc.json`. Procesa todo en la computadora de quien la usa; no tiene datos. |
| `README.md` | Este archivo. |

> ⚠️ **Nunca subir archivos CSV ni Excel a este repositorio.** El repositorio es público: solo la base cifrada está protegida.

## De dónde salen los datos
- **Universo de clientes** (promotor, supervisor, ruta, canal): BigQuery `distrosol_gold.dim_cliente` + `dim_vendedor`, consulta **UNIVERSO_APP** del Excel *INFORMACIÓN API*.
  - Promotor = primeros dígitos de la ruta de venta (ruta 112 → promotor 1). Solo promotores 1 a 18 de los 3 supervisores.
  - Ruta según días de visita: LUN/JUE = LUJU · MAR/VIE = MAVI · MIE/SAB = MISA · DOM = ruta 14 On Premise. Si el cliente se visita uno solo de los dos días, cuenta igual en esa ruta.
- **Volumen**: BigQuery `distrosol_gold.fact_ventas_mensual`, consulta **VOLUMEN_APP**, en HL. Solo meses cerrados.
  - `hl_cerveza`: división CERVEZAS.
  - `hl_ung`: unidad de negocio UNG sin envases (ENV GASEOS/AGUA).
- **Productos** (detalle de los clientes TOP): `fact_ventas_mensual` + `dim_producto`, consulta **PRODUCTOS_APP**. Marca y calibre por cliente, en HL: últimos 12 meses, últimos 3, mismos 3 del año anterior y último mes. QUILMES CLASICA se suma a QUILMES.
- **Censo**: análisis del censo Thomas (hojas CALC_ACT y CALC_ANT) → `censo_SPV.csv`.
  - Share = HL CMQ ÷ (HL CMQ + HL CCU + HL Otros). Mismo criterio del tablero CMQ (sin vinos value ni Gancia 0.0).
  - El censo se cruza por código de cliente: cada cliente aparece en su cartera actual, aunque en el censo figure con otro promotor.

## Cómo actualizar los datos (cuando cierra el mes)
1. En el Excel *INFORMACIÓN API*, actualizar las consultas **UNIVERSO_APP**, **VOLUMEN_APP** y **PRODUCTOS_APP** (panel *Consultas y conexiones* → clic derecho → Actualizar). No hace falta *Actualizar todo*.
2. Guardar cada hoja como **CSV UTF-8**:
   - UNIVERSO_APP → `universo_SPV.csv`
   - VOLUMEN_APP (hoja *Consulta1*) → `volumen_SPV.csv`
   - PRODUCTOS_APP → `productos_SPV.csv`
3. Abrir `generador_SPV.html`, cargar esos 3 CSV y `censo_SPV.csv`, escribir la contraseña → **Generar**.
   - El generador deja afuera solo a los promotores que no son del 1 al 18.
   - Si Volumen y Productos no llegan al mismo mes, avisa y no genera.
4. En este repositorio: **Add file → Upload files** → subir `datos_SPV.enc.json` (reemplaza al anterior) → **Commit changes**.
5. Esperar 1 o 2 minutos y abrir la app con Ctrl + F5.

El censo se actualiza solo cuando llega un censo nuevo.
Si se cambia la contraseña en el generador, la app se la va a pedir de nuevo a todos.
