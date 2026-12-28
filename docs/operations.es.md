[简体中文](operations.md) · [繁體中文](operations.zh-TW.md) · [English](operations.en.md) · [日本語](operations.ja.md) · [한국어](operations.ko.md) · **Español** · [Français](operations.fr.md)

[← Inicio](../README.es.md)　·　[Del contrato al cobro](projects.es.md)　·　[Historial de cambios](../CHANGELOG.es.md)

# Reparación de un enlace de fibra en un campus

**Ejemplo.** A las 09:12 se desconecta una unidad de red óptica (ONU) del edificio este. La terminal de línea óptica (OLT) de la central sigue respondiendo. El equipo necesita delimitar el impacto y comprobar después que se ha recuperado esa conexión.

## Cómo comprobar la vigencia de las mediciones

AOS consulta los equipos mediante SNMP y otros métodos. El administrador regula la concurrencia de tres colas de conmutadores y de la recogida principal y complementaria de las OLT. Se evita consultar el mismo equipo en paralelo. Si se agota el plazo, revisa la duración y la última muestra válida. Los fallos transitorios generan reintentos.

Un equipo Panabit queda pendiente de aprobación al enviar su primer informe. Solo después aparece en el monitor y el panel. Si vence el plazo sin recibir datos, se marca sin conexión hasta el siguiente informe. Las interfaces WAN y LAN virtuales se agrupan por separado.

| Elemento | Qué comparar |
| --- | --- |
| ONU y OLT | Contrastar la hora de caída y la potencia óptica de las ONU del mismo puerto PON para distinguir una avería individual de una colectiva. |
| Enlace ascendente | Comparar VLAN, estado de los puertos, tasas de envío y recepción, tráfico acumulado y velocidad nominal. Sin medición no se puede afirmar que el tráfico sea cero. |
| Puerta de enlace | Revisar la WAN y las sesiones de acceso, CPU, memoria, terminales conectados y conexiones activas. Los datos disponibles dependen del modelo y del método de recogida. |

Busca la entrega por cliente, número de contrato, identificador de circuito o IP. Cuando faltan mediciones válidas, las flechas simuladas en ambos sentidos solo indican conectividad. Su velocidad no mide el tráfico.

**Potencia recibida y atenuación.** En el mismo sentido e intervalo, transmitir a +2 dBm y recibir a −22 dBm implica una pérdida de 24 dB. La recepción por sí sola se puede contrastar con un umbral, pero no permite calcular la pérdida de todo el enlace.

<a name="daily-warnings"></a>

## ¿Qué avisos incluye el resumen de WeCom?

A las 09:00, hora de Pekín, AOS envía un único resumen al grupo de operaciones solo si hay nuevos avisos amarillos. Cada tipo de aviso aparece una vez por equipo y enlace, con la última medición válida.

Los avisos de baja potencia óptica indican si la señal débil se recibió en la ONU o en la OLT y distinguen el valor de referencia del umbral del equipo. Las alertas rojas, los cortes de alimentación y de enlace, las actualizaciones sobre la causa y los avisos de recuperación se siguen enviando de inmediato.

## De la alarma al trabajo de campo

El administrador cita la alarma y confirma la orden. AOS verifica que la incidencia siga activa y evita duplicados. El coordinador puede asignar la tarea o dejar que una cuadrilla autorizada la tome de la cola común.

La cuenta oficial notifica a los destinatarios vinculados las asignaciones, reasignaciones, nuevas reparaciones y cierres.

```mermaid
flowchart TD
    A["Equipo y puerto"] --> B["Confirmar la orden"]
    B --> C["Aceptar y enviar el informe"]
    C --> D{"Verificar el equipo afectado"}
    D -->|Restablecido| E["Cerrar la orden"]
    D -->|Persiste la avería| F["Reparar de nuevo"]
    F --> C
    D -->|Faltan datos| G["Revisión manual"]
    E --> H["Mano de obra pendiente de liquidar"]
```

| Aceptar una orden | Informar de la reparación |
| --- | --- |
| <a href="../assets/dispatch.png"><img src="../assets/dispatch.png" width="245" alt="Avería de fibra en la cola común"></a> | <a href="../assets/field.png"><img src="../assets/field.png" width="245" alt="Fotos geolocalizadas y materiales"></a> |

**La distancia en línea recta y la longitud instalada se registran por separado.** Con permiso de ubicación, la cuadrilla fotografía la avería y la reparación. Los puntos distan 111,2 m, pero el recorrido requiere 127,5 m de cable. Se añaden las fotos exigidas de las marcas del cable, las cajas de empalme y el número de fibras fusionadas.

## Volver a comprobar la ONU afectada

La ONU se recupera a las 09:36 y la cuadrilla envía el informe a las 09:37. AOS utiliza una medición posterior al informe.

| Comprobación a las 09:38 | Acción |
| --- | --- |
| ONU conectada y criterios de recuperación cumplidos | Cierre automático. La mano de obra que corresponde liquidar sigue asociada a la cuadrilla original. |
| Sigue desconectada o la potencia no alcanza el umbral de recuperación | Devolver la orden para continuar la reparación y presentar otro informe. |
| Solo se ve la OLT, la muestra ha caducado o ha cambiado el equipo | Solicitar revisión manual. |

El corte duró **24 minutos**. Las 09:38 marcan la comprobación. La conexión volvió a las 09:36.

<a name="recovery"></a>

## Cómo interpretar el aviso de recuperación

La alerta muestra la descripción de la ONU o, si falta, el nombre del equipo. Los eventos del dispositivo permiten distinguir un corte de alimentación de una pérdida de señal óptica. La pérdida de señal por sí sola no demuestra una rotura de fibra. Si faltan pruebas, la causa queda pendiente de comprobación.

Por ejemplo, el equipo registró la caída a las 09:12 y la recuperación a las 09:36. El corte duró **24 minutos**. Si el sondeo detectó el fallo a las 09:13 y confirmó la recuperación a las 09:38, entre ambas comprobaciones pasaron **25 minutos**. Si falta uno de los dos eventos del equipo, la duración real queda sin verificar.

## Si el servicio vuelve antes de enviar el informe

- **Sin crear** → Cerrar la propuesta
- **Sin aceptar** → Cancelar, registrar el motivo y avisar
- **Aceptada, sin informe** → Pedir confirmación a quien la aceptó
- **Con informe, en revisión o en liquidación** → Seguir el proceso habitual

**Aceptada, sin informe**

```mermaid
flowchart TD
    A["Recuperación de la misma avería confirmada"] --> B["Pedir confirmación a quien la aceptó"]
    B --> C{"¿Confirmó quien la aceptó?"}
    C -->|No| D["Mantener la orden"]
    C -->|Sí| E{"¿Coinciden identidad, equipo y muestra?"}
    E -->|No| D
    E -->|Sí| F["Cancelar y registrar el motivo"]
```

Tras la confirmación, AOS vuelve a comprobar la identidad, el equipo afectado y la última muestra. Si la avería se repite o el equipo cambia, no hay cancelación automática. Una orden cancelada no genera gastos de mano de obra pendientes de liquidación.

<a name="ai"></a>

## Si el servicio de IA deja de responder

AOS admite Claude, OpenAI y DeepSeek. Los administradores pueden elegir un modelo principal y otro de respaldo para cada tarea y configurar por separado los grupos y los mensajes directos de WeCom.

Pega una configuración de New API de confianza para completar la dirección del chat y obtener la lista de modelos. Al seleccionar un modelo se guarda una conexión nueva sin cambiar las asignaciones principales ni las de respaldo.

La IA interviene por defecto ante pérdidas simultáneas de señal óptica o desconexiones repetidas. Si los indicios del mismo elemento no cambian, no se repite la consulta. El administrador puede ajustar el alcance, el tiempo de espera y el límite diario de tokens. Cada registro muestra el equipo, la interfaz, el motivo y la conclusión.

Comprueba la dirección HTTPS completa para ver el estado y la latencia sin enviar la clave. Busca un modelo en la lista del proveedor y envía una solicitud breve para verificar el acceso. La configuración se guarda al completarla. Los datos pendientes se conservan solo en la página actual.

AOS guarda las API principal y de respaldo, los modelos y el nivel de razonamiento al seleccionarlos. Los administradores pueden consultar las solicitudes y el consumo de tokens de los últimos 30 días por módulo y finalidad.

El panel separa las solicitudes de trabajo, las pruebas manuales y las comprobaciones de recuperación. Cada registro muestra el módulo, la finalidad, el proveedor, el modelo, la latencia y el resultado. Si faltan datos de tokens de entrada o salida, se indica que no están disponibles. Se excluyen las consultas, las respuestas y las claves.

Por ejemplo, DeepSeek Flash puede servir de respaldo al verificar la recuperación de una incidencia. Si falla el servicio principal, AOS prueba el respaldo dentro del tiempo restante, comprueba el principal cada minuto y vuelve a él cuando se recupera. Se pueden consultar el número de fallos y el historial de cambios. Se mantienen los permisos y los requisitos de evidencia y aprobación.

El respaldo cubre las consultas sobre módulos, el reconocimiento de placas, las sugerencias de nombres de ONU y puertos de conmutadores, el análisis de averías y la verificación de la recuperación. En WeCom incluye la interpretación de preguntas, la selección de consultas de solo lectura, las respuestas y la revisión de informes de campo.

<a name="wan"></a>

## Trazado de la conexión del cliente

> **En pruebas aisladas, aún sin publicar.** Se busca seguir la ruta desde el punto de entrega hasta la salida WAN real. Los tramos sin evidencia quedan sin verificar.

En fibra, se parte del equipo vinculado. Si el cliente usa su propio conmutador, se parte del puerto de entrega acordado y de la dirección MAC verificada de su puerta de enlace.

```mermaid
flowchart TD
    A["Punto de entrega"] --> B["ONU y VLAN de servicio de la OLT"]
    A --> C["Puerto del cliente"]
    B --> D["Tabla MAC y enlace de agregación"]
    C --> D
    D --> E["Dirección de origen y sesiones"]
    E --> F["Salida WAN de cada sesión"]
```

Las sesiones de un cliente pueden utilizar salidas distintas. El puerto por sí solo no identifica la salida. Las direcciones en conflicto, la falta de sesiones y las muestras caducadas requieren una comprobación adicional.
