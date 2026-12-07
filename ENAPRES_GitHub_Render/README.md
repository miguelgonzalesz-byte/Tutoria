# Panel ENAPRES — Alerta Vecinal

Sitio web estático para explorar indicadores agregados de ENAPRES y escenarios descriptivos para 2027. El panel incluye filtros por año y mes, tablas de calor, serie anual y una sección de proyección.

## Archivos

- `index.html`: página de inicio.
- `ENAPRES_Mensual_Departamento_2020_2023.csv`: resumen mensual por departamento.
- `ENAPRES_Percepcion_Anual_Departamento_2015_2025.csv`: serie anual publicada.
- `ENAPRES_Proyeccion_2027_Departamento.csv`: escenarios 2026–2027.
- `ENAPRES_Datos_y_Proyeccion_2027.zip`: paquete de datos descargable desde el panel.
- `render.yaml`: configuración para publicar el sitio estático en Render.

## Publicar en GitHub y Render

1. Descomprime este paquete. Crea un repositorio en GitHub y sube **el contenido de esta carpeta** (incluido `render.yaml` en la raíz).
2. En Render, elige **New → Blueprint**, conecta el repositorio y confirma el despliegue. Render leerá `render.yaml` y publicará `index.html` junto con los CSV.
3. Al terminar, Render mostrará la dirección pública del sitio. Los siguientes cambios que subas a la rama conectada se desplegarán automáticamente.

También puedes elegir **New → Static Site** y configurar `Build Command` como `echo "Sitio estatico listo"` y `Publish Directory` como `.`.

## Alcance de los datos

La página puede publicarse como sitio estático: los gráficos y tablas se generan en el navegador. Los resultados son descriptivos y no predicen delitos ni identifican por sí solos zonas peligrosas. La sección 2027 muestra escenarios de percepción de inseguridad, no una predicción de delitos.
