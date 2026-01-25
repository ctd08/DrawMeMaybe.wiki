# Installation und Systemvorbereitungen
## Installationsreihenfolge:
1. Ur-Treiber
2. Ros2
3. Moveit2

## UR5e
Bei diesem Projekt wurde der Robogter UR5e von UR(Universal Robots) verwendet. Um den Roboter zu bewegen werden zuerst die Treiber für den Roboter benötigt.   
Die ganze Intallationanleitung finet man auf der offiziellen Seite von UR(Universal Robots) 
[UR5e-Treiber](https://docs.universal-robots.com/Universal_Robots_ROS_Documentation/doc/ur_robot_driver/ur_robot_driver/doc/installation/installation.html "Treiber bei offiziellen Seite von UR")   
Es gibt zwei Möglichkeiten um die Treiber zu intallieren:   
### Apt-Installation (immer zu empfehlen)
```sudo apt-get install ros-${ROS_DISTRO}-ur``` (siehe offizielle Webseite von UR)
### Manuell in Ros2 bauen (nur bei sonderfällen anwenden)
(siehe: [UR5e-Treiber](https://docs.universal-robots.com/Universal_Robots_ROS_Documentation/doc/ur_robot_driver/ur_robot_driver/doc/installation/installation.html "Treiber bei offiziellen Seite von UR"))  

## Ros2
Das Ros2-Framework bzw. der 'ur-robot-driver' übernimmt die Umrechnung der Positionen bzw. Pfade  in Gelenkwinkel und Gelenkgeschwindigkeiten und schickt diese in diesem Fall über das Netzwerk an den Roboter.  
Die ganze Installationsanleitung ist auf der offiziellen Seite: [Ros2-Installation](https://docs.ros.org/en/humble/Installation.html "Installationsanleitung für Ros2") 
Da ROS oder ROS2 nur auf bestimmten System entwickelt wurde insbesondere Ubuntu haben wir uns für Ubuntu 22.4 LTS entschieden.
[Ros2-Installation für Ubuntu 22.4LTS](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html "Installationsanleitung für Ros2 auf Ubuntu 22.4 LTS")   
Unser Workspace für die die Ausführung der Ros2 nodes befindet sich in dem Ordner ```.../DrawMeMaybe/ros2_ws/``` und 
unsere Packages sind in dem Ordner ```.../DrawMeMabe/ros2_ws/src/```

Hinweis: Wir hatten es zuerst mit Python versucht und sind wegen den Kompatibiltätsproblemen mit den Python-Versionen zu dem Frontend zu C++ gewechselt.

## Moveit2
Um die Pfadplanungen für die Karikatur machen zu können wird noch das Framework Moveit2 benötigt. In diesem wird der Pfad, der aus Linien und Punkte besteht, in eine kompletten ausführbaren Pfad umgerechne und an Ros2 weitergeleitet
Die ganze Installation findet man auf der offiziellen Dokumentation:  
[Moveit2 für Ros2 Humble Ubuntu 22.4LTS](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html "Installationsanleitung für Moveit2 für Ros2 und Ubuntu 22.4 LTS")  
Es gibt zwei Methoden für die Installation:  
### Apt-Installtaion  
```sudo apt install ros-humble-moveit```  
### selber bauen  
(siehe: [Moveit2 für Ros2 Humble Ubuntu 22.4LTS](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html "Installationsanleitung für Moveit2 für Ros2 und Ubuntu 22.4 LTS"))  

# Package erstellen
Alle benötigten Nodes egal Python oder C++ sollten in dem jeweiligen Packages gespeichert sein.
## C++-Package
Die Packages können auf verschiedenste Art erstellt werden:
(siehe Ros2-Dokumentation: [Package-Dokumentation](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html "Dokumentation für die Erstellung des Packages")) 
Alle Nodes sind im Verzeichnis ```./src/``` abgespeichert  

### Ros-Befehl (Packagename und Nodename)
```ros2 pkg create --build-type ament_cmake --dependencies rclcpp --node-name my_node <package_name>```  

### Ros-Befehl (nur Package)
```ros2 pkg create --build-type ament_cmake --dependencies rclcpp <package_name>```  
und als nächstet muss in dem Ordner ```./src/``` die Node mit der Endung: '.cpp' abgelegt werden.  
Dazu muss aber die nötigen Depencies und Sichtbarkeit der Node über Ros2 -> ```ros2 run <packagename> <nodename>```  
in der Datei ```CMakeLists.txt``` hinterlegt werden.
Die Datei muss im Grundgerüst entsprechend so aussehen:
```
cmake_minimum_required(VERSION 3.8)
project(my_package)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(moveit_ros_planning_interface REQUIRED)
find_package(rclcpp REQUIRED)
find_package(tf2_geometry_msgs REQUIRED)
find_package(moveit_visual_tools REQUIRED)

add_executable(move_moveit src/move_moveit.cpp)

target_include_directories(move_moveit PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
target_compile_features(move_moveit PUBLIC c_std_99 cxx_std_17)  # Require C99 and C++17
ament_target_dependencies(
  my_node
  "moveit_ros_planning_interface"
  "rclcpp"
)


install(TARGETS move_moveit
  my_node
  DESTINATION lib/${PROJECT_NAME})

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  # the following line skips the linter which checks for copyrights
  # comment the line when a copyright and license is added to all source files
  set(ament_cmake_copyright_FOUND TRUE)
  # the following line skips cpplint (only works in a git repo)
  # comment the line when this package is in a git repo and when
  # a copyright and license is added to all source files
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
```
Dabei:
* macht 'add_executable' die neue Node in Ros2 sichtbar (muss für jede Node existieren)
* fügt mit 'find_package(<depencie> REQUIRED)...'dem Package hinzu
* legt 'ament_target_depencies' die benötigten Depencies fest (muss für jede benötigte Depencie existieren)
* setzt mit 'install(TARGETS ....' die Node ausführbar. In diesem Block muss jede Node untereinander stehen.  

## Python-Package
Alle Nodes sind in dem Ordner ```... /<paketname>/<paketname>/```abgespeichert

### Ros2-Befehl(Paketname und Nodename)
```ros2 pkg create --build-type ament_python --dependencies rclcpp --node-name my_node my_package```

### Ros2-Befehl(Paktname)
```ros2 pkg create --build-type ament_python --dependencies rclcpp <package_name>```
und als nächstet muss in dem Ordner ```./<my_package>/``` die Node mit der Endung: '.python' abgelegt werden.  
Dazu muss aber die nötigen Depencies und Sichtbarkeit der Node über Ros2 -> ```ros2 run <my_package> <my_node>```  
in der Datei ```./ros2_ws/<my_package>/setup.py``` hinterlegt werden.
Die Datei muss im Grundgerüst entsprechend so aussehen:
```
from setuptools import find_packages, setup

package_name = 'my_package'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools',
                    'svgtools',          
                      ],
    zip_safe=True,
    maintainer='drawmemaybe',
    maintainer_email='cristina.tutunariu@tha.de',
    description='TODO: Package description',
    license='TODO: License declaration',
    extras_require={
        'test': [
            'pytest',
        ],
    },
    entry_points={
        'console_scripts': [
            'my_node = my_package.my_node:main',
        ],
    },
)
```
Dabei:
* müssen die Depencies in 'install_requires=[... ' eingetragen werden
* die Node als Entry-Point in ''console_scripts': [...' eingetragen werden
# Programmierung bzw. Ansteuerung
Die Ansteuerung in moveit2 habe ich über das MoveGroup-Interface von C++ gemacht (siehe Code in .../ros2_ws/src/my_example_pkg_cpp/src/). 