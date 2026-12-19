# ■ Uka3D『Miku3Day's』■

Ukagaka de escritorio con un modelo 3D de **Hatsune Miku** para [SSP](https://ssp.shillest.net/), renderizado con el modulo **Uka3D**.

**Version:** **[1.0.0]** ・ **Fecha de realizacion:** 29 de marzo de 2026

![Miku en el escritorio](docs/dances.png)

## Indice

- [Sobre este ghost](#sobre-este-ghost)
- [Caracteristicas](#caracteristicas)
- [Requisitos](#requisitos)
- [Instalacion](#instalacion)
- [Como interactuar](#como-interactuar)
- [Modelo personalizado](#modelo-personalizado)
- [Notas sobre el funcionamiento](#notas-sobre-el-funcionamiento)
- [Problemas comunes](#problemas-comunes)
- [Datos, reinicio y desinstalacion](#datos-reinicio-y-desinstalacion)
- [Cambios respecto al original](#cambios-respecto-al-original)
- [Creditos](#creditos)
- [Licencia](#licencia)
- [Descargo de responsabilidad](#descargo-de-responsabilidad)

## Sobre este ghost

Este ghost es una prueba del modulo de renderizado de shells 3D para SSP **『[Uka3D](https://seesaawiki.jp/uka3d/)（仮）β』** (Miku3Day's, Ver 0.3.0.0), el rendimiento es el esperado por una version beta.

Miku es un programa de IA desarrollado como sistema de soporte de interfaz para VOCALOID『Hatsune Miku』. El proyecto se cancelo a medio camino en el 2016 y decidi continuarlo agregando mas funciones de interaccion con bailes, sistema de afecto y logros.

## Caracteristicas

- Modelo 3D de Miku en tu escritorio, con animaciones y expresiones.
- Menu principal al hacer doble clic sobre ella.
- Reacciones distintas segun la zona del cuerpo que toques o acaricies.
- Estados de **confianza** y **actitud** que cambian con tu convivencia.
- Conversaciones aleatorias, avisos de la hora y saludos o despedidas segun el momento del dia.
- **15 logros** (no se listan aqui para no arruinar la sorpresa).
- **6 conjuntos de ropa:** Default, White, Winter, Summer, Rolling y School. y uno extra al **completar todos los logros**.
- **12 Bailes** (se pueden desactivar para que el ghost inicie mas rapido).
- Menu de depuracion con opciones adicionales.
- Soporte para modelos MMD personalizados.

## Requisitos

- Windows (SSP es una aplicacion de Windows).
- Descargar [SSP](https://ssp.shillest.net/) desde su pagina.
- 1GB de RAM, consumo entre 600-700 MB
- El puerto **9801** libre (lo usa el SSTP de Uka3D, ver [Notas sobre el funcionamiento](#notas-sobre-el-funcionamiento)).

## Instalacion

1. Instala [SSP](https://ssp.shillest.net/).
2. Descarga el archivo `.nar` desde la pagina de [Releases](**COMPLETAR: URL_DEL_REPOSITORIO**/releases).
3. Haz doble clic en el `.nar` (o arrastralo a la ventana de SSP). SSP lo importara automaticamente.

> [IMPORTANTE!]
> Con los bailes activados, el inicio tarda mas de lo normal (aproximadamente **30s a 1min**). Puedes desactivarlos en **[ Menu Debug > Desactivar bailes]**, junto con otras opciones.

## Como interactuar

- **Doble clic** sobre Miku para abrir el menu principal.
- Mueve el mouse sobre distintas partes de su cuerpo (por ejemplo la cabeza) y reaccionara de forma diferente.
- Si abusas muchas veces, se molestara. Tratala bien para ganarte su confianza.
- Desde el menu puedes ver su estado de animo, tus logros y cambiar conjuntos de ropa.

## Modelo personalizado

Puedes usar un modelo propio en formato MMD (`.pmd` o `.pmx`).

1. Copia la carpeta del modelo, junto con sus texturas, a `ghost/miku3days/shell/master/uka3d/CARPETA_MODELO/`.
2. Cambia el nombre del archivo del modelo a `miku`, por ejemplo:

   | Nombre original   | Nombre nuevo |
   | ----------------- | ------------ |
   | `cj.pmd`          | `miku.pmd`   |
   | `sonic_miku.pmd`  | `miku.pmd`   |
   | `goku.pmx`        | `miku.pmx`   |
   | `kasane_teto.pmx` | `miku.pmx`   |

3. Copia todas las animaciones `default/miku0XX.vmd` dentro de `CARPETA_MODELO/`.

> [NOTA]
> Las animaciones pueden verse deformadas si la estructura de huesos del modelo no es compatible con ellas (cadera, dedos, etc).

4. Abrir el archivo aya_bootend.dic y cambiar el valor de las variables
   - path_custom_model = "`NOMBRE_DE_LA_CARPETA`"
   - name_custom_model = "`miku.pmx`" o "`miku.pmd`"

## Notas sobre el funcionamiento

- **Escala y posicion.** Uka3D todavia no esta conectado con las funciones del shell de SSP (escala del shell, mostrar siempre al frente, etc.). Si el personaje se ve demasiado grande, cambia el valor de `camparam00.len`, en la linea 6 de `shell/master/uka3d/camera.txt`, a un valor de entre **37.0 y 40.0** aproximadamente.
- **Mostrar siempre al frente.** Activalo desde el **[Opciones > Activar enfrente]**, aparte de la opcion de SSP. No es lo mismo que la opcion de aparecer al frente al hablar.
- **No uses la recarga del ghost.** Si usas la recarga de GHOST desde la paleta de desarrollo de SSP, el renderizado de Uka3D dejara de funcionar, porque no pasa por el proceso de preparacion de Uka3D. Evitala. Si ya la usaste, reinicia el ghost desde el icono de la bandeja del sistema para volver a la normalidad.
- **Puerto 9801.** El SSTP de Uka3D solo funciona con el puerto **9801**. En entornos donde ese puerto no se puede usar, el ghost no funcionara correctamente.

## Problemas comunes

**El ghost tarda mucho en iniciar.**
Es normal con los bailes activados (30s a 1min). Desactivalos desde el menu de depuracion.

**Miku desaparecio o dejo de verse despues de recargar el ghost.**
Reinicia el ghost desde el icono de la bandeja del sistema. Evita la recarga desde la paleta de desarrollo.

**Miku se ve demasiado grande.**
Ajusta `camparam00.len` como se explica en [Notas sobre el funcionamiento](#notas-sobre-el-funcionamiento).

## Datos, reinicio y desinstalacion

- **Progreso.** Conforme avanzas desbloquearas logros para que no se sienta tan solo los cuales puedes hacer de manera opcional.
- **Reiniciar a Miku.** El menu incluye una opcion para reiniciarla la cual borra todos los logros y estadisticas
- **Desinstalar.** Elimina las carpetas `ghost/miku3days` y `balloon/miku3days_b` del directorio de SSP, o usa el administrador de ghosts de SSP.

## Cambios respecto al original

El ghost original es obra de yasi. Esta version fue traducida y modificada por RyanAg06 agregando lo siguiente:

- Traduccion al espanol.
- Sistema de actitud y confianza
- 6 Nuevos conjuntos de ropa
- 1 Atuendo especial al tener todos los logros
- 15 Logros para desbloquear
- 12 Bailes disponibles con audio y coreografia

## Creditos

| Rol                       | Persona                    | Enlaces                                                                                |
| ------------------------- | -------------------------- | -------------------------------------------------------------------------------------- |
| Autor original            | Yasi                       | [(Twitter)](https://twitter.com/yasi_naga) ・ [Pagina Web](http://www.mydimension.jp/) |
| Modificacion y traduccion | RyanAg06                   | [Pagina Web](https://mystuff-ag.vercel.app)                                            |
| Modelo MMD incluido       | Lat Miku ver. 2.31         | [DevianArt](https://www.deviantart.com/starlightglimmer1423)                           |
| Personaje                 | Crypton Future Media, Inc. | [Piapro Character License](https://piapro.jp/license/character_guideline)              |

## Licencia

Este ghost es una obra derivada del personaje『Hatsune Miku』de Crypton Future Media, Inc., creada bajo la [Licencia de Personajes Piapro](https://piapro.jp/license/character_guideline).

El modelo MMD del shell incluido es **Lat Miku Ver2.31**, de Lat. Para mas detalles, consulta `shell_readme.txt` dentro de `shell/master/uka3d`.

**Redistribucion.** Se puede redistribuir el archivo `.nar` sin alterar la composicion de archivos ni su contenido, dentro del alcance de la Licencia de Personajes Piapro y de las licencias descritas en el `readme.txt` de cada archivo incluido. Confirma cada `readme.txt`. En general, esta prohibido redistribuirlo con cambios en la composicion o el contenido. Si algo no esta claro, contacta a yasi a traves de los enlaces de la seccion [Creditos](#creditos).

**Archivos de diccionario (`.dic`, etc.).** Para usar o modificar los archivos de diccionario del ghost no es necesario mencionar a yasi como fuente de la modificacion, y en general esta permitido. Sin embargo, si se usan en un personaje que corresponda a los Personajes Piapro, se aplica la Licencia de Personajes Piapro, asi que ten cuidado. Si el resultado de la modificacion se usa en un personaje que no sea de Piapro, esa limitacion no se aplica.

## Descargo de responsabilidad

El creador del ghost no asume ninguna responsabilidad por los datos que puedan ocurrir debido al uso de este ghost o de los archivos incluidos en el.
