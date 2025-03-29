Ramas Principales
* main: Rama principal utilizada para versiones estables del MVP (Producto Mínimo Viable).

* develop: Rama de desarrollo donde se integran y prueban nuevas funcionalidades antes de pasar a main

Ramas Secundarias
* feature/{nombre}
* bugfix/{nombre}
* release/{versión}
* hotfix/{nombre}

Flujo de Trabajo implementacion

<img src="https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=2631" width="600">

    Desarrollar una nueva funcionalidad

        git checkout develop

        git checkout -b feature/nueva-funcionalidad

        Realizar cambios y hacer commits.

        git push origin feature/nueva-funcionalidad

        Crear un Pull Request (PR) a develop y revisar el código antes de fusionarlo.

    Preparar un release

        git checkout main

        git branch release/1.2.0

        Realizar pruebas y ajustes finales.

        Tag en el branch main (git tag v1.2.0)


    Corregir errores en producción

        git checkout main

        git checkout -b hotfix/error-critico

        Corregir el problema y hacer un commit.

        Fusionar en main y develop.

        git tag v1.2.1 (si aplica).