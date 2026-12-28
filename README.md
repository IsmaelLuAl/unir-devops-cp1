# Calculadora en Python · Caso práctico 1-A de DevOps & Cloud (UNIR)

Este proyecto parte del [repositorio docente de UNIR](https://github.com/anieto-unir/helloworld). Utiliza una calculadora en Python con una API REST en Flask para practicar la integración continua con Jenkins.

**Estado actual.** Las 10 pruebas unitarias han pasado en dos equipos Windows con Python 3.15.3 y las mismas versiones de las dependencias. La ejecución completa del pipeline y las pruebas de integración y rendimiento siguen pendientes de validación en ambos equipos.

## Ejecutar las pruebas unitarias

Necesitas Git, Python con `venv` y `pip`, y acceso a los paquetes durante la instalación. Los comandos se han preparado para PowerShell en Windows. Para estas pruebas puedes dejar Flask, WireMock y Jenkins apagados.

### 1. Obtener el código

Si ya tienes el repositorio abierto, empieza en el paso 2 desde la raíz del proyecto. Para una copia nueva, ejecuta:

```powershell
git clone https://github.com/IsmaelLuAl/unir-devops-cp1.git
Set-Location unir-devops-cp1
```

Mientras la [PR de preparación del entorno](https://github.com/IsmaelLuAl/unir-devops-cp1/pull/1) siga abierta, usa la rama que contiene `requirements.txt`:

```powershell
git switch chore/setup-dev-environment
```

Una vez integrada la PR, puedes utilizar `master` actualizada.

### 2. Preparar el entorno local

Comprueba la versión de Python y crea el entorno virtual la primera vez que trabajes en cada equipo:

```powershell
python --version
python -m venv .venv
```

Activa el entorno al abrir una terminal nueva. Instala las dependencias la primera vez y cuando cambie [requirements.txt](requirements.txt):

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip check
```

El resultado esperado de la última comprobación es `No broken requirements found.`. Cada equipo genera su propia carpeta `.venv`, que queda fuera del control de versiones.

### 3. Ejecutar y comprobar los resultados

```powershell
python -m pytest test/unit -v
```

La versión inicial de la suite devuelve `10 passed`. Ese recuento indica cuántas pruebas se han superado. La cobertura de líneas y ramas se mide por separado.

## Estructura del proyecto

| Ruta                                               | Contenido                                                                   |
| -------------------------------------------------- | --------------------------------------------------------------------------- |
| [app/](app/)                                       | Lógica de la calculadora, utilidades y API Flask.                           |
| [test/unit/](test/unit/)                           | Pruebas unitarias de la calculadora y las utilidades.                       |
| [test/rest/](test/rest/)                           | Pruebas de integración de la API.                                           |
| [test/wiremock/mappings/](test/wiremock/mappings/) | Respuestas simuladas del servicio externo.                                  |
| [test/jmeter/flask.jmx](test/jmeter/flask.jmx)     | Plan de pruebas de rendimiento para JMeter.                                 |
| [pytest.ini](pytest.ini)                           | Configuración de pytest, marcadores y ruta de importación de la aplicación. |
| [JENKINSFILE](JENKINSFILE)                         | Pipeline de partida para Jenkins.                                           |

## Alcance del caso práctico

El primer reto consiste en automatizar las pruebas y publicar sus resultados en Jenkins. Después se distribuirán las etapas entre tres agentes y se ampliarán las pruebas para alcanzar el 100 % de cobertura de líneas y ramas.

| Actividad                     | Herramientas previstas                       |
| ----------------------------- | -------------------------------------------- |
| Pruebas unitarias             | Python y pytest                              |
| Integración REST              | Flask, pytest y WireMock sobre Java          |
| Análisis estático y seguridad | Flake8 y Bandit                              |
| Rendimiento                   | Apache JMeter sobre Java                     |
| Cobertura                     | Coverage.py                                  |
| Orquestación e informes       | Jenkins, Java y los plugins correspondientes |

El fichero de dependencias actual cubre Flask, pytest y sus dependencias transitivas. Las herramientas de análisis, seguridad y cobertura se incorporarán en las etapas correspondientes. El pipeline de partida contiene una ruta local a WireMock que debe adaptarse antes de ejecutarlo en otro equipo.

## Resolución de problemas

**PowerShell bloquea la activación del entorno.** Puedes usar el intérprete de la carpeta local directamente, sin cambiar la política de ejecución:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m pytest test/unit -v
```

**Pytest muestra `ModuleNotFoundError: No module named 'app'`.** Ejecuta las pruebas desde la raíz del repositorio y comprueba que pytest carga `pytest.ini`. La opción `pythonpath = .` permite localizar el paquete `app` durante la recopilación de pruebas.

**Falta `requirements.txt`.** Ejecuta `git status` para comprobar la rama activa y revisa el paso 1.
