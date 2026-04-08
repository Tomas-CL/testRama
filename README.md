# testRama
Comenzado con el uso de las ramas

## Comandos

1. Crear una rama

```bash
git branch nombre-de-tu-rama
```
Por ejemplo, si estás desarrollando una nueva función de registro, podrías usar:

``` bash
git branch nueva-funcion-registro
```
2. Cambiar de rama

Para moverte entre ramas, usa:

``` bash
git checkout nombre-de-la-rama
```

Si quieres volver a la rama principal después de haber trabajado en una rama secundaria, sería así:

```bash
git checkout main
```
3. Funcionar ramas (Merge)

Cuando terminas el trabajo en una rama y quieres unir los cambios al proyecto principal, debes fusionar la rama con la principal. Esto se hace usando el comando git merge desde la rama principal:

```bash
git checkout main
git merge nombre-de-la-rama
```

Git fusionará los cambios en la rama principal. Es posible que durante la fusión surjan **conflictos** (cuando dos ramas tienen cambios en el mismo archivo). Git te avisará claramente y te dará instrucciones para resolverlos.

4. Eliminar ramas

Para mantener tu proyecto limpio, es recomendable borrar las ramas cuando ya no las necesitas. Puedes eliminar una rama local usando:

```bash
git branch -d nombre-de-la-rama
```

Si la rama ya ha sido fusionada, se eliminará fácilmente. Si no está fusionada, Git te advertirá y podrás eliminarla forzando con este comando:git branch -D nombre-de-la-rama

5. Subir rama al GitHub
Cambiate de rama a la que creaste, has un ``git add`` y un ``git commit -m ""`` y finalmente haz un push.
```bash
git push -u origin nombre-de-tu-rama
```

### Errores frcuentes y como solucionarlos

Estos son algunos problemas comunes y soluciones rápidas:

- **Estoy en la rama equivocada:**
    Antes de empezar a trabajar, revisa siempre en qué rama estás con git branch. Si cambiaste archivos por error en otra rama, puedes llevar esos cambios contigo a la rama correcta usando **git stash** o **git cherry-pick**.

- **Tengo conflictos al hacer merge:**
    Los conflictos aparecen cuando dos ramas editan el mismo archivo en el mismo sitio. Git te mostrará claramente dónde está el problema y podrás corregirlo manualmente. Asegúrate de revisar bien los conflictos antes de confirmarlos.

- **Borré una rama por error**:
    Si borraste accidentalmente una rama, no te preocupes, Git guarda durante un tiempo estos cambios y puedes recuperarlos consultando el historial **(git reflog)** y creando de nuevo la rama desde el punto correcto.

 ### Consejos finales sobre Git Branch

 Usar ramas en Git requiere práctica, pero rápidamente se convertirá en algo sencillo y natural. Recuerda:

- Empieza con ramas pequeñas y simples.
- Usa nombres descriptivos para tus ramas.
- Fusiona tus cambios frecuentemente para evitar conflictos grandes.
- Utiliza **Pull Requests** en plataformas como GitHub para revisar el código con tu equipo antes de unirlo a las ramas principales.

Con estas indicaciones, usar **Git Branch** dejará de ser complicado y se convertirá en parte normal de tu día a día programando.

### Comandos utiles

Aquí tienes un resumen de los comandos más importantes para trabajar con ramas en Git:

- git branch: Lista todas las ramas locales. La rama en la que estás actualmente tiene un asterisco (*) delante.

- git branch [nombre_de_la_rama]: Crea una nueva rama local.

- git checkout [nombre_de_la_rama]: Cambia a la rama especificada.
  
- git checkout -b [nueva_rama] [rama_base]: Crea una nueva rama y cambia a ella.
  
- git merge [nombre_de_la_rama]: Une la rama especificada con la rama actual.
  
- git branch -d [nombre_de_la_rama]: Elimina una rama local si ya ha sido unida.
  
- git branch -D [nombre_de_la_rama]: Fuerza la eliminación de una rama local, incluso si no ha sido unida.
  
- git branch -a: Lista todas las ramas (locales y remotas).
  
- git push origin --delete [nombre_de_la_rama]: Elimina una rama del repositorio remoto.

![](/captura_Comandos.png)
