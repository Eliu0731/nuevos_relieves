# nuevos_relieves

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Eliu0731/nuevos_relieves/blob/main/relieve_limpio_colab.ipynb)

Relieve de provincias de la República Dominicana con **estética limpia**: render de Blender (Cycles) del relieve flotando sobre
un suelo gris claro con sombra larga y suave, y encima rótulos jerárquicos, título, escala y fuentes.

![ejemplo](ejemplos/santiago_rodriguez.jpg)

## Qué incluye
- Relieve hipsométrico (verde oliva → arena → ocre → cumbres gris-lila) con sombra larga.
- **Pueblos** (la capital en negrita y mayor; tres tamaños más según rango), **cimas** en cursiva con su altitud (las tres más altas, mayores),
  **ríos** con nombre a lo largo del cauce, **presas / embalses** (OpenStreetMap + presas conocidas) y **municipios** (mayúsculas espaciadas en sans, tercera tipografía, pegados al punto de su cabecera; `municipios=False` los quita).
- Bloque de título en el rincón más libre: «PROVINCIA DE», nombre, subtítulo, barra de escala, denominador y fuentes.

## Uso
```python
import mapa_sombra_rotulos as msr
msr.generar_render_rotulado(
    "Santiago Rodríguez",
    limites=dict(archivo="provincias.gpkg", campo="TOPONIMIA"),   # límites oficiales del IGN (incluidos)
    blender="bpy",            # módulo bpy (pip install bpy) o ruta a un ejecutable de Blender
    ancho_render=3200, muestras=16,
)
```
Parámetros útiles: `n_pueblos` (30), `n_cimas` (26), `n_rios` (10), `presas` (True), `tam` (multiplica el tamaño de todos los rótulos),
`titulo`, `kicker`, `subtitulo`, `dem` (`"cop30"` por defecto, `"gem15"`, `"terrarium"` o GeoTIFF propios), `paleta` (`"limpia"`, `"hipso"`, `"arcilla"`).
El render de Blender se guarda en la carpeta de trabajo: con `reutilizar_render=True` (por defecto) volver a rotular no lo repite.

## Notas
- Las presas que GeoNames y OSM no nombran se añaden a mano en `PRESAS_RD` (nombre, lon, lat); las erratas de GeoNames, en `NOMBRES_FIX`.
- OpenStreetMap (vía OpenFreeMap) nombra pocos ríos por provincia y casi ningún arroyo.
- Datos: GeoNames, OpenStreetMap, Copernicus GLO-30, límites del IGN (DPA 2023).
- Cuaderno de Colab: `relieve_limpio_colab.ipynb` (instala Blender y genera la provincia que elijas).
