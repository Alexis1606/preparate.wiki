# **Boceto BI:**
Para el desarrollo del reporte se ocupa la herramienta de Power BI Desktop (https://powerbi.microsoft.com/es-es/desktop/ ).

Para la publicación de reporte en internet se ocupa el servicio de Power BI proporcionado por Microsoft con una cuenta de Office 365 y una licencia Free del mismo servicio.

La conexión del Power BI Desktop a una Base de Datos SQL es de manera nativa por lo cual hace más sencilla la vinculación.

# Funcionamiento de Power BI
Con Power BI Desktop, puede conectarse a datos (que normalmente son varios orígenes de datos), dar forma a dichos datos (con las consultas que crean modelos de datos precisos y convincentes) y usar modelos para crear informes (que otros pueden aprovechar, compartir y usar como punto de partida).

Una vez que haya completado los pasos (conectarse a datos, darles forma, crear el informe) satisfactoriamente, puede guardar el trabajo en el formato de archivos de Power BI Desktop, que es la extensión .pbix. Los archivos de Power BI Desktop se pueden compartir como cualquier otro archivo, pero la forma más contundente de hacerlo es cargarlos (compartirlos) en el servicio Power BI.

Power BI Desktop centraliza, simplifica y agiliza lo que de otro modo podría ser un proceso de diseño y creación de repositorios e informes de inteligencia empresarial disperso, arduo y desconectado.
 
# Servidor en la nube:
Para el desarrollo de la Aplicación se usó como proveedor de servicios AWS ec2 (https://aws.amazon.com/es/ec2/).

Funcionalidad de Amazon EC2
Amazon EC2 presenta un auténtico entorno virtual de cómputo que permite utilizar interfaces de servicios web para lanzar instancias con distintos sistemas operativos, cargarlas con su entorno de aplicaciones personalizado, administrar sus permisos de acceso a la red y ejecutar su imagen utilizando los sistemas que desee.

Para utilizar Amazon EC2, simplemente necesita:
Seleccionar una imagen de máquina de Amazon (AMI) de plantilla preconfigurada para que entre en funcionamiento de inmediato. O bien crear una AMI que contenga sus aplicaciones, bibliotecas, datos y valores de configuración asociados.
Configure la seguridad y el acceso a red en su instancia de Amazon EC2.
Seleccione los tipos de instancia que desee y, a continuación, inicie, finalice y monitorice tantas instancias de su AMI como sea necesario, a través de las API de servicio web o la variedad de herramientas de administración proporcionadas.
Determine si desea una ejecución en varias localizaciones, utilizar puntos de enlace de IP estática o adjuntar almacenamiento de bloques continuo a sus instancias.
Pague sólo por los recursos que realmente consuma, como las horas de uso de instancias o la transferencia de datos.
 
# Servidor Base de datos:
ara el desarrollo de la base de datos se usó como proveedor de servicios AWS RDS(https://aws.amazon.com/es/rds/)
Características clave de Amazon RDS
Algunas de las características que se enumeran a continuación son específicas de ciertos motores de base de datos de Amazon RDS. Consulte la página de información de cada motor para obtener los detalles específicos.

Menor carga administrativa

Facilidad de uso
Puede utilizar la consola de administración de AWS, la interfaz de línea de comandos de AWS RDS o sencillas llamadas al API para obtener acceso a las capacidades de una base de datos relacional lista para la producción en cuestión de minutos.

Las instancias de base de datos de Amazon RDS están preconfiguradas con los parámetros y ajustes adecuados para el motor y la clase que haya seleccionado. Puede lanzar una instancia de base de datos y conectar su aplicación en cuestión de minutos. Los grupos de parámetros de base de datos ofrecen un control minucioso de la base de datos y la posibilidad de ajustarla.

Monitorización y métricas
Amazon RDS ofrece métricas de Amazon CloudWatch para las instancias de base de datos sin cargo adicional. Puede utilizar la consola de administración de AWS para ver métricas operativas clave, incluidos el uso de la potencia de cómputo, la capacidad de memoria y de almacenamiento, la actividad de E/S y las conexiones de instancias de bases de datos. RDS también proporciona monitorización mejorada, que proporciona acceso a más de 50 métricas de CPU, memoria, sistema de archivos y E/S de disco.

Parches de software automáticos
Amazon RDS garantizará que el software de base de datos relacional de sus implementaciones permanezca actualizado con los últimos parches. Tiene la opción de controlar si se deben aplicar parches a su instancia de base de datos o no, y el momento en que se deben aplicar.

Desempeño

Almacenamiento de uso general (SSD)
El almacenamiento de uso general de Amazon RDS es una opción de almacenamiento en SSD que ofrece una base constante de 3 IOPS por GB provisionado y la posibilidad de alcanzar ráfagas de hasta 3 000 IOPS. Este tipo de almacenamiento es apto para una amplia gama de cargas de trabajo de base de datos.

Almacenamiento de IOPS provisionadas (SSD)
La opción de almacenamiento de IOPS provisionadas en SSD de Amazon RDS está diseñada para proporcionar un desempeño de entrada y salida rápido, predecible y consistente. Debe especificar una tasa de IOPS al crear una instancia de base de datos y Amazon RDS aprovisionará esa tasa de IOPS durante todo el ciclo de vida de la instancia de base de datos. Este tipo de almacenamiento está optimizado para cargas de trabajo de base de datos transaccionales con uso intensivo de operaciones de E/S (OLTP). Puede aprovisionar hasta 30 000 IOPS por instancia de base de datos, aunque las IOPS obtenidas en realidad pueden variar dependiendo de la carga de trabajo de la base de datos, el tipo de instancia y el motor de base de datos elegido.

Escalabilidad

Escalado automático con tan solo pulsar un botón
Puede escalar los recursos informáticos y de memoria para ampliar o reducir la implementación, hasta un máximo de 32 vCPU y 244 GiB de RAM. Las operaciones de escalado de los recursos informáticos normalmente se llevan a cabo en cuestión de unos minutos.

Escalado del almacenamiento sencillo
Según aumenten sus requisitos, puede aprovisionar almacenamiento adicional. El motor de Amazon Aurora incrementa automáticamente el tamaño del volumen de la base de datos a medida que crecen sus necesidades de almacenamiento de la base de datos, hasta un máximo de 64 TB o la cantidad máxima que establezca. Los motores MySQL, MariaDB, Oracle y PostgreSQL le permiten aprovisionar hasta 6 TB de almacenamiento en el momento sin tiempo de inactividad.

Disponibilidad y durabilidad

Backups automatizados
Activada de forma predeterminada, la función de backup automatizada de Amazon RDS permite la recuperación a un momento dado de su instancia de base de datos. Amazon RDS realizará un backup de sus logs de base de datos y de transacciones y los almacenará durante un periodo de retención que puede especificar el usuario. Esto le permitirá restablecer la instancia de base de datos a cualquier segundo dentro de su periodo de retención, hasta los últimos cinco minutos. El periodo de retención de backup automático se puede configurar hasta un máximo de 35 días.

Snapshots de base de datos
Las instantáneas de base de datos son backups que inicia el usuario de la instancia almacenada en Amazon S3, que se conservará hasta que se eliminen explícitamente. Puede crear una nueva instancia a partir de instantáneas de base de datos cuando lo desee. Aunque los snapshots de base de datos hacen las veces de backups completos, solo se le factura el uso de almacenamiento incremental.

Despliegues Multi-AZ
Los despliegues Multi-AZ de Amazon RDS ofrecen una mejora de la disponibilidad y la durabilidad de las instancias de base de datos, lo que las hace idóneas para las cargas de trabajo de bases de datos de producción. Cuando aprovisiona una instancia de base de datos Multi-AZ, Amazon RDS replica los datos de forma sincrónica en una instancia en espera de una zona de disponibilidad (AZ) diferente.
Sustitución de host automática
Amazon RDS sustituye automáticamente la instancia de informática de la implementación en caso de error del hardware.

Seguridad

Cifrado de datos en tránsito y en reposo
Amazon RDS le permite cifrar sus bases de datos mediante las claves que administra a través del AWS Key Management Service (KMS). En una instancia de base de datos que se ejecute con cifrado de Amazon RDS, los datos almacenados en reposo en el almacenamiento subyacente están cifrados, al igual que sus backups automatizados, las réplicas de lectura y las snapshots.

Amazon RDS soporta el cifrado de datos transparente en SQL Server y Oracle. El cifrado de datos transparente en Oracle está integrado con AWS CloudHSM, lo que permite generar, almacenar y administrar de forma segura sus claves criptográficas en aparatos de módulo de seguridad de hardware (HSM) de un solo usuario dentro de la nube de AWS.

Amazon RDS soporta el uso de SSL para proteger los datos en tránsito. 

Aislamiento de red
AWS recomienda ejecutar las instancias de base de datos en Amazon VPC, lo que le permite aislar la base de datos en su propia red virtual y conectarse a su infraestructura de TI on-premise usando VPN IPsec cifradas estándar del sector. Puede configurar los ajustes del firewall y controlar el acceso de red a las instancias de la base de datos. 

Permisos a nivel de recursos
Amazon RDS se integra con AWS Identity and Access Management (IAM) y le ofrece la posibilidad de controlar las acciones que los usuarios y grupos de AWS IAM pueden realizar en recursos específicos de Amazon RDS, desde instancias de base de datos hasta instantáneas, grupos de parámetros y grupos de opciones. 
Además, puede etiquetar los recursos de Amazon RDS y controlar las acciones que pueden realizar los usuarios y grupos de IAM en grupos de recursos que tengan la misma etiqueta y valor asociado. Por ejemplo, puede configurar las reglas de IAM para garantizar que los desarrolladores puedan modificar las instancias de base de datos de “Desarrollo”, pero de tal manera que solo los administradores de la base de datos puedan modificar las instancias de base de datos de “Producción”.

Manejabilidad

Monitorización y métricas
Amazon RDS ofrece métricas de Amazon CloudWatch para las instancias de base de datos sin cargo adicional. Puede usar la consola de administración de AWS para ver más de 40 métricas operativas clave de las instancias de base de datos, incluidos el uso de la capacidad de cómputo, de memoria y de almacenamiento, el desempeño de las consultas, el índice de aciertos de caché y las conexiones activas.

Notificaciones de eventos
Amazon RDS puede notificarle eventos de la base de datos por email o SMS a través de Amazon SNS. Puede utilizar la consola de administración de AWS o las API de Amazon RDS para suscribirse a más de 40 eventos de base de datos diferentes asociados a las instancias de bases de datos. 

Gobernanza de la configuración
Amazon RDS se integra con AWS Config para respaldar la conformidad y mejorar la seguridad al registrar y auditar los cambios en la configuración de su instancia de base de datos, incluidos grupos de parámetros, grupos de subred, snapshots, grupos de seguridad y suscripciones a eventos.

Rentabilidad

Pague sólo por lo que utilice.
Con Amazon RDS no existen los compromisos iniciales, sino que simplemente se paga una cuota mensual por cada instancia de base de datos lanzada. Además, cuando acabe de utilizar una instancia de base de datos, puede eliminarla fácilmente. Para obtener más detalles, consulte la página de precios de Amazon RDS.

Instancias reservadas
Las instancias reservadas de Amazon RDS ofrecen la opción de reservar una instancia de base de datos durante un periodo de un año o tres años y obtener a cambio un descuento significativo, en comparación con los precios de las instancias bajo demanda, para la instancia de base de datos.
 

