#  Comando git
## ¿Qué es Git?
Git es un sistema de control de versiones que permite guardar cambios en proyectos, trabajar en equipo y mantener un historial del código.
---
## Comandos de Git

## 1. git init
### ¿Para qué sirve?
Convierte una carpeta normal en un proyecto Git.


### Sintaxis:
```bash
git init
```
### Ejemplo:
Si tienes una carpeta llamada SistemaNotas, ejecutas:

git init

Esto crea un repositorio local.
---
## 2. git add
### ¿Para qué sirve?
Agrega archivos al área de preparación (staging area) para ser confirmados (committed).
### Sintaxis:
```bash
git add <archivo>
```
### Ejemplo:
Si quieres agregar un archivo llamado index.html, ejecutas:
git add index.html
Si quieres agregar todos los archivos, ejecutas:
git add .
---
## 3. git commit
### ¿Para qué sirve?
Guarda los cambios en el repositorio con un mensaje descriptivo.
### Sintaxis:
```bash
git commit -m "Mensaje descriptivo"
```
### Ejemplo:
Si quieres guardar los cambios con el mensaje "Agrega archivo index.html", ejecutas:
git commit -m "Agrega archivo index.html"
---
## 4. git status
### ¿Para qué sirve?
Muestra el estado de los archivos en el repositorio, indicando cuáles han sido modificados, agregados o eliminados.
### Sintaxis:
```bash
git status
```
### Ejemplo:
Si quieres ver el estado de tu repositorio, ejecutas:
git status
---
## 5. git log
### ¿Para qué sirve?
Muestra el historial de commits realizados en el repositorio.
### Sintaxis:
```bash
git log
```
### Ejemplo:
Si quieres ver el historial de commits, ejecutas:
git log
---
## 6. git branch
### ¿Para qué sirve?
Muestra las ramas existentes en el repositorio y permite crear nuevas ramas.
### Sintaxis:
```bash
git branch
```
### Ejemplo:
Si quieres ver las ramas existentes, ejecutas:
git branch
Si quieres crear una nueva rama llamada "nueva-funcionalidad", ejecutas:
git branch nueva-funcionalidad
---
## 7. git checkout
### ¿Para qué sirve?
Permite cambiar entre ramas o restaurar archivos.
### Sintaxis:
```bash
git checkout <rama>
```
### Ejemplo:
Si quieres cambiar a la rama "nueva-funcionalidad", ejecutas:
git checkout nueva-funcionalidad
---
## 8. git merge
### ¿Para qué sirve?
Combina los cambios de una rama con otra.
### Sintaxis:
```bash
git merge <rama>
```
### Ejemplo:
Si quieres combinar los cambios de la rama "nueva-funcionalidad" con la rama principal "main", primero cambias a la rama principal:
git checkout main
Luego ejecutas:
git merge nueva-funcionalidad
---
## 9. git push
### ¿Para qué sirve?
Envía los cambios locales a un repositorio remoto.
### Sintaxis:
```bash
git push <remoto> <rama>
```
### Ejemplo:
Si quieres enviar los cambios de la rama "main" al repositorio remoto llamado "origin", ejecutas:
git push origin main
---
## 10. git pull
### ¿Para qué sirve?
Obtiene los cambios del repositorio remoto y los fusiona con el repositorio local.
### Sintaxis:
```bash
git pull <remoto> <rama>
```
### Ejemplo:
Si quieres obtener los cambios de la rama "main" del repositorio remoto "origin", ejecutas:
git pull origin main
---
## 11. git clone
### ¿Para qué sirve?
Permite copiar un repositorio remoto a tu máquina local.
### Sintaxis:
```bash
git clone <url-del-repositorio>
```
### Ejemplo:
Si quieres clonar un repositorio desde GitHub, ejecutas:
git clone
---
## 12. git remote
### ¿Para qué sirve?
Permite gestionar los repositorios remotos asociados a tu proyecto.
### Sintaxis:
```bash
git remote add <nombre> <url-del-repositorio>
```
### Ejemplo:
Si quieres agregar un repositorio remoto llamado "origin" con la URL "
---
## 13. git reset
### ¿Para qué sirve?
Permite deshacer cambios en el área de preparación o en los commits.
### Sintaxis:
```bash
git reset <opción> <commit>
```
### Ejemplo:
Si quieres deshacer el último commit pero mantener los cambios en el área de preparación, ejecutas:
git reset --soft HEAD~1
Si quieres deshacer el último commit y eliminar los cambios, ejecutas:
git reset --hard HEAD~1
---
## 14. git stash
### ¿Para qué sirve?
Permite guardar temporalmente los cambios no confirmados para limpiar el área de trabajo.
### Sintaxis:
```bash
git stash
```
### Ejemplo:
Si tienes cambios sin confirmar y quieres guardarlos temporalmente, ejecutas:
git stash
Si quieres aplicar los cambios guardados, ejecutas:
git stash apply
---
