MoveIt 2 en ROS 2 Jazzy
========================

Introducción a MoveIt2
------------------------

1. Fundamentos de MoveIt 2
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

MoveIt 2 es un conjunto de herramientas para planificar movimientos de
robots, consultar cinemática, comprobar colisiones y coordinar la ejecución
de trayectorias mediante controladores. No genera por sí mismo señales
eléctricas para los motores.

**Componentes esenciales**

.. list-table:: Relación entre las herramientas
   :header-rows: 1
   :widths: 24 76

   * - Herramienta
     - Función
   * - URDF
     - Describe los eslabones, las articulaciones, sus límites y las geometrías.
   * - Xacro
     - Permite crear URDF mediante propiedades, macros y argumentos; no es obligatorio si ya existe un URDF válido.
   * - SRDF
     - Define grupos de planificación, posturas y reglas semánticas de colisión.
   * - ``/joint_states``
     - Publica las posiciones y, cuando están disponibles, velocidades y esfuerzos articulares.
   * - TF2
     - Gestiona las transformaciones entre sistemas de coordenadas.
   * - ``robot_state_publisher``
     - Combina URDF y estados articulares para publicar transformaciones TF.
   * - ``move_group``
     - Coordina solicitudes de planificación, escenas, cinemática y ejecución.
   * - Planning Scene
     - Representa el robot, su entorno y los objetos considerados para colisiones.
   * - IK Solver
     - Calcula valores articulares que intentan alcanzar una pose objetivo.
   * - OMPL
     - Biblioteca de planificación; incluye algoritmos como RRTConnect.
   * - ``joint_trajectory_controller``
     - Recibe y ejecuta trayectorias de articulaciones mediante ``FollowJointTrajectory``.
   * - ``ros2_control``
     - Relaciona controladores con interfaces de hardware, real o simulado.
   * - RViz 2
     - Visualiza el robot, los objetivos, las escenas y las trayectorias.

**Flujo general**

.. code-block:: text

   URDF / Xacro -------+
                       +--> Modelo del robot ------+
   SRDF + YAML --------+                           |
                                                   v
   /joint_states + TF2 ------------------------> MoveIt 2
                                                   |
                                                   v
                                         Trayectoria planificada
                                                   |
                                                   v
                                        joint_trajectory_controller
                                                   |
                                                   v
                                          ros2_control / hardware
                                                   |
                                          +--------+--------+
                                          |                 |
                                    Mock hardware       Robot físico

Una trayectoria planificada no es equivalente a una trayectoria ejecutada.
En la fase de simulación, el controlador simulado puede actualizar estados
sin disponer de motores ni sensores físicos.

Scara con MoveIt
-----------------

1. Modelo utilizado: ensamblaje
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El robot de esta práctica tiene cuatro eslabones y tres articulaciones:

.. code-block:: text

   ensamblaje
   base_link
       |
       +-- brazo_joint (revolute, eje Z)
               |
               +-- brazo_link
                       |
                       +-- antebrazo_joint (revolute, eje Z)
                               |
                               +-- antebrazo_link
                                       |
                                       +-- efector_joint (prismatic)
                                               |
                                               +-- efector_link

.. list-table:: Articulaciones según el URDF compartido
   :header-rows: 1
   :widths: 27 23 25 25

   * - Nombre
     - Tipo
     - Posición mínima
     - Posición máxima
   * - ``brazo_joint``
     - Revoluta
     - -3.01 rad
     - 3.01 rad
   * - ``antebrazo_joint``
     - Revoluta
     - -3.01 rad
     - 3.01 rad
   * - ``efector_joint``
     - Prismática
     - -0.10 m
     - 0.00 m

Ubicaciones originales:

.. code-block:: text

   /home/espe2026512/ros2_ws/src/mi_pkg_python/urdf/
   |-- ensamblaje.urdf
   `-- meshes/
       |-- base_link.STL
       |-- brazo_link.STL
       |-- antebrazo_link.STL
       `-- efector_link.STL

.. note::

   Los archivos ``ensamblaje.urdf`` y sus STL pertenecen al paquete
   ``mi_pkg_python``. El paquete de configuración de MoveIt se crea
   **por separado** como ``ensamblaje_moveit_config``.

2. Preparación del URDF original
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**2.1. Verificar las rutas**

.. code-block:: bash

   cd ~/ros2_ws
   ls -l src/mi_pkg_python/urdf/
   ls -l src/mi_pkg_python/urdf/meshes/
   ros2 pkg prefix mi_pkg_python

Las mallas deben existir con la capitalización exacta. Las referencias
del URDF utilizan rutas como:

.. code-block:: xml

   <mesh filename="package://mi_pkg_python/urdf/meshes/brazo_link.STL"/>

**2.2. Conservar una copia del URDF**

.. code-block:: bash

   cp ~/ros2_ws/src/mi_pkg_python/urdf/ensamblaje.urdf \
      ~/ros2_ws/src/mi_pkg_python/urdf/ensamblaje_original.urdf

**2.3. Corregir los límites articulares**

En el modelo exportado desde SolidWorks, las articulaciones
``brazo_joint`` y ``antebrazo_joint`` tenían velocidad y esfuerzo
iguales a cero. Para planificar correctamente deben definirse límites
positivos, compatibles con la mecánica real.

.. code-block:: xml

   <joint name="brazo_joint" type="revolute">
     <!-- Conservar el origin, parent, child y axis originales -->
     <limit lower="-3.01" upper="3.01" effort="10.0" velocity="1.0"/>
   </joint>

Se aplica la misma modificación de ``limit`` a ``antebrazo_joint``.
El bloque anterior es **ilustrativo**: no debe reemplazar la definición
completa del joint ni borrar sus etiquetas originales.

El límite original de ``efector_joint`` puede mantenerse provisionalmente:

.. code-block:: xml

   <limit lower="-0.1" upper="0.0" effort="1.0" velocity="0.25"/>

Los valores numéricos de esta sección son orientativos para **simulación**;
no son especificaciones verificadas de actuadores físicos.


3. Instalar MoveIt 2 y abrir Setup Assistant
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En Ubuntu 24.04 LTS con ROS 2 Jazzy:

.. code-block:: bash

   sudo apt install -y ros-jazzy-moveit ros-jazzy-moveit-setup-assistant
   sudo apt install -y ros-jazzy-ros2-control ros-jazzy-ros2-controllers

No se necesitan entornos virtuales para este procedimiento.

.. code-block:: bash

   QT_QPA_PLATFORM=xcb ros2 launch moveit_setup_assistant setup_assistant.launch.py

Si VirtualBox muestra errores de OpenGL/GLX o ``Invalid parentWindowHandle``,
puede probarse, únicamente para esa ejecución:

.. code-block:: bash

   QT_QPA_PLATFORM=xcb LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe \
     ros2 launch moveit_setup_assistant setup_assistant.launch.py

Es una solución de compatibilidad gráfica, no una modificación de URDF.

4. Configurar el robot en MoveIt Setup Assistant
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**4.1. Start Screen**

Seleccionar **Create New MoveIt Configuration Package** y cargar:

.. code-block:: text

   /home/espe2026512/ros2_ws/src/mi_pkg_python/urdf/ensamblaje.urdf

Pulsar **Load Files**. Se debe visualizar la geometría del robot. Si
faltan mallas, volver a comprobar el punto 4.

**4.2. Self-Collisions**


Seleccionar **Self-Collisions** y presionar **Generate Collision Matrix**.
Esta operación propone pares de eslabones cuya comprobación de colisión
puede omitirse. Revisar las exclusiones antes de aceptarlas.

.. warning::

   El URDF exportado utiliza los STL detallados también para colisiones.
   Para sistemas más grandes o simulaciones exigentes, es preferible
   preparar mallas de colisión simplificadas. Una matriz de colisiones
   generada incorrectamente puede ocultar colisiones relevantes.

**4.3. Virtual Joints**

Para un robot de base fija, el virtual joint es opcional. Se puede
configurar:

.. list-table:: Virtual joint opcional
   :header-rows: 1

   * - Campo
     - Valor
   * - Joint Name
     - ``virtual_joint``
   * - Parent Frame
     - ``world``
   * - Child Link
     - ``base_link``
   * - Joint Type
     - ``fixed``

Si se utiliza ``world`` como marco global, asegurar que los nodos que
representan ese marco proporcionen las transformaciones apropiadas.
En la práctica verificada por el usuario, MoveIt también funcionó sin
crear este virtual joint: asumió una base fija.

**4.4. Planning Groups**

Crear un nuevo grupo **brazo** con los siguientes parámetros:

.. list-table:: Grupo de planificación
   :header-rows: 1

   * - Campo
     - Valor
   * - Group Name
     - ``brazo``
   * - Kinematic Solver
     - ``kdl_kinematics_plugin/KDLKinematicsPlugin``
   * - Kin. Search Resolution
     - ``0.005``
   * - Kin. Search Timeout (sec)
     - ``0.05``
   * - Kin. parameters file
     - Vacío
   * - Group Default Planner
     - ``RRTConnectkConfigDefault``, si se ofrece; en caso contrario dejar la opción inicial y comprobar OMPL posteriormente.

Seleccionar **Add Kin. Chain** y definir:

* Base Link: ``base_link``.
* Tip Link: ``efector_link``.

Guardar el grupo. La cadena debe contener las articulaciones
``brazo_joint``, ``antebrazo_joint`` y ``efector_joint``.

**4.5. Robot Poses**

Crear posturas articulares asociadas al grupo ``brazo``. Valores de ejemplo:

.. list-table:: Posturas de prueba (sujetas a verificación de colisiones)
   :header-rows: 1
   :widths: 30 35 35

   * - Articulación
     - ``Home``
     - ``Pick`` (ejemplo)
   * - ``brazo_joint``
     - 0.0 rad
     - 0.4 rad
   * - ``antebrazo_joint``
     - 0.0 rad
     - -0.3 rad
   * - ``efector_joint``
     - -0.05 m
     - -0.08 m

Guardar **Home** y **Pick** si las dos configuraciones son válidas y
no presentan colisiones en la escena. Los valores son ejemplos de
posición articular, no objetivos XYZ del efector.

**4.6. End Effectors y Passive Joints**

En este modelo se puede dejar **End Effectors** sin configurar, porque
``efector_link`` ya es el eslabón terminal y no se ha definido un
mecanismo de pinza independiente. No agregar **Passive Joints** porque
las tres articulaciones del grupo se consideran actuadas.

**4.7. ros2_control URDF Modifications**

Seleccionar:

* **Command Interfaces**: ``position``.
* **State Interfaces**: ``position`` y ``velocity``.
* Mantener ``velocity`` y ``effort`` de Command Interfaces desmarcados.
* Mantener ``effort`` de State Interfaces desmarcado.

Pulsar **Add interfaces** y verificar que el XML generado contiene las
tres articulaciones con esos tipos de interfaz.

.. code-block:: xml

   <joint name="brazo_joint">
     <command_interface name="position"/>
     <state_interface name="position"/>
     <state_interface name="velocity"/>
   </joint>

.. note::

   Este fragmento resume las interfaces. El asistente puede generar
   también parámetros de valor inicial y la estructura completa
   ``<ros2_control>``. No pegar el fragmento aislado en el URDF.

**4.8. ROS 2 Controllers**

Seleccionar **ROS 2 Controllers**, pulsar **Add Controller** y registrar:

.. list-table:: Controlador ROS 2
   :header-rows: 1

   * - Campo
     - Valor
   * - Controller Name
     - ``ensamblaje_controller``
   * - Controller Type
     - ``joint_trajectory_controller/JointTrajectoryController``
   * - Planning Group Joints
     - ``brazo`` (las tres articulaciones)

Guardar el controlador.

**4.9. MoveIt Controllers**

Seleccionar **MoveIt Controllers**, pulsar **Add Controller** y registrar:

.. list-table:: Interfaz MoveIt para el controlador
   :header-rows: 1

   * - Campo
     - Valor
   * - Controller Name
     - ``ensamblaje_controller``
   * - Controller Type
     - ``FollowJointTrajectory``
   * - Planning Group Joints
     - ``brazo``

Los nombres de controlador deben coincidir en las dos secciones. La
interfaz ``FollowJointTrajectory`` se utiliza para enviar trayectorias.

**4.10. Perception, Launch Files y Author Information**

* **Perception**: elegir ``None`` si no se dispone de un sensor 3D.
* **Launch Files**: conservar los archivos sugeridos, incluido ``demo.launch.py``.
* **Author Information**: escribir los datos de autor y correo de la práctica.

**4.11. Configuration Files**

Elegir como destino:

.. code-block:: text

   /home/espe2026512/ros2_ws/src/ensamblaje_moveit_config

Pulsar **Generate Package**. El nuevo paquete no reemplaza a
``mi_pkg_python``.

5. Revisar los archivos generados
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   cd ~/ros2_ws
   find src/ensamblaje_moveit_config -maxdepth 2 -type f | sort

Los archivos exactos dependen de las opciones seleccionadas. Los más
importantes son:

.. list-table:: Archivos y responsabilidades
   :header-rows: 1
   :widths: 33 67

   * - Archivo
     - Para qué sirve
   * - ``*.srdf``
     - Grupos, posturas, virtual joints y pares de colisión deshabilitados.
   * - ``kinematics.yaml``
     - Plugin y parámetros de cinemática inversa.
   * - ``joint_limits.yaml``
     - Límites de velocidad y aceleración para planificación y temporización.
   * - ``ompl_planning.yaml``
     - Parámetros y algoritmos de planificación OMPL.
   * - ``ros2_controllers.yaml``
     - Configuración de los controladores de ``ros2_control``.
   * - ``moveit_controllers.yaml``
     - Relación entre MoveIt, controladores y acciones de ejecución.
   * - ``demo.launch.py``
     - Lanzamiento de demostración con MoveIt, RViz y controladores simulados cuando estén configurados.
   * - ``.setup_assistant``
     - Metadatos que utiliza el asistente para reutilizar la configuración.

.. important::

   Algunos archivos pueden generarse con nombres o estructuras diferentes.
   Inspeccionar el directorio real antes de reemplazar un YAML.
   No borrar parámetros adicionales de un archivo generado solo porque
   no aparezcan en un ejemplo simplificado.

**5.1. Comprobar ``kinematics.yaml``**

.. code-block:: bash

   nano ~/ros2_ws/src/ensamblaje_moveit_config/config/kinematics.yaml

Configuración de referencia para el grupo ``brazo``:

.. code-block:: yaml

   brazo:
     kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
     kinematics_solver_search_resolution: 0.005
     kinematics_solver_timeout: 0.05
     position_only_ik: true

La última opción es útil al experimentar con la IK de posición de este
robot de 3 GDL, pero es **opcional** para la planificación puramente
articular.

**5.2. Corregir ``joint_limits.yaml``**

.. code-block:: bash

   nano ~/ros2_ws/src/ensamblaje_moveit_config/config/joint_limits.yaml

Asegurarse de que los límites tengan valores **decimales**, por ejemplo
``1.0`` en lugar de ``1``, porque ROS 2 distingue parámetros de tipo
entero y de tipo decimal. La falta de límites de aceleración puede
impedir la parametrización temporal de la trayectoria.

Ejemplo válido para pruebas simuladas:

.. code-block:: yaml

   default_velocity_scaling_factor: 0.1
   default_acceleration_scaling_factor: 0.1

   joint_limits:
     brazo_joint:
       has_velocity_limits: true
       max_velocity: 1.0
       has_acceleration_limits: true
       max_acceleration: 1.0

     antebrazo_joint:
       has_velocity_limits: true
       max_velocity: 1.0
       has_acceleration_limits: true
       max_acceleration: 1.0

     efector_joint:
       has_velocity_limits: true
       max_velocity: 0.25
       has_acceleration_limits: true
       max_acceleration: 0.25

Las velocidades de articulaciones revolutas se expresan en rad/s y sus
aceleraciones en rad/s². Para la prismática son m/s y m/s².

.. warning::

   Estos límites son **didácticos para simulación**. Antes de usar
   actuadores reales deben sustituirse por valores validados de los
   motores, reductores, controladores y estructura mecánica.

**5.3. Confirmar el hardware simulado**

La demostración debe disponer de un componente ``ros2_control`` que
cargue, para esta práctica, el plugin:

.. code-block:: xml

   <plugin>mock_components/GenericSystem</plugin>

El asistente puede generar esta configuración dentro de archivos
Xacro o URDF complementarios. Revisar el contenido de los archivos
generados y el registro de lanzamiento; no agregar manualmente un
segundo bloque ``ros2_control`` duplicado.

6. Compilar e iniciar la demostración
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   colcon build --symlink-install --packages-select mi_pkg_python ensamblaje_moveit_config
   ros2 pkg prefix ensamblaje_moveit_config

Lanzar la demostración:

.. code-block:: bash

   QT_QPA_PLATFORM=xcb ros2 launch ensamblaje_moveit_config demo.launch.py

Si la configuración está completa, deben iniciarse, entre otros,
``move_group``, ``robot_state_publisher``, RViz 2, ``ros2_control_node``,
``ensamblaje_controller`` y ``joint_state_broadcaster``.

En otra terminal, con los mismos scripts de configuración de ROS:

.. code-block:: bash

   ros2 node list
   ros2 action list -t
   ros2 service list -t
   ros2 control list_controllers
   ros2 topic echo /joint_states --once

Verificar los límites que usa MoveIt:

.. code-block:: bash

   ros2 param get /move_group robot_description_planning.joint_limits.brazo_joint.max_velocity
   ros2 param get /move_group robot_description_planning.joint_limits.brazo_joint.max_acceleration

Espera encontrar ambos controladores en estado ``active`` y el grupo
``brazo`` disponible en el panel **MotionPlanning** de RViz.

7. Usar RViz 2 para planificar
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En el panel **MotionPlanning**:

#. Seleccionar **Planning Group = brazo**.
#. Establecer una postura inicial válida, por ejemplo **Home**.
#. Elegir una postura objetivo válida, por ejemplo **Pick**.
#. Mantener **Use Cartesian Path** desactivado para la primera prueba.
#. Definir **Planning Time = 5.0 s**.
#. Establecer **Velocity Scaling = 0.10** y **Accel. Scaling = 0.10**.
#. Presionar **Plan** y examinar la trayectoria.
#. Si la trayectoria es válida, presionar **Execute** o **Plan & Execute**.

.. note::

   **Plan** solamente calcula una trayectoria. **Execute** envía una
   trayectoria previamente calculada. **Plan & Execute** solicita ambas
   acciones en secuencia. En esta guía se emplea hardware simulado.

**7.1. Pruebas cartesianas**

Con el sistema funcionando, activar **Use Cartesian Path** y probar
objetivos pequeños y alcanzables. Si la herramienta no conserva la
orientación exigida, si existen límites cinemáticos o colisiones, la
operación puede retornar un porcentaje de trayectoria menor al 100 %.

En los registros de esta práctica se observaron dos eventos importantes:

* La planificación articular con OMPL y RRTConnect se completó correctamente.
* Una solicitud cartesiana devolvió ``0.000000%`` del recorrido pedido.

Estas dos observaciones son compatibles: la capacidad de planificar
movimientos articulares no garantiza planificación cartesiana completa.

**7.2. Herramientas del panel MotionPlanning**

Además de los botones de planificación, RViz 2 ofrece controles para
inspeccionar y modificar el estado del robot.

.. list-table:: Controles principales de RViz MotionPlanning
   :header-rows: 1
   :widths: 30 70

   * - Control
     - Función
   * - **Planning Group**
     - Selecciona las articulaciones que participarán en la planificación; aquí se usa ``brazo``.
   * - **Start State**
     - Define la configuración de partida. Para ejecutar en hardware, el estado real debe coincidir razonablemente con el inicio de la trayectoria.
   * - **Goal State**
     - Indica la postura objetivo; puede seleccionarse una postura predefinida o modificarse interactivamente.
   * - **Plan**
     - Calcula una trayectoria, pero no la ejecuta.
   * - **Execute**
     - Envía la trayectoria ya planificada al controlador configurado.
   * - **Plan & Execute**
     - Planifica y luego solicita ejecución si la planificación fue válida.
   * - **Stop**
     - Pide detener/cancelar la ejecución en curso; el resultado puede indicar una operación interrumpida.
   * - **Planning Time**
     - Tiempo máximo concedido a la búsqueda del planificador.
   * - **Planning Attempts**
     - Cantidad de intentos de planificación solicitados.
   * - **Velocity Scaling**
     - Escala las velocidades máximas, por ejemplo ``0.10`` equivale a un 10 % del límite configurado.
   * - **Accel. Scaling**
     - Escala las aceleraciones máximas de la trayectoria.
   * - **Use Cartesian Path**
     - Intenta generar un camino del efector en el espacio cartesiano, con soluciones IK intermedias.
   * - **Collision-aware IK**
     - Al modificar interactivamente la pose objetivo, solicita que la IK considere colisiones.
   * - **Approx IK Solutions**
     - Permite soluciones IK aproximadas cuando el solver y la configuración las admiten; revisar su error antes de ejecutar.
   * - **Joints**
     - Muestra y permite modificar valores articulares de los estados de consulta.
   * - **Scene Objects**
     - Permite incorporar y administrar obstáculos de la escena de planificación.
   * - **Stored States**
     - Facilita consultar posturas predefinidas del SRDF.
   * - **Status**
     - Muestra el estado de comunicación y planificación.

El marcador interactivo del efector puede resultar limitado en robots
subactuados. Para un robot 2R+1P conviene practicar primero con
**Joints** y estados articulares conocidos, antes de solicitar poses
cartesianas arbitrarias.

8. Diagnóstico y errores frecuentes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Mensajes y soluciones
   :header-rows: 1
   :widths: 39 61

   * - Mensaje o síntoma
     - Interpretación y corrección
   * - ``InvalidParameterTypeException`` para ``max_velocity``
     - YAML contiene un entero en lugar de un decimal; usar ``1.0`` y recompilar.
   * - ``No acceleration limit was defined``
     - Definir ``has_acceleration_limits: true`` y ``max_acceleration`` para cada articulación.
   * - ``No Planning Scene Loaded``
     - Verificar que ``move_group`` continúa activo y que no falló al cargar los parámetros.
   * - ``Invalid parentWindowHandle`` o fallos GLX
     - Probar ``QT_QPA_PLATFORM=xcb``; en VirtualBox, considerar renderizado por software.
   * - ``base_link has an inertia specified``
     - Advertencia de KDL sobre la inercia del eslabón raíz; puede resolverse con un link ficticio fijo, sin eliminar masas físicas.
   * - ``No 3D sensor plugin(s) defined``
     - No se ha configurado un sensor 3D de actualización de Octomap; no impide planificar con colisiones modeladas.
   * - ``Overrun detected``
     - El ciclo de control no mantiene exactamente la frecuencia deseada, algo posible en VirtualBox.
   * - ``Computed Cartesian path ... 0%``
     - Recorrido cartesiano no satisfecho: revisar IK, orientación, alcance, límites y colisiones.
   * - ``CONTROL_FAILED`` después de ``stop``/cancelación
     - En el registro suministrado hubo una orden de parada que canceló la ejecución; no asumir automáticamente un error de modelo.

.. important::

   Para resolver errores de un lanzamiento revisar primero el registro
   de terminal y determinar qué **proceso** falló. Una ventana de RViz
   abierta no implica que ``move_group`` y todos los controladores
   funcionen correctamente.


9. Correciones IK y límites para un robot
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

archivo de configuración de límites dinámicos del robot

.. code-block:: bash

    # joint_limits.yaml allows the dynamics properties specified in the URDF to be overwritten or augmented as needed
    # For beginners, we downscale velocity and acceleration limits.
    # You can always specify higher scaling factors (<= 1.0) in your motion requests.  # Increase the values below to 1.0 to always move at maximum speed.
    default_velocity_scaling_factor: 0.1
    default_acceleration_scaling_factor: 0.1

    # Specific joint properties can be changed with the keys [max_position, min_position, max_velocity, max_acceleration]
    # Joint limits can be turned off with [has_velocity_limits, has_acceleration_limits]
    joint_limits:
    antebrazo_joint:
        has_velocity_limits: true
        max_velocity: 1.0
        has_acceleration_limits: true
        max_acceleration: 1.0
    brazo_joint:
        has_velocity_limits: true
        max_velocity: 1.0
        has_acceleration_limits: true
        max_acceleration: 1.0
    efector_joint:
        has_velocity_limits: true
        max_velocity: 0.25
        has_acceleration_limits: true
        max_acceleration: 0.25

archivo de configuración del motor moveit

.. code-block:: bash

    brazo:
    kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
    kinematics_solver_search_resolution: 0.0050000000000000001
    kinematics_solver_timeout: 0.050000000000000003
    position_only_ik: true

10. Control a través de un nodo

.. code-block:: python

    """Control XYZ del robot ensamblaje mediante MoveIt 2 (ROS 2 Jazzy).

    Primero obtiene la IK con /compute_ik y luego solicita planificación o
    planificación + ejecución a /move_action. Por defecto NO ejecuta motores.

    Ejemplos:

    0.55 0.05 0.06

    0.55 0.05 0.06 --ejecutar
    """

    import argparse
    import copy
    import math
    import sys
    import time

    import rclpy
    from rclpy.action import ActionClient
    from rclpy.duration import Duration
    from rclpy.node import Node
    from moveit_msgs.action import MoveGroup
    from moveit_msgs.msg import Constraints, DisplayTrajectory, JointConstraint, MoveItErrorCodes
    from moveit_msgs.srv import GetPositionIK
    from sensor_msgs.msg import JointState

    # Los nombres deben coincidir con el URDF, SRDF y grupo creado en MoveIt Setup Assistant.
    GRUPO = 'brazo'
    BASE = 'base_link'
    EFECTOR = 'efector_link'
    ARTICULACIONES = ('brazo_joint', 'antebrazo_joint', 'efector_joint')


    class ControlScaraXYZ(Node):
        def __init__(self):
            # Inicializa el nodo y sus interfaces de comunicación con MoveIt.
            super().__init__('control_scara_xyz')
            self.estado = None  # Último mensaje de posiciones articulares disponible.
            # Suscripción: estados actuales publicados por joint_state_broadcaster.
            self.create_subscription(JointState, '/joint_states', self.recibir_estado, 10)
            # Servicio ROS 2: convierte la posición XYZ objetivo en valores articulares.
            self.ik = self.create_client(GetPositionIK, '/compute_ik')
            # Acción ROS 2: planifica la trayectoria y, opcionalmente, la ejecuta.
            self.move_group = ActionClient(self, MoveGroup, '/move_action')
            # Publica la trayectoria calculada para reproducirla desde RViz.
            self.publicador_plan = self.create_publisher(DisplayTrajectory, '/display_planned_path', 10)

        def recibir_estado(self, mensaje):
            # Acepta únicamente mensajes que contienen las tres articulaciones del SCARA.
            if all(nombre in mensaje.name for nombre in ARTICULACIONES):
                self.estado = copy.deepcopy(mensaje)

        def esperar_estado(self, espera=10.0):
            # Procesa callbacks hasta recibir /joint_states o agotar el tiempo de espera.
            limite = time.monotonic() + espera
            while rclpy.ok() and self.estado is None and time.monotonic() < limite:
                rclpy.spin_once(self, timeout_sec=0.1)
            if self.estado is None:
                raise RuntimeError('No se reciben las 3 articulaciones en /joint_states')

        def calcular_ik(self, x, y, z):
            # IK: obtiene q1, q2 y d3 para una posición XYZ, sin mover el robot.
            if not self.ik.wait_for_service(timeout_sec=10.0):
                raise RuntimeError('No está disponible el servicio /compute_ik')

            # Crea la solicitud de cinemática inversa para el grupo y efector indicados.
            solicitud = GetPositionIK.Request()
            datos = solicitud.ik_request
            datos.group_name = GRUPO
            datos.ik_link_name = EFECTOR
            datos.pose_stamped.header.frame_id = BASE
            datos.pose_stamped.header.stamp = self.get_clock().now().to_msg()
            datos.pose_stamped.pose.position.x = x
            datos.pose_stamped.pose.position.y = y
            datos.pose_stamped.pose.position.z = z
            # Quaternion identidad; position_only_ik evita exigir esta orientación a KDL.
            datos.pose_stamped.pose.orientation.w = 1.0
            # Usa el estado articular recibido como semilla de la búsqueda de IK.
            datos.robot_state.joint_state = copy.deepcopy(self.estado)
            datos.robot_state.is_diff = True
            # Descarta soluciones en colisión según la escena de planificación de MoveIt.
            datos.avoid_collisions = True
            datos.timeout = Duration(seconds=1.0).to_msg()

            # Llama al servicio de manera asíncrona y espera procesando eventos ROS.
            futuro = self.ik.call_async(solicitud)
            rclpy.spin_until_future_complete(self, futuro, timeout_sec=15.0)
            if not futuro.done() or futuro.result() is None:
                raise RuntimeError('El servicio /compute_ik no respondió a tiempo')

            respuesta = futuro.result()
            if respuesta.error_code.val != MoveItErrorCodes.SUCCESS:
                raise RuntimeError(f'No se encontró una IK válida. Código MoveIt: {respuesta.error_code.val}')

            # Extrae solo los tres grados de libertad; la respuesta puede incluir más joints.
            joint_state = respuesta.solution.joint_state
            posiciones = dict(zip(joint_state.name, joint_state.position))
            if not all(nombre in posiciones for nombre in ARTICULACIONES):
                raise RuntimeError('La respuesta IK no contiene las tres articulaciones')
            return {nombre: posiciones[nombre] for nombre in ARTICULACIONES}

        def mover(self, posiciones, ejecutar=False, velocidad=0.1):
            # Construye un objetivo articular para OMPL y espera su resultado final.
            if not self.move_group.wait_for_server(timeout_sec=10.0):
                raise RuntimeError('No está disponible la acción /move_action')

            # Parámetros de planificación: intentos, tiempo máximo y factores de velocidad.
            objetivo = MoveGroup.Goal()
            req = objetivo.request
            req.group_name = GRUPO
            req.pipeline_id = 'ompl'
            req.num_planning_attempts = 3
            req.allowed_planning_time = 5.0
            req.max_velocity_scaling_factor = velocidad
            req.max_acceleration_scaling_factor = velocidad
            # Parte del estado actual conocido por MoveIt, no de una postura fija.
            req.start_state.is_diff = True

            # Cada JointConstraint indica la posición deseada y su tolerancia admisible.
            restricciones = Constraints()
            for nombre, valor in posiciones.items():
                # La prismática usa metros; las revolutas utilizan radianes.
                tolerancia = 0.002 if nombre == 'efector_joint' else 0.01
                restricciones.joint_constraints.append(JointConstraint(
                    joint_name=nombre, position=float(valor),
                    tolerance_above=tolerancia, tolerance_below=tolerancia, weight=1.0
                ))
            req.goal_constraints = [restricciones]

            # Sin --ejecutar solo se calcula el plan; con --ejecutar se solicita movimiento.
            objetivo.planning_options.plan_only = not ejecutar
            objetivo.planning_options.look_around = False
            objetivo.planning_options.replan = False
            objetivo.planning_options.planning_scene_diff.is_diff = True
            objetivo.planning_options.planning_scene_diff.robot_state.is_diff = True

            # Envía el objetivo de acción y espera confirmación de que fue aceptado.
            envio = self.move_group.send_goal_async(objetivo)
            rclpy.spin_until_future_complete(self, envio, timeout_sec=15.0)
            if not envio.done() or envio.result() is None:
                raise RuntimeError('MoveIt no respondió al enviar el objetivo')
            manejador = envio.result()
            if not manejador.accepted:
                raise RuntimeError('MoveIt rechazó la solicitud de movimiento')

            self.get_logger().info('Ejecutando...' if ejecutar else 'Calculando trayectoria (sin ejecutar)...')
            # Espera la finalización real de la planificación/ejecución.
            futuro = manejador.get_result_async()
            rclpy.spin_until_future_complete(self, futuro)
            if not futuro.done() or futuro.result() is None:
                raise RuntimeError('No se recibió el resultado de MoveIt')

            # Comprueba el código de MoveIt antes de considerar el objetivo completado.
            resultado = futuro.result().result
            if resultado.error_code.val != MoveItErrorCodes.SUCCESS:
                raise RuntimeError(f'Falló planificación o ejecución. Código MoveIt: {resultado.error_code.val}')
            # Muestra en RViz el plan calculado, aunque no se haya ejecutado.
            n = len(resultado.planned_trajectory.joint_trajectory.points)
            if n:
                visualizacion = DisplayTrajectory()
                visualizacion.model_id = 'ensamblaje'
                visualizacion.trajectory_start = resultado.trajectory_start
                visualizacion.trajectory = [resultado.planned_trajectory]
                self.publicador_plan.publish(visualizacion)
                rclpy.spin_once(self, timeout_sec=0.3)
            self.get_logger().info(f'Objetivo completado. Puntos planificados: {n}')


    def main():
        # argparse permite introducir X Y Z y opciones desde ros2 run.
        parser = argparse.ArgumentParser(description='Control cartesiano XYZ de ensamblaje con MoveIt 2')
        parser.add_argument('x', type=float, help='Coordenada X en metros respecto a base_link')
        parser.add_argument('y', type=float, help='Coordenada Y en metros respecto a base_link')
        parser.add_argument('z', type=float, help='Coordenada Z en metros respecto a base_link')
        parser.add_argument('--ejecutar', action='store_true', help='Planificar Y ejecutar (por defecto: solo plan)')
        parser.add_argument('--velocidad', type=float, default=0.1, help='Factor de velocidad y aceleración (0, 1]')
        args = parser.parse_args()
        # Evita NaN, infinitos y factores de velocidad fuera de rango.
        if not all(math.isfinite(v) for v in (args.x, args.y, args.z)):
            parser.error('Las coordenadas deben ser números finitos')
        if not 0.0 < args.velocidad <= 1.0:
            parser.error('--velocidad debe estar entre 0 (excluido) y 1 (incluido)')

        # Inicia ROS, obtiene el estado actual, solicita IK y planifica/ejecuta.
        rclpy.init()
        nodo = ControlScaraXYZ()
        try:
            nodo.esperar_estado()
            print(f'Objetivo XYZ: ({args.x:.4f}, {args.y:.4f}, {args.z:.4f}) m')
            posiciones = nodo.calcular_ik(args.x, args.y, args.z)
            for nombre, valor in posiciones.items():
                print(f'  {nombre}: {valor:.5f} {"m" if nombre == "efector_joint" else "rad"}')
            nodo.mover(posiciones, ejecutar=args.ejecutar, velocidad=args.velocidad)
        except (RuntimeError, KeyboardInterrupt) as exc:
            nodo.get_logger().error(str(exc) or 'Interrumpido')
            sys.exit(1)
        finally:
            # Libera el nodo y finaliza correctamente el contexto de ROS 2.
            nodo.destroy_node()
            if rclpy.ok():
                rclpy.shutdown()


    if __name__ == '__main__':
        main()



10. Referencias
~~~~~~~~~~~~~~~~~~~~~~~~

* `MoveIt Setup Assistant (oficial) <https://moveit.picknik.ai/main/doc/examples/setup_assistant/setup_assistant_tutorial.html>`_.
* `MoveIt Quickstart in RViz <https://moveit.picknik.ai/main/doc/tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.html>`_.
* `MoveIt: URDF y SRDF <https://moveit.picknik.ai/main/doc/examples/urdf_srdf/urdf_srdf_tutorial.html>`_.
* `MoveIt: configuración de cinemática <https://moveit.picknik.ai/main/doc/examples/kinematics_configuration/kinematics_configuration_tutorial.html>`_.
* `MoveIt: configuración de controladores <https://moveit.picknik.ai/main/doc/examples/controller_configuration/controller_configuration_tutorial.html>`_.
* `ros2_control Jazzy <https://control.ros.org/jazzy/>`_.
* `Documentación oficial de colcon <https://colcon.readthedocs.io/en/main/>`_.

.. note::

   Las páginas enlazadas de MoveIt son de la documentación principal
   (``main``), que puede evolucionar respecto de la versión distribuida
   con Jazzy. La guía adopta las herramientas y el flujo efectivamente
   utilizados en este proyecto con ROS 2 Jazzy en Ubuntu 24.04.
