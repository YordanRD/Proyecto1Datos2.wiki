Algoritmos

## **Conexión Servidor-Cliente**

El servidor es programado en c++. Utiliza la qt para crear un servidor que va a escuchar en un puerto predefinido, este servidor al escuchar una solicitud de conexión, la acepta para crear un socket. Para el cliente, de igual manera es creado mediante qt y su sistema de servers, este envía y recibe los datos enviados por el server.

## **Generar Json**
Mediante el uso de las herramientas ofrecidas por qt para el uso de json, el sistema lee línea por línea las peticiones para crear una variable escritas por el usuario y las escribe en formato json para que sean recibidas por el servidor. 

## **Asignar espacio de memoria**
Al recibir un archivo json, el servidor creará nuevas variables dentro de un espacio de la memoria preestablecido, el tamaño de la variable será establecido por el archivo json al igual que su tipo. Después de esto el servidor enviará un pointer para que sea asignado por la interfaz.