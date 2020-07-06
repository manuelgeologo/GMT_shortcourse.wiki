# Welcome to the GMT_shortcourse wiki!

## Navegar en el arbol de directorios

cd (change directory), pwd (print working directory)

cd (ir al directorio home)

cd ~/shortcourse (ir a la la carpeta shortcourse en /home)
 

## Examinar el directorio actual

ls (lista cada archivo y subcarpeta en la carpeta actual)

ls -1 (lista también pero con más información)

ls *.sh (lista solo los scripts bash)

ls *.pdf > plots.txt (crea un txt con los gráficos de formato PDF)

ls -t | head (muestra los 10 archivos recientes, puedens ser menos head -4)

#Crear y borrar directorios 

mkdir dir (crea una subcarpeta llamada dir en la carpeta donde estés) 

rmdir dir (borrar la subcarpeta dir en la carpeta que estés)

rm -f file (borrar el archivo file)

rm -f *.pdf (borra todos los archivos pdf de la carpeta(

rm -rf figs (borra la carpeta figs y su contenido)

## Hacer que un script sea ejecutable

chmod +x script.sh (da permiso para ejecutar el script)

### se puede correr el scrpt de diferentes manera

1. bash script.sh (lo da como argumento a bash)
2. bash -xv script.sh (lo mismo, pero imprime los comandos al correr)
3. script.sh (lo corre como un programa si lo configuras como ejecutable)
