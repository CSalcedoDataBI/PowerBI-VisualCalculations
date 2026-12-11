# Caída desde el máximo

Cada mes, **a qué distancia queda del mejor mes hasta la fecha**: 0 % es un mes récord y la columna baja tanto como se quedó por debajo. `MAXX` sobre `WINDOW(1, ABS, 0, REL, ROWS)` guarda el máximo acumulado sin ninguna medida nueva.

Ficha, vista previa y cálculos para copiar: <https://csalcedodatabi.com/recursos/galeria-calculos-visuales/caida-desde-maximo>

![Caída desde el máximo](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Caida_Desde_Maximo.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el tablero está en la página **«Caída desde el máximo»** (en español) y **«Drop from the peak (EN)»** (en inglés): cabecera, segmentador, tarjetas, el visual con su cálculo visual y un visual de apoyo.

```
Caida_Desde_Maximo/
├── pbip/          el informe + su modelo, en texto
├── caida-desde-maximo.dax    los cálculos visuales, para copiar
└── Caida_Desde_Maximo.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Gráfico de columnas: eje `DimDate[YearMonth]` (tu mes, ordenado) y `[Total Sales]` (tu medida), oculta en el visual.
2. Crea los tres cálculos visuales en este orden: `Mejor mes hasta la fecha`, `Bajo el mejor mes` y `Color caída`. `Bajo el mejor mes` con formato `0.0%;-0.0%;"Récord"`; `Color caída` oculto y de tipo texto.
3. Formato > Columnas > Color > **fx** > Valor de campo > `Color caída`. Pon `Mejor mes hasta la fecha` en la información sobre herramientas.

Sin medidas nuevas en el modelo ni visuales personalizados: un visual nativo y sus cálculos visuales.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
