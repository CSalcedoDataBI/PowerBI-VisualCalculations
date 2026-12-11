# Escalera de puestos

Las 12 marcas que más venden en 2024 y, en naranja, **lo que le falta a cada una para alcanzar a la de arriba**. `PREVIOUS` con `ORDERBY` por ventas trae el valor de la marca anterior en el ranking, no en el orden alfabético del eje.

Ficha, vista previa y cálculos para copiar: <https://csalcedodatabi.com/recursos/galeria-calculos-visuales/escalera-puestos>

![Escalera de puestos](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Escalera_Puestos.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el tablero está en la página **«Escalera de puestos»** (en español) y **«Rank ladder (EN)»** (en inglés): cabecera, segmentador, tarjetas, el visual con su cálculo visual y un visual de apoyo.

```
Escalera_Puestos/
├── pbip/          el informe + su modelo, en texto
├── escalera-puestos.dax    los cálculos visuales, para copiar
└── Escalera_Puestos.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Gráfico de barras apiladas: eje `DimProduct[Brand]` (tu categoría) y `[Total Sales]` (tu medida). Filtra un año y un Top N de 12 por la medida.
2. Crea `Le falta para subir`: se apila sobre la barra como el tramo que falta. Ordena el visual por la medida, descendente.
3. Colorea la medida en azul y el cálculo en un tono claro. La tabla de apoyo usa `Puesto`.

Sin medidas nuevas en el modelo ni visuales personalizados: un visual nativo y sus cálculos visuales.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
