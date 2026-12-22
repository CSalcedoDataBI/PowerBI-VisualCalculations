# PowerBI-VisualCalculations | Cálculos visuales para Power BI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![YouTube](https://img.shields.io/badge/YouTube-Channel-FF0000?logo=youtube)](https://www.youtube.com/@CSalcedoDataBI)

**Cálculos visuales** para Power BI: DAX que vive dentro del visual (`FIRST`, `WINDOW`, `PREVIOUS`, `RANK`…), sin medidas nuevas en el modelo y sin visuales personalizados. Cada uno va en un tablero básico listo para abrir: cabecera, segmentador, tarjetas, el visual con su cálculo y un visual de apoyo. Hermano de [PowerBI-SVG](https://github.com/CSalcedoDataBI/PowerBI-SVG), [PowerBI-Deneb](https://github.com/CSalcedoDataBI/PowerBI-Deneb) y [PowerBI-HTML](https://github.com/CSalcedoDataBI/PowerBI-HTML).

Galería con vista previa: <https://csalcedodatabi.com/recursos/galeria-calculos-visuales/>

<p align="center"><a href="Indice_Base_100/"><img src="Indice_Base_100/preview.png" width="100%" alt="Índice base 100"></a></p>

## Qué trae cada carpeta

```
Nombre_Del_Visual/
├── README.md              qué responde, qué campos necesita, cómo conectarlo a tus datos
├── pbip/Nombre_Del_Visual.*  el informe sobre el maestro Contoso-Retail (2023–2024), en texto
├── <visual>.dax           los cálculos visuales sueltos, para copiar
└── Nombre_Del_Visual.zip  todo lo anterior
```

## Cómo se usa

1. Descarga el `.zip` de la carpeta y descomprímelo.
2. Abre `pbip/Nombre_Del_Visual.pbip` en Power BI Desktop y pulsa **Actualizar** la primera vez (lee los datos de SampleDataSets).
3. El tablero está en su página; el README de la carpeta dice qué cálculos visuales crear y qué campos cambiar.

## Visuales

Haz clic en una imagen para abrir su carpeta: README, cálculos visuales y PBIP.

<table>
<tr><td align="center" width="50%"><a href="Indice_Base_100/"><img src="Indice_Base_100/card.png" width="100%" alt="Índice base 100"></a><br><b><a href="Indice_Base_100/">Índice base 100</a></b></td><td align="center" width="50%"><a href="Caida_Desde_Maximo/"><img src="Caida_Desde_Maximo/card.png" width="100%" alt="Caída desde el máximo"></a><br><b><a href="Caida_Desde_Maximo/">Caída desde el máximo</a></b></td></tr>
<tr><td align="center" width="50%"><a href="Escalera_Puestos/"><img src="Escalera_Puestos/card.png" width="100%" alt="Escalera de puestos"></a><br><b><a href="Escalera_Puestos/">Escalera de puestos</a></b></td><td align="center" width="50%"><a href="Aceleracion_Crecimiento/"><img src="Aceleracion_Crecimiento/card.png" width="100%" alt="Aceleración del crecimiento"></a><br><b><a href="Aceleracion_Crecimiento/">Aceleración del crecimiento</a></b></td></tr>
<tr><td align="center" width="50%"><a href="Pareto_ABC/"><img src="Pareto_ABC/card.png" width="100%" alt="Pareto 80/20 con clases A, B y C"></a><br><b><a href="Pareto_ABC/">Pareto 80/20 con clases A, B y C</a></b></td><td align="center" width="50%"><a href="Banda_Volatilidad/"><img src="Banda_Volatilidad/card.png" width="100%" alt="Banda de volatilidad"></a><br><b><a href="Banda_Volatilidad/">Banda de volatilidad</a></b></td></tr>
</table>

**Did this help you?** Tell me what worked and what did not: [open an issue](https://github.com/CSalcedoDataBI/PowerBI-VisualCalculations/issues/new/choose). Spanish is welcome too.

## Licencia

MIT. Úsalo, cámbialo y compártelo; se agradece la mención.

---

<div align="center">

[![Sitio](https://img.shields.io/badge/Sitio-csalcedodatabi.com-1F3A5F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://csalcedodatabi.com)
[![Blog](https://img.shields.io/badge/Blog-art%C3%ADculos-1F3A5F?style=for-the-badge&logo=rss&logoColor=white)](https://csalcedodatabi.com/blog)
[![Galería Deneb](https://img.shields.io/badge/Galer%C3%ADa-Deneb-1F3A5F?style=for-the-badge&logo=json&logoColor=white)](https://csalcedodatabi.com/deneb)
[![Galería SVG](https://img.shields.io/badge/Galer%C3%ADa-SVG-1F3A5F?style=for-the-badge&logo=svg&logoColor=white)](https://csalcedodatabi.com/recursos/galeria-svg/)
[![Galería cálculos visuales](https://img.shields.io/badge/Galer%C3%ADa-C%C3%A1lculos%20visuales-1F3A5F?style=for-the-badge&logo=powerbi&logoColor=white)](https://csalcedodatabi.com/recursos/galeria-calculos-visuales/)
[![Galería HTML](https://img.shields.io/badge/Galer%C3%ADa-HTML-1F3A5F?style=for-the-badge&logo=html5&logoColor=white)](https://csalcedodatabi.com/recursos/galeria-html/)

[![YouTube](https://img.shields.io/badge/YouTube-Canal-1F3A5F?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@CSalcedoDataBI)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Perfil-1F3A5F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik00Ljk4IDMuNWEyLjUgMi41IDAgMSAxIDAgNSAyLjUgMi41IDAgMCAxIDAtNXpNMyA5aDR2MTJIM3pNOSA5aDMuOHYxLjdoLjFjLjUtMSAxLjgtMiAzLjgtMiA0IDAgNC44IDIuNiA0LjggNlYyMWgtNHYtNS42YzAtMS4zIDAtMy0xLjktM3MtMi4xIDEuNC0yLjEgMi45VjIxSDl6Ii8%2BPC9zdmc%2B&logoColor=white)](https://www.linkedin.com/in/cristobal-salcedo)
[![Contacto](https://img.shields.io/badge/Contacto-correo-1F3A5F?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contacto@csalcedodatabi.com)

</div>
