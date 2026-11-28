# Cómo se publica un visual

Cada visual entra con su carpeta, su fila en la galería del README y su foto. Lo comprueba `tools/check-package.ps1 <carpeta>`, que falla si falta algo.

## La foto (`preview.png`)

- **El tablero de la página**, recortado al lienzo, sin la interfaz de Power BI Desktop.
- 1200 px de ancho como mínimo (el check lo exige). PNG.
- Datos del modelo maestro Contoso-Retail, nunca de un cliente. Sin logos ni fotos de personas.

**Cómo se saca:** `pbi-captura.ps1` del PBIP abierto en Desktop y recorte exacto al lienzo de la página.

## La tarjeta de la galería (`card.png`)

La foto encajada en un lienzo blanco de 1600×900 (16:9), para que todas las celdas de la galería midan igual. Se genera desde `preview.png`: encajada en 1520×820, centrada, con 40 px de margen.

## La carpeta

`Nombre_Con_Guiones_Bajos/` con `README.md`, `Nombre_Con_Guiones_Bajos.zip`, la pieza suelta (`<slug>.dax`, los cálculos visuales) y `pbip/Nombre_Con_Guiones_Bajos.pbip`.

## Cómo se construye

Cada visual se escribe con la CLI `dv` (dax-visuals) (`dv visual add --spec`) y se valida con `dv validate`: nunca `visual.json` a mano.

