1. Git clone
Git clone es un comando para descargarte el código fuente existente desde un repositorio remoto (como Github, por ejemplo). En otras palabras, Git clone básicamente realiza una copia idéntica de la última versión de un proyecto en un repositorio y la guarda en tu ordenador.

2. Git branch
Las ramas (branch) son altamente importantes en el mundo de Git. Usando ramas, varios desarrolladores pueden trabajar en paralelo en el mismo proyecto simultáneamente. Podemos usar el comando git branch para crearlas, listarlas y eliminarlas.
git branch <nombre-de-la-rama> (creamos la rama)
git push <nombre-remoto> <nombre-rama> (subimos la rama a repositorio)
git branch (vemos las ramas existentes)
git branch -d <nombre-de-la-rama> (Borra rama )

3. Git checkout
Este es también uno de los comandos más utilizados en Git. Para trabajar en una rama, primero tienes que cambiarte a ella. Usaremos git checkout principalmente para cambiarte de una rama a otra. 
git checkout <nombre-de-la-rama>

4. Git status
El comando de git status nos da toda la información necesaria sobre la rama actual.
git status (veremos el estado, en rojo los cambios pendientes, en verde los que estan listos para subir a repositorio)

5. Git add
Cuando creamos, modificamos o eliminamos un archivo, estos cambios suceden en local y no se incluirán en el siguiente commit (a menos que cambiemos la configuración).
git add <archivo> (agrega solo el archivo que indicamos)
git add . (añade todos los archivos)

6. Git commit
Este sea quizás el comando más utilizado de Git. Una vez que se llega a cierto punto en el desarrollo, queremos guardar nuestros cambios (quizás después de una tarea o asunto específico).  
Git commit es como establecer un punto de control en el proceso de desarrollo al cual puedes volver más tarde si es necesario.
git commit -m "mensaje de confirmación"
Importante: Git commit guarda tus cambios únicamente en local.

7. Git push
Después de haber confirmado tus cambios, el siguiente paso que quieres dar es enviar tus cambios al servidor remoto. Git push envía tus commits al repositorio remoto.
git push <nombre-remoto> <nombre-de-tu-rama>
Importante: Git push solamente carga los cambios que han sido confirmados.

8. Git pull
El comando git pull se utiliza para recibir actualizaciones del repositorio remoto. Este comando es una combinación del git fetch y del git merge lo cual significa que cundo usemos el git pull recogeremos actualizaciones del repositorio remoto (git fetch) e inmediatamente aplicamos estos últimos cambios en local (git merge).
git pull <nombre-remoto>

9. Git revert
A veces, necesitaremos deshacer los cambios que hemos hecho. Hay varias maneras para deshacer nuestros cambios en local y/o en remoto (dependiendo de lo que necesitemos), pero necesitaremos utilizar cuidadosamente estos comandos para evitar borrados no deseados.
Entonces, solo necesitamos especificar el código de comprobación que encontrarás junto al commit que queremos deshacer:
git revert 3321844

10. Git merge
Cuando ya hayas completado el desarrollo de tu proyecto en tu rama y todo funcione correctamente, el último paso es fusionar la rama con su rama padre (dev o master). Esto se hace con el comando git merge.

Primero, debes cambiarte a la rama dev:
git checkout dev
Antes de fusionar, debes actualizar tu rama dev local:
git fetch
Por último, puedes fusionar tu rama de características en la rama dev:
git merge <nombre-de-la-rama>
