# Manual de uso

## Crear proyecto en eclipse

1. Clonar el proyecto mediante Git en una carpeta local [![Loader_e4a
](https://github.com/Arquisoft/Loader_e4a.git)](https://github.com/Arquisoft/Loader_e4a.git).
2. Importar el proyecto clonado a Eclipse.
3. Actualizar dependencias con Maven.

## Ejecucion

Para ejecutar la aplicacion se debe ir al directorio *ejecucion* y una vez ahi se dispondra de tres archivos .bat:

* *Help*: Para ver la ayuda de la aplicacion.
* *Info*: Para ver la informacion sobre la aplicacion.
* *Test*: Para realizar una ejecucion de la aplicacion.

Ademas para realizar una ejecucion de la aplicacion por uno mismo se debera ejecutar en la linea de comandos la siguiente instruccion:

	mvn -q exec:java -Dexec.mainClass="main.LoadAgents" -Dexec.args="Aqui iran los argumentos a usar"
	
	e.j.:mvn -q exec:java -Dexec.mainClass="main.LoadAgents" -Dexec.args="load src/test/resources/test.csv src/test/resources/test.xlsx"
