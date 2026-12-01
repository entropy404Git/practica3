# https://github.com/entropy404Git/practicas1_2.git


# ITMA 2

# Práctica 3. Git y GitHub U4

**Alumno:** Napoles Sanchez Jose Eduardo
**Materia:** Fundamentos de Ingeniería de Software
**Unidad:** 4
**Práctica:** 3
**PROFESOR** Diego Alberto Bollas Paredes

## Introducción


En esta práctica trabajé con diferentes herramientas y comandos de Git y GitHub para reforzar los conocimientos adquiridos en las prácticas anteriores. Realicé ejercicios de Git Stash, resolución de conflictos, colaboración entre repositorios, Fork, Pull Requests y etiquetas. También desarrollé un ejercicio final en el que apliqué estos procedimientos para organizar y administrar los cambios de un proyecto.

## Desarrollo


### Actividad 1. Stash

####  Actualizar el repositorio local

Primero, ingresé al repositorio `practica-git` y cambié a la rama principal `master`. Posteriormente, ejecuté `git pull` para obtener los últimos cambios del repositorio remoto.

```bash
cd ~/practica-git
git switch master
git pull
git status
```

La terminal confirmó que la rama `master` estaba actualizada con `origin/master`.

Al ejecutar `git status`, Git identificó un archivo sin seguimiento llamado `REV_Practica_1REVISION`. Este archivo se mantuvo sin modificaciones y no se agregó al control de versiones durante este paso.

![Paso 1. Actualización del repositorio](imagenes/01_actualizacion_repositorio.png)

####  Empezar un cambio sin terminarlo

Para simular un trabajo que todavía no está terminado, agregué una nueva tarea al archivo `pendientes.md` mediante el siguiente comando:

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
```

Posteriormente, ejecuté `git status` para comprobar los cambios realizados.

Git identificó `pendientes.md` como un archivo modificado que todavía no ha sido agregado al área de preparación (*staging area*). Esto permitirá guardar temporalmente el cambio utilizando `git stash` en el siguiente paso.

![Paso 2. Empezar un cambio sin terminarlo](imagenes/02_cambio_sin_terminar.png)


####  Guardar los cambios temporalmente con Git Stash

Para guardar temporalmente el cambio realizado en `pendientes.md`, utilicé el comando `git stash push` con el parámetro `-m` para asignarle una descripción al almacenamiento temporal.

```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

La terminal confirmó que los cambios del directorio de trabajo y del área de preparación fueron guardados correctamente con el mensaje `borrador de tareas`.

Al ejecutar `git status`, Git indicó que no había cambios pendientes en el directorio de trabajo. El archivo sin seguimiento `REV_Practica_1REVISION` permaneció sin modificaciones.

Finalmente, `git stash list` permitió consultar los cambios almacenados temporalmente.



![Paso 3. Guardar los cambios temporalmente con Git Stash](imagenes/03_guardar_cambios_stash.png)


**Comprobación de los cambios almacenados**

Para verificar que el borrador se guardó correctamente, ejecuté el comando `git stash list`, que permite consultar los cambios almacenados temporalmente.

```bash
git stash list
```

La terminal mostró dos elementos:

- `stash@{0}: On master: borrador de tareas`
- `stash@{1}: On master: Guardar documentacion de la practica`

El primer elemento corresponde al borrador creado durante esta actividad. El segundo corresponde a un almacenamiento temporal que ya existía anteriormente.

Esto confirma que el borrador de la tarea quedó guardado en la lista de Stash.



![Comprobación de los cambios almacenados con git stash list](imagenes/04_comprobacion_stash_list.png)




####  Atender la urgencia

Después de guardar temporalmente el borrador con `git stash`, surgió la necesidad de realizar un cambio urgente en el archivo `README.md`.

Para atenderlo sin perder el trabajo almacenado, creé una nueva rama llamada `corrige-readme`:

```bash
git switch -c corrige-readme
```

Posteriormente, agregué el texto `Autor: TU NOMBRE` al archivo `README.md`:

```bash
echo "Autor: TU NOMBRE" >> README.md
```

Agregué el archivo al área de preparación y registré los cambios mediante un commit:

```bash
git add README.md
git commit -m "Agrega autor al README"
```

Una vez terminado el cambio, regresé a la rama principal `master` y fusioné la rama `corrige-readme`:

```bash
git switch master
git merge corrige-readme
```

La terminal confirmó que la fusión se realizó correctamente mediante un avance rápido (*Fast-forward*), incorporando la modificación de `README.md` a la rama `master`.



![Paso 4. Atender la urgencia mediante una rama y merge](imagenes/05_atender_urgencia.png)




####  Recuperar el borrador

Después de realizar el cambio urgente en `README.md`, recuperé el trabajo que había guardado temporalmente utilizando el comando `git stash pop`.

```bash
git stash pop
git status
cat pendientes.md
```

La terminal confirmó que los cambios almacenados fueron recuperados correctamente. Al consultar el contenido de `pendientes.md`, comprobé que la tarea `Tarea a medias (borrador)` volvió a aparecer.

El comando `git stash pop` también eliminó el elemento recuperado de la lista de almacenamiento temporal.



![Paso 5. Recuperar el borrador con git stash pop](imagenes/06_recuperar_borrador.png)





# Actividad 2. Resolución de conflictos

####  Crear dos ramas que parten del mismo punto

Primero, cambié a la rama principal `master` y creé una nueva rama llamada `version-a`.

```bash
git switch master
git switch -c version-a
```

Posteriormente, modifiqué la primera línea del archivo `pendientes.md` para establecer el título correspondiente a la versión A. Después, agregué el archivo al área de preparación y registré los cambios mediante un commit.

```bash
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"
```

A continuación, regresé a `master` y creé una segunda rama llamada `version-b`, partiendo del mismo punto inicial.

```bash
git switch master
git switch -c version-b
```

En esta segunda rama modifiqué nuevamente la primera línea de `pendientes.md`, utilizando un título diferente. Finalmente, agregué el archivo y registré los cambios.

```bash
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```

De esta manera, ambas ramas contienen modificaciones diferentes en la misma línea del mismo archivo. Esta situación permitirá provocar un conflicto durante la fusión.



![Paso 1. Crear dos ramas que parten del mismo punto](imagenes/07_creacion_ramas_version_a_version_b.png)




####  Fusionar la primera rama 

Primero, cambié a la rama principal `master` y ejecuté la fusión de la rama `version-a`.

```bash
git switch master
git merge version-a
```

Git realizó la fusión correctamente mediante un avance rápido (*Fast-forward*), incorporando los cambios de `version-a` al archivo `pendientes.md` de la rama principal.

La operación modificó una línea del archivo, sin generar conflictos.



![Paso 2. Fusionar la primera rama mediante Fast-forward](imagenes/08_fusion_version_a.png)



####  Provocar un conflicto de fusión

Después de integrar la rama `version-a` en `master`, intenté fusionar la segunda rama utilizando el siguiente comando:

```bash
git merge version-b
```

Git detectó que el archivo `pendientes.md` había sido modificado en la misma línea por ambas ramas. Debido a que los cambios eran diferentes, no pudo realizar la fusión automáticamente.

La terminal mostró un mensaje de conflicto de contenido (CONFLICT), indicando que era necesario resolverlo manualmente antes de completar la fusión.



![Paso 3. Conflicto de fusión entre version-a y version-b](imagenes/09_conflicto_fusion_version_b.png)






####  Entender las marcas del conflicto

Para identificar el conflicto generado durante la fusión, ejecuté los comandos `git status` y `cat pendientes.md`.

```bash
git status
cat pendientes.md
```

El comando `git status` indicó que existían rutas no fusionadas y que el archivo `pendientes.md` tenía modificaciones en ambas ramas.

Al consultar su contenido, identifiqué las siguientes marcas de conflicto:

- `<<<<<<< HEAD`: indica el inicio de la versión actual de `master`, correspondiente a la versión A.
- `=======`: separa las dos versiones en conflicto.
- `>>>>>>> version-b`: indica el final de la versión entrante, correspondiente a la versión B.

Estas marcas permiten identificar las modificaciones realizadas por cada rama y determinar qué contenido se conservará al resolver el conflicto.


![Paso 4. Identificar las marcas del conflicto de fusión](imagenes/10_identificacion_marcas_conflicto.png)




####  Resolver el conflicto

Abrí el archivo `pendientes.md` en el editor de texto y revisé las modificaciones realizadas por ambas ramas.

Para resolver el conflicto, decidí conservar un título único:

```text
# Lista de pendientes del proyecto
```

Eliminé las tres marcas de conflicto (`<<<<<<<`, `=======` y `>>>>>>>`) y mantuve las tareas existentes en el archivo.

Finalmente, guardé los cambios utilizando `Ctrl + S`.



![Paso 5. Resolución del conflicto en pendientes.md](imagenes/11_resolucion_conflicto.png)



####  Finalizar la fusión

Una vez resuelto el conflicto en `pendientes.md`, agregué el archivo al área de preparación y registré la resolución mediante un commit.

```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
```

El commit generado fue `849f0f6`, con el mensaje `Resuelve conflicto de título en pendientes`. El historial gráfico permitió comprobar la integración de los cambios realizados en las ramas `version-a` y `version-b`.

Posteriormente, eliminé las ramas auxiliares y ejecuté `git push` para publicar los cambios.

```bash
git branch -d version-a version-b
git push
```



![Paso 6. Finalizar la fusión y publicar los cambios](imagenes/12_finalizacion_fusion.png)

**Comprobación final del conflicto**

Para verificar que la resolución se había completado correctamente, ejecuté los siguientes comandos:

```bash
grep -r "<<<<<<<" .
git status
```

El comando `grep` no devolvió resultados, lo que indica que no se encontraron marcas de conflicto en los archivos examinados.

Por su parte, `git status` confirmó que me encontraba en la rama `master` y que el árbol de trabajo estaba limpio, sin cambios pendientes de confirmar.



![Comprobación del estado limpio del repositorio](imagenes/13_comprobacion_estado_limpio.png)






####  Clonar una segunda copia

Para simular la colaboración entre dos personas, cloné el repositorio de la Práctica 3 en una segunda carpeta llamada `practica3-compañera`.

Ejecuté los siguientes comandos:

```bash
cd ~
git clone git@github.com:entropy404Git/practica3.git practica3-companera
cd ~/practica3-companera
git status
```

Git descargó correctamente los archivos y el historial del repositorio. Finalmente, comprobé que la segunda copia se encontraba en la rama `main`, actualizada con `origin/main` y sin cambios pendientes.



![Paso 1. Clonar una segunda copia del repositorio](imagenes/14_clon_segunda_copia.png)



####  La compañera hace un cambio y lo sube

Desde la segunda copia del repositorio, simulé que una compañera agregaba una nueva tarea al archivo `pendientes.md`.

Ejecuté los siguientes comandos:

```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```

Git registró el cambio mediante el commit `c548058` y posteriormente lo publicó correctamente en GitHub, actualizando la rama `main`.

![Paso 2. La compañera agrega una tarea y publica los cambios](imagenes/15_companera_publica_cambios.png)



#### Ver los cambios del repositorio remoto

Ejecuté `git fetch` para consultar los cambios publicados en el repositorio remoto sin modificar los archivos de mi copia local.

Posteriormente, utilicé `git log --oneline main..origin/main` para identificar los commits que están en el repositorio remoto, pero que todavía no aparecen en mi rama local.

```bash
git fetch
git log --oneline main..origin/main
```

El resultado mostró el commit `c548058`, correspondiente al cambio realizado por la compañera: "Compañera: agrega tarea de documentación".

Esto permitió comprobar que el cambio ya estaba disponible en GitHub, aunque todavía no se había incorporado a mi copia principal.



![Paso 4. Consultar cambios del repositorio remoto](imagenes/14_comprobar_cambios_remotos.png)


####  Traer los cambios del repositorio remoto

Después de comprobar los cambios disponibles en el repositorio remoto, ejecuté `git pull` para incorporarlos a mi copia principal.

```bash
git pull
cat pendientes.md
```

Git realizó una fusión automática mediante `Fast-forward` e incorporó el archivo `pendientes.md`.

Finalmente, utilicé `cat pendientes.md` para comprobar que el contenido recibido era correcto. El archivo mostró la tarea agregada por la compañera: "Revisar documentación de GitHub".



![Paso 5. Incorporar y comprobar los cambios recibidos](imagenes/15_integracion_cambios_remotos.png)



####  Un `push` rechazado

Primero, desde la segunda copia del repositorio, la compañera agregó una nueva tarea al archivo `pendientes.md`.

Ejecuté los siguientes comandos:

```bash
git add pendientes.md
git commit -m "Compañera: tarea 2"
git push
```

Git registró el cambio mediante el commit `748fc0` y lo publicó correctamente en la rama `main` del repositorio remoto.



![Paso 6. La compañera publica su segundo cambio](imagenes/16_segundo_cambio_companera.png)




La compañera publicó un segundo cambio en el repositorio remoto. Posteriormente, desde mi copia principal, agregué una tarea diferente y creé mi propio commit sin descargar previamente los cambios remotos.

Ejecuté:

```bash
git add pendientes.md
git commit -m "Agrega mi tarea 2"
git push
```

Al intentar publicar los cambios, Git rechazó el `push` mediante el error `non-fast-forward`, debido a que la rama remota contenía un commit que todavía no estaba integrado en mi copia local.

Este comportamiento evita sobrescribir los cambios publicados por otra persona y permite conservar el trabajo de ambos colaboradores.


![Paso 6. Git rechaza el push por existir cambios remotos](imagenes/17_push_rechazado.png)



##### Resolución del conflicto

Al ejecutar `git pull --no-rebase`, Git detectó modificaciones simultáneas en el archivo `pendientes.md`, por lo que fue necesario resolver el conflicto manualmente.

Abrí el archivo con el editor Nano y conservé las tareas de ambos colaboradores, eliminando las marcas de conflicto.

El contenido final quedó de la siguiente manera:

```text
- Revisar documentación de GitHub
- Tarea mía 2
- Tarea de la compañera 2
```

Después guardé los cambios y preparé el archivo para registrar la resolución.

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

Con esto se integraron las modificaciones de ambos colaboradores en la rama `main`.

#### Punto de control C. Comprobación de la colaboración

Finalmente, comprobé el resultado de la colaboración entre las dos copias del repositorio.

Ejecuté los comandos:

```bash
git status
cat pendientes.md
git log --oneline --graph -6
```

El archivo `pendientes.md` conservó las tareas de ambos colaboradores. Además, el historial permitió identificar los commits realizados desde las dos copias y el commit utilizado para resolver el conflicto.

El resultado demuestra que los cambios de ambos colaboradores fueron integrados y publicados correctamente en GitHub.

![Punto de control C. Historial y comprobación de las tareas](imagenes/19_punto_control_C.png)



### Parte D. Fork y Pull Request

#### Hacer el Fork

Ingresé al repositorio de prueba `octocat/Spoon-Knife` y utilicé la opción **Fork** para crear una copia independiente dentro de mi cuenta personal de GitHub.

Configuré el propietario como `entropy404Git` y conservé el nombre original `Spoon-Knife`.

GitHub creó una copia del repositorio en mi cuenta, permitiéndome trabajar sobre ella sin modificar directamente el proyecto original.



![Paso 1. Creación del Fork](imagenes/20_fork_repositorio.png)



####  Clonar mi Fork

Después de crear el Fork en GitHub, abrí la terminal de Pop!_OS y me situé en mi directorio personal.

Ejecuté el siguiente comando para clonar mi repositorio:

```bash
git clone git@github.com:entropy404Git/Spoon-Knife.git
```

Git descargó los archivos y el historial del repositorio en una carpeta llamada `Spoon-Knife`.

La clonación finalizó correctamente, como se muestra en la evidencia.


![Paso 2. Clonación del Fork](imagenes/21_clonacion_fork.png)



####  Conectar el repositorio original como upstream

Configuré el repositorio original de Octocat como un segundo remoto llamado `upstream`, mediante el comando:

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
```

Posteriormente, ejecuté `git remote -v` para comprobar la configuración.

El resultado mostró dos remotos:

- `origin`: apunta a mi Fork personal.
- `upstream`: apunta al repositorio original de Octocat.

Esta configuración permite trabajar desde mi propia copia y consultar los cambios del proyecto original.


![Paso 3. Configuración de remotos](imagenes/22_configuracion_upstream.png)




####  Crear una rama y hacer mi aporte

Creé una nueva rama llamada `mi-primera-contribucion` para realizar una modificación sin afectar la rama principal.

Posteriormente, generé el archivo `saludo.txt` con un mensaje de presentación y registré los cambios mediante un commit.

```bash
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

Finalmente, publiqué la rama en mi Fork de GitHub.



![Paso 4. Crear rama y publicar contribución](imagenes/23_rama_y_aporte.png)



#### Resultado del Pull Request

GitHub creó correctamente el Pull Request número **#42546**, titulado «Agrega saludo de práctica».

El Pull Request quedó abierto en el repositorio original `octocat/Spoon-Knife`, con un commit y sin conflictos con la rama base.

Con este procedimiento practiqué cómo proponer cambios a un proyecto ajeno mediante un Fork y un Pull Request, sin modificar directamente el repositorio original.



![Pull Request creado](imagenes/25_pull_request_creado.png)



####  Mantener actualizado mi Fork

Para consultar los cambios del repositorio original ejecuté:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

Git indicó que mi rama estaba actualizada respecto al repositorio original, por lo que no fue necesario integrar cambios adicionales.



![Paso 6. Actualización del Fork](imagenes/26_actualizacion_fork.png)



## Parte E. Tags (etiquetas)

####  Crear una etiqueta

Regresé al repositorio `practica-git` y cambié a la rama `practica-3`.

Creé una etiqueta anotada para identificar una versión estable del proyecto:

```bash
git tag -a v1.0 -m "Primera versión estable"
git tag
```

La etiqueta `v1.0` permite identificar una versión específica del historial del proyecto.



![Creación de etiqueta v1.0](imagenes/27_creacion_tag_v1.0.png)



####  Publicar la etiqueta

Después de crear la etiqueta anotada `v1.0`, la publiqué en el repositorio remoto mediante:

```bash
git push origin v1.0
```

De esta manera, la etiqueta quedó disponible en GitHub para identificar la primera versión estable del proyecto.



![Publicación de la etiqueta v1.0](imagenes/28_publicacion_tag_v1.0.png)



## Ejercicio final

###  Crear la rama final

Para comenzar el ejercicio final, creé una nueva rama llamada `final`, tomando como punto de partida la rama `practica-3`.

```bash
git switch -c final
```

Esta rama permitirá desarrollar los cambios del ejercicio sin modificar directamente la rama principal.



![Creación de la rama final](imagenes/29_creacion_rama_final.png)



####  Modificar tres archivos y realizar commits

En la rama `final` realicé modificaciones en tres archivos diferentes: `README.md`, `pendientes.md` y `Practica_3_Git_GitHub.md`.

Cada modificación se registró mediante un commit independiente, utilizando `git add` y `git commit`.

De esta manera practiqué el registro individual de cambios en Git.


![Tres modificaciones y tres commits](imagenes/30_tres_archivos_commits.png)


#### Provocar un conflicto de fusión

Creé dos ramas, `final-a` y `final-b`, a partir de la rama `final`. En ambas modifiqué la primera línea del archivo `pendientes.md` con títulos diferentes.

Posteriormente, fusioné primero `final-a` y después `final-b` con `final`. La segunda fusión produjo un conflicto porque ambas ramas modificaron la misma línea.



![Conflicto de fusión del ejercicio final](imagenes/31_conflicto_ejercicio_final.png)


#### Resolver el conflicto de fusión

Al fusionar las ramas `final-a` y `final-b`, Git detectó un conflicto de contenido en `pendientes.md`, debido a que ambas ramas modificaron la misma línea.

Abrí el archivo, conservé la versión A, eliminé las marcas de conflicto y registré la resolución mediante un nuevo commit.



![Resolución del conflicto del ejercicio final](imagenes/32_resolucion_conflicto_final.png)


#### Utilizar Git Stash para guardar cambios temporalmente

Realicé una modificación temporal en `pendientes.md` sin registrarla mediante un commit. Después utilicé `git stash push` para guardar el cambio y dejar limpia la rama.

Cambié a `master` para atender una actualización urgente, registrándola mediante un commit. Finalmente, regresé a la rama `final` y recuperé el borrador con `git stash pop`.



![Uso de Git Stash en el ejercicio final](imagenes/33_stash_cambio_urgente.png)



####  Registrar el borrador recuperado

Después de recuperar el cambio temporal mediante `git stash pop`, registré nuevamente la modificación en la rama `final` con un commit.

```bash
git add pendientes.md
git commit -m "Recupera borrador despues de cambio urgente"
```

####  Publicar la rama final y abrir un Pull Request

Publiqué la rama `final` en GitHub y preparé un Pull Request dirigido a `master`, para integrar el trabajo del ejercicio final.



![Pull Request del ejercicio final](imagenes/34_pull_request_ejercicio_final.png)



#### Publicación de la rama final

Publiqué la rama `final` en el repositorio remoto mediante `git push -u origin final`.

GitHub confirmó la creación de la rama remota y proporcionó el enlace para abrir el Pull Request correspondiente.



![Publicación de la rama final](imagenes/34_publicacion_rama_final.png)


#### Fusión del Pull Request final

El Pull Request número 2 fue fusionado correctamente en GitHub. Los cambios de la rama `final` quedaron integrados en `master` y el Pull Request pasó al estado cerrado.



![Pull Request final fusionado](imagenes/35_pull_request_final_fusionado.png)






## Conclusion

reforce el conocimiento sobre el uso de Git y GitHub, especialmente al trabajar con ramas, resolver conflictos y colaborar mediante repositorios remotos. También comprendí la importancia de utilizar Git Stash para guardar cambios temporalmente y de los Pull Requests para integrar modificaciones. Finalmente, pude aplicar lo aprendido en un ejercicio más completo, fortaleciendo mis habilidades para administrar proyectos utilizando control de versiones.

# https://github.com/entropy404Git/practicas1_2.git