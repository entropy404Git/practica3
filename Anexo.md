# Anexo. Comandos 
 algunos comandos de Git utilizados 
### 1. `git status`

Muestra el estado actual del repositorio e indica si existen archivos modificados, nuevos o pendientes de confirmar.

```bash
git status
```

### 2. `git branch`

Permite visualizar las ramas existentes en el repositorio. La rama actual aparece identificada con un asterisco.

```bash
git branch
```

### 3. `git switch`

Se utiliza para cambiar de una rama a otra.

```bash
git switch nombre-rama
```

### 4. `git stash`

Guarda temporalmente los cambios realizados en el directorio de trabajo sin necesidad de crear un commit.

```bash
git stash
```

### 5. `git stash list`

Muestra la lista de cambios que se han guardado temporalmente mediante `git stash`.

```bash
git stash list
```

### 6. `git stash pop`

Recupera los cambios guardados más recientemente y los aplica al directorio de trabajo. Después elimina esa entrada de la lista de stash si se aplica correctamente.

```bash
git stash pop
```

### 7. `git merge`

Integra los cambios de una rama en la rama actual. Durante este proceso pueden presentarse conflictos que deben resolverse manualmente.

```bash
git merge nombre-rama
```

### 8. `git log --oneline`

Muestra el historial de commits de forma resumida, presentando el identificador y el mensaje de cada confirmación.

```bash
git log --oneline
```

