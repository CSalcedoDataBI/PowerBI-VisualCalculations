# Pareto 80/20 con clases A, B y C

¿**Cuántas subcategorías hacen el 80 % de las ventas**? Columnas de mayor a menor, la línea del % acumulado, un corte del 80 % y cada columna pintada según su clase: **A** (el 80 % de las ventas), **B** (hasta el 95 %) y **C** (el resto). Todo con cálculos visuales: `RUNNINGSUM` con `ORDERBY` acumula de mayor a menor y `COLLAPSEALL` da el total, sin ninguna medida nueva en el modelo.

[English below](#english)

![Pareto 80/20 con clases A, B y C](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Pareto_ABC.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el tablero está en la página **«Pareto 80/20»** (en español) y **«Pareto 80/20 (EN)»** (en inglés): cabecera, segmentador de año, tarjetas, el Pareto y una tabla con la clase de cada subcategoría.

```
Pareto_ABC/
├── pbip/             el informe + su modelo, en texto
├── pareto-abc.dax    los cálculos visuales (ES y EN), para copiar
└── Pareto_ABC.zip    todo lo anterior
```

## Qué hace cada cálculo, en llano

| Cálculo visual | Qué hace |
|---|---|
| `% del total` | Las ventas de la subcategoría entre el total de todas las columnas (`COLLAPSEALL` sube al total sin salir del visual). |
| `% acumulado` | Suma las ventas desde la columna más grande hasta esta (`RUNNINGSUM` con `ORDERBY` por ventas de mayor a menor) y lo divide entre el total. Es la línea. |
| `Corte 80 %` | Una línea fija en el 80 %, dibujada en el mismo eje que la línea del acumulado. |
| `Clase` | Mira el acumulado **antes** de esta columna: si aún no llegaba al 80 % es A, si no llegaba al 95 % es B y, si no, C. Así la columna que cruza el 80 % sigue siendo A. |
| `Color clase` | Traduce la clase a un color (oculto); el color de las columnas sale de aquí. |

**Por qué cuesta sin cálculos visuales:** en una medida del modelo, el acumulado por valor necesita `RANKX` o un `WINDOW` sobre `ALLSELECTED` de la categoría, con su desempate y su total, y otra medida para la clase. Aquí son cinco líneas que solo ven lo que hay en el visual y respetan el segmentador.

## Cómo lo conecto a MIS datos

1. Gráfico de líneas y columnas agrupadas: eje = tu categoría (`DimProduct[SubCategoryName]`), columnas = tu medida (`[Total Sales]`), ordenado por la medida de mayor a menor.
2. Crea los cálculos en este orden: `% del total` y `Clase` en la información sobre herramientas; `% acumulado` y `Corte 80 %` como líneas, con formato `0%`; `Color clase` oculto y de tipo texto. En `% acumulado`, cambia `[SubCategoryName]` por el nombre de tu categoría.
3. Formato > Columnas > Color > **fx** > Valor de campo > `Color clase`. Eje secundario de 0 a 1.

Sin medidas nuevas en el modelo ni visuales personalizados: un visual nativo y sus cálculos visuales.

---

## English

**How many subcategories make 80% of sales?** Columns from largest to smallest, the cumulative % line, an 80% cut-off and each column coloured by its class: **A** (80% of sales), **B** (up to 95%) and **C** (the rest). All with visual calculations: `RUNNINGSUM` with `ORDERBY` accumulates from largest to smallest and `COLLAPSEALL` gives the total, with no new measure in the model.

Unzip, open `pbip/Pareto_ABC.pbip` in Power BI Desktop and press **Refresh** the first time (data from [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets), MIT). The dashboard is on page **"Pareto 80/20 (EN)"**, with the Spanish version on **"Pareto 80/20"**.

| Visual calculation | What it does |
|---|---|
| `% of total` | The subcategory's sales over the total of all columns (`COLLAPSEALL` goes up to the total without leaving the visual). |
| `Cumulative %` | Adds sales from the largest column down to this one (`RUNNINGSUM` with `ORDERBY` sales descending) and divides by the total. It is the line. |
| `80% cut-off` | A fixed line at 80%, on the same axis as the cumulative line. |
| `Class` | Looks at the cumulative share **before** this column: below 80% it is A, below 95% it is B, otherwise C. So the column that crosses 80% is still A. |
| `Class color` | Turns the class into a colour (hidden); the columns take their colour from it. |

**Why it is hard without visual calculations:** as a model measure, a running total by value needs `RANKX` or a `WINDOW` over `ALLSELECTED` of the category, with its tie-break and its total, plus another measure for the class. Here it is five lines that only see what is in the visual and follow the slicer.

**Connect it to your data:** line and clustered column chart with your category on the axis and your measure as columns, sorted descending. Create the calculations from `pareto-abc.dax` (English block), replace `[SubCategoryName]` with your category, set `Cumulative %` and `80% cut-off` to `0%`, and colour the columns with **fx** > Field value > `Class color`.

## Licencia · License

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
