# Baile Flow V41 · Proyecto Verano

## Novedad V41 — Paquetes excepcionales de 2 y 3 clases

- Se permiten paquetes de **1 a 24 clases**. Los paquetes de **2 o 3 clases son excepcionales** y requieren escribir manualmente un **precio total** (no se crea una tarifa pública ni se alteran los valores oficiales).
- Se permite aplicar crédito ya reconocido, incluso la totalidad del precio, con **dinero recibido $0**, sin generar un nuevo pago ni contar nuevamente el crédito como ingreso.
- Ejemplo: paquete de 3 clases, precio acordado $12.000, crédito aplicado $12.000, dinero recibido $0, saldo pendiente $0. La alumna recibe sus 3 clases, sin afectar el saldo de otras alumnas.
- Se mantiene la posibilidad de registrar clases retroactivas y paquetes pendientes de pago. Las ventas existentes no se recalculan.
- El formulario ahora indica expresamente qué dato corregir cuando el precio de un paquete excepcional no está informado.

## Instalación

Guardar un backup actualizado de V40; sustituir los cinco archivos `index.html`, `app.js`, `styles.css`, `manifest.json`, `README.md` del repositorio original. No subir el backup JSON a GitHub. Comprobar V41 en pantalla y en el título del navegador.

## Histórico de cambios

## Versión V40

## Novedades V40

- **Clases y presencias por mes**: bloques plegables (Diciembre 2026, Enero 2027, etc.), con el mes actual abierto o, si no hay clases, el más reciente. Conserva las clases retroactivas en su fecha.
- **Receso de ciclos regulares**: Iquique desde 01-12-2026, Alto Hospicio desde 01-01-2027, sin término automático. Se administra desde Turmas > Receso. La generación automática queda pausada y las clases antiguas no realizadas se ocultan del calendario y de la lista activa. Los registros con asistencias, pagos, vínculos de ciclos y créditos se conservan. Las clases pendientes de ciclos NO se convierten automáticamente: la docente debe revisar el crédito individual.
- **Paquetes con pago pendiente**: el nuevo paquete sugiere $0 en dinero recibido y permite guardar y registrar presencias con saldo pendiente y confirmación de aviso. Posteriormente se usa Registrar pago desde el paquete, conservando fechas de cobro reales.
- **Compatibilidad**: preserva V39, upgrades, transferencias excepcionales, créditos, notas y asistencia retroactiva.

## Instalación
Exportar backup actualizado y sustituir exactamente los cinco archivos del repositorio de GitHub: `index.html`, `app.js`, `styles.css`, `manifest.json`, `README.md`. No publicar el backup JSON. Verificar V40 en el título y aplicación.

## Protección de datos
El recesso no elimina ciclos ni registros asociados: solo oculta las clases que no ocurrieron y bloquea generación regular durante recesso. No concede créditos por faltas automáticamente. No se altera el almacenamiento local ni la estructura financiera previa.

## Historial V39

### Novedades V39

- **Ampliar paquete** en Ver detalles → Más opciones · Gestión excepcional. Se incrementa cantidad y precio total, sin recrear la compra, preservando las asistencias, los créditos usados y la vigencia original. Admite la diferencia pagada con fecha real y método; si no pagó toda la diferencia, queda pendiente.
- No permite ampliar paquetes recibidos o ya repartidos por transferencia excepcional; esos casos requieren revisión administrativa para evitar desajustes.
- El sistema nunca registra otra vez ingresos anteriores: solo el dinero adicional introducido.


- **Observaciones rápidas**: nota de una línea dentro del perfil de cada alumna, editable y guardada automáticamente al salir del campo. Se conserva en el backup JSON. Las observaciones extensas anteriores siguen separadas.
- **Gestión excepcional > Transferir clases disponibles**: desde los detalles del paquete, bajo «Más opciones · Gestión excepcional». Transfiere solo clases no utilizadas a otra alumna ya registrada; no mueve pagos, créditos ni ingresos y conserva fecha de activación y vencimiento. Las asistencias ya realizadas permanecen en el paquete de origen. Se registra un historial administrativo de la excepción.
- El paquete recibido muestra sus clases, sin una marca visible de “compartido” en los casilleros del perfil. En los registros administrativos se conserva trazabilidad.
- Paquetes con pagos pendientes, congelados o vencidos no permiten la transferencia. La cantidad se valida antes de confirmar.
- **Importante:** para una hija que también asistió a una clase pasada, primero realiza la transferencia y luego registra su presencia retroactivamente en esa misma clase desde su perfil.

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
- Después de instalar, verificar que la cabecera diga V39 y comprobar la información antes de registrar nuevas operaciones.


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
- La cabecera visible muestra «V39».
- La pestaña del navegador muestra «Baile Flow · V39».
- El README y el manifiesto reflejan V39.
- Los archivos JS/CSS usan un nuevo identificador de caché para facilitar la carga de la versión actualizada.
- El backup exportado indica `version: V39`.


## Cambios V37 — asistencia y pagos retroactivos
- Se permite crear clases con fechas anteriores a la fecha actual y marcar asistencias pasadas.
- Las asistencias anteriores a la fecha real de compra **exigen confirmación explícita**, pero no se falsifica ni modifica la fecha del pago.
- La activación se recalcula desde la primera asistencia histórica registrada cuando corresponda; las fechas de validez se calculan cronológicamente.
- Se verifica que todas las asistencias del paquete estén dentro de los 30 días (más prórrogas y congelamientos), incluso cuando se registran fuera de orden.
- Las compras permiten fecha real retroactiva. Un error en la fecha de pago registrada puede corregirse en «Paquete > Más opciones > Gestión excepcional» con motivo y rastro administrativo.
- Mantiene intactas las funciones de gestión de crédito antiguo y anulación de duplicados de V30.

## Cambios V37 — tarjetas visuales
- En el ciclo histórico, la clase marcada como «Convertida en crédito» se muestra con su fecha y etiqueta «Crédito», con fondo amarillo suave de la misma familia visual que el aviso del ciclo. Se mantiene protegida contra registro de presencia o falta.
- En cada paquete de verano, las clases usadas muestran fecha `DD/MM` y día abreviado en español chileno (LUN, MAR, MIÉ, JUE, VIE, SÁB, DOM). Se ordenan cronológicamente, incluso si las asistencias se cargan más tarde y fuera de orden.
- Las casillas todavía disponibles quedan vacías y verde claro. En paquetes de 8 o 12 clases, las casillas se distribuyen en filas de cuatro para preservar la lectura en celular.
- Esta entrega modifica la presentación de los registros; no convierte ni registra créditos y no altera los pagos, clases, presencias ni información histórica guardados.

## Cambios V37 — modalidades y calendario
- Cada casilla de asistencia utilizada en los paquetes del Proyecto Verano muestra **DD/MM**, abreviatura del día en español y modalidad **SB** (Samba Básico), **ST** (Samba Técnico) o **RB** (Ritmos Brasileiros). Los datos provienen de la clase registrada; no se vuelven a introducir manualmente.
- Inicio > Calendario reúne las clases históricas y las clases de Paquetes del Proyecto Verano, incluidas las retroactivas, con sus fechas reales.
- Las clases antiguas de Alto Hospicio (Semillarbol / Alto Hospicio) se identifican como **AH** en el calendario.
- Al tocar un día aparecen tanto las clases antiguas como las de Proyecto Verano; estas últimas ofrecen acceso directo a sus presencias y edición.
- Los códigos SB/ST/RB indican modalidad y AH indica ubicación. La distinción visual no cambia los registros ni los cálculos financieros.

## Cambios V37 — paquetes personalizados y pagos

- Las ventas nuevas admiten 1 clase o de 4 a 24 clases (2 y 3 no están definidos).
- Precio sugerido por tramo: 4–7 a tarifa del paquete de 4; 8–11 a tarifa del de 8; 12–24 a tarifa del de 12; clase individual a tarifa de 1.
- El precio total es editable para acuerdos individuales, sin cambiar los precios oficiales ni las ventas históricas.
- Se conserva en cada venta el precio acordado y, desde V37, también el valor sugerido al vender.
- «Registrar abono» pasa a «Registrar pago», con modalidad total/parcial, fecha real, monto y medio de pago.
- Los pagos pendientes se mantienen hasta que se registre su recepción; no se generan ingresos ficticios.
- Antes de actualizar desde V33, exportar respaldo desde la aplicación en uso.

## Cambios V37 — accesos desde el perfil de la alumna
- En el ciclo antiguo, tocar una clase «No registrada» ofrece «Convertir en crédito». Se debe elegir expresamente entre vincular un crédito existente (sin aumentar saldo) o generar un crédito nuevo con importe y motivo confirmados. Se bloquean vínculos duplicados, y los ciclos de Alto Hospicio se excluyen de esta ruta rápida.
- En el paquete de verano, tocar un casillero verde claro permite registrar la asistencia de esa alumna, seleccionando por fecha una clase existente o creando una nueva (hora, modalidad, local). Ambas opciones usan el mismo calendario general.
- Tocar una asistencia ya usada abre la corrección de clase o la retirada de la presencia con confirmación y actualización del saldo, sin duplicar usos.
- Se mantienen verificaciones de saldo, pago pendiente, congelamiento, vigencia y advertencia sobre clase anterior al pago; la modalidad Samba Técnico requiere confirmar cuando no hay nivel técnico registrado.
- Las ventas y los pagos históricos no se modifican automáticamente al actualizar.

## Corrección V37 — falso aviso de crédito vinculado
- El registro de una clase desde el perfil verifica los créditos por **alumna y ciclo**, no solo por identificador de clase compartida.
- Una conversión de otra alumna en la misma fecha no bloquea la operación.
- Se siguen bloqueando enlaces duplicados para la misma alumna y ciclo.
- No se alteran créditos, saldos o asistencias existentes al cargar esta versión.

## Corrección V37 — crédito por múltiples clases

- La conversión desde el perfil distingue agregar el valor de una clase nueva al crédito existente de solo vincular una clase cuyo valor ya estaba reconocido.
- Si se agrega el valor, se actualizan monto original y saldo disponible del crédito, con auditoría, sin registrar dinero nuevo.
- En Paquetes → Migración de créditos → Créditos registrados aparece «Revisar saldo y clases», para corregir manualmente el caso de clases ya vinculadas sin importe acumulado.
- La corrección NUNCA se aplica automáticamente al abrir: requiere revisión y confirmación; no recrea el crédito ni altera pagos históricos.
