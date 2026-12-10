# Banda de volatilidad

¿**Qué meses se salieron de lo normal**? Las ventas de cada mes frente a una banda hecha con los **seis meses anteriores**: su media ± una desviación estándar. Un punto verde marca el mes que quedó por encima y uno rojo el que quedó por debajo. Todo con cálculos visuales sobre `WINDOW`, sin ninguna medida nueva en el modelo.

[English below](#english)

![Banda de volatilidad](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Banda_Volatilidad.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el tablero está en la página **«Banda de volatilidad»** (en español) y **«Volatility band (EN)»** (en inglés): cabecera, segmentador de categoría, tarjetas, la banda y una tabla con el estado de cada mes.

```
Banda_Volatilidad/
├── pbip/                    el informe + su modelo, en texto
├── banda-volatilidad.dax    los cálculos visuales (ES y EN), para copiar
└── Banda_Volatilidad.zip    todo lo anterior
```

## Qué hace cada cálculo, en llano

| Cálculo visual | Qué hace |
|---|---|
| `Media 6 meses` | `WINDOW(-6, REL, -1, REL, ROWS)` toma los seis meses **anteriores** a cada mes (sin contarlo a él) y `AVERAGEX` saca su media. Si aún no hay seis meses detrás, queda en blanco: por eso la banda empieza en el 7.º mes. |
| `Desviación 6 meses` | Lo mismo con `STDEVX.P`: cuánto se movieron esos seis meses. Va en la información sobre herramientas. |
| `Distancia a la media (desv.)` | Cuántas desviaciones se aleja el mes de su media: más de +1 o menos de −1 es salirse de la banda. En la información sobre herramientas. |
| `Banda superior` / `Banda inferior` | La media más y menos una desviación: el rango normal. |
| `Por encima` / `Por debajo` | Repiten las ventas del mes solo si salieron de la banda; si no, en blanco. Se dibujan como puntos sueltos verdes y rojos. |
| `Estado` / `Color estado` | En la tabla de la derecha, el nombre del caso y su color de fondo. |

**Por qué cuesta sin cálculos visuales:** una media y una desviación móviles en el modelo necesitan `DATESINPERIOD` u `OFFSET` sobre la tabla de fechas, un `CALCULATETABLE` por mes y cuidado con el contexto del segmentador; aquí `WINDOW` recorre los meses que ya están en el visual.

## Cómo lo conecto a MIS datos

1. Gráfico de líneas: eje = tu mes ordenado (`DimDate[YearMonth]`), valores = tu medida (`[Total Sales]`).
2. Crea los cálculos en este orden: `Media 6 meses`, `Desviación 6 meses` (en información sobre herramientas), `Banda superior`, `Banda inferior`, `Por encima` y `Por debajo`.
3. Formato > Líneas: bandas finas y discontinuas; en `Por encima` y `Por debajo`, sin trazo y con marcador grande (verde y rojo).
4. ¿Otra ventana? Cambia `-6` y el `= 6` por tu número de meses.

Sin medidas nuevas en el modelo ni visuales personalizados: un visual nativo y sus cálculos visuales.

---

## English

**Which months broke out of the normal range?** Each month's sales against a band built from the **six previous months**: their mean ± one standard deviation. A green dot marks a month above it and a red dot a month below. All with visual calculations over `WINDOW`, with no new measure in the model.

Unzip, open `pbip/Banda_Volatilidad.pbip` in Power BI Desktop and press **Refresh** the first time (data from [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets), MIT). The dashboard is on page **"Volatility band (EN)"**, with the Spanish version on **"Banda de volatilidad"**.

| Visual calculation | What it does |
|---|---|
| `6-month mean` | `WINDOW(-6, REL, -1, REL, ROWS)` takes the six months **before** each month (not counting it) and `AVERAGEX` averages them. Until six months exist behind it, it stays blank: that is why the band starts in month 7. |
| `6-month std dev` | The same with `STDEVX.P`: how much those six months moved. It is in the tooltip. |
| `Gap vs mean (std devs)` | How many standard deviations the month sits from its mean: above +1 or below −1 means it left the band. In the tooltip. |
| `Upper band` / `Lower band` | The mean plus and minus one standard deviation: the normal range. |
| `Above` / `Below` | Repeat the month's sales only when it left the band, blank otherwise. They are drawn as loose green and red dots. |
| `Status` / `Status color` | In the table on the right, the name of the case and its background colour. |

**Why it is hard without visual calculations:** a moving mean and standard deviation as model measures need `DATESINPERIOD` or `OFFSET` over the date table, a `CALCULATETABLE` per month and care with the slicer context; here `WINDOW` walks the months already in the visual.

**Connect it to your data:** line chart with your sorted month on the axis and your measure as values. Create the calculations from `banda-volatilidad.dax` (English block) in that order; make the bands thin and dashed and draw `Above` and `Below` with no line and a large marker. For another window, change `-6` and `= 6`.

## Licencia · License

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
