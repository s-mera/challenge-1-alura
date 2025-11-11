# AluraStoreLatam - Análisis de Tiendas Latam

## Propósito del Análisis

El objetivo principal de este proyecto es realizar un estudio comparativo de cuatro tiendas latinoamericanas utilizando datos reales sobre ventas, productos, satisfacción del cliente y logística. El análisis busca identificar fortalezas, debilidades y ofrecer una recomendación fundamentada sobre cuál tienda sería la mejor opción para una posible adquisición por parte de un inversionista.

## Estructura del Proyecto y Organización de Archivos

- **AluraStoreLatam.ipynb**: Notebook principal con todo el análisis, gráficos y comentarios.
- **Datasets utilizados**:
    - tienda_1.csv
    - tienda_2.csv
    - tienda_3.csv
    - tienda_4.csv
  (Automáticamente importados desde repositorio público en GitHub)
- **Secciones del notebook**:
    1. Importación de datos y preparación
    2. Análisis de facturación total por tienda
    3. Ventas por categorías de productos
    4. Calificación promedio de cada tienda
    5. Análisis de productos más y menos vendidos
    6. Costo de envío promedio por tienda
    7. Resumen de fortalezas y debilidades
    8. Informe final y recomendación

## Ejemplos de Gráficos e Insights Obtenidos

- **Gráfico de barras - Total de Ventas por Tienda**
    - Permite comparar el volumen de facturación entre tiendas.
    - *Insight*: La Tienda tiene los mayores ingresos, mientras que la Tienda4 es la que menos factura.
- **Gráfico de barras - Productos Más y Menos Vendidos**
    - Permite identificar cuáles son los productos estrella y los que tienen menor rotación.
    - *Insight*: El 'Iphone 15' y el 'Refrigerador' son los productos de mayor valor; la 'Cuerda para saltar' y el 'Cubo mágico 8x8' son los de menor impacto en ingresos.
- **Gráfico circular - Costo de Envío Promedio por Tienda**
    - *Insight*: La Tienda4 destaca por ofrecer el menor costo de envío; la Tienda tiene el mayor.
- **Insights clave**:
    - Los electrónicos son la categoría líder en todas las tiendas.
    - Todas las tiendas tienen una calificación promedio de satisfacción de 4.
    - Tienda2 y Tienda3 ofrecen el mejor balance entre ingresos y costos operativos para adquirir.

## Instrucciones para Ejecutar el Notebook

1. Requisitos previos:
    - Acceso a Google Colab o un entorno Jupyter Notebook.
    - Tener instalada la librería pandas, matplotlib y seaborn (en Colab ya vienen instaladas).
2. Abrir el archivo `AluraStoreLatam.ipynb` en Google Colab.
3. Ejecuta todas las celdas en orden (“Runtime” → “Run all”).
4. Los datos se descargan automáticamente desde el repositorio público; no necesitas subir archivos manualmente.
5. Ve interpretando cada sección y sus comentarios para seguir el flujo del análisis.
