En la función `toggle_favorite` de la vista, toda la lógica para agregar o quitar favoritos estaba **directamente en la vista**, usando el modelo `Favorite`. 

<img width="463" height="195" alt="image" src="https://github.com/user-attachments/assets/47bc8dc1-6013-4653-8c53-3d703b3df7a4" />

### ¿Por qué era necesario aplicar DIP?

La vista depende directamente de los detalles de la base de datos. Si en el futuro quiero cambiar cómo se manejan los favoritos (por ejemplo, que dependan del usuario, o guardarlos en otra base), tendría que modificar la vista y mezclar responsabilidades. Esto genera un alto acoplamiento.

---
