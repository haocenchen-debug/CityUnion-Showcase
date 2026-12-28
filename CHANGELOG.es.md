[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · [English](CHANGELOG.en.md) · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · **Español** · [Français](CHANGELOG.fr.md)

[← Inicio](README.es.md)　·　[Ejemplo de reparación](docs/operations.es.md)

# CityUnion · Novedades del producto

Fechas en horario de Pekín. Las versiones de desarrollo y las verificaciones no indican un despliegue en producción. Los primeros registros usan la fecha de archivo.

## 2026-12-28

### [AOS · Resumen diario de avisos amarillos en WeCom](docs/operations.es.md#daily-warnings)

WeCom agrupa los avisos amarillos cada día a las 09:00, hora de Pekín. El resumen reúne los avisos repetidos del mismo enlace e identifica el extremo que recibió la señal óptica débil.

### En producción

- **PMS · Vista del contrato** Un clic en el contrato abre la vista general. Un clic en una rama la expande o la contrae. Haga doble clic para abrir los detalles a la derecha. En el último nivel basta un clic. En el móvil, los detalles ocupan toda la pantalla.
- **PMS · Vista previa de adjuntos** Los PDF nuevos se convierten en imágenes en segundo plano, empezando por la primera página. Los anteriores se convierten al abrir la vista previa por primera vez y las imágenes se reutilizan. Se conservan los originales y los permisos.
- **PMS · Conexión de varios equipos** Elija un puerto por equipo. Si comparten línea, cada equipo a partir del segundo puede usar la conexión del anterior. Puede completar los puertos pendientes más tarde. Todos los equipos se vinculan a la vez cuando se completa la selección.
- **PMS · Localización del módem óptico** La IP completa permite buscar coincidencias exactas. La MAC del módem permite comprobar la OLT, el puerto PON y el número de ONU. Solo se preselecciona el puerto si hay un único equipo y una sola ubicación válida.
- **PMS · Proyectos y contratos** Los proyectos se agrupan por responsable. El grupo del proyecto más reciente va primero y los proyectos sin responsable visible van al final. Si se repite un teléfono, se indica qué campo corregir. Los contratos mensuales admiten de 1 a 18 meses. Los proyectos sin conexión a la red mantienen la facturación y el historial de equipos.
- **AOS · Vinculación de equipos** Tras la activación, AOS comprueba cada punto de conexión. Un equipo puede compartir la línea del anterior. Si hay un conflicto, se cancela todo el lote. Los reintentos no ocupan puertos adicionales.
- **AOS · Búsqueda por IP de gestión** Una IP completa debe coincidir exactamente con la dirección de gestión. La consulta de una OLT por dirección muestra un resumen sin enumerar los demás módems ópticos del puerto.
- **AOS · Verificación del módem óptico** Solo se preselecciona una coincidencia única, en línea y con una muestra válida. Tras la activación, AOS vuelve a comprobar la versión del contrato, la MAC y la ubicación. Si cambia el equipo o el puerto, la vinculación queda en espera.
- **AOS · Panel de supervisión** La tarjeta de la ONU muestra el nombre del cliente solo a usuarios autorizados y con una vinculación contractual única y verificada. En los demás casos se prioriza la descripción del equipo, que también permite buscarlo en el inventario.
- **AOS · Nombres sin conexión** Si no se puede leer el nombre de una ONU, se muestran el último nombre verificado de esa unidad y la hora de la muestra. El nombre anterior deja de usarse si se sustituye el equipo o se borra el nombre expresamente.
- **AOS · Tipos de avería** Los avisos de avería y recuperación distinguen equipos, interfaces, líneas y ONU. Se corrigió un error que anunciaba la recuperación de un puerto de conmutador como la de una ONU.
- **AOS · Revisión de averías** Una cola independiente ejecuta 2 comprobaciones en paralelo por defecto, con un intervalo configurable de 1 a 5. El equipo afectado da prioridad a la revisión y los demás mantienen su sondeo. Se pueden comparar la primera muestra y la más reciente. La investigación continúa hasta 15 minutos después de la recuperación.
- **AOS · Avisos de recuperación** La duración aparece primero, seguida del fallo original y las horas de detección y recuperación. Solo se indican los puertos confirmados. Las duraciones basadas en sondeos se marcan como estimadas.
- **PMS · Fichas de proyecto** La parte superior se colorea por responsable y la central por número de proyecto. Los colores se mantienen al volver. La sección de vinculación del cliente con WeChat conserva el fondo claro.
- **AOS y diagnóstico** Ni el número de alarmas, ni registros antiguos, ni una sola ONU desconectada bastan para declarar una avería general. Solo se notifican problemas concretos. La recuperación exige verificar gestión, enlaces y alarmas.
- **AOS y enlaces** El primer aviso, las aclaraciones y la recuperación identifican ambos extremos cuando se conocen. Conectar en otro puerto no resuelve la incidencia original.
- **Muestreo de AOS** El monitor distingue el diagnóstico anterior de las muestras pendientes. Un puerto PON omitido según el plan conserva su temporizador sin bloquear los demás.

### Versiones de desarrollo del miniprograma

- **Miniprograma v1.0.10** El personal puede consultar sus tareas asignadas y gestionar altas, cargos, facturas y cobros desde la vista del contrato. Puede elegir puertos por equipo y previsualizar cada página del PDF. Los períodos del mismo año aparecen por separado. Solo se ha subido la versión de desarrollo.
- **Miniprograma v1.0.9** Las fichas del personal usan los colores de la web. Toque el número o sus últimas cifras para copiarlo entero. Los pendientes, completados, archivados y resultados de búsqueda se agrupan por responsable antes de paginar. El grupo del proyecto más reciente aparece primero y los proyectos sin responsable visible al final.

## 2026-12-27

### En producción

- **Relojes de AOS** Se comprueba el reloj al registrar el equipo y en las lecturas ordinarias de los equipos existentes. Se muestran la hora original y la ajustada según el desfase medido, sin cambiar el equipo.
- **Avisos de AOS** El primer aviso indica el enlace y la causa si se conoce. Si se aclara después, se actualiza el aviso pendiente o se envía una sola ampliación. Otro corte eléctrico cuenta como incidencia nueva.
- **Recogida de datos** Las consultas principales, las complementarias y las colas se actualizan solas. Se distinguen los tiempos de espera SNMP de los errores de identidad y se identifica el paso interrumpido. Si tarda el guardado de concurrencia, se consulta el resultado.
- **Órdenes de AOS** Desde una alerta se accede al equipo sin perder filtros al volver. Se puede elegir o escribir equipo y puerto, guardar borradores y localizar campos pendientes. En pantallas pequeñas se separa el botón de anulación.
- **IAM** Las listas conservan la posición y muestran el alcance de las acciones en lote. Se pueden filtrar errores por página, conservar etiquetas de versión si falla el guardado y guardar por separado la configuración de avisos y su revisión.
- **Proyectos PMS** Se conservan el proyecto y los filtros al volver. Se avisa antes de perder correcciones y se recuperan borradores y motivos de devolución. La vista previa detecta omisiones y MAC duplicadas y permite volver a consultar los períodos.
- **Facturación PMS** Si una activación tardía reúne dos cuotas anuales V2 en el mismo año, se mantienen sus importes, cargos, facturas y conciliaciones independientes. Confirmar de nuevo no duplica cargos ni modifica el historial.
- **Documentos PMS** Se corrigieron la revisión de escaneos, las unidades monetarias y los números de serie. Cambiar de documento limpia adjuntos y selecciones. Los avisos caducados ya no bloquean los de pago.
- **Acceso y cuenta oficial** Al cambiar de cuenta QR solo se usa la última comprobación y se evita vincular dos veces. Las cuadrillas pueden reintentar el vídeo sin errores del paso anterior.
- **Plataforma** La herramienta de publicación de AOS se limita a verificar, cambiar y restaurar versiones.

### Versiones de desarrollo del miniprograma

- **Miniprograma v1.0.8** Al cambiar de teléfono o identidad se borra el número anterior y se conservan los datos válidos del enlace compartido. Los borradores V2 se guardan automáticamente. La recepción de facturas por QR sigue desactivada.

### Verificación

- **AOS y acceso** Se probaron las claves públicas por conmutador y la aprobación, activación y revocación de solicitudes anteriores de cuadrillas. El acceso por clave en conmutadores sigue desactivado.

## 2026-12-26

### En producción

- **Acceso óptico AOS** Las lecturas posteriores de pérdida de alimentación o señal actualizan la alerta sin perder su confirmación. Se distingue la duración registrada de la estimada, se evita duplicar recuperaciones y se agrupan avisos ópticos por puerto PON.
- **Cortes repetidos** Una ONU genera un aviso con 3 cortes en 1 hora o 5 en 24 horas. Solo cuentan transiciones confirmadas de conectada a desconectada. Repetir lecturas no suma cortes ni se abre una orden automáticamente.
- **AOS e IA** Se reintentan comprobaciones de órdenes tras fallos transitorios y se registra aparte la falta de pruebas. Si ambos modelos fallan durante 5 minutos, los administradores vinculados reciben un aviso privado por WeCom y otro al recuperarse.
- **Conmutadores AOS** Se separan SNMP y las consultas complementarias por comandos. Si fallan, se muestran el siguiente intento y los puertos ya leídos.
- **Enlaces de clientes** La búsqueda por MAC en recogida de datos y clientes muestra equipo, puerto, VLAN y hora. Distingue direcciones propias y aprendidas. El panel destaca rutas verificadas, la IA respeta los permisos y las salidas dudosas quedan pendientes.
- **PMS e IAM** El escritorio abre la gestión de proyectos. Al crear o corregir se contrastan nombres de otros proyectos y clientes. Solo se pueden repetir teléfonos dentro del proyecto. Se incluyen empleados, cuadrillas, fijos, proyectos archivados y contratos anteriores.
- **Correcciones PMS** Los proyectos vacíos que cumplan los requisitos admiten corrección o anulación. Si corresponde, otra persona revisa la solicitud mientras se suspenden los trámites. Se conservan número e historial.
- **Contratos PMS** Tras elegir proyecto, el formulario V2 reutiliza datos y se guarda automáticamente. Los anteriores conservan su formato. Quien revisa puede ver el texto y los adjuntos, pero no aprobar su propia solicitud.
- **Sellos y cobros** La tarea abre el contrato. Tras la aprobación, quien presentó la versión sube la copia sellada por ambas partes. Se indican los permisos de consulta, alta y edición. Las condiciones generan períodos y solicitudes de factura.
- **Entrega PMS y AOS** Se asignan responsables por etapa y proyecto con excepciones por versión. Se busca por IP, modelo o descripción y se verifica el puerto antes de confirmar la activación. La sincronización comprueba la versión y evita sobrescribir vínculos en conflicto.
- **Puertos PMS** Solo se preselecciona si una MAC identifica un único puerto válido. Con varias MAC se elige a mano o se completa más tarde. En producción solo se consultó. La preselección y la escritura se probaron en aislamiento.

### Versiones de desarrollo del miniprograma

- **Miniprograma v1.0.6** Se alternan pendientes y finalizados en proyectos, contratos, facturas y devoluciones. Las tarjetas señalan omisiones y permiten corregir proyectos y detectar nombres o teléfonos repetidos.
- **Miniprograma v1.0.7** La barra del personal ocupa menos y mantiene visibles la palabra clave y la etapa al plegar la búsqueda.

### Verificación

- **IAM** Se verificó el catálogo de API de entrega, trámites, búsqueda por MAC y trazado de enlaces de clientes.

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

### En producción

- **Acceso y AOS** Tras autorizar el teléfono en WeChat, se confirma en una pantalla el nombre o el número de proyecto del cliente. Se conservan permisos. El personal y las cuadrillas solicitan altas en la cuenta oficial.
- **Cuenta oficial y PMS** El personal verifica su cuenta antes de vincularla. Un administrador de PMS aprueba las altas y el acceso a proyectos se concede por separado.
- **PMS** Los centros de contratos y aprobación comparten un borrador por proyecto para altas, traspasos y renovaciones. Se cerraron las nuevas solicitudes de firma electrónica. Los archivos previos permiten descarga y verificación del sello.
- **IAM** Se incorporaron al catálogo la cuenta oficial, la gestión de contratos, los turnos de aprobación y la configuración de IA.

### Versiones de desarrollo del miniprograma

- **Miniprograma v1.0.5** Identificación en una pantalla, tarjetas deslizables para contratos, vista previa de adjuntos y cálculo previo de devoluciones.

## 2026-12-24

### AOS · Supervisión y recogida de datos

El panel solicita datos al abrirlo y al volver a la pestaña. Se actualiza cada 15 segundos mientras está visible. Se ha optimizado el dibujo de los enlaces animados y la barra lateral. El sondeo de OLT reintenta con pausas los fallos transitorios. Las discrepancias de identidad o permisos requieren revisión.

### [CityUnion · Novedades del producto](https://www.cityunion.link/platform/es/)

Las guías del producto y los diagramas de operaciones y gestión de proyectos están disponibles en siete idiomas.

### En producción

- **Supervisión** Si falta la hora de recepción, se vuelve a comprobar la conexión para evitar falsas alarmas de caída del túnel.

## 2026-12-23

### En producción

- **Panel de AOS** Menús por tarea y preguntas sobre avisos u órdenes citados en WeCom. El panel destaca averías, permite ocultar los puntos, adapta controles al tema y reduce el parpadeo.
- **Recogida AOS** Se muestran duración y tiempos de espera con tres colas de conmutadores y concurrencia ajustable. Se detallan velocidad por sentido, puertos OLT y VLAN. Algunos modelos carecen de contadores por abonado.
- **PMS** Los adjuntos de compra se cargan por página con reintentos. Las vistas de proyecto y compartidas recalculan devoluciones según ingresos, impuestos y coste del proveedor. Se archivan los originales sellados.
- **IAM y web** Se ampliaron las API de operaciones y proyectos. La web describe enlaces dedicados y redes empresariales y educativas, con preguntas frecuentes y diagramas desde el envío de la cuadrilla hasta el cobro.

### Versiones de desarrollo del miniprograma

- **Miniprograma v1.0.1** Vista previa de varias páginas, registro de devoluciones y solicitudes de pago.
- **Miniprograma v1.0.2** Un acceso móvil agrupa los proyectos, contratos, facturas y devoluciones autorizados.
- **Miniprograma v1.0.3** Se ajustaron la forma del botón flotante en los bordes, la agrupación y los espacios.
- **Miniprograma v1.0.4** Las cuentas de revisión usan datos aislados con el acceso habitual. Las comprobaciones posteriores de devoluciones se probaron aparte.

### Verificación

- **AOS** Se probó el trazado del puerto de entrega a la salida y la guía de consulta de datos de pasarelas.

## 2026-12-22

### En producción

- **Acceso e IAM** Se unificaron los dominios de producción. Una coincidencia QR única abre el espacio elegido. Los conflictos requieren verificación personal. Cada servicio aplica vínculos y permisos al enviar avisos.
- **AOS y PMS** Se migraron los servicios. Los grupos y chats privados de WeCom comparten el flujo de consulta y mantienen los permisos de cada sistema.

### Versiones de desarrollo del miniprograma

- **Miniprograma v1.0** Dominios de producción para órdenes, proyectos, ajustes de pagos a proveedores y centro del cliente.

## 2026-12-21

### Historial de desarrollo

- **AOS y cuenta oficial** Las pasarelas aprobadas se supervisan y pasan a desconectadas si dejan de informar. Las asignaciones y reasignaciones se validan aparte de las reparaciones y cierres.
- **PMS** Se distinguen totales con impuestos y ajustes contractuales. Modificar pagos a proveedores exige permisos y nueva aprobación según el estado.
- **IAM** Se añadieron fichas, accesos por proyecto, vínculos WeChat, aprobación en varios clientes y versiones de API. Se ensayó la recuperación.

## 2026-12-20

### Historial de desarrollo

- **AOS** Se unificó la compilación web y se separaron despliegue y reversión de web, API y recogida con controles de compatibilidad.
- **Acceso y miniprograma** Se vincularon personal, cuentas, cuadrillas y clientes con auditoría. Tras verificar el teléfono se muestran los espacios por perfil.

## 2026-12-19

### Historial de desarrollo

- **12/15–19 · Cuenta oficial** Se incorporaron solicitudes de cuadrillas, revisión, menú de órdenes, asignaciones, ubicación e informes de campo.
- **12/15–19 · Miniprograma y acceso** Espacios de operaciones y proyectos, consulta de proyectos autorizados por el cliente y acceso de administración a órdenes.
- **12/15–19 · PMS** Solicitudes de equipos, archivo de sellos, vinculación WeChat y estado de equipos de clientes.
- **PMS y área de clientes** Las consultas autorizadas muestran al cliente, las renovaciones vigentes y el origen del registro de equipos. El estado se transmite cifrado. Los originales sellados admiten búsqueda por número, verificación y avisos por WeCom.

## 2026-12-18

### Historial de desarrollo

- **PMS · Contratos** Redacción guiada, recuperación de borradores, colaboración temporal, reutilización de datos y calendario de pagos. Cada página lleva versión y código de control. Se reutilizan los datos archivados y se factura desde la activación real.
- **Miniprograma e inicio de sesión** Se comprueba el vínculo único con WeChat. Las fichas de proyecto abren los formularios móviles según los permisos.

## 2026-12-17

### Historial de desarrollo

- **PMS** Los requisitos de las comisiones se verifican por cuenta, mes y cobro real para evitar duplicados. Las fichas indican justificantes pendientes y estado. El antiguo circuito de sellado incluía aprobación individual, revisión por página y archivo de copias firmadas.

## 2026-12-16

### Historial de desarrollo

- **PMS · Equipos** Cada equipo relaciona su placa, número de serie y MAC. Tras leer el código de barras se elige la dirección correcta.

## 2026-12-15

### Historial de desarrollo

- **PMS · Ejecución** Solicitudes de varios equipos, cumplimentación delegada, recogida autorizada y devoluciones con control de referencias y números de serie. Las renovaciones actualizan el vencimiento. Cada proyecto admite su fórmula de comisiones.
- **PMS · Conciliación** Extractos XLS. El correo distingue extractos y justificantes bancarios por periodo y conserva los originales reenviados.

## 2026-12-14

### Historial de desarrollo

- **PMS · Correo** Los destinatarios configurados solo reciben los documentos de conciliación nuevos que llegan después de activar el reenvío.

## 2026-12-11

### Historial de desarrollo

- **PMS · Proyectos** Archivo, permisos por proyecto y límites de alta. Las fichas web y móviles comparten el registro de contratos y permiten copiar identificadores. WeCom ofrece consultas privadas según permisos, uso compartido y avisos de aprobación.
- **PMS · Cuentas** Las facturas y los cobros parciales se vinculan a la cuenta principal. La conciliación requiere justificante y separa el saldo pendiente. Las fichas de proveedores muestran documentos, saldos y pagos. El correo corporativo sincroniza, reconoce y reenvía originales.
- **PMS · Comisiones** El cálculo se basa en contratos y costes de compra. La aprobación y el pago se registran por separado. Los permisos y los comprobantes vigentes rigen el registro, el pago, los impuestos y el control de duplicados. Se excluyen las anulaciones.

## 2026-12-10

### Historial de desarrollo

- **PMS V1.5** Permisos por proyecto, acceso compartido limitado, versiones y formularios de contratos. La vista del contrato reúne aceptación, ejecución, proveedores, periodos y originales. Los contratos importados conservan las fechas de operación.
- **PMS · Reconocimiento** Lectura de zonas de contratos, facturas y justificantes bancarios. Se conserva la evidencia de cada campo, se revisan importes contradictorios y se reutilizan plantillas entre proyectos.
- **PMS · Finanzas** Se enlazan cargos, facturas, cobros, liquidaciones, comisiones y margen bruto. Las compras se asocian al contrato y al periodo del cliente. Se conservan los justificantes de facturas retiradas. Exportación por permisos y actualización de datos históricos.
