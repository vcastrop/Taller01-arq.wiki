Usabilidad (UX / Accesibilidad básica)
======================================

**Lo que sí cumples**

-   **Diseño responsive base**

    -   **Dónde:** `myapp/templates/base.html` → `<meta name="viewport"...>` y `myapp/static/myapp/styles.css` (layouts con `flex`, tarjetas, etc.).

    -   **Cómo se ve:** la UI se adapta en móviles (texto y tarjetas no desbordan).

-   **Jerarquía visual y consistencia**

    -   **Dónde:** `base.html` (cabecera/nav/footer), `service_list.html` / `service_detail.html` / `create_service.html` / `favorites.html`.

    -   **Cómo se ve:** misma navegación y estilos en todas las vistas; títulos `<h2>`, botones y tarjetas coherentes.

-   **Flujos claros**

    -   **Dónde:** `myapp/urls.py` (rutas sencillas) y links en plantillas.

    -   **Cómo se ve:** puedes listar → ver detalle → calificar → marcar favorito → ver favoritos, y crear servicios.

-   **Feedback visual en favoritos (estado activo/inactivo)**

    -   **Dónde:** `service_list.html` (icono favorito con JS que alterna clase).

    -   **Cómo se ve:** el ícono cambia al añadir/quitar de favoritos sin recargar la página.

**Mejorar (usabilidad/accesibilidad)**

-   Agregar **labels** accesibles y `aria-*` en formularios y botones de favoritos; incluir **mensajes de validación** de forma visible.

-   Mejorar **contraste** y foco de teclado; añadir `:focus` en botones/enlaces y **skip link**.

-   WCAG: textos alternativos/`aria-label` para íconos (Font Awesome) y roles en la nav.