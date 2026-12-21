# Cartera Supervisores · Distrosol (SPV)

App web de uso interno para los supervisores de ventas de Distrosol. Sirve como apoyo en las visitas a clientes y en los coachings: muestra la cartera de cada promotor con el **volumen de cerveza año contra año** y el **share de CMQ del censo Thomas** de cada cliente.

**Link de la app:** https://analistaventas-distrosol.github.io/SPV_DISTROSOL/index_SPV.html

## Cómo se usa
1. La primera vez pide la contraseña. Después queda guardada en el celular.
2. El supervisor elige su nombre y ve a sus promotores, con su variación de volumen.
3. Entra a un promotor y elige una ruta (LUJU, MAVI, MISA, DOM) o toda la cartera.
4. En la lista de clientes puede buscar, filtrar (caen más de 10 %, crecen, nuevos, sin venta, sin censo) y ordenar (nombre, volumen, caída, menor share).
5. En la ficha del cliente ve:
   - **Volumen (HL):** acumulado del año contra el mismo período del año anterior, o mes a mes.
   - **Share CMQ del censo Thomas:** total, por segmento y por calibre, censo actual contra censo anterior.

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
  - Promotor = primeros dígitos de la ruta de venta (ruta 112 → promotor 1).
  - Ruta según días de visita: LUN/JUE = LUJU · MAR/VIE = MAVI · MIE/SAB = MISA · DOM = ruta 14 On Premise. Si el cliente se visita uno solo de los dos días, cuenta igual en esa ruta.
- **Volumen**: BigQuery `distrosol_gold.fact_ventas_mensual`, división CERVEZAS, consulta **VOLUMEN_APP**. Solo meses cerrados.
- **Censo**: análisis del censo Thomas (hojas CALC_ACT y CALC_ANT) → `censo_SPV.csv`.
  - Share = HL CMQ ÷ (HL CMQ + HL CCU + HL Otros).

## Cómo actualizar los datos
1. En el Excel *INFORMACIÓN API*: **Datos → Actualizar todo**.
2. Exportar las hojas como **CSV UTF-8**:
   - UNIVERSO_APP → `universo_SPV.csv`
   - VOLUMEN_APP → `volumen_SPV.csv`
3. Abrir `generador_SPV.html`, cargar los 3 CSV (más `censo_SPV.csv`) y la contraseña → **Generar**.
4. En este repositorio: **Add file → Upload files** → subir `datos_SPV.enc.json` (reemplaza al anterior) → **Commit changes**.

El censo se actualiza solo cuando llega un censo nuevo.
Si se cambia la contraseña en el generador, la app se la va a pedir de nuevo a todos.
