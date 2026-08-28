# Focus Dial

Temporizador estilo pomodoro con un dial que puedes arrastrar para fijar los minutos. Todo corre en una sola página, sin dependencias ni servidor.

## Uso

Abre `index.html` en tu navegador:

```bash
open index.html
```

- **Arrastra el dial** para fijar los minutos (1–60). También funciona mientras el temporizador está en marcha.
- **Espacio** inicia o pausa la sesión.
- **Iniciar / Pausar** y **Reiniciar** controlan la sesión actual.

## Funciones

- Tres modos predefinidos: Enfoque (25 min), Descanso corto (5 min) y Descanso largo (15 min).
- Racha de días seguidos con al menos una sesión de enfoque.
- Estadísticas del día: sesiones, minutos enfocados y descansos.
- Registro de las sesiones de hoy con su hora.
- Aviso sonoro y destello al terminar cada sesión.
- Tema claro/oscuro automático según las preferencias del sistema.

## Datos

El progreso se guarda en `localStorage` del navegador bajo la clave `focusDial.v1`. No se envía nada a ningún servidor. Usa **Borrar historial de hoy** para vaciar las sesiones del día.
