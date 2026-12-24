[简体中文](projects.md) · [繁體中文](projects.zh-TW.md) · [English](projects.en.md) · [日本語](projects.ja.md) · [한국어](projects.ko.md) · **Español** · [Français](projects.fr.md)

[← Inicio](../README.es.md)　·　[De la alarma a la liquidación del trabajo](operations.es.md)

# Un circuito y dos cobros

**Ejemplo.** El campus debe 24.000 yuanes este periodo. Paga primero 5.000 y después 19.000. El responsable necesita el saldo pendiente y Finanzas debe poder rastrear cada justificante hasta su contrato y periodo.

## Acordar la entrega y el calendario de pagos

Registra el cliente, dirección, ancho de banda, duración, importe con impuestos y frecuencia de pago. Las modificaciones indican por separado los aumentos o reducciones.

![Redacción de un contrato de servicio de red en PMS](../assets/pms-contract.png)

El proyecto conserva el contrato firmado y sellado, la aceptación y las renovaciones. Los campos digitalizados se contrastan con el original y se corrigen si procede. Desde el contrato se accede al periodo correspondiente.

## Conciliar los justificantes con la cuenta

```mermaid
flowchart TD
    A["Proyecto y contrato"] --> B["Aceptación y cuenta del periodo"]
    B --> C["Facturas emitidas"]
    B --> D["Primer cobro de 5.000 CNY"]
    B --> E["Segundo cobro de 19.000 CNY"]
    D --> F["Verificar justificantes y saldo"]
    E --> F
    F --> G["Confirmar la imputación"]
    G --> H["Actualizar el saldo"]
```

Facturar y cobrar se controlan por separado. Aunque ya se haya facturado el total, queda comprobar que el cobro se imputó al periodo correcto.

| Progreso | Total imputado | Saldo por aplicar |
| --- | --- | --- |
| Cuenta creada | ¥0 | ¥24.000 |
| Primer cobro aplicado | ¥5.000 | ¥19.000 |
| Segundo registrado, pendiente de confirmar | ¥5.000 | ¥19.000 |
| Segundo aplicado | ¥24.000 | ¥0 |

<a href="../assets/receipt.png"><img src="../assets/receipt.png" width="354" alt="Confirmar 19.000 yuanes contra la cuenta vinculada"></a>

Al registrar un cobro desde la cuenta se conserva la referencia. En las altas manuales, el responsable la selecciona. PMS revisa el justificante, el importe y las imputaciones previas. Impide duplicados en cuentas saldadas y recalcula el estado tras una anulación.

## Compras, pagos y comisiones

El centro de aprobaciones separa solicitudes pendientes y tramitadas. Se pueden aprobar o devolver con un motivo. Para cambiar el importe se requieren permisos y un estado que admita cambios.

| Operación | Control |
| --- | --- |
| Compras | Revisar contratos, facturas de proveedores, pagos y justificantes por proyecto. |
| Modificar el pago | Los borradores siguen siendo borradores. Las solicitudes pendientes, devueltas o aprobadas pero sin pagar requieren nueva aprobación al cambiar el importe. Un pago ejecutado con justificante queda bloqueado. |
| Solicitar comisiones | Registrar por contrato los gastos de agencia, intermediación, canal o recomendación. Verificar la cuantía admisible según los cobros aplicados antes de solicitar la aprobación. |

## ¿Quién puede consultar los registros?

El responsable sigue las entregas, ingresos y gastos. Finanzas confirma la imputación según sus permisos. El cliente solo accede a los datos autorizados. Las acciones del miniprograma dependen de la versión publicada y de los permisos.
