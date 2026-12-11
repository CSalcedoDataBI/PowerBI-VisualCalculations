# Aceleración del crecimiento

El crecimiento frente al año anterior de cada mes de 2024, en **verde si crece más que el mes anterior y en rojo si crece menos**. `PREVIOUS` sobre el % interanual mide si el ritmo se acelera o se frena.

Ficha, vista previa y cálculos para copiar: <https://csalcedodatabi.com/recursos/galeria-calculos-visuales/aceleracion-crecimiento>

![Aceleración del crecimiento](preview.png)

---

## Abre y pinta

El informe usa **Contoso-Retail** (2023–2024), el modelo maestro de la galería, con los datos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) (MIT) leídos por internet. Descomprimes, abres `pbip/Aceleracion_Crecimiento.pbip` en Power BI Desktop, pulsas **Actualizar** la primera vez y el tablero está en la página **«Aceleración del crecimiento»** (en español) y **«Growth acceleration (EN)»** (en inglés): cabecera, segmentador, tarjetas, el visual con su cálculo visual y un visual de apoyo.

```
Aceleracion_Crecimiento/
├── pbip/          el informe + su modelo, en texto
├── aceleracion-crecimiento.dax    los cálculos visuales, para copiar
└── Aceleracion_Crecimiento.zip         todo lo anterior
```

## Cómo lo conecto a MIS datos

1. Gráfico de columnas: eje `DimDate[MonthNameShort]` (tu mes) y `[Sales YoY %]` (tu % interanual). Filtra un año.
2. Crea `Cambio del crecimiento` (en la información sobre herramientas) y `Color aceleración` oculto, de tipo texto.
3. Formato > Columnas > Color > **fx** > Valor de campo > `Color aceleración`.

Sin medidas nuevas en el modelo ni visuales personalizados: un visual nativo y sus cálculos visuales.

## Licencia

MIT — ver [LICENSE](../LICENSE). Hecho por [CSalcedoDataBI](https://csalcedodatabi.com).
