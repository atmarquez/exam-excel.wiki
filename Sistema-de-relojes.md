## Sistema de relojes

Exam‑Excel utiliza dos relojes sincronizados:

### Reloj de sesión
- Mide el tiempo total del examen
- Calculado como: NOW() − inicio de sesión
- Se muestra en Pregunta!B2

### Reloj de pregunta
- Mide el tiempo dedicado a la pregunta actual
- Se reinicia automáticamente al cambiar de pregunta
- Se muestra en Pregunta!E2

### Comportamiento visual
- < 60 s → verde
- 60–90 s → parpadeo naranja
- ≥ 90 s → rojo fijo

Ambos relojes están controlados por el mismo ciclo `Application.OnTime`
para evitar desincronización.