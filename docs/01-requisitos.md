# Especificación de Requisitos (SRS) – Totuma de Nahe

## 1. Propósito del proyecto
Sistema de gestión de pedidos para el restaurante **Totuma de Nahe** que centraliza las operaciones de mesas, domicilios (incluidos los recibidos por WhatsApp) y pedidos para llevar, junto con extras con costo, clientes frecuentes con fiado y abonos, control de pagos, cierres diarios de caja, reportes de ventas e impresión de tickets de cocina y recibos de pago.

## 2. Roles y actores operativos
- **Mesera:** Registra comandas de mesas, agrega productos, extras con costo y observaciones o notas del cliente.
- **Cajera:** Registra comandas de mesa, domicilio (incluidos pedidos por WhatsApp) o para llevar; confirma la salida y entrega de domicilios; gestiona pagos, abonos y fiados; genera recibos de pago y realiza cierres diarios de caja.
- **Cocina:** Recibe la comanda impresa en el ticket de cocina (identificando si la registró una mesera o la cajera) y avanza el estado de preparación del pedido.
- **Cliente (Mesa, Domicilio o Para llevar):** Realiza el pedido; si es cliente frecuente, puede quedar asociado a compras a crédito/fiado y abonos posteriores.

## 3. Requisitos funcionales

| Código | Requisito funcional | Detalle operativo para Totuma de Nahe |
| :--- | :--- | :--- |
| **RF01** | Registrar pedidos de mesas | Permite identificar cada mesa y registrar una o varias comandas en una misma mesa. |
| **RF02** | Registrar pedidos a domicilio | Registra nombre del cliente, dirección y detalles del pedido, incluyendo pedidos recibidos por WhatsApp. |
| **RF03** | Registrar pedidos para llevar | Registra pedidos para recoger en el restaurante sin asignar mesa ni ruta de domicilio. |
| **RF04** | Identificar quién creó cada pedido | Registra si la comanda fue creada por una **Mesera** o por la **Cajera** para mostrarlo en cocina. |
| **RF05** | Enviar comandas directamente a cocina | Envía el pedido al flujo de cocina al confirmarlo y registra su envío. |
| **RF06** | Imprimir comandas para cocina | Genera el ticket de cocina con quién creó el pedido (`Mesera` o `Cajera`), tipo de pedido, productos, extras y notas. |
| **RF07** | Actualizar estados de preparación | Permite actualizar el estado de preparación del pedido (por ejemplo: pendiente, en preparación, listo o entregado). |
| **RF08** | Registrar métodos de pago | Soporta efectivo, transferencia, pagos combinados, anticipos, pago al recibir y fiado con abonos. |
| **RF09** | Generar tickets de pago | Emite el recibo o comprobante de caja al registrar un pago o abono. |
| **RF10** | Confirmar salida y entrega de domicilios | Registra cuándo la cajera confirma la salida del domicilio y cuándo se entrega al cliente. |
| **RF11** | Registrar todas las ventas | Centraliza todas las ventas de mesas, domicilios y pedidos para llevar para su control. |
| **RF12** | Realizar cierres diarios de caja | Consolida los movimientos del día (ingresos por método de pago, abonos recibidos y saldos pendientes). |
| **RF13** | Consultar reportes de ventas | Permite consultar ventas y resúmenes filtrados por fecha/periodo, tipo de pedido o estado. |
| **RF14** | Gestionar productos y precios | Administra platos fijos, especiales del día, precios base y extras con costo adicional (como cambiar o añadir papa a la francesa a una carne asada), además de notas. |
| **RF15** | Gestionar clientes frecuentes, fiado y abonos | Identifica clientes frecuentes, permite registrar compras con saldo pendiente y aplicar abonos posteriores. |

## 4. Reglas de negocio principales (RN)
- **RN-01 (Trazabilidad del origen):** Toda comanda debe registrar si la creó una mesera o la cajera y reflejarlo en el ticket de cocina.
- **RN-02 (Costo de extras):** Todo extra con costo adicional debe sumarse al total de la comanda junto con el precio base del producto y su cantidad.
- **RN-03 (Saldo pendiente y abonos):** Un pedido puede tener pago anticipado, pago al recibir, pago combinado o quedar con saldo pendiente (fiado) para abonar después; el saldo pendiente equivale al total menos los pagos/abonos registrados.
- **RN-04 (Control de domicilios):** Todo domicilio debe permitir registrar los datos del cliente y confirmar tanto la salida desde el restaurante (por la cajera) como la entrega.
- **RN-05 (Cierre y trazabilidad):** Toda venta, pago, abono y cierre diario debe quedar registrado para consulta en reportes y control de caja.
