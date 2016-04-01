#Comentarios
En el archivo /index.php se define el ambiente de desarrollo
En el archivo /application/controllers/Main.php es necesario cambiar el destinatario de los correos de los recordatorios ya que ppor motivos de pruebas y testeo se usa el propio de la empresa al igual que en /application/controllers/Requisicion.php y /application/controllers/Servicio.php
La base de datos advanzer_ch_pruebas es la que se usa de pruebas y va ligada al puerto 5000; es necesario establecerlo en /application/config/database.php y para test y desarrollo monté un servidor en mi máquina local

Se generan backups de martes a sábado de los cambios realizados el día anterior y se guardan en /opt/rh/backups

El branch test es el actualizado en el puerto 5000 (apache_dir/pruebas/advanzer)

El branch master es el actualizado en el puerto 3000 (apache_dir/advanzer)