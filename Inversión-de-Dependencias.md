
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

<img width="622" height="396" alt="image" src="https://github.com/user-attachments/assets/cc9433b9-e976-4774-bfa5-1ce61c00c247" />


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