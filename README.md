# ■ Uka3D Miku3Day's』
## Fecha: 2026/03/29

## ■ Resumen
Este ghost es un ghost de prueba para el modulo de renderizado de shell 3D dedicado a SSP 『Uka3D（仮）β』.
El rendimiento del ghost es como se esperaba.

## ■ Notas sobre el funcionamiento
Actualmente, Uka3D no esta interconectado con las funciones principales del SSP relacionadas con el shell (escala del shell, siempre mostrar al frente, etc.).
Si el tamaao del personaje es demasiado grande, cambiar el valor de camparam00.len en la linea 6 de shell/uka3d/camera.txt
a alrededor de 37.0～40.0 podria hacerte feliz.

Para mostrar siempre al frente, configura "mostrar al frente" desde el menu principal del ghost > Configuracion de visualizacion del ghost,
por separado del lado SSP. (No corresponde a la configuracion de aparecer al frente al hablar).

Ademas, si usas la funcion de recarga de GHOST desde la paleta de desarrollo de SSP, el renderizado de Uka3D dejara de funcionar.
Por favor, evita usarla en principio. (Ocurre porque no pasa por el proceso de preparacion de Uka3D).
Si la usaste, reinicia el GHOST desde el icono de tareas para volver a la normalidad.

Actualmente, el SSTP de Uka3D solo corresponde al puerto 9801. En entornos donde no se puede usar el puerto 9801,
no funcionara correctamente, asi que ten cuidado.


## ■ Licencia
Este ghost es una obra derivada del personaje 『Hatsune Miku』 de Crypton Future Media, Inc.,
creado bajo la Licencia de Personajes Piapro [aqui](http://piapro.jp/license/character_guideline).

El modelo MMD para el shell incluido usa Lat Miku Ver2.31 hecho por Lat.
Para mas detalles, consulta shell_readme.txt dentro de miku3days/shell/uka3d.

La redistribucion sin alterar la composicion de archivos y el contenido dentro del archivo nar es posible
dentro del alcance de la Licencia de Personajes Piapro mencionada anteriormente y las licencias descritas en cada readme.txt de los archivos incluidos.
Asegurate de confirmar cada readme.txt.
En casos que involucren cambios en la composicion o contenido, esta prohibido en principio. Si no esta claro, contacta a yasi por los medios de contacto a continuacion.

Para el uso y modificacion de archivos de diccionario del ghost (dic, etc.), no es necesario mencionar el nombre de yasi como fuente de modificacion,
y en principio esta OK, pero si se usa en personajes que corresponden a Personajes Piapro,
corresponde a la Licencia de Personajes Piapro, asi que ten cuidado.
Si como resultado de la modificacion se usa en personajes que no son Personajes Piapro, no se aplica esa limitacion.


## ■ Descargo de responsabilidad
El creador del ghost no asume ninguna responsabilidad por datos que ocurran debido al uso de este ghost y los archivos incluidos en el ghost.

## Creador del ghost・Distribuidor
- yasi(twitter:@yasi_naga)
[Pagina](http://www.mydimension.jp/)
- Modificado y traducido por RyanAg06
[Pagina](https://mystuff-ag.vercel.app)