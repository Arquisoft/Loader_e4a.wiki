# **Wiki GestUsers**

Se trata de un sistema Informático de análisis de incidencias que estará dividido en cuatro módulos:

* **Loader**: Cargará los datos de los agentes que podrán enviar incidencias al sistema. Podrá haber diferentes tipos de agentes: personas físicas, entidades, sensores, etc.
Cada tipo de usuario estará identificado por una palabra clave.

* **Agents**: Servicio Web _REST_ que permitirá consultar y
obtener información de los agentes, anteriormente citados, que participan en el sistema.

* **InciManager** Se encargará de tramitar las incidencias que serán enviadas por los agentes. Este se comunicará con _Agents_ para comprobar que los agentes dados de alta en el sistema si tienen permisos para enviar incidencias.

En este repositorio nos centraremos en el desarrollo de ambos módulos, Loader y Agents.

## Authors originales

* Daniel Alba Muñiz (UO245188)
* José Luis Bugallo González (UO244702)
* Ignacio Escribano Burgos (UO227766)
* Daniel Duque Barrientos (UO245553)
* Rubén de la Varga Cabero (UO246977)
* David Lorenzo González (UO244795)
* Martín Peláez Díaz (UO236974)
* Laura Menéndez Pérez (UO244646)
* Fernando Palazuelo Ginzo (UO244588)

## Authors modificacion

* Pablo Amorín Triana (UO237060)
* Hugo Perez Fernandez (UO250708)
* Iván Casielles Alvarez (UO251063)
* Mirza Ojeda Vieira (UO251443)
* Antonio Payá González (UO251065)
