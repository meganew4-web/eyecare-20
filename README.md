# EyeCare 20 — Higiene visual para Wear OS

**EyeCare 20** es una aplicación independiente de higiene visual diseñada exclusivamente para relojes con **Wear OS** (probada en **Samsung Galaxy Watch 5 Pro** con Wear OS 6 / One UI 8 Watch).

Te ayuda a proteger la vista durante jornadas largas frente a la pantalla mediante recordatorios discretos con vibración, pausas largas basadas en tiempo activo real y ejercicios suaves manos libres — **sin conexión a Internet, sin anuncios y sin aplicación complementaria en el teléfono**.

---

## Descarga

Descarga el archivo `.apk` más reciente desde la sección **[Releases](../../releases/latest)**.

---

## Qué hace EyeCare 20

### Recordatorios 20-20-20
- Te avisa cada **20 minutos** (configurable entre 1 y 60 min) con una vibración breve para mirar un objeto lejano (6 m o más) durante **20 segundos**.
- Acciones rápidas directamente desde la notificación sin tener que abrir la app: **Iniciar descanso**, **Posponer 5 min**, **Completar** o **Pausar**.
- **Sin acumulación**: si ignoras un aviso, nunca se apilan notificaciones ni vibra varias veces seguidas.

### Recordatorio de parpadeo y enfoque (independientes)
- **Parpadeo consciente (manos libres)**: te recuerda parpadear lentamente 10 veces sin necesidad de estar tocando el reloj en la oficina, con una guía visual suave opcional.
- **Cambio de enfoque cercano/lejos (opcional)**: 3 repeticiones tranquilas sin forzar la vista.
- Ambos pueden activarse o desactivarse por separado en *Configuración*.

### Pausa larga cada 2 horas de trabajo activo
- Tras **120 minutos de trabajo real** (excluyendo descansos y periodos en pausa), te envía una vibración diferenciada para alejarte de la pantalla durante **5 minutos**.
- Tiene prioridad automática si coincide con un descanso de 20 minutos y reinicia el ciclo al finalizar.

### Pensada para horario de oficina
- **Control manual**: empieza inactiva; tú decides cuándo iniciar, pausar, reanudar o finalizar tu jornada.
- **Horario y días activos**: programa tus días laborales de forma individual (`L M X J V S D`, por ejemplo solo lunes, miércoles y viernes) y tu horario exacto en bloques de 15 minutos (por defecto `09:30 – 18:00`) para evitar avisos por la noche o en días libres.
- **Estadísticas diarias y resumen de sesión**: descansos completados, omitidos, pausas largas, tiempo activo y porcentaje de cumplimiento.

### Bajo consumo y privacidad total
- Utiliza el mismo mecanismo nativo de alarmas de Wear OS (`AlarmManager`) sin servicios permanentes en segundo plano ni bucles de CPU.
- Tema oscuro puro optimizado para pantallas circulares AMOLED.
- Respeta el modo **No molestar** y **Modo cine** del reloj.
- **100% offline**: no recopila datos personales ni solicita ubicación, micrófono, cámara, sensores de salud ni acceso a Internet.

---

## Requisitos e instalación

- **Reloj compatible**: Wear OS 3.0 o superior (API 30+), pantalla circular recomendada.
- **Instalación por ADB (Depuración inalámbrica)**:
  1. Descarga `EyeCare20-v1.1.0-wear.apk` desde **[Releases](../../releases/latest)**.
  2. En tu reloj: **Ajustes → Acerca del reloj → Información de software** → pulsa 5 veces en **Versión de software**.
  3. Entra en **Opciones de desarrollador** y activa **Depuración de ADB** y **Depuración inalámbrica**.
  4. Desde un PC en la misma red Wi-Fi:
     ```bash
     adb pair <IP_RELOJ>:<PUERTO_VINCULACION>
     adb connect <IP_RELOJ>:<PUERTO_PRINCIPAL>
     adb install -r EyeCare20-v1.1.0-wear.apk
     ```
  5. Abre **EyeCare 20** en tu reloj, concede el permiso de **Notificaciones** y desactiva la depuración inalámbrica al terminar para ahorrar batería.

---

## Licencia y distribución

Aplicación distribuida únicamente en formato binario compilado (APK) para uso personal en dispositivos Wear OS. El código fuente no es público.
