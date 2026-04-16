## Selección aleatoria de preguntas

La función `ObtenerPreguntaAleatoria` sigue estas reglas:

1. Prioridad absoluta a preguntas marcadas en revisión
2. Respeto de filtros activos (vistos, fallados, ocultos)
3. Bucle de intentos acotado (no se bloquea nunca)
4. Si no hay coincidencia perfecta, devuelve la mejor candidata encontrada

El comportamiento está diseñado para garantizar siempre la continuidad del examen,
incluso con filtros restrictivos.