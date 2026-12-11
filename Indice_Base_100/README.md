# Índice base 100

Un gráfico de líneas donde **todas las categorías salen de 100** en el primer trimestre de 2023: así se compara cuánto creció cada una, no su tamaño. El cálculo visual `FIRST` toma el primer valor de cada serie.

Ficha, vista previa y cálculos para copiar: <https://csalcedodatabi.com/recursos/galeria-calculos-visuales/indice-base-100>

![Índice base 100](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Indice_Base_100.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el tablero está en la página **«Índice base 100»** (en español) y **«Index, base 100 (EN)»** (en inglés): cabecera, segmentador, tarjetas, el visual con su cálculo visual y un visual de apoyo.

```
Indice_Base_100/
├── pbip/          el informe + su modelo, en texto
├── indice-base-100.dax    los cálculos visuales, para copiar
└── Indice_Base_100.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Gráfico de líneas: eje `DimDate[YearQuarter]` (o tu columna de periodo), leyenda `DimProduct[CategoryName]` (tu categoría) y `[Total Sales]` (tu medida) en el eje Y.
2. Selecciona el visual > **Nuevo cálculo visual** > pega `Índice base 100` con formato `0`.
3. Oculta `[Total Sales]` en el visual (ojo cerrado) para dibujar solo el índice; añade una línea de referencia en 100.

Sin medidas nuevas en el modelo ni visuales personalizados: un visual nativo y sus cálculos visuales.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
