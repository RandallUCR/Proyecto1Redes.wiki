## Estudiantes: Ronald Sancho Madrigal B66666 Graciela Porras Rojas B75923, Randall Centeno Vargas B61776, Jordan Castillo Arias B61599

# Descripción del Proyecto
Para el primer entregable del proyecto se va a programar un servidor y un cliente a través del lenguaje de programación Python haciendo uso de sockets y de más elementos como threads. Para realizar dicho proyecto se va a tener una interfaz en el lado servidor, donde va a contener una tabla con los hash malignos y otra con los clientes que se van conectando al servidor, los hash malignos van a estar contenidos en una base de datos en MySQL. Por el lado del cliente, a través de la interfaz se puede obtener la ruta de la carpeta que se desea analizar y ejecutar la revisión según el hash de los archivos comprándolos con los que contiene el servidor. También para realizar este análisis existe la opción en la interfaz del cliente de seleccionar en un calendario y 2 campos de hora y los minutos para programar el análisis de los archivos. En el caso de que se encuentren archivos con virus estos se va a mover a una carpeta llamada cuarentena.

# Objetivos
1. Investigar sobre el algoritmo de encriptación MD5 para comparar los hash de los archivos seleccionados y los hash malignos que contiene el servidor
2. Elaborar la conexión Cliente con Servidor utilizando a través de sockets en Python para el envío y recepción de hash e información de alguna anomalía encontrada.

# Referencias Bibliográficas
Python Org. (2019). tkinter — Python interface to Tcl/Tk. Recuperado de https://docs.python.org/3/library/tkinter.html

GeeksforGeeks. (2020). Create Table Using Tkinter. Recuperado de https://www.geeksforgeeks.org/create-table-using-tkinter/

Lázaro, E. (2019). Cómo conectarse a MySQL usando Python. Recuperado de https://www.neoguias.com/como-conectarse-a-mysql-usando-python/
                
Josue, (2016). Crear un servidor capaz de atender multiples clientes en python 3.6. Recuperado de https://es.stackoverflow.com/questions/62936/crear-un-servidor-capaz-de-atender-multiples-clientes-en-python-3-6
               
Recursos Python, (2014). Servidor TCP Multi-hilo Recuperado de https://recursospython.com/codigos-de-fuente/servidor-tcp-multi-hilo/
