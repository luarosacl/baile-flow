# Baile Flow V30 — Proyecto Verano

Basado en el código original V28.1; conserva la gestión histórica de clases, ciclos, reposiciones y finanzas. Agrega la sección **Paquetes** para Iquique.

## Instalación
Se mantienen los cinco archivos habituales de GitHub: `index.html`, `app.js`, `styles.css`, `manifest.json`, `README.md`. Antes de sustituir archivos en el sitio en uso, hacer **backup** de los datos actuales. Antes de instalar, exportar y guardar una copia del backup actual.

## Reglas de verano
- Productos de 1 / 4 / 8 / 12 clases; valores iniciales CLP 7.000 / 22.000 / 36.000 / 42.000, editables en Más.
- Precio editable para cada nueva compra. Los pagos parciales se admiten, con saldo pendiente y registro de abonos posteriores. El dinero nuevo se registra en Finanzas; crédito anterior se aplica como descuento sin duplicar recaudación.
- Activación en la primera presencia si ocurre antes de 7 días, de lo contrario a los 7 días desde la compra. Vigencia 30 días, calculada por fecha civil.
- Presencias registradas manualmente y retroactivamente desde Paquetes > Clase y presencias; no se registran faltas. Se descuentan al confirmar; una corrección devuelve el saldo.
- Cuatro indicadores adicionales en Inicio: últimas 2 clases; faltan 7 días para vencer; vencidos; congelados, todos abren lista.
- Prórroga y congelamiento manual con motivo, en opciones discretas del paquete. Congelar pausa la cuenta, descongelar reanuda.
- El nivel técnico no queda bloqueado, solo requiere confirmación para casos sin vínculo técnico activo. Sin cupos máximos. Sin acceso de alumnas.
- La migración de créditos antiguos muestra propuestas calculadas desde ciclos pagados con clases futuras sin presencia; exige revisión y aprobación manual, por prudencia; NO transforma faltas automáticamente. Los datos V28.1 permanecen y los antiguos ciclos no se eliminan.

## Seguridad
Funciona todavía con `localStorage` local, sin sincronización entre dispositivos. Exportar backup desde Más antes y después de registrar cambios. No distribuir backups con datos personales junto a los archivos públicos del sitio.

## Advertencias
- La importación de backups reemplaza los datos de este navegador; exporta antes de importar.
- Las clases de Iquique de verano se registran en la nueva sección **Paquetes**, independientemente de las turmas históricas. Revisar/actualizar las turmas activas antiguas conforme al calendario real para evitar duplicar la agenda.
- Después de instalar, verificar que la cabecera diga V30 y comprobar la información antes de registrar nuevas operaciones.


## Migración con trazabilidad
- Cada clase migrada se vincula a un crédito con su identificador. No altera presencias históricas ni los pagos antiguos.
- Créditos registrados anteriormente pueden vincularse a clases pendientes sin generar un nuevo crédito.
- No se permite duplicar vínculos por clase ni generar crédito adicional desde un mismo ciclo.
- Los ciclos que tienen todas las clases resueltas, incluidas las convertidas, se consideran concluidos.
- Los créditos manuales sin ciclo siguen disponibles, pero no cierran automáticamente clases.
- Hacer backup antes de actualizar.

## Anulación segura de créditos duplicados
- En Paquetes > Migración de créditos > Créditos registrados, botón «Anular crédito duplicado». Requiere confirmación y motivo.
- Un crédito ya usado en un paquete NO puede anularse desde esta función; se requiere revisión de la compra.
- La anulación mantiene el registro con saldo cero, fecha y motivo. Si ese crédito había convertido clases, revierte únicamente sus vínculos.
- No modifica ningún pago histórico, otros créditos o compras. Exportar backup actual antes de instalar esta actualización.

## Identificación de versión
- La cabecera visible muestra «V30».
- La pestaña del navegador muestra «Baile Flow · V30».
- El README y el manifiesto reflejan V30.
- Los archivos JS/CSS usan un nuevo identificador de caché para facilitar la carga de la versión actualizada.
- El backup exportado indica `version: V30`.
