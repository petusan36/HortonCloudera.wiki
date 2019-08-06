Objetivo: Con este taller se quiere demostrar la diferencia entre el sistema de archivos en la máquina y el sistema de archivos HDFS.

Para el ejercicio vamos a descargar los siguientes archivos: geolocation.csv y trucks.csv, para esto se debe abrir una terminal (_Para el acceso a la terminal o consola de comandos, se debe recordar que se puede accesar por el "Shell in a box", por un software de conexión SSH como putty_)  y ubicarse en la ruta donde queremos guardar. Una vez ubicados, se debe ejecutar la sentencia **wget** linux que permite descargar de una url los archivos antes mencionados. La sentencia queda de la siguiente manera:

`wget https://github.com/hortonworks/data-tutorials/raw/master/tutorials/hdp/manage-files-on-hdfs-via-cli-ambari-files-view/assets/drivers-datasets/geolocation.csv`

`wget https://github.com/hortonworks/data-tutorials/raw/master/tutorials/hdp/manage-files-on-hdfs-via-cli-ambari-files-view/assets/drivers-datasets/trucks.csv`

Con la instrucción anterior debió crear dos archivos en la ruta elegida, que se puede consultar con la sentencia ls

![Revisión creación ficheros en máquina virtual](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_1.PNG)

**_Es muy importante entender que los archivos se crearon en el sistema de archivos de la máquina y no de Hadoop._**

Una vez descargados los archivos y para poder asignar los privilegios que se requieren, se deben ejecutar los siguientes comandos:
1. Nos registramos con el usuario que tiene hadoop que es el `hdfs` para esto escribimos la siguiente línea en la terminal: `su hdfs` luego, similar que en la consola de comando de windows, usamos el comando para ir hasta la raíz del usuario al que se le va a asignar permisos, para dar el acceso, eso lo hacemos por medio del comando `cd`

![uso hdfs usuario y dirección a la raiz](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_2.PNG)

Como podemos observar el usuario ya no aparece como **_root_** al principio sino que aparece **_hdfs_**

Luego se deben dar los permisos al usuario sobre el directorio que queremos trabajar `hdfs dfs -chmod 777 /user`, con esto se le asignan los permisos full al usuario **hdfs** sobre el directorio **/user**, una vez asignados los permisos, se puede retornar al usuario root para continuar con los siguientes pasos, esto se puede hacer con el comando `exit`

#Creates a directory called hadoop under users
hdfs dfs -mkdir /user/hadoop

#Creates two directories geolocation.csv and trucks.csv under the directory hadoop
hdfs dfs -mkdir /user/hadoop/geolocation /user/hadoop/trucks

#Copy the geolocation.csv file to HDFS
hdfs dfs -put geolocation.csv /user/hadoop/geolocation

#Copy the trucks.csv file to HDFS
hdfs dfs -put trucks.csv /user/hadoop/trucks


#List the content of the hadoop directory
hdfs dfs -ls /user/hadoop

#List the content of the geolocation directory
hdfs dfs -ls /user/hadoop/geolocation

##List the content of the trucks directory
hdfs dfs -ls /user/hadoop/trucks

#Syntax for displaying the size of a file and directory in HDFS
hdfs dfs -du URI

#Displays the size of the directories in the hadoop directory including the geolocation.csv file
hdfs dfs -du  /user/hadoop/ /user/hadoop/geolocation/geolocation.csv


#Copying geolocation.csv into your local file system directory
hdfs dfs -get /user/hadoop/geolocation/geolocation.csv /home/