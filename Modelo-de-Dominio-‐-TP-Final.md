A continuación se presenta la versión final del diagrama de clases que representa el modelo de dominio diseñado para la aplicación:

<img width="2553" height="1485" alt="Class Diagram0" src="https://github.com/user-attachments/assets/ee99d4c3-c456-4284-b574-a443bfb8c02e" />


(CLICK DERECHO Y "ABRIR IMAGEN EN NUEVA PESTAÑA" PARA UNA MEJOR VISUALIZACIÓN)


***


El modelo está construido siguiendo los principios de Domain-Driven Design (DDD). Cada clase cumple un rol específico dentro del dominio y se ha clasificado como Entidad, Value Object, Aggregate Root o Servicio.


**Usuario**
La clase Usuario es una Entidad, ya que posee identidad propia y persiste en el tiempo aun cuando algunos de sus datos cambien.
Contiene atributos como nombre de usuario, nombre completo, correo, rol y foto de perfil.
Además, guarda las preferencias de notificación, lo cual le permite a cada usuario definir si desea recibir alertas por pantalla, por correo electrónico o ambas.

**DestinoTuristico**
La clase Destino también es una Entidad, identificada por un IdDestino.
Representa los lugares turísticos que el usuario puede buscar, consultar y eventualmente guardar en su lista personal.
Los destinos provienen de una API externa de datos geográficos.
Entre sus atributos principales se encuentran nombre, país, población, coordenadas y una imagen representativa.

**Opinión**
Permite que cada usuario puntúe un destino (1 a 5 estrellas) y deje un comentario privado.
Tiene identidad propia y se asocia a un usuario y un destino.

**ListaSeguimiento**
La Lista de Seguimiento se definió como una Entidad que actúa como Aggregate Root, ya que agrupa la relación entre el usuario y los destinos que este selecciona.
Es la encargada de mantener la consistencia en las operaciones de agregado o eliminación de destinos.
De esta forma, todas las interacciones relacionadas con los destinos guardados por el usuario pasan por este agregado.

**Notificación**
La clase Notificación se considera una Entidad.
Se genera en respuesta a cambios relevantes en los destinos (como la aparición de un evento nuevo o la modificación de datos importantes).
Una notificación está siempre asociada a un usuario, y se persiste en el sistema para mantener un historial de lo ocurrido.

**PreferenciasNotificación**
En este caso, se decidió modelar Preferencias de Notificación como un Value Object.
La razón principal es que no requiere identidad propia, sino que representa únicamente un conjunto de valores reemplazables (por ejemplo, notificación inmediata o semanal, formato preferido (EMail o por pantalla)).
Cuando cambian las preferencias, no se modifica la instancia actual sino que se sustituye por otra nueva.


***

Se modelaron como Entidades todos aquellos elementos que requieren identidad persistente, como Usuario, Destino, ListaSeguimiento y Notificación. Esto asegura que se mantengan en el tiempo aun si cambian sus atributos.

Se optó por un Value Object en el caso de PreferenciasNotificación, ya que sus valores se reemplazan completos cuando se modifican y no necesitan identificarse individualmente.

Se estableció a ListaSeguimiento como un Aggregate Root, ya que es la pieza clave que asegura la integridad entre usuarios y los destinos que estos están siguiendo. Toda operación relacionada a esa relación debería pasar obligatoriamente por ella.


***

El sistema se dividió en distintos Agregados para organizar mejor las responsabilidades y modelar el dominio:

Agregados Usuarios: Incluye a la entidad Usuario y al Value Object PreferenciasNotificación. Se encarga de la gestión de credenciales, roles y configuraciones de usuario.

Agregados Destino Turistico: Contiene la entidad Destino y las respectivas puntuaciones que recibe cada uno.

Agregado Notificaciones: Aquí se encuentra la ListaSeguimiento como agregado principal y la entidad Notificación. Abarcará la lógica de seguimiento y alertas al usuario.

Agregado Seguimiento: Concentra la lógica relacionada con las listas personales de destinos. Su propósito es permitir que cada usuario administre los lugares turísticos que desea seguir.