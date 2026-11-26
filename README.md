# CodeMaster

Plataforma web para practicar lógica de programación. Eliges un reto, escribes la solución en **Python, Java o Ruby** desde el navegador y la aplicación la evalúa al instante contra casos de prueba ocultos, mostrando el resultado caso por caso.

Proyecto académico para la materia Técnicas avanzadas de programación.

![Espacio de trabajo de CodeMaster con una solución en Python aceptada](capturas/11-resolver-python-aceptado.png)

## Funcionalidades

- **Banco de retos** con búsqueda y filtros por lenguaje y estado (resuelto, intentado, sin intentar).
- **Espacio de trabajo dividido**: enunciado, ejemplos y firma a la izquierda; editor de código a la derecha.
- **Editor con resaltado de sintaxis** (CodeMirror), autocompletado (`Ctrl + Espacio`), varios temas y plantilla inicial para cada lenguaje, con la firma de la función protegida contra edición.
- **Evaluación automática** en Python, Java y Ruby, con veredicto _Aceptado_, _Rechazado_ o _Error de compilación_ y detalle de entrada, salida esperada y salida obtenida en cada caso.
- **Restricciones por reto**: algunos prohíben la recursión o ciertas palabras clave (por ejemplo, resolver FizzBuzz sin `if`).
- **Progreso e historial**: anillo de progreso, envíos recientes, estadísticas, filtros y el detalle de cada envío con su código.
- **Cuentas de usuario** con registro e inicio de sesión.
- Interfaz oscura con animaciones y transiciones entre páginas, que respeta la opción "reducir movimiento" del sistema.

## Capturas

<table>
  <tr>
    <td width="50%"><img src="capturas/04-problemas.png" alt="Lista de problemas con progreso y envíos recientes"><br><sub><b>Banco de retos</b> con progreso, filtros y envíos recientes</sub></td>
    <td width="50%"><img src="capturas/12-resolver-python-rechazado.png" alt="Solución en Python rechazada con un caso fallido"><br><sub><b>Solución rechazada</b> con el detalle del caso que falló</sub></td>
  </tr>
  <tr>
    <td><img src="capturas/16-resolver-palabra-prohibida.png" alt="Envío bloqueado por usar una palabra prohibida"><br><sub><b>Restricciones por reto</b>: FizzBuzz sin <code>if</code></sub></td>
    <td><img src="capturas/20-historial.png" alt="Historial de envíos con estadísticas"><br><sub><b>Historial</b> con estadísticas y filtros</sub></td>
  </tr>
</table>

## Tecnologías

| Capa          | Herramientas                                                                            |
| ------------- | --------------------------------------------------------------------------------------- |
| Backend       | Python, Flask, Flask-Login, Flask-WTF, SQLAlchemy                                       |
| Base de datos | SQLite (por defecto) o cualquier base compatible con SQLAlchemy mediante `DATABASE_URL` |
| Frontend      | Jinja2, CSS propio, JavaScript sin frameworks, CodeMirror 5                             |
| Evaluación    | `exec` para Python; `javac`/`java` y `ruby` en subprocesos                              |

## Requisitos

- **Python 3.13** (las versiones fijadas en `requirements.txt` están probadas con esta versión).
- **JDK 17 o superior** con `javac` en el `PATH`, para evaluar soluciones en Java.
- **Ruby** en el `PATH`, para evaluar soluciones en Ruby.

Java y Ruby son opcionales: sin ellos la aplicación funciona, pero los envíos en esos lenguajes devolverán un error.

## Instalación

```bash
git clone <url-del-repositorio>
cd miniproyecto

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Crea un archivo `.env` en la raíz del proyecto con una clave secreta para las sesiones:

```env
SECRET_KEY=cambia-esto-por-una-clave-larga-y-aleatoria
# Opcional: por defecto se usa SQLite en instance/database.db
# DATABASE_URL=postgresql://usuario:clave@localhost/codemaster
```

Carga los problemas en la base de datos (crea las tablas si no existen; se puede volver a ejecutar para actualizar los enunciados):

```bash
python upload_problems.py
```

## Ejecución

```bash
flask --app main run --debug
```

Abre <http://127.0.0.1:5000>, crea una cuenta desde **Regístrate** y empieza a resolver.

## Cómo funciona la evaluación

1. Antes de ejecutar nada se revisan las restricciones del reto: palabras prohibidas y, si el reto no admite recursión, que `solution()` no se llame a sí misma.
2. El código se ejecuta con cada caso de prueba del reto:
   - **Python**: se ejecuta en el mismo proceso y se llama a `solution(*entrada)`.
   - **Java**: se compila `Solution.java` junto con un `Main` generado que convierte los argumentos al tipo de cada parámetro.
   - **Ruby**: se envuelve el código en un script que recibe los argumentos por línea de comandos.
3. La salida se compara con la esperada y el envío se guarda en el historial del usuario.

> **Aviso de seguridad:** el código de los usuarios se ejecuta **sin aislamiento** (sin sandbox ni límites de tiempo o memoria). Es adecuado para uso local o en clase, no para exponerlo públicamente en internet.

## Estructura del proyecto

```
miniproyecto/
├── main.py              # Rutas de Flask y evaluadores de Python, Java y Ruby
├── models.py            # Modelos: User, Problem, Solution
├── forms.py             # Formularios de inicio de sesión y registro
├── db.py                # Instancia de SQLAlchemy
├── upload_problems.py   # Carga o actualiza los retos en la base de datos
├── requirements.txt
├── static/
│   └── css/app.css      # Estilos, tema del editor y animaciones
└── templates/
    ├── base.html        # Plantilla base, íconos y scripts comunes
    ├── header.html      # Barra de navegación
    ├── login.html / signup.html / _auth_hero.html
    ├── problems.html    # Lista de retos y progreso
    ├── problem_detail.html  # Espacio de trabajo: enunciado, editor y resultados
    ├── history.html     # Historial de envíos
    └── view_solution.html   # Detalle de un envío
```

## Agregar un reto

Los retos se definen en la lista `problems` de `upload_problems.py`. Cada uno incluye:

- `name` y `description`
- `languages`: lenguajes permitidos
- `forbidden_words`: palabras que no se pueden usar
- `recursive`: `True` si se permite la recursión
- `input_params` y `output_type`: firma de la función (`int`, `str`, `float`, `bool`, `list[int]`)
- `examples`: un ejemplo correcto y uno incorrecto que se muestran en el enunciado
- `test_cases`: casos ocultos con `input` (lista de argumentos) y `expected_output`

Después de editar la lista, vuelve a ejecutar `python upload_problems.py`.
