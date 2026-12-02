# Actividad 15 — Historial de sensores y eventos (EVA / SIMC)

## Objetivo

Adaptar la lista reactiva de la Actividad 15 al contexto de los proyectos EVA y SIMC. El prototipo permite seleccionar lecturas de sensores y eventos, acumularlos en un historial y consultar un reporte agrupado sin recargar la página.

## Análisis de la consigna

La guía propone aplicar el patrón de carrito a distintos proyectos: mantener las selecciones en una lista, actualizar la interfaz con JavaScript y conservar los datos con `localStorage`. Para EVA / SIMC se reemplazaron los productos por lecturas y eventos de monitoreo. El PDF de referencia de la Actividad 19 presenta el formato de explicación del desarrollo, los requerimientos, la estructura de archivos y la conclusión; se tomó como modelo de organización para este informe.

## Funcionalidades implementadas

| Función | Implementación |
| --- | --- |
| Catálogo de sensores | Muestra cuatro lecturas de demostración con valor, unidad, dispositivo y estado. |
| Selección de lecturas | El botón “Agregar” guarda una copia de la lectura actual en el historial con fecha y hora. |
| Catálogo de eventos | Permite agregar avisos de umbral, calibración, conectividad e inspección al historial. |
| Persistencia | El arreglo se serializa en `localStorage` bajo la clave `actividad15_eva_simc_historial_v1` y se recupera al abrir la página. |
| Renderizado reactivo | Después de agregar o quitar un registro se vuelve a dibujar el historial y el reporte. |
| Reporte agrupado | Agrupa por sensor/evento, categoría o día. Para lecturas informa cantidad, promedio, mínimo y máximo; para eventos, cantidad registrada. |
| Filtros | Permite mostrar todos los registros, solo sensores o solo eventos, y filtrar por fecha. Los filtros afectan tanto al historial visible como al reporte. |
| Edición del historial | Se puede quitar un registro individual o vaciar la lista completa. |
| Exportación | Descarga los registros visibles como archivo CSV para abrirlos en una planilla. |
| Diseño adaptable | La interfaz ajusta sus columnas para pantallas grandes, tablets y celulares. |

## Requerimientos técnicos

- HTML5, CSS3 y JavaScript Vanilla en un único archivo `index.html`.
- Estado guardado en un arreglo de objetos JavaScript.
- Uso de `map()` y `join()` para renderizar catálogos y filas, `filter()` para aplicar filtros, `Map` para formar grupos y `reduce()` para calcular promedios.
- Eventos del DOM para agregar, quitar, filtrar, exportar y limpiar los datos.
- No utiliza frameworks ni requiere instalación de dependencias.

## Modelo de datos

Cada registro guarda un identificador, tipo (`sensor` o `event`), nombre, dispositivo o categoría y fecha/hora. Las lecturas guardan además valor y unidad. Los eventos guardan el detalle descriptivo. Los valores, dispositivos y avisos cargados en el prototipo son ficticios y sirven solo para demostrar la interfaz.

## Estructura de archivos

```text
AC15/
├── index.html
└── INFORME_ACTIVIDAD_15.md
```

## Uso

Abrir `index.html` en un navegador actualizado. Agregar algunas lecturas y eventos con sus botones, observar cómo se actualizan el historial y el reporte, cambiar el criterio de agrupación y probar los filtros. El botón “Exportar CSV” descarga los registros que están visibles. El botón “Vaciar” elimina el historial guardado después de pedir confirmación.

## Alcance y limitaciones

Es una simulación local: no consulta sensores físicos ni envía información a un servidor. El historial se almacena en el navegador y en el dispositivo donde se abre el archivo. Las lecturas de ejemplo son valores fijos; al agregar una lectura se conserva una captura de ese valor con la fecha y hora de selección.

## Conclusión

Se desarrolló un prototipo de historial para EVA / SIMC que adapta el estado de lista de la Actividad 15 a la selección de sensores y eventos. La interfaz actualiza el resumen sin recargar la página, conserva los registros en `localStorage` y genera agrupaciones para facilitar la consulta de lecturas y avisos. También incorpora filtros, eliminación de registros y exportación CSV. Los datos demostrativos no representan mediciones reales.
