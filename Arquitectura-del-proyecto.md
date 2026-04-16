## Arquitectura general

El proyecto sigue una separación clara de responsabilidades:

### Hojas
- **Principal**: inicio, filtros y control de sesión
- **Pregunta**: interfaz principal del examen
- **BD**: base de datos de preguntas
- **Glosario**: conceptos técnicos
- **Gráficos**: imágenes y figuras asociadas
- **Sesion** (oculta): estado interno de ejecución

### Módulos VBA
- modMotorExamen → selección y carga de preguntas
- modRespuestas → gestión de respuestas del usuario
- modInicioSesion → comienzo de una nueva sesión
- modContinuarSesion → reanudar sesión existente
- modNavegacionBD → localización de preguntas en la BD
- modRelojes → reloj de sesión y reloj por pregunta
- modRefrescarPregunta → actualización visual tras edición