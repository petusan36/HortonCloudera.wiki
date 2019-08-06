Objetivo: Con este taller se quiere demostrar la diferencia entre el sistema de archivos en la máquina y el sistema de archivos HDFS.

Para el ejercicio vamos a descargar los siguientes archivos: geolocation.csv y trucks.csv, para esto se debe abrir una terminal (_Para el acceso a la terminal o consola de comandos, se debe recordar que se puede accesar por el "Shell in a box", por un software de conexión SSH como putty_)  y ubicarse en la ruta donde queremos guardar. Una vez ubicados, se debe ejecutar la sentencia **wget** linux que permite descargar de una url los archivos antes mencionados. La sentencia queda de la siguiente manera:

`wget https://github.com/hortonworks/data-tutorials/raw/master/tutorials/hdp/manage-files-on-hdfs-via-cli-ambari-files-view/assets/drivers-datasets/geolocation.csv`

`wget https://github.com/hortonworks/data-tutorials/raw/master/tutorials/hdp/manage-files-on-hdfs-via-cli-ambari-files-view/assets/drivers-datasets/trucks.csv`

Con la instrucción anterior debió crear dos archivos en la ruta elegida, que se puede consultar con la sentencia `ls`

![Revisión creación ficheros en máquina virtual](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_1.PNG)

**_Es muy importante entender que los archivos se crearon en el sistema de archivos de la máquina y no de Hadoop._**

Una vez descargados los archivos y para poder asignar los privilegios que se requieren, se deben ejecutar los siguientes comandos:
1. Nos registramos con el usuario que tiene hadoop que es el `hdfs` para esto escribimos la siguiente línea en la terminal: `su hdfs` luego, similar que en la consola de comando de windows, usamos el comando para ir hasta la raíz del usuario al que se le va a asignar permisos, para dar el acceso, eso lo hacemos por medio del comando `cd`

![uso hdfs usuario y dirección a la raiz](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_2.PNG)

Como podemos observar el usuario ya no aparece como **_root_** al principio sino que aparece **_hdfs_**

Luego se deben dar los permisos al usuario sobre el directorio que queremos trabajar `hdfs dfs -chmod 777 /user`, con esto se le asignan los permisos full al usuario **hdfs** sobre el directorio **/user**, una vez asignados los permisos, se puede retornar al usuario root para continuar con los siguientes pasos, esto se puede hacer con el comando `exit`

![asignación permisos sobre directorio](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_3.PNG)

Lo siguiente a realizar es crear una serie de directorios en los que se van a guardar los archivos que están en la máquina, dentro del **sistema de archivos distribuidos de Hadoop (HDFS)**, para esto, vamos a crear primero el directorio raíz que va a contener otras dos carpetas en las que se van a guardar los archivos, en la terminal escribimos el siguiente comando `hdfs dfs -mkdir /user/hadoop`, luego vamos a crear los otros dos directorios: `hdfs dfs -mkdir /user/hadoop/geolocation /user/hadoop/trucks`, _"Notese que siempre estamos escribiendo la ruta completa donde se están aplicando los cambios para el comando"_. 

![Creación carpetas en hdfs](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_4.PNG)

Una vez creadas las carpetas vamos a mover los archivos a cada una de las carpetas usando el comando `put` escribimos las siguientes líneas para cada una de las carpetas, geolocation: `hdfs dfs -put geolocation.csv /user/hadoop/geolocation`, trucks: `hdfs dfs -put trucks.csv /user/hadoop/trucks`. Validamos la creación con el comando `hdfs dfs -ls /user/hadoop/geolocation /user/hadoop/trucks`

![Copiado de archivos a HDFS](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_5.PNG)

De igual manera con el comando `get` podemos enviar archivos al sistema de archivos de la máquina virtual, desde **HDFS**, usando el siguiente comando `hdfs dfs -get /user/hadoop/geolocation/geolocation.csv /home/`, para validar el copiado lo podemos hacer por medio del comando `ls /home`

![Copiado hacia de HDFS a la máquina](https://github.com/petusan36/HortonCloudera/blob/master/Imagenes/Taller%201/hdp_t1_6.PNG)

De lo anterior podemos concluir que, aunque estamos trabajando sobre una máquina se pueden tener distribuciones diferentes para los sistemas de archivos, en este caso **_HDFS vs sistema de archivos de la máquina( ext2, ext3, FAT, FAT32, etc)_** y es necesario identificar cuando se trabaja con uno y cuando con otro.