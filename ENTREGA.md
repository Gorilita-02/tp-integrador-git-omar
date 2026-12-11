# Entrega del Trabajo Práctico Integrador

## Datos del participante

- **Nombre y apellido:** Omar Rivas
- **Curso:** Introducción a Git y GitHub para la Gestión de Proyectos Digitales
- **Fecha de entrega:** 10/12/2026

## Enlace al repositorio

https://github.com/Gorilita-02/tp-integrador-git-omar

## Comandos utilizados

Durante el desarrollo del trabajo se utilizaron y estudiaron los siguientes comandos:

### Configuración y navegación

- `git config --global user.name`: configura el nombre del usuario.
- `git config --global user.email`: configura el correo electrónico.
- `git config --global --list`: permite consultar la configuración de Git.
- `pwd`: muestra la ubicación actual.
- `ls`: muestra los archivos y carpetas.
- `cd`: permite cambiar de directorio.
- `mkdir`: crea carpetas.
- `clear`: limpia la terminal.

### Administración del repositorio

- `git init`: inicializa un repositorio.
- `git status`: muestra el estado de los archivos.
- `git add`: prepara archivos para el próximo commit.
- `git commit -m`: registra los cambios con un mensaje.
- `git reset`: permite retirar archivos del área de preparación (staging) sin eliminar sus modificaciones.
- `git log`: muestra el historial de commits.
- `git log --oneline`: muestra el historial resumido.

### Conexión con GitHub

- `git remote add origin`: conecta el repositorio local con el remoto.
- `git remote -v`: muestra las direcciones remotas configuradas.
- `git push`: publica los cambios en GitHub.
- `git pull`: descarga e integra los cambios del repositorio remoto.
- `git clone`: permite copiar un repositorio remoto a la computadora.

### Trabajo con ramas

- `git branch`: muestra las ramas existentes.
- `git switch`: permite cambiar de rama o crear una nueva.
- `git checkout`: también permite cambiar de rama.
- `git merge`: integra los cambios de una rama en otra.

## Descripción del proceso

Se creó el repositorio `tp-integrador-git-omar` para organizar documentación y materiales de trabajo relacionados con la gestión de proyectos digitales.

Se organizó el proyecto mediante los siguientes archivos y carpetas:

- `README.md`: descripción general, objetivos y estructura del proyecto.
- `docs/`: contiene notas y documentación.
- `src/`: contiene el archivo principal del proyecto.
- `recursos/`: contiene ejemplos y materiales de consulta.
- `ENTREGA.md`: registra el desarrollo del trabajo práctico.

Se inicializó el repositorio local con Git y se realizaron modificaciones en los archivos, registrando los avances mediante commits.

Posteriormente, se conectó el repositorio local con GitHub y se publicaron los cambios mediante `git push`.

También se creó y utilizó la rama `mejorar-documentacion`, donde se ampliaron las notas sobre el control de versiones. Luego se integraron los cambios en `main` mediante `git merge`.

## Problemas encontrados

Durante el desarrollo se presentaron algunas dificultades al identificar los cambios pendientes de registrar y al trabajar con las ramas.

Se utilizaron los comandos `git status` y `git log` para controlar el estado del repositorio y verificar el historial de modificaciones.

También se trabajó con el área de preparación para comprender la diferencia entre los archivos modificados, los cambios preparados y los cambios registrados mediante commits.

## Reflexión final

La realización de este trabajo permitió comprender la importancia de utilizar Git y GitHub para organizar proyectos, registrar modificaciones y mantener un historial de versiones.

Aprendí a trabajar con repositorios locales y remotos, crear ramas, registrar commits e integrar cambios mediante merge.

También comprendí la utilidad de documentar los proyectos y mantener una estructura ordenada que facilite su consulta y colaboración.

Considero que estos conocimientos son fundamentales para desarrollar proyectos digitales de manera organizada y profesional.