# COMANDOS USADOS EN GIT #
### git help ###
>- Muestra una lista con los comandos más utilizados en GIT.
>
### git config --global ###
>- git config --global user.name "Name Surname": para establecer nuestro nombre
>- git config --global user.email "email" : para establecer nuestro correo
>
> Solo se hace una vez
>
### git init ###
>- Comando para crear un repositorio local con GIT
>
### git add ###
>- git add . : añadimos a GIT todo lo que tenemos en la carpeta
>- git add *.txt : añadimos todos los archivos con esa extensión
>- git add READ.md : solo añadimos ese fichero
>
### git clone URL/name.git NombreProyecto ###
>- Clona un proyecto de git en la carpeta NombreProyecto.
>- Nosotros lo clonamos a partir de la URL del directorio de GitHub
>
### git commit -m "mensaje" ###
>- Hace commit de los archivos que han sido modificados y GIT los está siguiendo.
>- git commit --amend -m "nombre commit" : para cambiar el nombre al commit
> 
> ej. despues de un git add
>
### 6. git status ###
>- Nos indica el estado del repositorio
>
> ej. un archivo sale en **rojo** cuando no lo hemos añadido (git add), un archivo sale en **verde** cuando ya lo hemos añadido, un archivo **no aparece** cuando ya hemos hecho commit
>
### ls -la ###
>- Nos muestra la carpeta en la que estamos y su contenido
>

### git push origin NOMBRERAMA ###
>- Para subir la rama al GitHub (repositorio remoto)
>  
### git checkout ###
>- git checkout -b NOMBRERAMA : creamos una rama con nombre NOMBRERAMA
>- git checkout NOMBRERAMA : cambiamos la rama a NOMBRERAMA
>

### git branch ###
>- Muestra una lista de las ramas
>- git branch -d branch-name : borra la rama con nombre branch-name
>
### git pull ###
>- bajar del repositorio de GitHub y fusionar con el local
>
### git merge nombre-rama ###
>- Fusiona nustra rama con la rama nombre-rama
>
### git log ###
>- Muestra los commits que hemos hecho
>- git log --oneline : más resumido
>
### git reset ###
>- git reset --soft : se elimina el commit pero no el archivo (aparece en verde en git status)
>- git reset --mixed : se elimina el commit pero no el archivo (aparece en rojo en git status)
>- git reset --hard : se elimina el commit y el archivo (ya no aparece en la carpeta)

### pwd ###
>- Nos muestra el directorio de la carpeta en la que estamos trabajando en local
>
### nano README.md ###
>- nos abre un editor de texto
>- podemos usar diferentes extensiones (.txt)
>- Para guardar: Control+s
>- Para salir: Control+x
>
### cd ###
>- cd .. : para salir a la carpeta anterior
>- cd NombreCarpeta : para entrar en la carpeta
>
### mkdir NombreCarpeta ###
>- Crea una nueva carpeta dentro de la carpeta en la que estamos
>





