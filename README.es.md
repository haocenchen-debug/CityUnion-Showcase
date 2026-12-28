[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md)

<p align="center">
  <a href="https://www.cityunion.link/"><img src="assets/cityunion-enterprise.png" width="380" alt="CityUnion"></a>
</p>

<h1 align="center">CityUnion · CNL 网联</h1>
<p align="center"><strong>Plataforma de operaciones de red y gestión de proyectos</strong></p>
<p align="center">
  <a href="docs/operations.es.md">De la alarma a la liquidación del trabajo</a> ·
  <a href="docs/projects.es.md">Del contrato al cobro</a> ·
  <a href="CHANGELOG.es.md">Historial de cambios</a> ·
  <a href="https://www.cityunion.link/platform/es/">Sitio del producto</a>
</p>

Cuando un campus pierde la conexión, el operador necesita identificar el circuito afectado y la cuadrilla debe saber dónde intervenir. Al renovar el contrato, el responsable del proyecto necesita la fecha de vencimiento, las actas de entrega y el saldo pendiente. **CityUnion** reúne estos registros para equipos que gestionan líneas dedicadas, redes de campus y redes empresariales.

![Topología de AOS con conmutadores, VLAN y tasas de tráfico en ambos sentidos](assets/aos-wall.png)

*Al seleccionar un enlace se comparan sus extremos. Tanto los casos como las capturas usan datos de ejemplo.*

## La ONU vuelve a estar en línea. ¿Debe desplazarse la cuadrilla?

Cuando se confirma la recuperación de la misma avería, AOS cancela las órdenes aún no aceptadas y registra el motivo. Si alguien ya aceptó la orden pero aún no entregó el informe, AOS pide su confirmación.

[Ver las condiciones de cancelación y un ejemplo de aviso →](docs/operations.es.md#recovery)

## Funciones por área

- **AOS · Recogida de datos**<br>Consultar conmutadores y OLT, aprobar equipos Panabit que envían datos, ajustar tareas simultáneas y revisar colas, tiempos de ejecución, esperas agotadas y reintentos.
- **AOS · Operaciones**<br>Asociar clientes a equipos y puertos de entrega. Revisar potencia óptica, VLAN, tráfico y estado de la WAN. Asignar y reasignar intervenciones, gestionar reparaciones pendientes y costes de mano de obra.
- **PMS · Ejecución**<br>Preparar, firmar, sellar y archivar contratos. Contrastar campos digitalizados con originales y seguir obras, aceptación, periodos de facturación y renovaciones.
- **PMS · Finanzas**<br>Conciliar facturas, cobros y saldos. Gestionar compras, facturas de proveedores, solicitudes de pago y aprobación de comisiones.
- **IAM · Acceso**<br>Gestionar fichas, cuentas vinculadas, roles, cuadrillas, clientes y aprobaciones. Mantener el catálogo de versiones de API, las reglas de aviso y el historial de auditoría.
- **WeChat**<br>La cuenta oficial ofrece instrucciones y avisos. El miniprograma permite aceptar y documentar trabajos y consultar proyectos. WeCom admite preguntas de seguimiento.

## Cómo se comprueba el acceso

```mermaid
flowchart TD
    A["Web y miniprograma"] --> C["Identidad y permisos"]
    B["Cuenta oficial y WeCom"] --> C
    C --> D["Operaciones en AOS"]
    C --> E["Proyectos en PMS"]
    D --> F["Equipos, órdenes y cuadrillas"]
    E --> G["Contratos, cargos y pagos"]
```

IAM gestiona identidades y roles. AOS comprueba el ámbito de gestión y la orden. PMS verifica los permisos del proyecto y las atribuciones financieras. Administrar IAM no otorga por sí solo el derecho de aprobar operaciones. El centro de mensajes define los avisos y cada sistema elige destinatarios según los vínculos y permisos.

[**Acceso web**](assets/web-login.png)　Elige AOS o PMS y escanea el código con WeChat. Si solo hay una cuenta vinculada, se abre directamente. En caso de conflicto se pide verificar la identidad.

## De la alarma a la liquidación del trabajo

La unidad óptica del edificio este pierde la conexión, pero la OLT sigue respondiendo. Un administrador confirma la orden y la cuadrilla entrega fotos y cantidades de material. AOS vuelve a consultar **la unidad afectada** y cierra la orden si se cumplen los criterios de recuperación. Los trabajos elegibles quedan pendientes de liquidación. Finanzas tramita el pago aparte.

WeCom envía un resumen diario de los nuevos avisos amarillos a las 09:00, hora de Pekín. Los cortes de enlace y las recuperaciones se notifican de inmediato.

[**Cuándo cerrar, devolver o revisar una orden →**](docs/operations.es.md)

## Del contrato al cobro

Desde un contrato se puede consultar cada periodo y sus justificantes. También se puede rastrear un ingreso hasta su periodo. PMS contrasta los importes y documentos, y una persona autorizada confirma la imputación del cobro.

![Redacción de un contrato de servicio de red en PMS](assets/pms-contract.png)

[**Dos cobros para una cuenta de 24.000 yuanes →**](docs/projects.es.md)

## Coordinación entre cuadrillas, operadores y clientes

| Aceptar una orden | Informar de la reparación | Buscar proyectos |
| --- | --- | --- |
| <a href="assets/dispatch.png"><img src="assets/dispatch.png" alt="Avería de fibra en la cola común" width="220"></a> | <a href="assets/field.png"><img src="assets/field.png" alt="Fotos geolocalizadas y materiales" width="220"></a> | <a href="assets/cnl-projects.png"><img src="assets/cnl-projects.png" alt="Lista de proyectos en el miniprograma" width="220"></a> |

Menciona al asistente en un grupo de WeCom vinculado o cita una alarma en privado. La IA interpreta el contexto y busca mediciones y órdenes según tus permisos. Si varios equipos comparten nombre, pide una ubicación o un identificador.

AOS admite Claude, OpenAI y DeepSeek. Los administradores pueden elegir un modelo principal y otro de respaldo para cada tarea y configurar por separado los grupos y los mensajes directos de WeCom. AOS guarda las API principal y de respaldo, los modelos y el nivel de razonamiento al seleccionarlos. Los administradores pueden consultar las solicitudes y el consumo de tokens de los últimos 30 días por módulo y finalidad. Se puede pegar la configuración de New API. Las reglas locales procesan las muestras habituales. La IA analiza las anomalías complejas de forma predeterminada. [Cómo funciona el respaldo →](docs/operations.es.md#ai)

> **Operador**　¿Cuánto tiempo estuvo desconectada la ONU del edificio este?<br>
> **Asistente**　24 minutos. Perdió la conexión a las 09:12 y la recuperó a las 09:36.<br>
> **Operador**　¿Qué potencia recibe ahora?<br>
> **Asistente**　−22 dBm a las 09:40. Falta la potencia transmitida en el otro extremo para calcular la atenuación.

Las cuadrillas siguen la guía de vinculación de la cuenta oficial y abren las órdenes de AOS. En el miniprograma 网联CNL, cada cliente solo ve los proyectos, contratos, facturas, estados de cuenta, archivos y líneas que tiene autorizados.

## Trazado de la conexión del cliente

**En pruebas aisladas, aún sin publicar.** Se busca seguir la ruta desde el punto de entrega hasta la salida WAN real. Los tramos sin evidencia quedan sin verificar. [Criterios para identificar la ruta →](docs/operations.es.md#wan)

---

Este repositorio presenta pantallas y procesos. No incluye código de la aplicación, configuración de despliegue ni expedientes de clientes.

[陕西城市网联网络科技有限公司](https://www.cityunion.link/)　·　[cswl@sxcswl.cn](mailto:cswl@sxcswl.cn)
