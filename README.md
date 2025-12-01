## Crea aplicacion MVC

- Es una aplicacion web para la gestion de Tarea
- Se debe hacer un CRUD de Tarea
- Cada Tarea debe tener:
  - Identificador
  - Titulo
  - Saber si esta completado o no

###### Tildes omitidas

- No se define 1 sola clase llamada Modelo, sino se crea unidades de informacion
- Acceso a una entidad que almacene informacion / datos => Repositorio
- Clase donde este definido parte de la implementacion del negocio => Servicio
- El Servicio accede al repositorio
-  Tarea -> TareaRepositorio -> TareaServicio
- En el controlador:
  - TareaControlador que trabaja con el Servicio directamente
- En la vista:
  - No usa clases, usa otro tipo de tecnologia (index.html basado en Thymeleaf)
- 