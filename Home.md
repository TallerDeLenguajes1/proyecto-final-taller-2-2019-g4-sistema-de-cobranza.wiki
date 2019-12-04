# Proyecto Final del Grupo 4 "Sistema de Cobranzas" wiki!

## Resumen del software
***
 Software de gestión de llamadas. Sirve para llevar registro de las llamadas, deudas y deudores por parte de una entidad o empresa a través de éste sistema. Éste software se gestiona a través de usuarios de distinto nivel de 'poder'. Hay 3 tipos de usuario:

1. Admin o administradores: Tienen como función principal actualizar la base datos con alta, baja y/o modificación de deudores, empresas, deudas y/o usuarios, por lo que tienen control total sobre el programa, entre otras de sus tareas están la verificación de los registros (ver si está todo en orden) y podrán hacer llamadas de cobro también.
2. Mod o modificadores: Tienen como función principal actualizar la base de datos con alta o modificación de deudores, empresas y/o deudas siempre por pedido de un superior (Admin), por lo que serían los que se encargan de altas y modificaciones en ausencia de los administradores.
3. Users o usuarios: Su tarea es única y exclusivamente la de dar altas de registros de llamadas por lo que debe llenar un formulario con los datos de la deuda, y el resultado de la llamada realizada.

## Diagrama de Clases
***
![Diagrama de clases](https://i.ibb.co/BHM8rn9/Whats-App-Image-2019-12-02-at-15-53-32.jpg)
## Entidad-Relación
***
![EntidadRelacion](https://i.ibb.co/RBtr0rD/Whats-App-Image-2019-12-03-at-21-15-08.jpg)
## Cómo Usar.
***
### Archivo configuracion
![ArchivoConfig](https://i.ibb.co/tCWY1sc/Sin-t-tulo.png)
  
  Archivo de configuraciòn: Se crea al conectarse por primera vez en el programa y sirve para configurar los datos de la conexiòn a la base de datos sin necesidad de cambiar el còdigo del programa.
### Ventana de Conexión
 Ésta es la primera ventana con la que vas a tener que interactuar para poder usar éste software. Consta de los siguientes elementos:

   ![VentanaLogIn](https://i.ibb.co/94DYrCq/Ventanalogin.png)
   1. Campos de ingreso de datos del usuario.
   2. Es un botón que sirve para mostrar la contraseña ingresada, si se presiona otra vez se vuelve a ocultar.
   3. Si los datos ingresados en los campos son correctos se procederá a la ventana principal del software.


Nota: El usuario administrador por defecto es:


Usuario: admin


Contraseña: admin

### Ventana de Registros
![CapturaRegistros](https://i.ibb.co/9r9DNxt/Captura-Registros.png)
   1. Son botones que abren una ventana nueva según el título del botón por ejemplo el botón deudor abrirá la ventana de interacción con los deudores.
   2. Son radio box (botones de opción) para elegir con qué dato se quiere buscar uno o varios registros.
   3. Es un indicador de coincidencias encontradas, si no hay nada en la caja de búsqueda se mostrarán todos los elementos de la base de datos.
   4. Aquí inicialmente saldrá los registros que están actualmente en la base de datos, cuando se realice una búsqueda los resultados también aparecerán aquí.
   5. (['Usuario conectado': 'lo pueden hacer'], [Admin: Todo]; [Mod: Alta, Modificar]; [User: Alta]): Alta es el botón para crear un registro nuevo donde dará la opción **OBLIGATORIA!** de elegir una deuda, para modificar debes primero elegir un registro de la lista y podrás modificar parte de sus datos y para borrar un registro debes elegirlo primero.
   6. Es un botón para exportar la lista de registros **ACTUAL!** a un archivo Excel.
### Ventana Deudores
![Ventana Deudores](https://i.ibb.co/ygtQJn1/Deudores.png)
  1. Son radio box (botones de opción) para elegir con qué dato se quiere buscar uno o varios deudores.
  2. Es un indicador de coincidencias encontradas, si no hay nada en la caja de búsqueda se mostrarán todos los elementos de la base de datos.
  3. Aquí inicialmente saldrá los deudores que están actualmente en la base de datos, cuando se realice una búsqueda los resultados también aparecerán aquí.
  4. (['Usuario conectado': 'lo pueden hacer'], [Admin: Todo]; [Mod: Alta, Modificar]; [User: Nada]): Alta es el botón para crear un deudor nuevo (Si ingresas mal el DNI de un deudor debes borrar al deudor y darlo de alta de nuevo), para modificar debes primero elegir un deudor de la lista y podrás modificar parte de sus datos y para borrar un deudor debes elegirlo primero.

### Ventana Deudas
![Ventana Deudas](https://i.ibb.co/pX5wzyt/Deudas.png)
  1. Son radio box (botones de opción) para elegir con qué dato se quiere buscar una o varias deudas.
  2. Es un indicador de coincidencias encontradas, si no hay nada en la caja de búsqueda se mostrarán todos los elementos de la base de datos.
  3. (['Usuario conectado': 'lo pueden hacer'], [Admin: Todo]; [Mod: Alta, Modificar]; [User: Nada]): Alta es el botón para crear una deuda nueva, para modificar debes primero elegir una deuda de la lista y podrás modificar parte de sus datos y para borrar una deuda debes de elegirla primero.

### Ventana Empresa
![Ventana Empresa](https://i.ibb.co/7jddfRy/Empresas.png)
  1. Son radio box (botones de opción) para elegir con qué dato se quiere buscar una o varias empresas.
  2. Es un indicador de coincidencias encontradas, si no hay nada en la caja de búsqueda se mostrarán todos los elementos de la base de datos.
  3. Aquí inicialmente saldrá las empresas que están actualmente en la base de datos, cuando se realice una búsqueda los resultados también aparecerán aquí.
  4. (['Usuario conectado': 'lo pueden hacer'], [Admin: Todo]; [Mod: Alta, Modificar]; [User: Nada]): Alta es el botón para crear una empresa nueva, para modificar debes primero elegir una empresa de la lista y podrás modificar parte de sus datos y para borrar una empresa debes de elegirla primero.

### Ventana Usuario
![Ventana Usuarios](https://i.ibb.co/D4sTJJd/Usuarios.png)

  El usuario "Admin" es el único que puede ver, crear, modificar y/o borrar usuarios por lo que es el único que puede entrar en ésta ventana.
  1. Son radio box (botones de opción) para elegir con qué dato se quiere buscar uno o varios usuarios.
  2. Es el cuadro de búsqueda para encontrar usuarios por su nombre, si no hay nada en la caja de búsqueda se mostrarán todos los elementos de la base de datos.
  3. (['Usuario conectado': 'lo pueden hacer'], [Admin: Todo]; [Mod: Invisible]; [User: Invisible]): Alta es el botón para crear un usuario nuevo, para modificar debes primero elegir un usuario de la lista y podrás modificar parte de sus datos y para borrar un usuario debes de elegirlo primero.

## Recursos Añadidos
***
### Material Design Xaml
 Al iniciar el desarrollo de la interfaz gráfica de nuestro proyecto empezamos a buscar librerías que 
nos permitieran mejorar la apariencia de nuestras ventanas, manteniendo una coherencia entre ellas y los 
objetos que contenían. Produciendo así una interfaz mas intuitiva y fácil de utilizar.

 En esta búsqueda fue que nos encontramos con la librería MaterialDesignEnXaml. Esta nos resulto muy apropiada
debido la gran cantidad de estilos que provee, la flexibilidad que permite a la hora de diseñar 
nuestras ventanas y sobre todo la simplicidad de su utilización e incorporación. 

 Esta librería esta basada en Material Design, un lenguaje visual que sintetiza los principios clásicos del buen diseño con la innovación de la tecnología y la ciencia. Fue desarrollado por Google en 2014 enfocado en el sistema android, pero su filosofía fue expandiéndose a todos los servicios de Google como Youtube y Gmail.

 Material Design recibe su nombre por estar basado en objetos materiales. 
 Piezas colocadas en un espacio (lugar) y con un tiempo (movimiento) determinado.
 Es un diseño donde la profundidad, las superficies, los bordes, las sombras y los colores juegan un papel
principal.
 Material Design en xaml nos provee de estos estilos para la mayoría de los controles de WPF.

### Links: 
* [Página principal](http://materialdesigninxaml.net/)
* [Repositorio de github](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit)

### Microsoft Office Interoperation
 Tras realizar una búsqueda de métodos para poder exportar los registros buscados a un archivo excel pude encontrar que se puede agregar una referencia de interoperacion de Excel para poder trabajar con los archivos, en el cual uso para poder agregar los datos que el usuario busca para exportar.
### Links: 
* [Librería](https://docs.microsoft.com/en-us/dotnet/api/microsoft.office.interop.excel?view=excel-pia)
* [Video Guía](https://www.youtube.com/watch?v=1gk64gR-dsc)
* [Código de ayuda](https://www.aprendeaprogramar.com/mod/forum/discuss.php?d=1432)
### MD5 Password Encryption
 En criptografía, MD5 (abreviatura de Message-Digest Algorithm 5, Algoritmo de Resumen del Mensaje 5) es un algoritmo de reducción criptográfico de 128 bits ampliamente usado. Uno de sus usos es el de comprobar que algún archivo no haya sido modificado.
### Links: 
* [Definición/Explicación](https://es.wikipedia.org/wiki/MD5)
* [Código ayuda](https://stackoverflow.com/questions/11454004/calculate-a-md5-hash-from-a-string)
* [Página de la librería](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.md5?view=netframework-4.8)
### Nlog Library
 NLog es una biblioteca de registro libre para .NET. Está licenciado bajo BSD-3, lo que significa que se puede usar en aplicaciones comerciales.
### Links: 
[Nlog Repositorio](https://github.com/NLog/NLog)
[Video explicativo](https://www.youtube.com/watch?v=NJiy2gV5upc)


***
### Base de Datos

Para la base de datos utilizamos mysql.
Para importar en mySqlWorkBench:
1. Crear un nuevo schema. 
2. Seleccionarlo como destino.
3. Correr el script CobranzaDB.sql.

Nota: En caso de error o usar un workbench anterior a la version 8, se debe cambiar la linea 50:


"/*!50003 SET collation_connection  = utf8mb4_0900_ai_ci"


por


"/*!50003 SET collation_connection  = utf8mb4_general_ci"




