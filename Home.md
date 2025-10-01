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

* * * * *

Compatibilidad
==============

**Lo que sí cumples**

-   **HTML/CSS estándar, sin APIs experimentales**

    -   **Dónde:** plantillas y `styles.css` (Flexbox, tipografías Google Fonts).

    -   **Cómo se ve:** funciona en navegadores modernos (Chrome/Firefox/Edge/Safari).

-   **Entregables estáticos bien configurados**

    -   **Dónde:** `senelit/settings.py` → `STATIC_URL`, `STATIC_ROOT`.

    -   **Cómo se ve:** permite `collectstatic` para despliegues (Heroku/Render).

**Mejorar (compatibilidad)**

-   Añadir **atributos de `lang="es"`** ya está, bien; considera `dir` si añades idiomas RTL.

-   Evitar dependencia fuerte de CDNs (Font Awesome/Google Fonts) para entornos sin internet --- sirve un **fallback** local.

* * * * *

Rendimiento
===========

**Lo que sí cumples**

-   **Reducción de N+1 en favoritos**

    -   **Dónde:** `myapp/views.py` → `favorite_list()` usa `Favorite.objects.select_related('service')`.

    -   **Cómo se ve:** menos consultas al renderizar la lista de favoritos.

-   **Canalización de estáticos lista**

    -   **Dónde:** `settings.py` (`STATIC_ROOT`).

    -   **Cómo se ve:** puedes minificar/hashear y servir desde CDN/servidor de estáticos en producción.

**Mejorar (rendimiento)**

-   **Paginación** en `service_list` y `favorites` (listas pueden crecer).

-   **Compresión y cacheo**: activar `WhiteNoise` o servidor de estáticos con `Cache-Control`/GZIP/Brotli.

-   **Minificar/Criticar CSS** (el CSS es único y grande; podrías cargar solo lo necesario por vista).

-   **Defer/async** a JS inline y mover scripts al final del body.

-   **Preload** de fuentes o usar `font-display: swap`.

* * * * *

Seguridad
=========

**Lo que sí cumples**

-   **Protección CSRF**

    -   **Dónde:** formularios (`{% csrf_token %}` en `create_service.html`, `signup.html`, `service_detail.html`) y **AJAX**

        -   `service_detail.html` y `favorites.html` traen el token con `getCookie('csrftoken')` y lo envían en `X-CSRFToken`.

    -   **Cómo se ve:** POSTs (calificar, favoritos) quedan cubiertos contra CSRF.

-   **ORM de Django**

    -   **Dónde:** `myapp/views.py` y `myapp/models.py`.

    -   **Cómo se ve:** consultas parametrizadas → **mitiga SQL Injection**.

-   **Autenticación estándar Django**

    -   **Dónde:** `signup_view` (usa `UserCreationForm` y `login()`), rutas `login`/`logout` en `myapp/urls.py`.

    -   **Cómo se ve:** registro e inicio/cierre de sesión seguros por defecto.

# 3. Inversión de Dependencias



<img width="777" height="256" alt="image" src="https://github.com/user-attachments/assets/58bbbd3c-1ae5-44fc-9d2a-76ed6e705cc7" />


### ¿Por qué era necesario aplicar DIP?

En la clase actual (antes del cambio), la vista `service_detail` está directamente conectada con el modelo `Rating`.  
Esto significa que la vista decide cómo se guarda un rating en la base de datos usando directamente el ORM de Django.

El problema de este enfoque es que la vista depende de un **detalle de implementación**.  
Si en el futuro quisiera cambiar la forma de guardar los ratings (por ejemplo, guardarlos en otra tabla, en un archivo o incluso en un servicio externo), tendría que **modificar la vista**, rompiendo el principio de separación de responsabilidades.

En palabras simples:  
La vista debería preocuparse por “qué” quiere hacer (guardar un rating), pero no por “cómo” se hace.  
Eso genera un acoplamiento fuerte y hace que el código sea más difícil de mantener y de probar.

---

<img width="739" height="280" alt="image" src="https://github.com/user-attachments/assets/6b41627e-a5b2-42b0-837f-02fc9807c554" />


### ¿Qué cambios se hicieron con DIP?

Con la Inversión de Dependencias apliqué el principio de que:  
**“Las clases de alto nivel (la vista) no deben depender de los detalles (el modelo), sino de abstracciones (una interfaz o servicio).”**

1. Creamos una abstracción llamada `AbstractRatingService` que define un contrato general para “guardar ratings”.  
2. Implementé esa abstracción con una clase `DjangoRatingService` que sí usa el modelo `Rating` internamente, pero **oculta los detalles**.  
3. En la vista, ya no dependo directamente de `Rating.objects.create(...)`, sino que uso `rating_service.add_rating(service, val)`.  
   Así, la vista solo sabe que existe un servicio que guarda ratings, sin importar cómo lo hace.

---


### Beneficios obtenidos

- **Desacoplamiento**: la vista ya no está atada al ORM de Django.  
- **Flexibilidad**: mañana puedo cambiar la lógica de ratings sin tocar la vista.  
- **Facilidad de pruebas**: puedo usar un servicio falso para testear sin acceder a la base de datos.  
- **Mejor mantenibilidad**: el código queda más limpio y preparado para crecer.

En conclusión, la DIP me permitió separar la lógica de negocio (gestionar ratings) de la lógica de presentación (las vistas), haciendo que mi proyecto sea más ordenado y fácil de evolucionar.