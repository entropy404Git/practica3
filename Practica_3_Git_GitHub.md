# ITMA 2

# Práctica 3. Git y GitHub U4

**Alumno:** Napoles Sanchez Jose Eduardo
**Materia:** Fundamentos de Ingeniería de Software
**Unidad:** 4
**Práctica:** 3
**PROFESOR** Diego Alberto Bollas Paredes

## Introducción

## Desarrollo


### Actividad 1. Stash

#### Paso 1. Actualizar el repositorio local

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

#### Paso 2. Empezar un cambio sin terminarlo

Para simular un trabajo que todavía no está terminado, agregué una nueva tarea al archivo `pendientes.md` mediante el siguiente comando:

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
```

Posteriormente, ejecuté `git status` para comprobar los cambios realizados.

Git identificó `pendientes.md` como un archivo modificado que todavía no ha sido agregado al área de preparación (*staging area*). Esto permitirá guardar temporalmente el cambio utilizando `git stash` en el siguiente paso.

![Paso 2. Empezar un cambio sin terminarlo](imagenes/02_cambio_sin_terminar.png)


#### Paso 3. Guardar los cambios temporalmente con Git Stash

Para guardar temporalmente el cambio realizado en `pendientes.md`, utilicé el comando `git stash push` con el parámetro `-m` para asignarle una descripción al almacenamiento temporal.

```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

La terminal confirmó que los cambios del directorio de trabajo y del área de preparación fueron guardados correctamente con el mensaje `borrador de tareas`.

Al ejecutar `git status`, Git indicó que no había cambios pendientes en el directorio de trabajo. El archivo sin seguimiento `REV_Practica_1REVISION` permaneció sin modificaciones.

Finalmente, `git stash list` permitió consultar los cambios almacenados temporalmente.

**Evidencia:**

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

**Evidencia complementaria:**

![Comprobación de los cambios almacenados con git stash list](imagenes/04_comprobacion_stash_list.png)




#### Paso 4. Atender la urgencia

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

**Evidencia:**

![Paso 4. Atender la urgencia mediante una rama y merge](imagenes/05_atender_urgencia.png)




#### Paso 5. Recuperar el borrador

Después de realizar el cambio urgente en `README.md`, recuperé el trabajo que había guardado temporalmente utilizando el comando `git stash pop`.

```bash
git stash pop
git status
cat pendientes.md
```

La terminal confirmó que los cambios almacenados fueron recuperados correctamente. Al consultar el contenido de `pendientes.md`, comprobé que la tarea `Tarea a medias (borrador)` volvió a aparecer.

El comando `git stash pop` también eliminó el elemento recuperado de la lista de almacenamiento temporal.

**Evidencia:**

![Paso 5. Recuperar el borrador con git stash pop](imagenes/06_recuperar_borrador.png)





# Actividad 2. Resolución de conflictos

#### Paso 1. Crear dos ramas que parten del mismo punto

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

**Evidencia:**

![Paso 1. Crear dos ramas que parten del mismo punto](imagenes/07_creacion_ramas_version_a_version_b.png)




#### Paso 2. Fusionar la primera rama (sin problema)

Primero, cambié a la rama principal `master` y ejecuté la fusión de la rama `version-a`.

```bash
git switch master
git merge version-a
```

Git realizó la fusión correctamente mediante un avance rápido (*Fast-forward*), incorporando los cambios de `version-a` al archivo `pendientes.md` de la rama principal.

La operación modificó una línea del archivo, sin generar conflictos.

**Evidencia:**

![Paso 2. Fusionar la primera rama mediante Fast-forward](imagenes/08_fusion_version_a.png)



#### Paso 3. Provocar un conflicto de fusión

Después de integrar la rama `version-a` en `master`, intenté fusionar la segunda rama utilizando el siguiente comando:

```bash
git merge version-b
```

Git detectó que el archivo `pendientes.md` había sido modificado en la misma línea por ambas ramas. Debido a que los cambios eran diferentes, no pudo realizar la fusión automáticamente.

La terminal mostró un mensaje de conflicto de contenido (*CONFLICT*), indicando que era necesario resolverlo manualmente antes de completar la fusión.

**Evidencia:**

![Paso 3. Conflicto de fusión entre version-a y version-b](imagenes/09_conflicto_fusion_version_b.png)






#### Paso 4. Entender las marcas del conflicto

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

**Evidencia:**

![Paso 4. Identificar las marcas del conflicto de fusión](imagenes/10_identificacion_marcas_conflicto.png)




#### Paso 5. Resolver el conflicto

Abrí el archivo `pendientes.md` en el editor de texto y revisé las modificaciones realizadas por ambas ramas.

Para resolver el conflicto, decidí conservar un título único:

```text
# Lista de pendientes del proyecto
```

Eliminé las tres marcas de conflicto (`<<<<<<<`, `=======` y `>>>>>>>`) y mantuve las tareas existentes en el archivo.

Finalmente, guardé los cambios utilizando `Ctrl + S`.

**Evidencia:**

![Paso 5. Resolución del conflicto en pendientes.md](imagenes/11_resolucion_conflicto.png)



#### Paso 6. Finalizar la fusión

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

**Evidencia:**

![Paso 6. Finalizar la fusión y publicar los cambios](imagenes/12_finalizacion_fusion.png)

**Comprobación final del conflicto**

Para verificar que la resolución se había completado correctamente, ejecuté los siguientes comandos:

```bash
grep -r "<<<<<<<" .
git status
```

El comando `grep` no devolvió resultados, lo que indica que no se encontraron marcas de conflicto en los archivos examinados.

Por su parte, `git status` confirmó que me encontraba en la rama `master` y que el árbol de trabajo estaba limpio, sin cambios pendientes de confirmar.

**Evidencia complementaria:**

![Comprobación del estado limpio del repositorio](imagenes/13_comprobacion_estado_limpio.png)


## Conclusiones