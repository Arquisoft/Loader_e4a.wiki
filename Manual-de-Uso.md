# Manual de uso

## Crear proyecto en eclipse

1. Clonar el proyecto mediante Git en una carpeta local [InciDashboard_e4a](https://github.com/Arquisoft/InciDashboard_e4a.git).
2. Importar el proyecto clonado a Eclipse.
3. Actualizar dependencias con Maven.

### Ejecucion

1. Arrancar HSQLDB
   * Para ello, acceder a la carpeta data/hsqldb/bin y lanzar el runServer.bat (o runServer.sh en caso de Linux/Mac).
2. Tener Apache Kafka. 
   * Instrucciones de instalación y despliegue en https://kafka.apache.org/quickstart.
2. Arrancar Apache Zookeeper desde directorio de Apache-kafka:
   * Mac/Linux: ``bin/zookeeper-server-start.sh config/zookeeper.properties``
   * Windows: ``bin\windows\zookeeper-server-start.bat config\zookeeper.properties``
3. Arrancar Apache Kafka desde directorio de Apache-kafka:
   * Mac/Linux: ``bin/kafka-server-start.sh config/server.properties``
   * Windows: ``bin\windows\kafka-server-start.bat config\server.properties``
4. Para arrancarlo todo y que funcione, se debe ejecutar el siguiente comando, estando situado en la carpeta InciDashboard_e4a:
``mvn spring-boot:run``
5. Para lanzar incidencias: En windows: bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic incidencia

``
{ "agent":{ 
		"username": "xxxxx",
		"password": "xxxxx",
		"kind": "xxxx"
	},
	"inciName": "xxxxx",
	"location":{	
		"lat": "xxxxx",
		"lon": "xxxxx"
	},
	"tags": "xxxxx",
	"moreInfo": "xxxxx",
	"properties":{
		"propiedad1": "xxxx",
		"propiedad2": "xxxx",
	}
}
``