# Dashboard de desempeño comercial – Adidas (Power BI)

Proyecto del curso de Data Analytics (Coderhouse), presentado el 08/09/2025.

## Objetivo
Comparar el desempeño de ventas y ganancias entre canales: in-store, outlet y online.

## Datos
- Fuente: archivo Excel "Adidas ventas.xlsx", provisto por Coderhouse para el curso
- Período: 2020–2021
- Alcance: 9.648 registros de ventas, 50 estados, 52 ciudades y 2.48 millones de unidades vendidas

## Qué incluye
- 4 páginas: Portada, Ventas, Ganancias y Mapa geográfico
- KPIs: ventas totales, unidades vendidas, ganancia promedio por venta y ventas y ganancia por canal
- Filtros por año, mes y ciudad, y botón para quitar filtros
- Herramientas: Power BI, DAX

## Modelo de datos
- Esquema en estrella: tabla de hechos VENTAS y dimensiones Calendario, Localizacion (ciudad, estado y región) y MINORISTAS, con relaciones uno a muchos
- Tabla _Medidas para centralizar los indicadores
- Medidas DAX con CALCULATE y DIVIDE: ventas totales, ganancia total, margen %, unidades vendidas y ventas y ganancia por canal
- Tabla calendario creada con DAX (2020–2021)
- Preparación: eliminación de valores nulos y ajuste de tipos de datos (fecha, porcentaje y decimal)

## Hallazgos
- Ventas totales de $899.9 mill.: in-store $356.64 mill. (≈40%), outlet $295.59 mill. (≈33%) y online $247.67 mill. (≈28%).
- Las ventas mensuales tienen su pico en julio ($95.48 mill.) y su piso en marzo ($56.81 mill.).
- Ganancia total de $332.13 mill.: in-store 38.4%, outlet 32.5% y online 29%.
- Men's Street Footwear es el producto con más ganancia ($82.80 mill.).
- New York lidera en ventas ($64 mill.) y en ganancias ($23.33 mill.).

## Vista previa
![Portada](Captura%20de%20pantalla%202026-12-17%20105402.png)
![Ventas](Captura%20de%20pantalla%202026-12-17%20105537.png)
![Ganancias](Captura%20de%20pantalla%202026-12-17%20105552.png)
![Mapa geográfico](Captura%20de%20pantalla%202026-12-17%20105604.png)

## Archivo
Descargá [Comparativa_Métodos_Venta_EliasKumrich.pbix](Comparativa_M%C3%A9todos_Venta_EliasKumrich.pbix) y abrilo con Power BI Desktop.
