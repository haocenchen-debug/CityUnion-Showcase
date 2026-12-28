[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · [English](CHANGELOG.en.md) · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · **Español** · [Français](CHANGELOG.fr.md)

[← Inicio](README.es.md)　·　[Ejemplo de reparación](docs/operations.es.md)

# CityUnion · Novedades del producto

## 2026-12-28

### [AOS · Resumen diario de avisos amarillos en WeCom](docs/operations.es.md#daily-warnings)

WeCom agrupa los avisos amarillos cada día a las 09:00, hora de Pekín. El resumen reúne los avisos repetidos del mismo enlace e identifica el extremo que recibió la señal óptica débil.

## 2026-12-25

### [AOS · Guardado automático y seguimiento del uso](docs/operations.es.md#ai)

AOS guarda las API principal y de respaldo, los modelos y el nivel de razonamiento al seleccionarlos. Los administradores pueden consultar las solicitudes y el consumo de tokens de los últimos 30 días por módulo y finalidad.

El panel separa las solicitudes de trabajo, las pruebas manuales y las comprobaciones de recuperación. Cada registro muestra el módulo, la finalidad, el proveedor, el modelo, la latencia y el resultado. Si faltan datos de tokens de entrada o salida, se indica que no están disponibles. Se excluyen las consultas, las respuestas y las claves.

### [AOS · Elegir modelos de IA por tarea](docs/operations.es.md#ai)

AOS admite Claude, OpenAI y DeepSeek. Los administradores pueden elegir un modelo principal y otro de respaldo para cada tarea y configurar por separado los grupos y los mensajes directos de WeCom.

Pega una configuración de New API de confianza para completar la dirección del chat y obtener la lista de modelos. Al seleccionar un modelo se guarda una conexión nueva sin cambiar las asignaciones principales ni las de respaldo.

La IA interviene por defecto ante pérdidas simultáneas de señal óptica o desconexiones repetidas. Si los indicios del mismo elemento no cambian, no se repite la consulta. El administrador puede ajustar el alcance, el tiempo de espera y el límite diario de tokens. Cada registro muestra el equipo, la interfaz, el motivo y la conclusión.

Comprueba la dirección HTTPS completa para ver el estado y la latencia sin enviar la clave. Busca un modelo en la lista del proveedor y envía una solicitud breve para verificar el acceso. La configuración se guarda al completarla. Los datos pendientes se conservan solo en la página actual.

### [AOS · Alertas y órdenes de trabajo](docs/operations.es.md#recovery)

La alerta muestra la descripción de la ONU o, si falta, el nombre del equipo. Los eventos del dispositivo permiten distinguir un corte de alimentación de una pérdida de señal óptica. La pérdida de señal por sí sola no demuestra una rotura de fibra. Si faltan pruebas, la causa queda pendiente de comprobación.

Por ejemplo, el equipo registró la caída a las 09:12 y la recuperación a las 09:36. El corte duró **24 minutos**. Si el sondeo detectó el fallo a las 09:13 y confirmó la recuperación a las 09:38, entre ambas comprobaciones pasaron **25 minutos**. Si falta uno de los dos eventos del equipo, la duración real queda sin verificar.

Cuando se confirma la recuperación de la misma avería, AOS cancela las órdenes aún no aceptadas y registra el motivo. Si alguien ya aceptó la orden pero aún no entregó el informe, AOS pide su confirmación.

Tras la confirmación, AOS vuelve a comprobar la identidad, el equipo afectado y la última muestra. Si la avería se repite o el equipo cambia, no hay cancelación automática. Una orden cancelada no genera gastos de mano de obra pendientes de liquidación.

### [AOS · Centro de IA · WeCom](docs/operations.es.md#ai)

El respaldo cubre las consultas sobre módulos, el reconocimiento de placas, las sugerencias de nombres de ONU y puertos de conmutadores, el análisis de averías y la verificación de la recuperación. En WeCom incluye la interpretación de preguntas, la selección de consultas de solo lectura, las respuestas y la revisión de informes de campo.

En WeCom se puede citar una alerta tanto en grupos como en mensajes directos. Si el modelo principal agota el tiempo de espera, alcanza un límite de solicitudes o falla, AOS intenta usar DeepSeek Flash en el tiempo restante. Comprueba el modelo principal cada minuto y vuelve a él cuando se recupera. Se respetan los dictámenes válidos de avería persistente o resultado no concluyente. Los permisos, la verificación de pruebas y las aprobaciones siguen vigentes.

## 2026-12-24

### AOS · Supervisión y recogida de datos

El panel solicita datos al abrirlo y al volver a la pestaña. Se actualiza cada 15 segundos mientras está visible. Se ha optimizado el dibujo de los enlaces animados y la barra lateral. El sondeo de OLT reintenta con pausas los fallos transitorios. Las discrepancias de identidad o permisos requieren revisión.

### [CityUnion · Novedades del producto](https://www.cityunion.link/platform/es/)

Las guías del producto y los diagramas de operaciones y gestión de proyectos están disponibles en siete idiomas.
