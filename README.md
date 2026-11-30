# Pipeline CI/CD Java

## 1. Descripción del proyecto

Este proyecto implementa un flujo de integración continua (CI) y despliegue continuo (CD) para una aplicación Java utilizando Maven, Git y GitHub Actions.

El proyecto utiliza Java 17 y Maven para gestionar la compilación y ejecución de pruebas automatizadas.

## 2. Tecnologías utilizadas

- Java 17.
- Apache Maven.
- Git y GitHub.
- GitHub Actions.
- JUnit 5.
- Selenium.

## 3. Estrategia de control de versiones

Se utiliza un flujo de trabajo basado en dos ramas principales:

- `main`: contiene la versión estable del proyecto.
- `develop`: rama destinada al desarrollo e integración de cambios.

## 4. Estrategia de pruebas implementada

Se implementaron tres tipos de pruebas:

### Pruebas unitarias

Archivo: `src/test/java/cl/automatizacion/AppTest.java`

Permiten comprobar el funcionamiento de componentes individuales de la aplicación.

### Pruebas de integración

Archivo: `src/test/java/cl/automatizacion/AppIT.java`

Permiten verificar la integración y funcionamiento conjunto de los componentes.

### Pruebas de aceptación

Archivo: `src/test/java/cl/automatizacion/AppAcceptanceTest.java`

Comprueban que la aplicación ejecute correctamente su funcionalidad esperada.

## 5. Ejecución de pruebas

Para ejecutar las pruebas desde la terminal, utilizar:

```bash
mvn clean verify
```

Para compilar y generar el paquete de la aplicación:

```bash
mvn clean package
```

## 6. Pipeline de integración continua (CI)

El pipeline se encuentra configurado en:

`.github/workflows/ci.yml`

Se ejecuta mediante eventos `push` y `pull_request` sobre las ramas `main` y `develop`.

Sus principales etapas son:

1. Descargar el código del repositorio.
2. Configurar Java 17.
3. Compilar el proyecto y ejecutar las pruebas automatizadas.
4. Generar el archivo JAR.
5. Publicar los reportes de pruebas y el artefacto de la aplicación.

## 7. Pipeline de despliegue (CD)

El despliegue se encuentra configurado en el mismo archivo:

`.github/workflows/ci.yml`

El trabajo de despliegue se ejecuta después de completar correctamente la compilación y las pruebas.

El script `deployment/deploy.sh` permite copiar el archivo JAR al ambiente de pruebas y verificar que el despliegue se haya realizado correctamente.

## 8. Mecanismo de rollback

El proyecto incorpora el script:

`deployment/rollback.sh`

Este script permite recuperar una versión anterior de la aplicación cuando existe una copia de respaldo.

El pipeline también contempla un paso condicional para ejecutar el rollback si ocurre un fallo durante el despliegue.

**Nota:** El mecanismo está configurado, pero su recuperación automática ante un fallo controlado debe validarse mediante una ejecución específica.

## 9. Estructura principal del proyecto

```text
pipeline-ci-cd-java/
├── .github/
│   └── workflows/
│       └── ci.yml
├── deployment/
│   ├── deploy.sh
│   ├── rollback.sh
│   ├── backup/
│   └── test-environment/
├── src/
│   ├── main/
│   │   └── java/
│   └── test/
│       └── java/
│           └── cl/
│               └── automatizacion/
│                   ├── AppTest.java
│                   ├── AppIT.java
│                   └── AppAcceptanceTest.java
├── pom.xml
└── README.md
```

## 10. Evidencias de funcionamiento

Se incorporarán capturas de pantalla que demuestran la configuración y ejecución del proyecto:

- Evidencia 1: repositorio GitHub y ramas.
- Evidencia 2: configuración del archivo `pom.xml`.
- Evidencia 3: compilación exitosa del proyecto.
- Evidencia 4: configuración del pipeline CI.
- Evidencia 5: ejecución de pruebas unitarias y de integración.
- Evidencia 6: ejecución exitosa del pipeline en GitHub Actions.
- Evidencia 7: código de la prueba de aceptación.
- Evidencia 8: script de despliegue `deploy.sh`.
- Evidencia 9: script de rollback `rollback.sh`.
- Evidencia 10: ejecución del despliegue en el ambiente de pruebas.
- Evidencia 11: comprobación del archivo JAR desplegado.
- Evidencia 12: configuración de los trabajos de build y deploy.
- Evidencia 13: ejecución exitosa de ambos trabajos en GitHub Actions.

## 11. Repositorio

Repositorio del proyecto:

https://github.com/MatiSantibanez14/pipeline-ci-cd-java