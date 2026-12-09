Modelo digital
==============

.. note::

   Analiza un modelo mantenido por su fabricante en :doc:`la práctica de URDF y TF2 del xArm 6 <xarm_modelo>`.


Archivos URDF con ROS2
------------------------

¿Qué es URDF? 
~~~~~~~~~~~~~~~~~

Un archivo URDF (Unified Robot Description Format) es un archivo que 
permite describir la estructura física de un robot para que ROS 2 
pueda conocer cómo está construido.

Dicho de forma sencilla, un URDF es como el plano digital de un robot: 
indica qué piezas tiene, cómo están conectadas y cómo pueden moverse 
unas respecto a otras.

1. ¿Qué información contiene un URDF?

Un archivo URDF utiliza el lenguaje XML para describir principalmente 
dos elementos:

-  Links (eslabones): Representan las partes rígidas del robot, 
   como la base, los brazos, las ruedas o la herramienta.

-  Joints (articulaciones): Definen cómo se conectan los eslabones 
   y qué movimientos están permitidos, como girar o desplazarse linealmente.

También puede incluir dimensiones, geometrías visuales, masas, propiedades de inercia y modelos de colisión.

2. ¿Cómo se relaciona el URDF con ROS 2?

ROS 2 utiliza la descripción URDF como referencia para comprender la 
estructura del robot.

- Archivo URDF: Describe piezas y articulaciones

- ROS 2: robot_state_publisher + joint_states + TF

- RViz 2: Visualización del robot y sus movimientos

Por ejemplo, cuando una articulación gira 45°, ROS 2 puede utilizar el 
URDF y la posición de esa articulación para calcular cómo deben ubicarse los demás eslabones.

Así, en RViz 2 puedes observar cómo cambia la postura del robot.

Crear archivos URDF
~~~~~~~~~~~~~~~~~~~~~

Para crear archivos URDF en base a diseños personalidados de robots con
solidworks, es necesario descargar la extensión URDF.

`Extension-Solid <https://github.com/ros/solidworks_urdf_exporter>`__,
para versiones de SolidWorks superiores a la 2021. Seleccionar la
opción: SolidWorks 2021

Una vez generado el archivo CAD con el que se va a trabajar, es
necesario configurar el arbol de juntas y eslabones del robot usando la
extensión de archivos URDF.

.. figure:: solid.png
   :alt: Imagen

   Imagen

Esta extensión generará una carpeta con los documentos necesarios para
la simulación el robot. Se puede visualizar la configuración obtenida
utilizando la herramienta online
`viewer-urdf <https://gkjohnson.github.io/urdf-loaders/javascript/example/bundle/index.html>`__,
para usarlo, se debe arrastrar la carpeta generada por SolidWorks en la
pantalla de visualizador y esta generará una interfaz de manipulación
rapida del modelo obtenido.

.. figure:: image.png
   :alt: Ejemplo

   Ejemplo

En el siguiente enlace
`Scara-URDF <https://drive.google.com/open?id=15o6Q_H6R-In0UsSA8FMnYaNj3OwC1M9L&usp=drive_fs>`__,
se encuentra el modelo base que será utilizado para configurar el
visualizador RVIZ2 de ROS2.

Visualización de archivos URDF
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Para visualizar y manipular el archivo URDF creado se utiliza la
herramienta RVIZ, a continuación se muestra los pasos para su
configuración.

1. Instalar paquetes necesarios

.. code:: bash

   sudo apt install ros-jazzy-joint-state-publisher-gui

2. Copiar archivos al paquete

Dentro del paquete ``mi_pkg_python``, se debe crear los directorios:
``urdf/meshes`` y ``launch``.

- Directorio urdf: agregar el archivo urdf generado y dentro del
  subdirectorio meshes: colocar todos los archvos STL
- Directorio launch: crear un archivo vacio
  ``visualizar_rviz.launch.py``

::

   mi_pkg_python/
   ├── urdf/
   │   ├── ensamblaje.urdf
   │   └── meshes/
   │       ├── base_link.STL
   │       └── brazo_link.STL
   │       └── antebrazo_link.STL
   │       └── efector_link.STL
   ├── launch/
   │   ├── visualizar_rviz.launch.py

nota: Es importante revisar la correcta escritura de los diferentes
archivos.

3. Verifica y edita las rutas en el URDF

Dentro de ``ensamblaje.urdf``, es necesario revisar que las rutas a las
mallas estén definidas con prefijo ``package://``, por ejemplo:

.. code:: xml

   <mesh filename="package://mi_pkg_python/urdf/meshes/base_link.STL"/>

En este punto es necesario revisar que los parámetros sean diferentes de
0, por ejemplo:

.. code:: xml

   <limit lower="-1.57" upper="1.57" effort="1.0" velocity="1.0" />


4. Modificar ``setup.py`` para instalar los recursos

Dentro de ``setup.py``, realizar la modificación del bloque
``data_files`` de la sigueinte forma:

.. code:: python

   data_files=[
       ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
       ('share/' + package_name, ['package.xml']),
       ('share/' + package_name + '/urdf', ['urdf/ensamblaje.urdf']),
       ('share/' + package_name + '/urdf/meshes', [
           'urdf/meshes/base_link.STL',
           'urdf/meshes/brazo_link.STL',
           'urdf/meshes/antebrazo_link.STL',
           'urdf/meshes/efector_link.STL',
       ]),
       ('share/' + package_name + '/launch', ['launch/visualizar_rviz.launch.py']),
       ],


5. Crear el archivo de lanzamiento

Crea el archivo ``launch/visualizar_rviz.launch.py`` con el siguiente
contenido:

.. code:: python

   # Importa la clase principal para definir lanzamientos en ROS 2
   from launch import LaunchDescription

   # Importa la acción Node para lanzar nodos ROS 2
   from launch_ros.actions import Node

   # Permite obtener la ruta del directorio share de un paquete instalado
   from ament_index_python.packages import get_package_share_directory

   # Módulo estándar para trabajar con rutas de archivos
   import os

   # Función principal requerida por ROS 2 para ejecutar este archivo de lanzamiento
   def generate_launch_description():
       # Construye la ruta completa del archivo URDF dentro del paquete
       urdf_file = os.path.join(
           get_package_share_directory('mi_pkg_python'),  # Paquete que contiene el URDF
           'urdf',
           'ensamblaje.urdf'
       )

       # Devuelve la lista de nodos a lanzar
       return LaunchDescription([

           # Nodo que publica el URDF en el topic /robot_description
           Node(
               package='robot_state_publisher',
               executable='robot_state_publisher',
               name='robot_state_publisher',
               parameters=[{'robot_description': open(urdf_file).read()}]  # Carga el contenido del URDF
           ),

           # Nodo que abre una interfaz gráfica con sliders para mover las juntas
           Node(
               package='joint_state_publisher_gui',
               executable='joint_state_publisher_gui',
               name='joint_state_publisher_gui',
               output='screen'
           ),

           # Nodo que lanza RViz2 para visualizar el robot
           Node(
               package='rviz2',
               executable='rviz2',
               name='rviz2',
               output='screen'
           )
       ])

**¿Por qué se usan estos nodos?**

- ``robot_state_publisher``: publica la descripción del robot
  (``robot_description``) para que RViz2 la use.
- ``joint_state_publisher_gui``: permite mover las juntas manualmente
  mediante sliders.
- ``rviz2``: lanza la visualización.


6. Compilar y lanzar

.. code:: bash

   cd ~/ros2_ws
   colcon build --packages-select mi_pkg_python
   ros2 launch mi_pkg_python visualizar_rviz.launch.py

Manejo de datos en RVIZ con URDF.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En este caso se busca crear archivos que permitan obtener y colocar
valores en las juntas del modelo URDF creado.

Los datos de las juntas se publican y escuchan utilizando el tipo de
mensaje ``JointState``

**JointState**

El mensaje ``JointState`` representa el **estado actual de las
articulaciones** del robot.

**Campos del mensaje**

::

   Header header
   string[] name
   float64[] position
   float64[] velocity
   float64[] effort

+--------------+------------------------------------------------------------+
| Campo        | Descripción                                                |
+==============+============================================================+
| ``name``     | Lista de nombres de juntas (ej:                            |
|              | ``['brazo_joint', 'antebrazo_joint']``)                    |
+--------------+------------------------------------------------------------+
| ``position`` | Posiciones angulares o lineales actuales                   |
+--------------+------------------------------------------------------------+
| ``velocity`` | (Opcional) Velocidad de cada junta                         |
+--------------+------------------------------------------------------------+
| ``effort``   | (Opcional) Torque o esfuerzo de cada junta                 |
+--------------+------------------------------------------------------------+

..

   Solo ``name`` y ``position`` son requeridos para publicar el estado
   del robot.

**Ejemplo:**

Dentro de la carpeta mqtt_python crear los archivos  ``0_urdf_sub.py`` y ``0_urdf_pub.py``

.. tabs::

   .. group-tab:: 0_urdf_sub.py

      .. code:: python

         import rclpy
         from rclpy.node import Node
         from sensor_msgs.msg import JointState

         class JointMonitor(Node):
            def __init__(self):
               super().__init__('joint_monitor')
               self.subscription = self.create_subscription(
                     JointState,
                     '/joint_states',
                     self.callback,
                     1
               )

            def callback(self, msg):
               for i, name in enumerate(msg.name):
                     if name == "brazo_joint" or name == "antebrazo_joint" or name == "efector_joint":
                        self.get_logger().info(f"{name} → {msg.position[i]:.3f} rad")

         def main(args=None):
            rclpy.init(args=args)
            node = JointMonitor()
            rclpy.spin(node)
            node.destroy_node()
            rclpy.shutdown()

   .. group-tab:: 0_urdf_pub

      .. code:: python

         import rclpy
         from rclpy.node import Node
         from sensor_msgs.msg import JointState
         import math
         import time

         class JointPublisher(Node):
            def __init__(self):
               super().__init__('joint_publisher_manual')
               self.pub = self.create_publisher(JointState, '/joint_states', 1)
               self.timer = self.create_timer(0.1, self.publish_joints)  # 10 Hz
               self.angulo    = 0.0
               self.distancia = 0.0
               self.signo = 1

            def publish_joints(self):
               msg = JointState()
               msg.header.stamp = self.get_clock().now().to_msg()
               msg.name = ['brazo_joint', 'antebrazo_joint', 'efector_joint']
               
               # Movimiento sinusoidal para prueba
               brazo     = math.sin(self.angulo) 
               antebrazo = math.cos(self.angulo) 
               efector   = self.distancia
               
               msg.position = [brazo, antebrazo, efector]

               self.pub.publish(msg)
               self.get_logger().info(f'Publicando: brazo={brazo:.2f}, antebrazo={antebrazo:.2f}, efector {efector:.2f}')

               if self.distancia >= 0.040:
                     self.signo = -1
               
               if self.distancia <= 0.000:
                     self.signo = 1

               self.distancia += 0.001*self.signo 
               self.angulo += 0.005

         def main(args=None):
            rclpy.init(args=args)
            node = JointPublisher()
            rclpy.spin(node)
            node.destroy_node()
            rclpy.shutdown()

Agregar los programas en el setup.py para poder ejecutarlos con ROS2.


**tf2**

| ``tf2`` es el sistema que gestiona **transformaciones espaciales entre
  los frames** del robot.
| Permite conocer **la posición y orientación de cada parte** del robot
  en tiempo real.

ROS 2 Jazzy ya incluye tf2 por defecto en la mayoría de instalaciones,
pero se puede instalar instalarlo con:

.. code:: bash

   sudo apt update
   sudo apt install ros-jazzy-tf2 ros-jazzy-tf2-ros ros-jazzy-tf2-tools

**¿Qué hace?**

- Administra un árbol de transformaciones
- Calcula la pose de cada ``link`` con respecto a otro (``base_link``,
  ``efector_link``, etc.)
- Usa transformaciones 3D (posición + orientación con cuaterniones)


**¿Quién publica los ``tf``?**

+---------------------------+---------------------------------------------+
| Fuente                    | Transformaciones que publica                |
+===========================+=============================================+
| ``robot_state_publisher`` | Desde ``base_link`` hasta cada ``joint``    |
|                           | (usando URDF + ``/joint_states``)           |
+---------------------------+---------------------------------------------+
| Sensores / cámaras        | ``base_link → sensor_link``, etc.           |
+---------------------------+---------------------------------------------+
| Nodos personalizados      | Transforms adicionales según necesidad      |
+---------------------------+---------------------------------------------+


**¿Cómo obtener la pose del efector?**

Con ``tf2``, puedes usar:

.. code:: bash

   ros2 run tf2_ros tf2_echo base_link efector_link

**Ejemplo**

1. Dentro de la carpeta mqtt_python crear el archivo ``0_tf2.py``

.. code:: python


   # Importa las clases necesarias de tf2 para escuchar transformaciones
   from tf2_ros import TransformListener, Buffer

   # Importa la API principal de ROS 2 en Python
   import rclpy
   from rclpy.node import Node

   # Define una clase que extiende de Node para crear un nodo ROS 2
   class EffectorPose(Node):
       def __init__(self):
           # Inicializa el nodo con el nombre 'effector_pose'
           super().__init__('effector_pose')

           # Crea un buffer donde se almacenan las transformaciones
           self.tf_buffer = Buffer()

           # Crea un listener que va llenando el buffer automáticamente con los datos de /tf
           self.tf_listener = TransformListener(self.tf_buffer, self)

           # Crea un temporizador que llama a la función lookup_pose cada 0.5 segundos
           self.timer = self.create_timer(0.5, self.lookup_pose)

       # Esta función se llama periódicamente para obtener la pose del efector
       def lookup_pose(self):
           try:
               # Busca la transformación desde 'base_link' hasta 'efector_link'
               # El tiempo es "now", es decir, la transformación más reciente disponible
               t = self.tf_buffer.lookup_transform(
                   'base_link',        # Frame de referencia (padre)
                   'efector_link',     # Frame hijo (efector final)
                   rclpy.time.Time())  # Tiempo: ahora

               # Extrae la posición y orientación de la transformación
               pos = t.transform.translation
               rot = t.transform.rotation

               # Imprime por consola (logger) la pose actual del efector
               self.get_logger().info(
                   f"Pose: x={pos.x:.2f}, y={pos.y:.2f}, z={pos.z:.2f} | "
                   f"q=({rot.x:.2f}, {rot.y:.2f}, {rot.z:.2f}, {rot.w:.2f})"
               )

           except Exception as e:
               # Si ocurre algún error (ej. aún no existe la transformación), lo muestra como advertencia
               self.get_logger().warning(f"No transform: {e}")

   # Función principal que lanza el nodo
   def main(args=None):
       rclpy.init(args=args)          # Inicializa el sistema ROS 2
       node = EffectorPose()          # Crea una instancia del nodo
       rclpy.spin(node)               # Mantiene el nodo activo procesando eventos
       rclpy.shutdown()              

Agregar el codigo en el setup.py para poder ejercutarlo con ROS2.

**Nota**

Si existe un problema de dependencias al ejecutar el código, edita el
archivo package.xml y asegúrate de incluir:

::

   <exec_depend>tf2_ros</exec_depend>
   <exec_depend>geometry_msgs</exec_depend>
   <exec_depend>builtin_interfaces</exec_depend>


.. |alt text| image:: image-1.png
.. |image1| image:: circuit_image-1.png

Archivos Xacro en ROS 2
-----------------------

En ROS 2, los robots normalmente se describen mediante archivos **URDF**
(*Universal Robot Description Format*). El URDF define la estructura del robot:
links, joints, geometría visual, colisiones e inercias.

Sin embargo, cuando un robot crece en complejidad o se necesita reutilizar el
mismo modelo varias veces, escribir todo directamente en URDF se vuelve poco
práctico.

Para esto se utiliza **XACRO** (*XML Macros*), una herramienta que permite
generar archivos URDF de forma más ordenada, reutilizable y parametrizable.

La idea principal es:

- **XACRO** es el archivo que editamos nosotros.
- **URDF** es el resultado final que ROS 2 utiliza.

Instalación de XACRO
~~~~~~~~~~~~~~~~~~~~~~

Para usar XACRO en ROS 2, primero se debe instalar el paquete correspondiente
a la distribución de ROS 2 utilizada.

.. code-block:: bash

   sudo apt update
   sudo apt install ros-$ROS_DISTRO-xacro

Para verificar la instalación:

.. code-block:: bash

   which xacro

También se puede probar ejecutando:

.. code-block:: bash

   dpkg-query -W -f='${Version}\n' ros-jazzy-xacro

Diferencia entre URDF y XACRO
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**URDF**

Un archivo URDF es un archivo XML plano. Define directamente todos 
los elementosdel robot.

Ejemplo simple en URDF:

.. code-block:: xml

   <link name="base_link"/>

   <joint name="brazo_joint" type="revolute">
     <parent link="base_link"/>
     <child link="brazo_link"/>
   </joint>

El problema aparece cuando se quiere reutilizar el mismo robot varias veces,
por ejemplo para lanzar dos robots iguales en RViz2. Si ambos robots tienen
links llamados ``base_link`` o joints llamados ``brazo_joint``, los nombres se
repiten y se generan conflictos en TF y en ``joint_states``.

**XACRO**

XACRO permite agregar variables, argumentos y macros.

Por ejemplo, se puede usar un prefijo:

.. code-block:: xml

   <link name="${prefix}base_link"/>

De esta manera, el mismo robot puede generarse como:

.. code-block:: text

   r1_base_link
   r2_base_link

Esto permite lanzar dos robots iguales sin conflictos de nombres.

Conversión de URDF a XACRO
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Para convertir un archivo ``.urdf`` a ``.urdf.xacro`` se deben seguir varios
pasos.

1. Cambiar la extensión del archivo

Por ejemplo, si se tiene:

.. code-block:: text

   ensamblaje.urdf

se puede crear una nueva versión:

.. code-block:: text

   touch ensamblaje.urdf.xacro

2. Agregar el espacio de nombres de XACRO

En un URDF normal se suele tener algo como:

.. code-block:: xml

   <robot name="ensamblaje">

En XACRO se debe cambiar por:

.. code-block:: xml

   <robot xmlns:xacro="http://ros.org/wiki/xacro" name="ensamblaje">

**3. Agregar un argumento para el prefijo**

Justo después de abrir la etiqueta ``robot``, se agrega:

.. code-block:: xml

   <xacro:arg name="prefix" default=""/>
   <xacro:property name="prefix" value="$(arg prefix)"/>

Estas dos líneas son muy importantes.

La primera línea declara el argumento:

.. code-block:: xml

   <xacro:arg name="prefix" default=""/>

La segunda línea permite usar ese argumento como variable dentro del archivo:

.. code-block:: xml

   <xacro:property name="prefix" value="$(arg prefix)"/>

Si no se agrega la propiedad, puede aparecer el error:

.. code-block:: text

   error: name 'prefix' is not defined

**4. Agregar el prefijo a links y joints**

Antes:

.. code-block:: xml

   <link name="base_link"/>

   <joint name="brazo_joint" type="revolute">
     <parent link="base_link"/>
     <child link="brazo_link"/>
   </joint>

Después:

.. code-block:: xml

   <link name="${prefix}base_link"/>

   <joint name="${prefix}brazo_joint" type="revolute">
     <parent link="${prefix}base_link"/>
     <child link="${prefix}brazo_link"/>
   </joint>

Se debe agregar ``${prefix}`` en:

- ``link name``
- ``joint name``
- ``parent link``
- ``child link``

Ejemplo más completo:

.. code-block:: xml

   <link name="${prefix}base_link"/>

   <link name="${prefix}brazo_link"/>

   <joint name="${prefix}brazo_joint" type="revolute">
     <origin xyz="0 0 0" rpy="0 0 0"/>
     <parent link="${prefix}base_link"/>
     <child link="${prefix}brazo_link"/>
     <axis xyz="0 0 1"/>
     <limit lower="-2.95" upper="2.95" effort="5.0" velocity="1.57"/>
   </joint>

Importante:

Los archivos STL o DAE normalmente no necesitan prefijo, porque son archivos
compartidos por ambos robots.

Ejemplo:

.. code-block:: xml

   <mesh filename="package://mi_pkg_python/urdf/meshes/base_link.STL"/>

Esto puede mantenerse igual.

**Probar el archivo XACRO**

Antes de usar el archivo XACRO en un launch, es recomendable probarlo desde la
terminal.

Ejemplo:

.. code-block:: bash

   ros2 run xacro xacro src/mi_pkg_python/urdf/ensamblaje.urdf.xacro prefix:=r1_

También se puede generar un URDF temporal:

.. code-block:: bash

   ros2 run xacro xacro src/mi_pkg_python/urdf/ensamblaje.urdf.xacro prefix:=r1_ > /tmp/robot_r1.urdf

Si no aparece ningún error, el archivo XACRO está correctamente definido.

**XACRO en archivos launch**

En ROS 2, normalmente no se genera manualmente el archivo URDF. En su lugar,
se ejecuta XACRO desde el archivo launch y el resultado se pasa directamente al
parámetro ``robot_description``.

Ejemplo básico:

.. code-block:: python

   from launch.substitutions import Command
   from launch.substitutions import PathJoinSubstitution
   from launch_ros.substitutions import FindPackageShare

   xacro_file = PathJoinSubstitution([
       FindPackageShare("mi_pkg_python"),
       "urdf",
       "ensamblaje.urdf.xacro"
   ])

   robot_description = Command([
       "ros2 run xacro xacro ",
       xacro_file,
       " prefix:=r1_"
   ])

Luego se entrega esta descripción al nodo ``robot_state_publisher``:

.. code-block:: python

   Node(
       package="robot_state_publisher",
       executable="robot_state_publisher",
       parameters=[{
           "robot_description": robot_description
       }]
   )

El nodo ``robot_state_publisher`` se encarga de publicar las transformaciones TF
del robot a partir del URDF generado y de los datos de ``joint_states``.

Multi-robot con XACRO
---------------------

Cuando se desea lanzar dos robots iguales en un solo RViz2, no se deben duplicar
los archivos URDF manualmente. Lo correcto es usar un solo archivo XACRO y
generar dos versiones con prefijos diferentes.

La idea es:

.. code-block:: text

   ensamblaje.urdf.xacro
       ├── prefix:=r1_  ->  robot 1
       └── prefix:=r2_  ->  robot 2

Resultado:

.. code-block:: text

   r1_base_link
   r1_brazo_link
   r1_brazo_joint

   r2_base_link
   r2_brazo_link
   r2_brazo_joint

De esta forma, los nombres de los links, joints y frames TF no se pisan.

**Launch para dos robots iguales**

Ejemplo de archivo launch para lanzar dos robots iguales en RViz2:

.. code-block:: python

   from launch import LaunchDescription
   from launch_ros.actions import Node
   from launch.substitutions import Command
   from launch.substitutions import PathJoinSubstitution
   from launch_ros.substitutions import FindPackageShare


   def generate_launch_description():

      xacro_file = PathJoinSubstitution([
         FindPackageShare("mi_pkg_python"),
         "urdf_2",
         "ensamblaje.urdf.xacro"
      ])

      robot1_description = Command([
         "ros2 run xacro xacro ",
         xacro_file,
         " prefix:=r1_"
      ])

      robot2_description = Command([
         "ros2 run xacro xacro ",
         xacro_file,
         " prefix:=r2_"
      ])

      robot_state_publisher_r1 = Node(
         package="robot_state_publisher",
         executable="robot_state_publisher",
         name="robot_state_publisher",
         namespace="r1",
         output="screen",
         parameters=[
               {"robot_description": robot1_description},
               {"publish_robot_description": True}
         ],
         remappings=[
               ("/joint_states", "joint_states"),
               ("/robot_description", "robot_description")
         ]
      )

      robot_state_publisher_r2 = Node(
         package="robot_state_publisher",
         executable="robot_state_publisher",
         name="robot_state_publisher",
         namespace="r2",
         output="screen",
         parameters=[
               {"robot_description": robot2_description},
               {"publish_robot_description": True}
         ],
         remappings=[
               ("/joint_states", "joint_states"),
               ("/robot_description", "robot_description")
         ]
      )

      joint_state_publisher_r1 = Node(
         package="joint_state_publisher_gui",
         executable="joint_state_publisher_gui",
         name="joint_state_publisher_gui",
         namespace="r1",
         output="screen",
         remappings=[
               ("/joint_states", "joint_states")
         ]
      )

      joint_state_publisher_r2 = Node(
         package="joint_state_publisher_gui",
         executable="joint_state_publisher_gui",
         name="joint_state_publisher_gui",
         namespace="r2",
         output="screen",
         remappings=[
               ("/joint_states", "joint_states")
         ]
      )

      static_tf_r1 = Node(
         package="tf2_ros",
         executable="static_transform_publisher",
         name="static_tf_r1",
         output="screen",
         arguments=[
               "0", "0", "0",
               "0", "0", "0",
               "world",
               "r1_base_link"
         ]
      )

      static_tf_r2 = Node(
         package="tf2_ros",
         executable="static_transform_publisher",
         name="static_tf_r2",
         output="screen",
         arguments=[
               "1.0", "0", "0",
               "0", "0", "0",
               "world",
               "r2_base_link"
         ]
      )

      rviz2 = Node(
         package="rviz2",
         executable="rviz2",
         name="rviz2",
         output="screen"
      )

      return LaunchDescription([
         robot_state_publisher_r1,
         robot_state_publisher_r2,
         joint_state_publisher_r1,
         joint_state_publisher_r2,
         static_tf_r1,
         static_tf_r2,
         rviz2
      ])


**Explicación del launch**

**Generación de los robots**

Estas líneas generan dos URDF diferentes a partir del mismo XACRO:

.. code-block:: python

   robot1_description = Command([
       "ros2 run xacro xacro ",
       xacro_file,
       " prefix:=r1_"
   ])

   robot2_description = Command([
       "ros2 run xacro xacro ",
       xacro_file,
       " prefix:=r2_"
   ])

El primer robot tendrá links y joints con prefijo ``r1_``.
El segundo robot tendrá links y joints con prefijo ``r2_``.

**Namespaces**

Cada robot se lanza dentro de un namespace diferente:

.. code-block:: python

   namespace="r1"
   namespace="r2"

Esto permite separar tópicos como:

.. code-block:: text

   /r1/joint_states
   /r2/joint_states

**Joint states independientes**

Cada robot tiene su propio ``joint_state_publisher_gui``:

.. code-block:: python

   joint_state_publisher_r1
   joint_state_publisher_r2

Esto permite mover cada robot de forma independiente.

**Transformaciones fijas al mundo**

Para que ambos robots aparezcan en posiciones diferentes dentro de RViz2, se
publican dos transformaciones fijas:

.. code-block:: text

   world -> r1_base_link
   world -> r2_base_link

Ejemplo:

.. code-block:: python

   arguments=[
       "1.0", "0", "0",
       "0", "0", "0",
       "world",
       "r2_base_link"
   ]

Esto coloca el segundo robot un metro desplazado en el eje X.


Dependencias en package.xml
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Para que el paquete declare correctamente sus dependencias, se recomienda agregar
en ``package.xml``:

.. code-block:: xml

   <exec_depend>xacro</exec_depend>
   <exec_depend>robot_state_publisher</exec_depend>
   <exec_depend>joint_state_publisher_gui</exec_depend>
   <exec_depend>rviz2</exec_depend>
   <exec_depend>tf2_ros</exec_depend>

Instalación de archivos en setup.py
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En paquetes tipo ``ament_python``, se debe asegurar que el archivo XACRO se
instale correctamente.

Ejemplo:

.. code-block:: python

   data_files=[
      ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
      ('share/' + package_name, ['package.xml']),
      ('share/' + package_name + '/urdf_1', ['urdf_1/ensamblaje.urdf']),
      ('share/' + package_name + '/urdf_1/meshes', [
         'urdf_1/meshes/base_link.STL',
         'urdf_1/meshes/brazo_link.STL',
         'urdf_1/meshes/antebrazo_link.STL',
         'urdf_1/meshes/efector_link.STL',
      ]),
      ('share/' + package_name + '/urdf_2', ['urdf_2/ensamblaje.urdf.xacro']),
      ('share/' + package_name + '/urdf_2/meshes', [
         'urdf_2/meshes/base_link.STL',
         'urdf_2/meshes/brazo_link.STL',
         'urdf_2/meshes/antebrazo_link.STL',
         'urdf_2/meshes/efector_link.STL',
      ]),
      ('share/' + package_name + '/launch', [
         'launch/visualizar_rviz.launch.py',
         'launch/visualizar_xacro.launch.py',
         'launch/xacro_robots.launch.py'
         ]),
      ],

Después de modificar ``setup.py`` o agregar archivos nuevos, se debe recompilar:

.. code-block:: bash

   colcon build --symlink-install
   source install/setup.bash

Configuración en RViz2
~~~~~~~~~~~~~~~~~~~~~~~

En RViz2:

1. Cambiar ``Fixed Frame`` a:

   .. code-block:: text

      world

2. Agregar un display tipo ``RobotModel`` para el robot 1.

   Description Topic:

   .. code-block:: text

      /r1/robot_description

3. Agregar otro display tipo ``RobotModel`` para el robot 2.

   Description Topic:

   .. code-block:: text

      /r2/robot_description

Si se usa un solo ``RobotModel``, RViz2 puede mostrar solo uno de los robots.
Por eso, para multi-robot, se recomienda agregar un ``RobotModel`` por cada
robot.


Errores comunes
---------------

Error: xacro no encontrado
~~~~~~~~~~~~~~~~~~~~~~~~~~

Mensaje típico:

.. code-block:: text

   file not found: [Errno 2] No such file or directory: 'xacro'

Solución:

.. code-block:: bash

   sudo apt install ros-$ROS_DISTRO-xacro

También se recomienda usar en el launch:

.. code-block:: python

   Command([
       "ros2 run xacro xacro ",
       xacro_file,
       " prefix:=r1_"
   ])

Error: prefix no definido
~~~~~~~~~~~~~~~~~~~~~~~~~

Mensaje típico:

.. code-block:: text

   error: name 'prefix' is not defined

Solución:

.. code-block:: xml

   <xacro:arg name="prefix" default=""/>
   <xacro:property name="prefix" value="$(arg prefix)"/>

Robots que se mueven juntos
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Si al mover un robot se mueven ambos, probablemente los dos están usando el
mismo tópico ``/joint_states``.

Solución:

- Usar namespaces diferentes.
- Remapear ``/joint_states`` a ``joint_states`` dentro de cada namespace.
- Usar un ``joint_state_publisher_gui`` por robot.

Conflictos de TF
~~~~~~~~~~~~~~~~

Si RViz muestra errores de TF o un robot se superpone con otro, probablemente
los links tienen nombres repetidos.

Solución:

- Agregar ``${prefix}`` a todos los links y joints.
- Verificar que existan ``r1_base_link`` y ``r2_base_link``.