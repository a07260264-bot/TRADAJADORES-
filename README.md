# TRADAJADORES-
PAGO DE LOS TRADAJADORES 

1. Introducción

Este reporte explica el funcionamiento y el contenido del sistema de control de trabajadores y pagos creado para una tienda. La aplicación permite administrar los datos de los empleados, registrar las horas trabajadas, capturar descuentos y calcular un pago estimado para un periodo.

El programa está desarrollado en Python. Utiliza Tkinter para mostrar una interfaz gráfica y SQLite para guardar la información en una base de datos local.

2. Objetivo del sistema

Ayudar al dueño de la tienda a llevar un control organizado de sus trabajadores y conocer, con base en las horas registradas y las tarifas configuradas, cuánto corresponde pagar a cada persona en un periodo semanal.

3. Configuración inicial

La aplicación incluye tres trabajadores precargados con las tarifas indicadas:

Trabajador

Pago por hora

Ever

$100.00

Juan

$80.00

José

$40.00

La jornada de referencia indicada para el negocio es de 10 horas al día y la frecuencia de pago es semanal. El sistema no genera automáticamente 10 horas por día: el dueño debe registrar las horas que cada trabajador realmente laboró.

4. ¿Qué contiene la aplicación?

4.1 Trabajadores y tarifa

Muestra los trabajadores, su puesto, la tarifa por hora y su estado (activo o inactivo). Permite agregar nuevos trabajadores, actualizar los datos de uno seleccionado y darlo de baja o reactivarlo. La baja conserva el historial registrado.

4.2 Registro de horas

Permite seleccionar al trabajador, indicar la fecha en formato AAAA-MM-DD, capturar las horas trabajadas y agregar una nota opcional. El registro se guarda como una jornada.

4.3 Descuentos

Permite registrar para cada trabajador una fecha, un concepto o motivo y un monto. Estos importes se suman para el periodo seleccionado y se restan al calcular el pago neto estimado. El sistema no decide si un descuento es legal; el dueño debe verificar que cualquier deducción sea procedente y esté documentada.

4.4 Pago / nómina

Permite elegir una fecha inicial y una fecha final. De forma predeterminada propone la semana actual, de lunes a domingo. Al pulsar “Calcular pago del periodo”, presenta para cada trabajador activo las horas acumuladas, tarifa por hora, pago bruto, descuentos registrados y pago neto estimado.

5. ¿Cómo calcula el pago?

El cálculo que utiliza la aplicación es:

Pago bruto = horas registradas × pago por hora

Pago neto estimado = pago bruto − descuentos registrados

Ejemplo ilustrativo: si Ever registra 40 horas en el periodo, su pago bruto sería 40 × $100 = $4,000. Si además se registra un descuento de $100, el pago neto estimado que muestra el sistema sería $3,900.

El resultado depende de las horas y descuentos capturados. Por eso es importante revisar que las fechas y cantidades sean correctas antes de usar el reporte como apoyo para pagar.

6. Base de datos

La información se almacena en el archivo trabajadores_tienda.db, que se crea automáticamente en la misma carpeta que el programa. La base de datos contiene tres tablas principales:

trabajadores: guarda nombre, puesto, pago por hora y estado activo o inactivo.

jornadas: guarda el trabajador, fecha, horas trabajadas y una nota opcional.

descuentos: guarda el trabajador, fecha, concepto y monto del descuento.

Las tablas de jornadas y descuentos se relacionan con la tabla de trabajadores mediante el identificador del trabajador. Esto permite consultar los registros de cada persona.

7. ¿Cómo se utiliza?

Abrir el programa control_trabajadores.py.

En “Trabajadores y tarifa”, revisar que Ever, Juan y José tengan las tarifas correctas.

En “Registrar horas”, elegir al trabajador y capturar la fecha y las horas reales de su jornada.

En “Descuentos”, registrar únicamente los conceptos y montos que correspondan y estén documentados.

En “Pago / nómina”, seleccionar el periodo semanal que se desea consultar.

Pulsar “Calcular pago del periodo” y revisar las horas, el pago bruto, los descuentos y el pago neto estimado.

8. Tecnologías utilizadas

Python: lenguaje que contiene las instrucciones y cálculos del sistema.

Tkinter: biblioteca utilizada para crear ventanas, pestañas, botones, campos y tablas.

SQLite: base de datos local donde se conservan los registros.

sqlite3: módulo de Python que permite conectar el programa con SQLite.

9. Alcances y limitaciones

El sistema sirve como herramienta sencilla de control interno para registrar trabajadores, horas, descuentos y estimar pagos por periodo. Conserva los registros en una base de datos local.

No calcula automáticamente impuestos, cuotas, horas extra, vacaciones, aguinaldo ni otras prestaciones. Tampoco genera recibos oficiales de nómina ni determina la legalidad de descuentos. Para procesar una nómina real, el dueño debe verificar las disposiciones laborales y fiscales aplicables y, si es necesario, utilizar asesoría especializada.

Se recomienda hacer copias de seguridad periódicas del archivo trabajadores_tienda.db y revisar los registros antes de cada pago.

10. Conclusión

El sistema permite al dueño de la tienda tener en un solo lugar la información básica de Ever, Juan y José, registrar sus horas de trabajo y documentar descuentos. Con esos datos calcula el pago bruto y el pago neto estimado de cada trabajador para el periodo seleccionado.

Su utilidad principal es facilitar el seguimiento de las horas y organizar los pagos semanales. La exactitud del resultado depende de que el dueño capture información real, completa y correcta.

11. Datos técnicos del proyecto

Nombre del programa: control_trabajadores.py

Archivo de base de datos: trabajadores_tienda.db

Forma de ejecución: python control_trabajadores.py

Frecuencia de pago configurada como referencia: semanal.

Tarifas iniciales: Ever $100/hora; Juan $80/hora; José $40/hora.
