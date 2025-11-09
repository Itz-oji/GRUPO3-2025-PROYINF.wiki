Al utilizar Apache JMeter se consideraron las siguientes opciones para todos los Thread Group:

* Number of Threads: 300
* Ramp-up period: 10 segundos
* Loop Count: 1

Además, al crear el HTTP Request Sampler, lo único que cambiaba en los 3 tipos de prueba fue el path, ya que los datos comunes fueron los siguientes:

* Protocol: http
* Server Name: 127.0.0.1
* Port Number: 8000
* HTTP Request Method: GET (excepto el último caso, que utiliza POST)

Los path utilizados fueron:
* Para ver las asignaturas disponibles: /api/subjects
* Para ver las preguntas de la asignatura de matemáticas: /api/questions/matematicas
* Para crear un nuevo examen: /api/exams

Los resultados almacenados en la carpeta loadtests/ corresponden al endpoint /api/questions/matematicas, donde se observa que los tiempos de respuesta se mantienen dentro del rango de los milisegundos, por lo que se encuentran dentro del resultado esperado (menor a 1 segundo).

Se considera que esto ocurre debido a que la cantidad de datos en la base de datos es reducida, lo que facilita las consultas y disminuye el tiempo de procesamiento en el servidor. En todos los casos, el sistema respondió de forma estable y consistente, sin errores de conexión ni degradación perceptible del rendimiento.