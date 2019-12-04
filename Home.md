# Proyecto Final del Grupo 4 "Sistema de Cobranzas" wiki!

## Resumen del software
***

 Software de gestión de llamadas. Sirve para cobrar por parte de una entidad o empresa a través de éste sistema. Se gestiona a través de usuarios de distinto nivel de 'poder'. Hay 3 tipos de usuario:

1. Admin o administradores: Tienen como función principal actualizar la base datos con alta, baja y/o modificación de deudores, empresas, deudas y/o usuarios, por lo que tienen control total sobre el programa, entre otras de sus tareas están la verificación de los registros (ver si está todo en orden) y podrán hacer llamadas de cobro también.
2. Mod o modificadores: Tienen como función principal actualizar la base de datos con alta o modificación de deudores, empresas y/o deudas siempre por pedido de un superior (admin), por lo que serían los que se encargan de altas y modificaciones en ausencia de los administradores.
3. Users o usuarios: Su tarea es única y exclusivamente la de dar altas de registros de llamadas por lo que debe llenar un formulario con los datos de la deuda, y el resultado de la llamada realizada.

## Diagrama de Clases
***
![Diagrama de clases](https://i.ibb.co/BHM8rn9/Whats-App-Image-2019-12-02-at-15-53-32.jpg)
## Entidad-Relación
***
![EntidadRelacion](https://i.ibb.co/RBtr0rD/Whats-App-Image-2019-12-03-at-21-15-08.jpg)
## Cómo Usar.
***
### Ventana de Conexión
![VentanaLogIn](https://i.ibb.co/94DYrCq/Ventanalogin.png)
   1. Campos de ingreso de datos del usuario.
   2. Es un botón que sirve para mostrar la contraseña ingresada, si se presiona otra vez se vuelve a ocultar.
   3. Si los datos ingresados en los campos son correctos se procederá a la ventana principal del software.
### Ventana de Registros
![CapturaRegistros](https://i.ibb.co/9r9DNxt/Captura-Registros.png)
   1. Son botones que abren una ventana nueva según el título del botón por ejemplo el botón deudor abrirá la ventana de interacción con los deudores.
   2. Son radio box (botones de opción) para elegir con qué dato se quiere buscar uno o varios registros.
   3. Es un indicador de coincidencias, si hay varios registros con los mismo datos introducidos en la caja de búsqueda 
   4. Aquí inicialmente saldrá los registros que están actualmente en la base de datos, cuando se realice una búsqueda los resultados también aparecerán aquí.
   5. (['Usuario conectado': 'lo pueden hacer'], [Admin: Todo]; [Mod: Alta, Modificar]; [User: Alta]): Alta es el botón para crear un registro nuevo donde dará la opción **OBLIGATORIA!** de elegir una deuda, para modificar debes primero elegir un registro de la lista y podrás modificar parte de sus datos y para borrar un registro debes elegirlo primero.
   6. Es un botón para exportar la lista de registros **ACTUAL!** a un archivo Excel.




