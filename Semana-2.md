# Roles de Usuario

|Rol|Descripción|
|---|-----------|
|Administrador|Encargado de la gerencia del parqueadero|
|Empleado|Encargado de la operación diaria del parqueadero|

# Historias de Usuario

## Resumen

|ID|Nombre|Resumen|
|--|------|-------|
|HU01|Inicio sesión|Yo como usuario registrado de la aplicación deseo poder iniciar sesión con mi cuenta personal, para poder identificarme frente al sistema y acceder a las funcionalidades que me corresponden según mi rol.|
|**Empleado**|||
|HU02|Registrar la entrada de un vehículo|Como empleado, quiero poder ingresar la placa del vehículo cuando entra al parqueadero, para llevar un registro preciso de los vehículos que utilizan el servicio.|
|HU03|Registrar la salida de un vehículo|Como empleado, quiero poder registrar la salida de un vehículo cuando este se retira del parqueadero, para actualizar el estado del espacio ocupado y el tiempo total de parqueo.|
|HU04|Efectuar el cobro por el servicio|Como empleado, quiero poder calcular y cobrar el monto correspondiente al tiempo de parqueo de un vehículo, para que los clientes paguen por el servicio utilizado.|
|HU05|Consultar historial de vehículos ingresados|Como empleado, quiero poder consultar un historial de los vehículos que han ingresado y salido del parqueadero durante mi turno, para tener un control de la operación diaria.|
|**Administrador**||
|HU06|Visualizar el número de ingresos vehiculares por rango de fechas|Como administrador, quiero poder consultar el número total de vehículos que ingresaron al parqueadero en un rango de fechas específico, para analizar la demanda del servicio en diferentes períodos.|
|HU07|Obtener reportes de ingresos monetarios|Como administrador, quiero poder generar reportes de los ingresos monetarios obtenidos por el parqueadero en un rango de fechas, para evaluar la rentabilidad del negocio.|
|HU08|Ver el porcentaje de vehículos recurrentes|Como administrador, quiero poder ver el porcentaje de vehículos que han utilizado el servicio en más de una ocasión, para entender la fidelización de los clientes.|
|HU09|Configurar tarifas y horarios del parqueadero|Como administrador, quiero poder configurar y ajustar las tarifas y horarios del parqueadero en función de la demanda, para optimizar los ingresos del negocio.|
|HU010|Acceder a estadísticas clave de la operación|Como administrador, quiero poder visualizar estadísticas clave como la ocupación promedio del parqueadero, el tiempo promedio de estacionamiento por vehículo y la rotación de espacios, para tomar decisiones estratégicas basadas en datos.|


## Detalle

|Elemento|Descripción|
|--------|-----------|
|HU01|Yo como usuario registrado de la aplicación deseo poder iniciar sesión con mi cuenta personal, para poder identificarme frente al sistema y acceder a las funcionalidades que me corresponden según mi rol.|
|Criterios de Aceptación||
||El sistema debe permitir el ingreso satisfactorio de un usuario que ya esta registrado en la plataforma.|
||El sistema debe cargar la interfaz correspondiente según el rol del usuario que inició sesión.|
||Si el usuario que intenta ingresar no está registrado, el sistema no debe permitir su ingreso.|
||El sistema debe contar con una opción de recuperación de contraseña.|

|Elemento|Descripción|
|--------|-----------|
|HU02|Registrar la entrada de un vehículo|Como empleado, quiero poder ingresar la placa del vehículo cuando entra al parqueadero, para llevar un registro preciso de los vehículos que utilizan el servicio.|
|Criterios de Aceptación||
||El sistema debe permitir al empleado ingresar la placa del vehículo.|
||El registro debe incluir la fecha y hora de entrada automáticamente.|
||El sistema debe confirmar el registro exitoso y mostrar la información registrada.|
||Si la placa ya está registrada, el sistema debe notificar al empleado que el vehículo ya se encuentra en el parqueadero.|

|Elemento|Descripción|
|--------|-----------|
|HU03|Registrar la salida de un vehículo|Como empleado, quiero poder registrar la salida de un vehículo cuando este se retira del parqueadero, para actualizar el estado del espacio ocupado y el tiempo total de parqueo.|
|Criterios de Aceptación||
||El sistema debe permitir al empleado registrar la salida de un vehículo ingresando la placa.|
||El registro de salida debe incluir la fecha y hora de salida automáticamente.|
||El sistema debe actualizar el estado del espacio ocupado a disponible.|
||El sistema debe confirmar que la salida se ha registrado correctamente.|

|Elemento|Descripción|
|--------|-----------|
|HU04|Efectuar el cobro por el servicio|Como empleado, quiero poder calcular y cobrar el monto correspondiente al tiempo de parqueo de un vehículo, para que los clientes paguen por el servicio utilizado.|
|Criterios de Aceptación||
||El sistema debe calcular automáticamente el costo del servicio basado en la tarifa y el tiempo transcurrido desde la entrada.|
||El empleado debe poder visualizar el monto a cobrar antes de confirmar la transacción.|
||El sistema debe permitir registrar el método de pago utilizado (efectivo, tarjeta, etc.).|
||El sistema debe confirmar que el cobro se ha efectuado correctamente.|

|Elemento|Descripción|
|--------|-----------|
|HU05|Consultar historial de vehículos ingresados|Como empleado, quiero poder consultar un historial de los vehículos que han ingresado y salido del parqueadero durante mi turno, para tener un control de la operación diaria.|
|Criterios de Aceptación||
||El sistema debe permitir al empleado acceder a un historial de vehículos ingresados durante su turno.|
||El historial debe mostrar la fecha y hora de entrada y salida, junto con el monto cobrado.|
||El sistema debe permitir filtrar el historial por rango de fechas y/o placas de vehículos.|
||El sistema debe garantizar que el historial solo muestra datos del turno actual del empleado.|

|Elemento|Descripción|
|--------|-----------|
|HU06|Visualizar el número de ingresos vehiculares por rango de fechas|Como administrador, quiero poder consultar el número total de vehículos que ingresaron al parqueadero en un rango de fechas específico, para analizar la demanda del servicio en diferentes períodos.|
|Criterios de Aceptación||
||El sistema debe permitir al administrador seleccionar un rango de fechas específico.|
||El sistema debe mostrar el número total de vehículos que ingresaron durante ese rango de fechas.|
||El sistema debe permitir exportar el reporte en formato PDF o Excel.|

|Elemento|Descripción|
|--------|-----------|
|HU07|Obtener reportes de ingresos monetarios|Como administrador, quiero poder generar reportes de los ingresos monetarios obtenidos por el parqueadero en un rango de fechas, para evaluar la rentabilidad del negocio.|
|Criterios de Aceptación||
||El sistema debe permitir al administrador seleccionar un rango de fechas específico.|
||El sistema debe mostrar el total de ingresos monetarios obtenidos durante ese rango de fechas.|
||El reporte debe incluir un desglose de los ingresos por día.|
||El sistema debe permitir exportar el reporte en formato PDF o Excel.|

|Elemento|Descripción|
|--------|-----------|
|HU08|Ver el porcentaje de vehículos recurrentes|Como administrador, quiero poder ver el porcentaje de vehículos que han utilizado el servicio en más de una ocasión, para entender la fidelización de los clientes.|
|Criterios de Aceptación||
||El sistema debe identificar y calcular el porcentaje de vehículos que han ingresado más de una vez.|
||El sistema debe mostrar el número total de vehículos recurrentes y el porcentaje que representan sobre el total.|
||El sistema debe permitir al administrador ver detalles específicos de los vehículos recurrentes (número de veces que han ingresado, fechas).|
||Los datos deben poder ser exportados en formato PDF o Excel.|

|Elemento|Descripción|
|--------|-----------|
|HU09|Configurar tarifas y horarios del parqueadero|Como administrador, quiero poder configurar y ajustar las tarifas y horarios del parqueadero en función de la demanda, para optimizar los ingresos del negocio.|
|Criterios de Aceptación||
||El sistema debe permitir al administrador ajustar las tarifas de estacionamiento (por hora, por día, etc.).|
||El sistema debe permitir configurar los horarios de operación del parqueadero.|
||El sistema debe aplicar automáticamente las nuevas tarifas y horarios a partir de una fecha y hora definida por el administrador.|
||El sistema debe confirmar y registrar cualquier cambio realizado en tarifas y horarios.|

|Elemento|Descripción|
|--------|-----------|
|HU10|Acceder a estadísticas clave de la operación|Como administrador, quiero poder visualizar estadísticas clave como la ocupación promedio del parqueadero, el tiempo promedio de estacionamiento por vehículo y la rotación de espacios, para tomar decisiones estratégicas basadas en datos.|
|Criterios de Aceptación||
||El sistema debe proporcionar acceso a estadísticas como ocupación promedio, tiempo promedio de estacionamiento, y rotación de espacios.|
||El sistema debe permitir seleccionar un rango de fechas para generar estas estadísticas.|
||El sistema debe permitir exportar estas estadísticas en formato PDF o Excel.|