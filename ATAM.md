# Concerns
* **Responsive Desing** <br>
 Este concerns hace referencia a la interfaz del sistema, la cual se adapta automáticamente al tamaño y orientación de la pantalla en diferentes dispositivos, esto con el objetivo de mantener una buena experiencia visual y funcional sin importar el dispositivo que se utilice. Esto afecta directamente en atributos de calidad como:<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── **Usabilidad**: Facilidad de utilizar en diferentes pantallas<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── **Portabilidad**: Funcionamiento en distintos entornos y sistemas <br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── **Mantenibilidad**: Se actualiza fácilmente sin duplicar código para cada dispositivo <br>
Para abordar los requisitos de este concerns es necesario implementar diseños responsivos para la plataforma mediante el uso de Bootstrap u otros frameworks. Esto generaría un diseño responsivo y multiplataforma sin embargo generaría un mayor consumo de recursos del cliente.
* **Interoperabilidad**<br>
El concerns hace referencia a que la plataforma se comunique con otros sistemas o plataformas como Google Classroom esto para poder mantener los cursos de cada profesor en la plataforma. Esto afecta directamente en atributos de calidad como:<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── **Usabilidad**: Permite al usuario acceder a multiples servicios desde un mismo sistema<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── **Seguridad**: Implementa seguridad a la informacion de los clientes esto ya que los datos se encuentran en servicios seguros elegido por el cliente <br>
Para implementar el concerns se necesita modificar la comunicación del sistema para realizar comunicación con diversas plataformas como Google Classroom o las bases de datos del Demre. La implementación del concerns genera una plataforma más completa y útil para profesores y estudiantes sin embargo aumenta la complejidad arquitectónica del sistema.

* **Autenticación y control de acceso** <br>
Este concerns hace referencia a que los usuarios pueden ingresar mediante sus cuentas para luego ser autentificados. Esto afecta directamente en atributos de calidad como:<br>
  &nbsp;&nbsp;&nbsp;&nbsp;└── **Seguridad**: Esto debido a que solo usuarios con cuentas autorizadas pueden hacer uso de la plataforma <br>
Con el diseño actual del sistema este concerns ya está siendo abordado, esto debido a que se implementó un login de OAuth el cual autentifican a los usuarios con sus cuentas institucionales. La implementación genera una gran ganancia en seguridad esto ya que la autentificación queda en manos de proveedores confiables sin embargo se genera una dependencia total de este mismo, si el proveedor falla la plataforma falla.


