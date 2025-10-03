# Análisis de impacto 
Tomando en cuenta los nuevos requerimientos solicitados por el cliente para el proyecto de plataforma online para ensayos PAES vemos necesario la modificación de nuestro modelo de dominio y diagramas de contexto con ello también nuestros actores relevantes, siendo estos los cambios

## Actores relevantes:
### Internos
* #### **Docente**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── Los profesores se encargan de crear los ensayos, organizar las preguntas, publicarlos y revisar reportes de desempeño.


* #### **Estudiantes**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── Se encargan de realizar los ensayos, visualizar los ensayos disponibles y revisar los resultados.


* #### **Administrador**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── Se encarga de la gestión de los datos y de los usuarios.

### Externos
* #### **Sistema Externo de Autentificación**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── Se encarga de autentificar al usuario.


* #### **Datos resultados históricos Mineduc**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── Se encarga de proporcionar datos históricos de la institución.


* #### **Google Classroom**<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── Se encarga entregar listas de alumnos.

### Diagrama de contexto
![image](https://github.com/user-attachments/assets/8d57e9ff-eb6b-4266-b5ec-8b587c1b2c45)

## Modelo de dominio
![image](https://github.com/user-attachments/assets/d9d9ea58-74dc-4b3f-9b10-7e739afa8609)

# Justificación
Los cambios implementados en nuestros artefactos fueron provocados ya que la inclusión de estos requerimientos por parte del cliente genera que nuevos actores externos interactúen de manera directa con nuestro proyecto a su vez también cambian la forma en que nuestras entidades se relacionan entre ella, dado que la inclusión de Google classroom provoca una nueva forma de percibir a los cursos.
