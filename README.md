# Kanban Pro

Aplicación web interactiva de gestión de tareas tipo **Kanban** con seguimiento visual del progreso, vista de calendario, componente web encapsulado y recorrido guiado.

---

## Estructura y funcionalidades de la aplicación

1. **Gestión y tablero Kanban (`#board`):**
   * Permite **añadir nuevas tareas** con título y fecha límite mediante el formulario (`#task-form`), iniciándose en la columna **Per fer** (`todo`).
   * Organiza las tareas en tres columnas: **Per fer** (`todo`), **En curs** (`in-progress`) y **Fet** (`done`), permitiendo cambiar el estado de cada tarea desde su selector o eliminarla.
   * Incluye una **barra de progreso horizontal** (`#completionBarChart`) y una etiqueta de porcentaje (`#completionPercentLabel`) que reflejan la proporción de tareas completadas frente al total, cambiando de color según el porcentaje (`< 35%` rojo, `< 75%` amarillo, `>= 75%` verde).

2. **Web Component (`<task-badge>`):**
   * Componente personalizado con **Shadow DOM** (`attachShadow`) que muestra de forma reactiva el número total de tareas (`Tasques: X`) mediante el atributo observado `count`.

3. **Vista de calendario (`#calendar-view`):**
   * Permite alternar entre la vista de tablero Kanban y la vista de calendario (`#btn-toggle-view`).
   * Muestra las tareas como eventos coloreados según su estado y permite **arrastrar y soltar eventos entre fechas** (`editable: true` y `eventDrop`) para actualizar automáticamente la fecha límite (`dueDate`) de la tarea.

4. **Recorrido guiado y celebración (`Driver.js` + `canvas-confetti`):**
   * Al pulsar el botón **Ajuda** (`#btn-help`), se inicia un tour guiado con **Driver.js** (regresando primero a la vista de tablero si se estaba en el calendario) que explica el formulario, el flujo Kanban, el Web Component, la vista de calendario, la barra de progreso y la celebración con confetti.
   * **Confetti** se dispara al pasar una tarea a estado `done` (`celebrarTareaCompletada`) y al avanzar en la última etapa del tour (`onHighlighted`).

---

## Librerías y tecnologías utilizadas

* **Chart.js (`4.4.7`):** Renderiza la barra de progreso horizontal (`indexAxis: 'y'`) y actualiza su longitud, color y escala (`0` a `maxVal`) conforme cambian las tareas completadas y el total.
* **FullCalendar (`6.1.15`):** Gestiona la vista mensual del calendario (`dayGridMonth`), la sincronización de eventos y el arrastre de fechas (`eventDrop`).
* **Driver.js (`1.3.1`):** Proporciona el recorrido interactivo paso a paso (`popover`, progreso y hooks como `onHighlighted`).
* **canvas-confetti (`1.9.3`):** Ejecuta la animación de confeti al completar tareas o en el paso final del recorrido.
* **Web Components (Custom Elements + Shadow DOM):** Implementa `<task-badge>` de forma nativa sin librerías adicionales.