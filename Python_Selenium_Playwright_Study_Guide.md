# Python for QA Automation — Selenium & Playwright

**Guía de estudio para SDET / QA Automation Engineer**  
**Preparada para:** José Isaac Flores Castillo  
**Nivel:** fundamentos a intermedio-avanzado · **Base:** Python 3.12, Selenium 4, Playwright Python y Pytest.  
**Edición:** 17 de diciembre de 2026.

Esta guía complementa el Master Interview Guide de SDET. Está pensada para repasar fundamentos de Python, preparar entrevistas en inglés y construir automatización UI desde cero con ambos frameworks. Las explicaciones están en español; las preguntas y respuestas de entrevista, en inglés.

Los ejemplos de código usan una aplicación de práctica local incluida en el documento; las URLs `example.test` y las credenciales ficticias representan entornos de prueba, no servicios reales. Las versiones exactas de las dependencias deben elegirse y fijarse según el proyecto.

## Índice

- [Parte I. Python Core](#parte-i-python-core)
- [Parte II. Pytest](#parte-ii-pytest)
- [Parte III. Selenium WebDriver con Python](#parte-iii-selenium-webdriver-con-python)
- [Parte IV. Playwright con Python](#parte-iv-playwright-con-python)
- [Parte V. Proyecto práctico: la misma aplicación con ambos frameworks](#parte-v-proyecto-práctico-la-misma-aplicación-con-ambos-frameworks)
- [Parte VI. Arquitectura, CI/CD y diagnóstico](#parte-vi-arquitectura-cicd-y-diagnóstico)
- [Parte VII. Entrevista técnica y coding challenges](#parte-vii-entrevista-técnica-y-coding-challenges)
- [Parte VIII. Plan de estudio y referencias](#parte-viii-plan-de-estudio-y-referencias)

---

# Parte I. Python Core

## 1. Fundamentos del lenguaje

Python es un lenguaje de propósito general, con tipado dinámico y fuerte, sintaxis basada en indentación y múltiples paradigmas de programación. En QA lo usamos para modelar escenarios, operar sobre datos, automatizar interfaces y servicios, crear fixtures y validar resultados.

```python
# Variables y tipos básicos
name = "Isaac"           # str
age = 30                # int, valor ficticio
price = 19.99            # float
is_active = True         # bool
result = None            # NoneType

print(type(name))       # <class 'str'>
print(f"{name}: {is_active}")
```

| Tipo | Descripción | Mutable | Ejemplo |
|---|---|---|---|
| str | Texto Unicode | No | "QA" |
| int | Número entero | No | 42 |
| float | Punto flotante binario | No | 19.99 |
| bool | Booleano True/False | No | True |
| NoneType | Ausencia de valor | No | None |
| list | Secuencia mutable | Sí | [1, 2, 3] |
| tuple | Secuencia inmutable | No (puede contener objetos mutables) | (1, 2, 3) |
| dict | Pares clave-valor | Sí | {"id": 1} |
| set | Colección de valores únicos hashables | Sí | {1, 2, 3} |
| frozenset | Conjunto inmutable | No | frozenset({1, 2}) |

### 1.1 Conversión de tipos y operadores

```python
assert int("12") == 12
assert str(12) == "12"
assert float("3.5") == 3.5
assert 7 // 2 == 3           # floor division
assert 7 % 2 == 1            # remainder
assert 2 ** 3 == 8           # exponent
assert 2 < 3 and 4 >= 4
assert not False
assert "admin" in ["user", "admin"]
```

Evita convertir cualquier string con `bool()` esperando interpretar "false": cualquier string no vacío es truthy. Para importes monetarios utiliza un tipo decimal apropiado y reglas de redondeo definidas por negocio; no compares resultados financieros directamente como floats.

### 1.2 Truthiness, None, igualdad e identidad

```python
a = [1, 2]
b = [1, 2]
assert a == b              # same value
assert a is not b          # different objects
value = None
assert value is None
assert not []              # empty collection is falsy
assert bool("False")       # non-empty string is truthy
```

- `==`: igualdad de valores según la implementación del tipo.
- `is`: identidad; usar `is None` y `is not None`.
- `None` no es el número 0, ni False, ni una lista vacía.

## 2. Lists (listas)

Una lista es una secuencia ordenada y mutable. Permite duplicados y acceso por índice desde cero. Análoga conceptualmente a un ArrayList de Java, aunque las listas de Python no requieren que todos los elementos tengan el mismo tipo.

```python
browsers = ["chrome", "firefox", "chrome"]
assert browsers[0] == "chrome"
assert browsers[-1] == "chrome"
assert browsers[1:] == ["firefox", "chrome"]

browsers.append("webkit")
browsers.insert(1, "edge")
browsers.extend(["opera", "brave"])
browsers.remove("chrome")    # elimina la primera aparición
last = browsers.pop()        # elimina y retorna el último
assert last == "brave"
```

| Método | Uso | Detalle |
|---|---|---|
| append(x) | Agregar un elemento | Inserta incluso si x es una lista |
| extend(iterable) | Agregar varios | Añade los elementos del iterable |
| insert(i, x) | Insertar por posición | Desplaza elementos |
| remove(x) | Quitar primera coincidencia | ValueError si no existe |
| pop(i=-1) | Quitar y retornar | IndexError con lista vacía/índice inválido |
| index(x) | Primera posición | ValueError si no existe |
| count(x) | Contar apariciones | Devuelve entero |
| sort() | Ordenar in place | Retorna None |
| reverse() | Invertir in place | Retorna None |
| copy() | Copia superficial | Objetos anidados siguen compartidos |
| clear() | Eliminar todos | Modifica la lista |

```python
values = [3, 1, 2]
ordered = sorted(values)  # new list
assert values == [3, 1, 2]
assert ordered == [1, 2, 3]
values.sort()              # changes values
assert values == ordered
```

### 2.1 Slicing, comprensiones y copia

```python
numbers = [1, 2, 3, 4, 5]
assert numbers[1:4] == [2, 3, 4]
assert numbers[::2] == [1, 3, 5]
assert numbers[::-1] == [5, 4, 3, 2, 1]

even_numbers = [n for n in numbers if n % 2 == 0]
assert even_numbers == [2, 4]

original = ["login", "checkout"]
alias = original
alias.append("logout")     # changes original
copy = original.copy()
copy.append("search")      # doesn't change original list
assert original == ["login", "checkout", "logout"]
```

### 2.2 Shallow vs deep copy

```python
from copy import deepcopy

data = [{"id": 1, "active": True}]
shallow = data.copy()
shallow[0]["active"] = False
assert data[0]["active"] is False

independent = deepcopy(data)
independent[0]["active"] = True
assert data[0]["active"] is False
```

**Aplicación QA:** nunca compartas estructuras mutables de datos entre pruebas cuando una prueba puede modificar los valores.

## 3. Tuples (tuplas)

Secuencias ordenadas que no permiten reasignar sus posiciones. Adecuadas para pares fijos, locators Selenium y casos de prueba con múltiples valores.

```python
locator = ("id", "submit")
strategy, value = locator       # unpacking
assert strategy == "id"
assert value == "submit"
assert (42,) != (42)            # second expression is int

credentials = ("test-user", "fake-password")
assert credentials[0] == "test-user"

cases = [
    ("valid-user", "demo", True),
    ("unknown", "demo", False),
]
for username, password, expected in cases:
    assert isinstance(expected, bool)
```

Una tupla puede incluir una lista mutable; la tupla no se vuelve profundamente inmutable por ello:

```python
pair = ([1, 2], "fixed")
pair[0].append(3)
assert pair[0] == [1, 2, 3]
```

## 4. Dictionaries (diccionarios)

Almacenan pares clave-valor. Las claves deben ser hashables y únicas; los valores pueden repetirse. En Python actual conservan el orden de inserción. Equivalente conceptual a un Map de Java.

```python
user = {"id": 1, "name": "Isaac", "active": True}
assert user["name"] == "Isaac"
assert user.get("email") is None
assert user.get("email", "not configured") == "not configured"

user["role"] = "QA"
user.update({"active": False})
assert "role" in user
for key, value in user.items():
    print(key, value)

role = user.pop("role")
assert role == "QA"
```

| Método | Uso |
|---|---|
| get(key, default=None) | Consultar sin KeyError si no existe |
| keys(), values(), items() | Vistas de claves, valores o pares |
| update(other) | Insertar o actualizar |
| pop(key, default) | Eliminar y devolver el valor |
| setdefault(key, default) | Obtener o insertar valor por defecto |
| copy() | Copia superficial |
| clear() | Vaciar |

### 4.1 Contar frecuencias y preparar payloads

```python
names = ["Ana", "Isaac", "Ana"]
counts = {}
for name in names:
    counts[name] = counts.get(name, 0) + 1

assert counts == {"Ana": 2, "Isaac": 1}

payload = {"name": "Test product", "price": 100, "active": True}
required_fields = {"name", "price"}
assert required_fields.issubset(payload.keys())
```

**Error común:** `user["missing"]` lanza `KeyError`. Usa `get()` solo si la ausencia es esperada; para campos obligatorios, dejar fallar o afirmar que existen es mejor que ocultar problemas.

## 5. Sets (conjuntos)

Conjuntos de elementos únicos hashables; no existe orden de iteración garantizado. Útiles para duplicados, comparación de datos y cobertura.

```python
expected = {"login", "checkout", "logout"}
actual = {"checkout", "login", "search"}
assert expected - actual == {"logout"}     # missing
assert actual - expected == {"search"}     # unexpected
assert expected & actual == {"login", "checkout"}
assert expected | actual == {"login", "checkout", "logout", "search"}

duplicates = [10, 20, 10, 30]
assert len(duplicates) != len(set(duplicates))

unique_ordered = list(dict.fromkeys(duplicates))
assert unique_ordered == [10, 20, 30]

empty_set = set()
empty_dictionary = {}
```

## 6. Comparación de estructuras de datos

| Propiedad | list | tuple | dict | set |
|---|---|---|---|---|
| Sintaxis | [] | () | {key: value} | {value}, set() |
| Orden de inserción/posición | Sí | Sí | Sí, claves | No garantizado |
| Mutable | Sí | No | Sí | Sí |
| Duplicados | Sí | Sí | Claves no, valores sí | No |
| Acceso | Índice | Índice | Clave | Membresía |
| Ejemplo QA | Lista de productos | Locator/parametrización | Payload/headers | IDs únicos |
| Membresía típica | O(n) | O(n) | O(1) esperado para claves | O(1) esperado |

La complejidad de dict/set depende del hashing; O(1) no es una garantía universal. `list.append()` es O(1) amortizado, indexar es O(1), insertar en posiciones intermedias suele ser O(n). No uses sets cuando importa preservar el orden original.

## 7. Strings y archivos

```python
text = "  Login Successful  "
assert text.strip() == "Login Successful"
assert text.strip().lower() == "login successful"
assert "Successful" in text
assert ",".join(["smoke", "regression"]) == "smoke,regression"
assert "a,b,c".split(",") == ["a", "b", "c"]
assert "qa".upper() == "QA"
assert "result: success".replace("success", "failed") == "result: failed"
```

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "test_data.json"
    path.write_text(json.dumps({"id": 7, "active": True}), encoding="utf-8")
    payload = json.loads(path.read_text(encoding="utf-8"))
    assert payload["id"] == 7
```

Usa `with open(...)` o `Path` para liberar recursos correctamente. Nunca guardes credenciales reales en JSON de fixtures, repositorios o reportes.

## 8. Condicionales y bucles

```python
status = 201
if status == 201:
    print("Created")
elif status == 400:
    print("Invalid request")
else:
    print("Unexpected status")

for index, name in enumerate(["login", "search"], start=1):
    print(index, name)

for expected, actual in zip([200, 201], [200, 201], strict=True):
    assert expected == actual

attempt = 0
while attempt < 3:
    attempt += 1
assert attempt == 3
```

- `break`: termina el bucle.
- `continue`: pasa a la siguiente iteración.
- `pass`: no realiza acción.
- `range(start, stop, step)`: genera una secuencia de enteros con límite superior excluido.
- `enumerate`: índice y valor.
- `zip`: combina iterables; por defecto termina con el más corto. En Python 3.12, `strict=True` detecta longitudes distintas.

## 9. Funciones, argumentos y type hints

```python
def contains_product(products: list[str], target: str) -> bool:
    return target in products

assert contains_product(["Mouse", "Keyboard"], "Mouse")
assert not contains_product([], "Mouse")

def describe_test(name: str, priority: str = "high") -> str:
    return f"{name}: {priority}"

assert describe_test("Login", priority="critical") == "Login: critical"

def collect_results(*statuses, **metadata):
    return statuses, metadata

values, info = collect_results(200, 201, suite="smoke")
assert values == (200, 201)
assert info == {"suite": "smoke"}
```

Type hints ayudan a documentación, IDE y análisis estático; Python no los aplica como validación automática de tipos al ejecutar una función.

**Evita defaults mutables:**

```python
def add_test(name, tests=None):
    if tests is None:
        tests = []
    tests.append(name)
    return tests

assert add_test("login") == ["login"]
assert add_test("checkout") == ["checkout"]
```

## 10. OOP aplicada a testing

| Pilar | Definición aplicada |
|---|---|
| Encapsulation | Agrupar estado y operaciones; no exponer detalles innecesarios |
| Abstraction | Exponer una interfaz útil y ocultar detalles internos |
| Inheritance | Especializar una clase base |
| Polymorphism | Usar implementaciones diferentes mediante un comportamiento común |

```python
from abc import ABC, abstractmethod

class TestReporter(ABC):
    def __init__(self, suite: str):
        self.suite = suite
        self._results = []

    @abstractmethod
    def report(self, name: str, passed: bool) -> str:
        pass

class ConsoleReporter(TestReporter):
    def report(self, name: str, passed: bool) -> str:
        self._results.append((name, passed))
        return f"{self.suite}: {name} {'PASS' if passed else 'FAIL'}"

class ShortReporter(TestReporter):
    def report(self, name: str, passed: bool) -> str:
        return f"{name}: {passed}"

for reporter in [ConsoleReporter("smoke"), ShortReporter("regression")]:
    print(reporter.report("login", True))
```

- `self`: instancia actual; primer parámetro convencional en métodos de instancia.
- `__init__`: inicializa una instancia.
- `super()`: acceso cooperativo a métodos de clases base.
- `_name`: convención de atributo no público.
- `__name` dentro de clase: name mangling, no privacidad absoluta.
- `@staticmethod`: método que no recibe instancia/clase implícita.
- `@classmethod`: recibe la clase como `cls`.
- Python no soporta method overloading por firma como Java: otra definición con el mismo nombre reemplaza la anterior. Prefiere defaults, tipos explícitos, dispatch cuando se justifique.

### 10.1 Class vs instance variables

```python
class UserPage:
    route = "/users"              # class attribute
    def __init__(self, driver):
        self.driver = driver      # per-instance attribute
```

Evita un driver de navegador global o atributo de clase compartido entre tests concurrentes; inyecta una instancia por test o worker.

### 10.2 Dataclasses

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Credentials:
    username: str
    password: str

data = Credentials("qa-user", "demo-only")
assert data.username == "qa-user"
```

Una dataclass facilita modelar datos de tests; `frozen=True` impide reasignar atributos normalmente, pero no convierte objetos internos mutables en inmutables.

## 11. Excepciones y manejo de recursos

```python
def parse_id(value):
    try:
        parsed = int(value)
    except (ValueError, TypeError) as exc:
        raise ValueError("ID must be numeric") from exc
    else:
        if parsed <= 0:
            raise ValueError("ID must be positive")
        return parsed
    finally:
        print("Parsing attempt completed")

assert parse_id("42") == 42
```

| Exception | Causa |
|---|---|
| AssertionError | Comparación/expectativa fallida |
| TypeError | Operación con tipo incompatible |
| ValueError | Valor inválido para el tipo/operación |
| KeyError | Clave de dict inexistente |
| IndexError | Índice fuera de rango |
| AttributeError | Atributo/método inexistente |
| NameError | Nombre no definido |
| ModuleNotFoundError | Módulo/dependencia no encontrada |
| FileNotFoundError | Archivo inexistente |
| ZeroDivisionError | División por cero |
| TimeoutError | Tiempo agotado (librerías UI suelen tener clases propias) |

**Regla QA:** no captures `Exception` y luego continúes como si nada. Si capturas por diagnóstico o cleanup, preserva el fallo original. `assert` de Python puede deshabilitarse con ejecución optimizada (`python -O`); no uses assert para validaciones críticas de producción.

## 12. Iterators, generators, decorators y async

```python
def generate_ids(n):
    for index in range(n):
        yield f"QA-{index}"

assert list(generate_ids(3)) == ["QA-0", "QA-1", "QA-2"]

def log_call(func):
    from functools import wraps

    @wraps(func)
    def wrapper(*args, **kwargs):
        print("Executing", func.__name__)
        return func(*args, **kwargs)
    return wrapper

@log_call
def add(a, b):
    return a + b

assert add(2, 3) == 5
```

- Iterable: objeto que puede recorrerse (ej. lista).
- Iterator: objeto que devuelve próximos elementos con `next()` y termina con StopIteration.
- Generator: iterator creado por una función con `yield` o una expresión generadora.
- Decorator: envuelve o modifica una función/clase; Pytest usa `@pytest.fixture` y `@pytest.mark.parametrize`.
- Context manager: establece/libera un recurso alrededor de `with`.
- `async def` define una corrutina; `await` espera un awaitable sin bloquear el loop durante la espera cooperativa. Playwright dispone de API síncrona y asíncrona; no mezcles ambas dentro del mismo flujo.

## 13. Instalación, entornos virtuales y paquetes

```bash
python --version
python -m venv .venv
# macOS / Linux:
source .venv/bin/activate
# Windows PowerShell (ejecutar esto en lugar de source):
# .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pytest selenium playwright pytest-playwright
python -m playwright install chromium
python -m pip freeze > requirements.txt
```

Usa el intérprete de la misma venv en tu IDE. En macOS puede ser necesario usar `python3` al crearla; Windows también ofrece el launcher `py`.

| Término | Significado |
|---|---|
| Module | Archivo .py importable |
| Package | Organización de módulos (normalmente con __init__.py; también existen namespace packages) |
| pip | Gestor de instalación de paquetes |
| venv | Entorno aislado de Python |
| requirements.txt | Dependencias de instalación de un proyecto |
| pyproject.toml | Configuración y metadatos de herramientas/proyecto |

```bash
python -m pip show selenium
python -m pip show playwright
python -m pip check
python -m pytest --version
```

**Troubleshooting:** verifica la versión de Python/SDK, venv activa, PATH, permisos, proxy y dependencias. No desactives verificación TLS para sortear un proxy corporativo.

---

# Parte II. Pytest

## 14. ¿Qué es Pytest?

Framework de testing de Python que descubre y ejecuta tests, facilita asserts expresivos, fixtures, parametrización, marcas y plugins. Selenium y Playwright automatizan navegadores; Pytest organiza, ejecuta y reporta las pruebas.

### 14.1 Primer test

Guarda como `test_math.py`:

```python
def add(a, b):
    return a + b

def test_addition():
    assert add(2, 3) == 5

def test_negative():
    assert add(-2, 1) == -1
```

```bash
python -m pytest -q test_math.py
# Resultado esperado: 2 passed
```

Pytest descubre por defecto archivos test_*.py o *_test.py, funciones test_* y clases Test* (sin constructor de usuario para la recolección estándar).

## 15. Fixtures, conftest.py y scopes

```python
# conftest.py
import pytest

@pytest.fixture
def sample_products():
    return [{"id": 1, "name": "Mouse"}, {"id": 2, "name": "Keyboard"}]
```

```python
# test_products.py
def test_product_names(sample_products):
    assert [product["name"] for product in sample_products] == ["Mouse", "Keyboard"]
```

| Scope | Duración |
|---|---|
| function (default) | Una función/caso de test |
| class | Clase |
| module | Módulo/archivo |
| package | Paquete |
| session | Sesión de Pytest (por worker al usar xdist) |

**Yield fixture:** setup antes de `yield`, teardown después. Si una fixture falla antes de llegar a yield, no se ejecuta automáticamente su bloque posterior al yield; guarda los recursos con context managers o try/finally. Las fixtures ya completadas se limpian.

```python
import pytest
from pathlib import Path

@pytest.fixture
def temporary_report(tmp_path):
    report = tmp_path / "result.txt"
    report.write_text("passed", encoding="utf-8")
    try:
        yield report
    finally:
        report.unlink(missing_ok=True)

def test_report(temporary_report):
    assert temporary_report.read_text(encoding="utf-8") == "passed"
```

Otras built-in fixtures: `tmp_path` para archivos temporales, `monkeypatch` para sustituir variables/objetos en tests, `capsys` para captura de stdout/stderr, `request` para acceder a contexto de fixture/test.

## 16. Parametrize, markers y assertions

```python
import pytest

@pytest.mark.smoke
@pytest.mark.parametrize("status, expected_success", [
    (200, True),
    (201, True),
    (400, False),
    (503, False),
])
def test_http_success(status, expected_success):
    assert (200 <= status < 300) == expected_success
```

```ini
# pytest.ini
[pytest]
testpaths = tests
markers =
    smoke: critical smoke tests
    regression: comprehensive regression tests
    selenium: browser tests with Selenium
    playwright: browser tests with Playwright
```

```python
import pytest

def test_invalid_number():
    with pytest.raises(ValueError, match="invalid literal"):
        int("abc")

@pytest.mark.skip(reason="Feature unavailable in test environment")
def test_feature_not_enabled():
    pass

@pytest.mark.xfail(reason="Known tracked defect", strict=True)
def test_known_bug():
    assert False
```

- **skip**: no ejecuta el caso.
- **xfail**: registra fallo esperado; con strict=True, un XPASS provoca fallo de suite.
- **assert:** valida una condición. En UI dinámica no reemplaza una espera por estado; Playwright ofrece `expect()` y Selenium `WebDriverWait`.

## 17. Comandos y reporte

| Comando | Uso |
|---|---|
| python -m pytest -q | Modo conciso |
| python -m pytest -v | Detallado |
| python -m pytest -s | Mostrar salida capturada en tiempo real |
| python -m pytest tests/test_login.py | Ejecutar un archivo |
| python -m pytest tests/test_login.py::test_valid_login | Ejecutar un test |
| python -m pytest -k login | Filtrar por expresión/nombre |
| python -m pytest -m smoke | Filtrar por marker |
| python -m pytest --maxfail=1 | Parar tras un fallo |
| python -m pytest --lf | Reejecutar fallidos de ejecución anterior |
| python -m pytest --collect-only -q | Revisar recolección |
| python -m pytest --junitxml=reports/results.xml | Generar reporte JUnit XML |
| python -m pytest -n 2 | Paralelo con pytest-xdist instalado |

Pytest retorna exit codes: 0 todos pasaron; 1 tests fallidos; 2 interrupción; 3 error interno; 4 error de uso; 5 no se recolectaron tests. Un pipeline debe tratar "no tests collected" como problema cuando esperaba ejecutar pruebas.

## 18. Pytest hooks y buenas prácticas

Fixtures no son idénticas a los hooks. Fixtures proveen dependencias y ciclo de vida; hooks intervienen en eventos del runner (por ejemplo `pytest_runtest_makereport` para capturar resultados).

- No compartir driver/page globales.
- Datos independientes por test.
- Limpiar recursos aunque fallen asserts.
- Evaluar resultados reales, no solo que el click se ejecutó.
- Automatizar reportes, no ocultar errores con `try/except` ni reintentos ilimitados.

# Parte III. Selenium WebDriver con Python

## 19. Qué es Selenium y cómo funciona

Selenium WebDriver automatiza navegadores mediante una API compatible con el protocolo WebDriver. El test Python envía comandos al navegador a través de su driver. Con Selenium Grid o Remote WebDriver, el navegador puede ejecutarse en otra máquina.

```mermaid
flowchart LR
    T[Python test / Pytest] --> S[Selenium WebDriver client]
    S --> D[Browser driver / Remote WebDriver]
    D --> B[Chrome / Firefox / Edge]
    B --> A[Application under test]
```

| Concepto | Significado |
|---|---|
| WebDriver | Sesión y operaciones del navegador |
| WebElement | Referencia a un elemento localizado en DOM |
| By | Estrategias de localización |
| WebDriverWait | Espera por una condición |
| expected_conditions | Funciones que identifican estados esperados (EC) |
| ActionChains | Secuencias de interacción avanzada |
| Options | Configuración del navegador |
| Service | Configuración del proceso driver local |

### 19.1 Instalación

```bash
python -m pip install selenium pytest
```

Con Selenium 4 moderno, Selenium Manager puede resolver y gestionar el driver automáticamente al crear una sesión cuando corresponde. También requiere que el entorno pueda acceder a los ejecutables/navegadores necesarios. En empresas con proxy o CI restringido suele usarse una imagen preconfigurada o un driver compatible aprobado.

### 19.2 Primer script

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
try:
    driver.get("data:text/html,<h1>Hello QA</h1>")
    heading = driver.find_element(By.TAG_NAME, "h1")
    assert heading.text == "Hello QA"
finally:
    driver.quit()
```

### 19.3 Headless y navegador remoto

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument("--headless=new")
options.add_argument("--window-size=1440,900")
driver = webdriver.Chrome(options=options)
try:
    driver.get("data:text/html,<title>Smoke</title>")
    assert driver.title == "Smoke"
finally:
    driver.quit()
```

Para Grid, configura un servidor autorizado y usa `webdriver.Remote(command_executor=grid_url, options=options)`. Nunca asumas que headless reproduce todas las condiciones exactas de un navegador visible; verifica viewport, recursos y entorno.

## 20. Métodos de Selenium más usados

| Método | Descripción |
|---|---|
| driver.get(url) | Navegar |
| driver.current_url | URL actual |
| driver.title | Título |
| driver.back(), forward(), refresh() | Navegación |
| driver.find_element(by, value) | Primera coincidencia; error si no encuentra |
| driver.find_elements(by, value) | Lista de coincidencias; vacía si no encuentra |
| driver.get_cookies() | Obtener cookies |
| driver.switch_to | Targets: ventanas, frames, alerts, elementos activos |
| driver.execute_script(script, *args) | Ejecutar JavaScript en el contexto actual |
| driver.save_screenshot(path) | Guardar captura |
| driver.close() | Cerrar ventana actual |
| driver.quit() | Finalizar sesión completa |
| element.click() | Click |
| element.send_keys(text) | Ingresar teclas |
| element.clear() | Limpiar campo |
| element.text | Texto visible |
| element.get_dom_attribute(name) | Atributo declarado en DOM |
| element.get_property(name) | Propiedad de DOM |
| element.get_attribute(name) | Acceso de conveniencia a propiedad/atributo |
| element.is_displayed(), is_enabled(), is_selected() | Consultar estado |
| element.find_element(...) | Buscar dentro de un elemento |

## 21. Locators, CSS y XPath

```python
from selenium.webdriver.common.by import By

EMAIL = (By.ID, "email")
PASSWORD = (By.NAME, "password")
SUBMIT = (By.CSS_SELECTOR, "button[type='submit']")
LOGIN_LINK = (By.LINK_TEXT, "Sign in")
DASHBOARD = (By.XPATH, "//h2[normalize-space()='Dashboard']")

# En un test real:
# driver.find_element(*EMAIL).send_keys("qa-user")
```

`*EMAIL` desempaqueta la tupla en dos argumentos. `WebDriverWait(...).until(EC.visibility_of_element_located(EMAIL))` recibe la tupla completa.

| Strategy | Example |
|---|---|
| By.ID | "email" |
| By.NAME | "password" |
| By.CLASS_NAME | "product" (una clase, no una secuencia separada por espacios) |
| By.TAG_NAME | "button" |
| By.LINK_TEXT | "Sign in" |
| By.PARTIAL_LINK_TEXT | "Details" |
| By.CSS_SELECTOR | "[data-testid='search']" |
| By.XPATH | "//button[normalize-space()='Search']" |

### 21.1 CSS cheat sheet

| Selector | Selección |
|---|---|
| #email | ID email |
| .product | Clase product |
| input[name="email"] | Tipo y atributo |
| [data-testid="login-button"] | Atributo estable |
| .cart .total | Descendiente |
| .cart > .total | Hijo directo |
| button[disabled] | Atributo disabled |
| input[type="checkbox"]:checked | Checkbox seleccionado |

### 21.2 XPath cheat sheet

| XPath | Selección |
|---|---|
| //input[@id='email'] | Input con id |
| //button[normalize-space()='Sign in'] | Botón con texto exacto normalizado |
| //div[contains(@class,'product')] | Div con substring en atributo class (puede producir coincidencias adicionales) |
| //section[@id='cart']//button | Botón descendiente |
| //tr[td[normalize-space()='Mouse']] | Fila con celda determinada |
| //tr[td[normalize-space()='Mouse']]//button | Botón dentro de esa fila |
| (//li[@class='item'])[1] | Primera coincidencia global |
| .//button | Descendientes desde un WebElement |

Usa un locator estable, corto y único. Evita dependencias de índices, XPath absolutos y clases de estilo cambiantes. Si construyes selectores con valores dinámicos externos, escapa correctamente; preferir buscar por atributo de ID o filtrar datos ya recuperados.

## 22. Waits y sincronización: fundamental para SDET

| Wait | Descripción |
|---|---|
| Implicit wait | Configura búsqueda de elementos a nivel sesión; no espera toda condición |
| Explicit wait | Polling hasta que una condición específica se cumple |
| Fluent-style wait | WebDriverWait con timeout, poll_frequency e ignored_exceptions personalizados |
| time.sleep | Pausa fija, no sabe si aplicación está lista; evitar para sincronizar |

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.by import By
from selenium.common.exceptions import StaleElementReferenceException

# Ejemplo dentro de un test, con driver inicializado:
def wait_for_dashboard(driver):
    wait = WebDriverWait(
        driver,
        timeout=10,
        poll_frequency=0.2,
        ignored_exceptions=(StaleElementReferenceException,),
    )
    button = wait.until(EC.element_to_be_clickable((By.ID, "login")))
    button.click()
    return wait.until(
        EC.visibility_of_element_located((By.ID, "dashboard"))
    )
```

El timeout de Selenium se expresa en **segundos**. No mezcles tiempos implícitos y explícitos porque dificulta predecir el tiempo de espera.

| Expected Condition | Cuándo usar |
|---|---|
| presence_of_element_located(locator) | Existe en DOM, no necesariamente visible |
| visibility_of_element_located(locator) | Presente y visible |
| element_to_be_clickable(locator) | Visible y habilitado; un overlay todavía puede interceptar |
| invisibility_of_element_located(locator) | Loader desaparece o no visible |
| text_to_be_present_in_element(locator, text) | Contiene texto esperado |
| staleness_of(element) | Referencia dejó de representar DOM vigente |
| url_contains(text) | Ruta/URL actual incluye valor |
| frame_to_be_available_and_switch_to_it(locator) | Frame disponible; cambia contexto |
| alert_is_present() | Modal JavaScript disponible |
| number_of_windows_to_be(n) | Cantidad de handles esperada |

Espera una condición de negocio, no solo un componente visible. Ejemplo: verificar confirmación de pedido e ID, además de que desapareció el spinner.

## 23. Interacciones con elementos

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import Select

def fill_profile(driver):
    field = driver.find_element(By.ID, "username")
    field.clear()
    field.send_keys("qa-user")
    country = Select(driver.find_element(By.ID, "country"))
    country.select_by_visible_text("Mexico")
    box = driver.find_element(By.ID, "terms")
    if not box.is_selected():
        box.click()
    field.send_keys(Keys.TAB)
```

`Select` funciona con HTML `<select>`; para un control custom usa clicks y locators. Para upload con input file, envía la ruta absoluta del archivo.

### 23.1 ActionChains

```python
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.common.by import By

def hover_menu(driver):
    menu = driver.find_element(By.ID, "menu")
    ActionChains(driver).move_to_element(menu).perform()

def move_item(driver):
    source = driver.find_element(By.ID, "source")
    target = driver.find_element(By.ID, "target")
    ActionChains(driver).drag_and_drop(source, target).perform()
```

También existen `double_click()`, `context_click()`, `click_and_hold()`, `release()`, `key_down()` y `key_up()`.

### 23.2 JavaScript execution

```python
def scroll_to_element(driver, element):
    driver.execute_script(
        "arguments[0].scrollIntoView({block: 'center'});",
        element,
    )
```

No uses JS click como solución universal: puede saltarse condiciones reales de interacción del usuario y ocultar un fallo de UI.

## 24. Ventanas, tabs, iframes y alertas

```python
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

def open_details(driver):
    original = driver.current_window_handle
    before = set(driver.window_handles)
    driver.find_element(By.ID, "open-details").click()
    WebDriverWait(driver, 10).until(EC.new_window_is_opened(list(before)))
    new_handles = set(driver.window_handles) - before
    assert len(new_handles) == 1
    driver.switch_to.window(new_handles.pop())
    try:
        assert "Details" in driver.title
    finally:
        driver.close()
        driver.switch_to.window(original)

def handle_frame(driver):
    wait = WebDriverWait(driver, 10)
    wait.until(EC.frame_to_be_available_and_switch_to_it((By.ID, "frame")))
    try:
        wait.until(EC.element_to_be_clickable((By.ID, "confirm"))).click()
    finally:
        driver.switch_to.default_content()

def accept_alert(driver):
    alert = WebDriverWait(driver, 10).until(EC.alert_is_present())
    assert alert.text == "Confirm action"
    alert.accept()
```

## 25. Errores y excepciones de Selenium

| Exception | Causa probable | Solución |
|---|---|---|
| NoSuchElementException | Locator incorrecto/DOM incorrecto | Verificar ID, frame, estado y espera |
| StaleElementReferenceException | Elemento reemplazado por actualización DOM | Relocalizar usando locator; no cachear referencias dinámicas |
| TimeoutException | Condición no cumplida | Diagnosticar UI, red, datos, ambiente; no aumentar sin evidencia |
| ElementNotInteractableException | Elemento no interactuable | Verificar visibilidad/estado/locator |
| ElementClickInterceptedException | Overlay u otro elemento intercepta click | Esperar desaparición del overlay y listo real |
| InvalidSelectorException | Sintaxis inválida | Corregir CSS/XPath |
| NoSuchWindowException | Ventana cerrada o handle inválido | Cambiar a handle válido |
| NoSuchFrameException | Frame incorrecto/no cargado | Esperar y cambiar contexto |
| NoAlertPresentException | Alert inexistente | Esperar alert |
| SessionNotCreatedException | Driver/navegador/entorno incompatible | Revisar configuración y logs |
| WebDriverException | Sesión/proceso/comunicación | Revisar diagnóstico de infraestructura |

**Stale example:** en vez de guardar un WebElement antes de actualizar una tabla, conserva su locator y realiza una búsqueda nueva después del cambio. Evita capturar cualquier excepción como si el test hubiera pasado.

## 26. Page Object Model y uso con Pytest

POM encapsula locators y operaciones en objetos de página. El test conserva las expectativas de negocio. El proyecto local completo de la Parte V incluye un LoginPage y una fixture reutilizable lista para copiar.

```python
# Ejemplo autónomo de clase; require driver ya creado.
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class SearchPage:
    SEARCH = (By.ID, "search")
    SUBMIT = (By.ID, "search-button")
    RESULTS = (By.CSS_SELECTOR, "[data-testid='result']")

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 10)

    def search(self, query):
        field = self.wait.until(EC.visibility_of_element_located(self.SEARCH))
        field.clear()
        field.send_keys(query)
        self.wait.until(EC.element_to_be_clickable(self.SUBMIT)).click()

    def result_names(self):
        rows = self.wait.until(EC.visibility_of_all_elements_located(self.RESULTS))
        return [row.text for row in rows]
```

Este ejemplo espera al menos un resultado visible; un escenario de búsqueda sin resultados necesita una condición explícita de estado vacío. En apps con filtros asincrónicos, espera la finalización de la búsqueda antes de leer filas.

## 27. Selenium para desktop y caso QX Insight

Selenium apunta a contenido web. Para una app de escritorio con Chromium embebido que exponga una interfaz compatible, puedes evaluar:

```python
from selenium.webdriver.chrome.options import Options

def desktop_chromium_options(executable_path: str) -> Options:
    options = Options()
    options.binary_location = executable_path
    return options
```

Esto no garantiza que cualquier .exe funcione con ChromeDriver. Confirma compatibilidad entre app, Chromium, driver y su forma de iniciar una sesión; los controles nativos necesitan una solución desktop (por ejemplo, Ranorex en un entorno compatible). En tu ejercicio previo de QX Insight trabajaste con binary_location y POM: explica esa distinción si sale en entrevista.

---

# Parte IV. Playwright con Python

## 28. Qué es Playwright y su arquitectura

Playwright automatiza Chromium, Firefox y WebKit mediante APIs propias. Proporciona localización resiliente, aislamiento mediante contextos, sincronización por acción y assertions específicas de web, routing de red, trace y screenshots. Python ofrece sync_api y async_api.

```mermaid
flowchart LR
    P[Pytest test] --> PW[Playwright library]
    PW --> B[Browser]
    B --> C1[BrowserContext 1]
    B --> C2[BrowserContext 2]
    C1 --> PG1[Page / Tab]
    C2 --> PG2[Page / Tab]
```

| Clase | Responsabilidad |
|---|---|
| Playwright | Acceso a tipos de navegador y APIs |
| BrowserType | chromium, firefox, webkit |
| Browser | Instancia |
| BrowserContext | Sesión aislada (cookies y almacenamiento) |
| Page | Tab/ventana |
| Locator | Forma de localizar elementos cuando se utilizan |
| FrameLocator | Localizar dentro de iframe |
| APIRequestContext | Cliente HTTP |
| expect | Assertions con reintentos para locators/estado web |

### 28.1 Instalación y ejecución

```bash
python -m pip install playwright pytest-playwright
python -m playwright install chromium
# Para incluir dependencias de sistema en una imagen Linux compatible:
# python -m playwright install --with-deps chromium
```

```python
# primer_playwright.py
from playwright.sync_api import sync_playwright, expect

with sync_playwright() as pw:
    browser = pw.chromium.launch(headless=True)
    try:
        context = browser.new_context()
        try:
            page = context.new_page()
            page.set_content("<h1>Hello QA</h1>")
            expect(page.get_by_role("heading", name="Hello QA")).to_be_visible()
        finally:
            context.close()
    finally:
        browser.close()
```

```bash
python primer_playwright.py
```

El flujo manual es útil para scripts; en una suite con Pytest usa las fixtures del plugin para gestionar el ciclo de vida.

### 28.2 Playwright + Pytest

```python
# test_first_playwright.py
from playwright.sync_api import Page, expect

def test_simple_heading(page: Page):
    page.set_content("<h1>Dashboard</h1>")
    expect(page.get_by_role("heading", name="Dashboard")).to_be_visible()
```

```bash
python -m pytest test_first_playwright.py --browser chromium --headed
python -m pytest test_first_playwright.py --browser chromium --tracing retain-on-failure
```

**Diferencia con TypeScript:** en Python usamos Pytest + pytest-playwright, no el runner Node `@playwright/test` ni configuraciones TypeScript. El plugin maneja fixtures como browser, context, page, browser_type y opciones de ejecución. Si creas contextos manualmente, las opciones CLI no se aplican de forma automática a todos ellos.

## 29. Locators y selector strategy

```python
def login_locators(page):
    return {
        "email": page.get_by_label("Email"),
        "password": page.get_by_label("Password"),
        "submit": page.get_by_role("button", name="Sign in"),
        "navigation": page.get_by_test_id("navigation"),
        "dashboard": page.get_by_role("heading", name="Dashboard"),
    }
```

| Locator | Cuándo usar |
|---|---|
| page.get_by_role("button", name="Save") | Rol accesible y nombre |
| page.get_by_label("Email") | Campo asociado a label |
| page.get_by_text("No results") | Texto visible |
| page.get_by_placeholder("Search") | Placeholder cuando corresponde |
| page.get_by_test_id("save-button") | Atributo data-testid |
| page.get_by_alt_text("Logo") | Texto alternativo |
| page.locator("#email") | CSS |
| page.locator("xpath=//button[...]") | XPath cuando es imprescindible |
| locator.filter(has_text="Mouse") | Reducir coincidencias |
| locator.first, last, nth(i) | Posición cuando el orden es parte del requisito |

Prefiere locators semánticos o test IDs estables. Playwright es estricto para acciones sobre un elemento: si coinciden varios, debe desambiguarse; elegir `first` no soluciona necesariamente un selector malo.

### 29.1 Locator vs ElementHandle

Locator describe cómo encontrar un elemento y vuelve a resolverlo cuando se realizan operaciones o assertions. ElementHandle referencia un nodo específico de DOM y puede quedar detached. Por lo tanto, prioriza Locator.

## 30. Auto-waiting y assertions

Playwright aplica condiciones de actionability según la acción. Para click revisa, entre otros criterios, que el locator resuelva un objetivo, que esté visible, estable, habilitado y pueda recibir eventos. Para `fill` verifica el estado apropiado de edición. Esto no equivale a conocer los estados de negocio.

```python
from playwright.sync_api import expect

def submit_order(page):
    page.get_by_role("button", name="Submit").click()
    expect(page.get_by_test_id("status")).to_have_text("Completed", timeout=10000)
```

El timeout de Playwright se mide en **milisegundos** (10 segundos = 10_000). Las assertions con expect sobre locators reintentan la condición hasta éxito/timeout; un `assert locator.is_visible()` es una consulta inmediata, no una espera equivalente.

| Assertion | Valida |
|---|---|
| expect(locator).to_be_visible() | Visible |
| to_be_hidden() | Oculto/no presente |
| to_have_text("Text") | Texto esperado |
| to_contain_text("partial") | Texto parcial |
| to_have_count(3) | Número de coincidencias |
| to_have_value("abc") | Valor del control |
| to_be_checked() | Selección check/radio compatible |
| to_be_enabled(), to_be_disabled() | Estado |
| expect(page).to_have_url(...) | URL |
| expect(page).to_have_title(...) | Título |
| expect(api_response).to_be_ok() | HTTP 2xx |

Evita `page.wait_for_timeout()` para resolver timing. Evita `force=True` salvo caso justificado porque deshabilita ciertas verificaciones de acción. Espera la UI/response relevante. No uses networkidle como criterio universal de estar listo: una app puede mantener conexiones abiertas o iniciar tráfico posterior.

## 31. Métodos frecuentes

| Necesidad | Método |
|---|---|
| Navegar | page.goto(url), go_back(), reload() |
| Click | locator.click() |
| Escribir | locator.fill("value") |
| Presionar tecla | locator.press("Enter") |
| Hover | locator.hover() |
| Checkbox | locator.check(), uncheck() |
| Select HTML | locator.select_option(label="Mexico") |
| Arrastrar | source.drag_to(target) |
| Texto | locator.inner_text() |
| Textos colección | locator.all_inner_texts() |
| Contar | locator.count() |
| Atributo | locator.get_attribute("data-id") |
| Evaluar JS | page.evaluate(...) |
| Screenshot | page.screenshot(path="screen.png", full_page=True) |
| Localizar por test ID | page.get_by_test_id("...") |
| Cerrar | page.close(), context.close(), browser.close() |

```python
from playwright.sync_api import expect

def complete_profile(page):
    page.get_by_label("Username").fill("qa-user")
    page.get_by_label("Country").select_option(label="Mexico")
    page.get_by_label("Accept terms").check()
    expect(page.get_by_label("Username")).to_have_value("qa-user")
    expect(page.get_by_label("Accept terms")).to_be_checked()
```

`fill()` reemplaza el contenido de un campo editable; usa eventos de teclado si el comportamiento por tecla es parte del requisito.

## 32. Popups, frames, dialogs, upload y download

```python
from playwright.sync_api import expect

def test_popup(page):
    with page.expect_popup() as popup_info:
        page.get_by_role("link", name="Details").click()
    popup = popup_info.value
    expect(popup.get_by_role("heading", name="Details")).to_be_visible()

def confirm_iframe(page):
    frame = page.frame_locator("#payment")
    frame.get_by_role("button", name="Confirm").click()

def accept_dialog(page):
    page.once("dialog", lambda dialog: dialog.accept())
    page.get_by_role("button", name="Delete demo item").click()

def upload_file(page, path):
    page.locator('input[type="file"]').set_input_files(str(path))

def download_report(page, tmp_path):
    with page.expect_download() as info:
        page.get_by_role("button", name="Export").click()
    download = info.value
    destination = tmp_path / "report.csv"
    download.save_as(destination)
    assert destination.is_file()
```

Los listeners/event expectations deben instalarse antes de la acción que origina el evento. En ausencia de listeners, Playwright normalmente descarta dialogs. Si registras un handler, debes aceptar/descartar el modal para no bloquear la acción.

## 33. Network interception y mocking

Mocking permite simular respuestas de una dependencia para escenarios UI positivos, negativos y estados difíciles de reproducir. No valida que el backend real funcione.

```python
from playwright.sync_api import expect

def test_mocked_products(page):
    # Esta página ficticia se entrega sin acceder a Internet.
    def mock_document(route):
        route.fulfill(
            status=200,
            content_type="text/html",
            body="""<button id="load">Load</button><p id="result"></p>
                    <script>
                    document.querySelector('#load').onclick = async () => {
                      const response = await fetch('/api/products');
                      const products = await response.json();
                      document.querySelector('#result').textContent = products[0].name;
                    };
                    </script>""",
        )

    page.route("https://shop.example.test/", mock_document)
    page.route("**/api/products", lambda route: route.fulfill(
        status=200,
        json=[{"id": 1, "name": "Mouse"}],
    ))
    page.goto("https://shop.example.test/")

    with page.expect_response(lambda response:
            response.url.endswith("/api/products")
            and response.request.method == "GET") as network:
        page.get_by_role("button", name="Load").click()

    assert network.value.status == 200
    expect(page.locator("#result")).to_have_text("Mouse")
```

- `route.fulfill()`: responde de forma controlada.
- `route.continue_()`: deja pasar la request (si corresponde).
- `route.abort()`: simula interrupción.
- `page.on("request", callback)`: observa requests.
- `page.on("response", callback)`: observa respuestas.

Para aplicaciones que usan service workers, revisa si interfieren con routing o captura de requests. Considera deshabilitarlos en el contexto de pruebas cuando el diseño lo justifique.

## 34. API testing con Playwright Python

```python
import os
from playwright.sync_api import sync_playwright, expect

def check_health():
    with sync_playwright() as pw:
        request = pw.request.new_context(
            base_url=os.environ["API_URL"],
            extra_http_headers={"Authorization": "Bearer " + os.environ["API_TOKEN"]},
        )
        try:
            response = request.get("/health")
            expect(response).to_be_ok()
            assert response.status == 200
            assert response.json()["status"] == "UP"
        finally:
            request.dispose()
```

`APIRequestContext` también admite post, put, patch y delete. `page.request` comparte almacenamiento de cookies del contexto de browser; un request context independiente es útil para separación de sesiones. Valida contratos, valores de negocio y efectos, no solo status.

## 35. Sesiones, auth state y aislamiento

```python
from playwright.sync_api import expect

def save_authenticated_state(browser, base_url, user, password, state_path):
    context = browser.new_context()
    try:
        page = context.new_page()
        page.goto(base_url + "/login")
        page.get_by_label("Email").fill(user)
        page.get_by_label("Password").fill(password)
        page.get_by_role("button", name="Sign in").click()
        expect(page.get_by_role("heading", name="Dashboard")).to_be_visible()
        context.storage_state(path=state_path)
    finally:
        context.close()
```

Para reutilizar: `browser.new_context(storage_state=state_path)`. Proteger auth state como secreto y excluirlo de Git. La reutilización no debe generar interferencia entre tests (especialmente los que modifican el mismo usuario). Usa login real en escenarios de autenticación.

## 36. Screenshots, videos, tracing y debugging

```bash
python -m pytest tests/test_playwright.py --headed --slowmo 250
python -m pytest tests/test_playwright.py --tracing retain-on-failure --screenshot only-on-failure --video retain-on-failure
# Abrir una ruta de trace.zip concreta generada por el test:
python -m playwright show-trace test-results/RUTA_DEL_TEST/trace.zip
```

```python
# Script manual, no depende del plugin:
from playwright.sync_api import sync_playwright

def capture_trace(destination):
    with sync_playwright() as pw:
        browser = pw.chromium.launch()
        try:
            context = browser.new_context()
            try:
                context.tracing.start(screenshots=True, snapshots=True, sources=True)
                page = context.new_page()
                page.set_content("<h1>Trace example</h1>")
                page.get_by_role("heading").wait_for()
                context.tracing.stop(path=destination)
            finally:
                context.close()
        finally:
            browser.close()
```

Los traces pueden contener datos, headers, DOM y otras evidencias sensibles; aplicar políticas de almacenamiento, retención y acceso.

## 37. Excepciones y diagnóstico en Playwright

| Error | Causa habitual | Qué revisar |
|---|---|---|
| playwright.sync_api.TimeoutError | Operación no completa antes del timeout | Locator, readiness, red, estado |
| AssertionError | expect/assert no satisface expectativa | Resultado funcional, tiempo, evidencia |
| Error con strict mode violation | Múltiples coincidencias | Locator único y semántico |
| Error por target/browser/page cerrado | Sesión cerrada | Ciclo de vida y concurrencia |
| Error por locator no editable/acción no válida | Estado o tipo de control | Acción y semántica correcta |
| Error de browser launch | Browser no instalado o dependencias faltantes | Instalación, versión y entorno |

El tipo exacto/mensaje puede variar por versión. Usa la excepción Playwright exportada `from playwright.sync_api import TimeoutError as PlaywrightTimeoutError` para distinguir timeouts específicos.

## 38. API síncrona vs asíncrona

La mayoría de las suites Python con pytest-playwright pueden usar API síncrona. Una aplicación asíncrona puede requerir API async y soporte de fixtures correspondiente. No llames sync_api dentro de un asyncio loop activo.

```python
import asyncio
from playwright.async_api import async_playwright, expect

async def main():
    async with async_playwright() as pw:
        browser = await pw.chromium.launch()
        try:
            page = await browser.new_page()
            await page.set_content("<h1>Async</h1>")
            await expect(page.get_by_role("heading")).to_have_text("Async")
        finally:
            await browser.close()

if __name__ == "__main__":
    asyncio.run(main())
```

# Parte V. Proyecto práctico: la misma aplicación con ambos frameworks

## 39. Objetivo y estructura

Construiremos una pequeña app HTML local para practicar login válido/inválido, un listado de productos, filtro de búsqueda y estado sin resultados. El login es únicamente una simulación de UI, no una implementación de seguridad/autenticación real.

Crea los siguientes archivos en un directorio nuevo llamado `qa-lab`. Todo el código está incluido en este documento; no es necesario descargar una web externa.

```text
qa-lab/
├── app/
│   └── index.html
├── pages/
│   ├── __init__.py           # vacío
│   ├── selenium_shop.py
│   └── playwright_shop.py
├── tests/
│   ├── test_selenium.py
│   └── test_playwright.py
├── conftest.py
├── pytest.ini
├── requirements.txt
└── .gitignore
```

### 39.1 Aplicación local

**app/index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>QA Lab</title>
  <style>
    body { font: 16px system-ui, sans-serif; margin: 2rem; max-width: 700px; }
    label { display: block; margin-top: 1rem; }
    input, button { padding: .5rem; margin: .25rem 0; }
    [hidden] { display: none !important; }
    #error { color: #b00020; }
  </style>
</head>
<body>
  <h1>QA Lab</h1>
  <form id="login-form">
    <label for="username">Username</label>
    <input id="username" name="username" required>
    <label for="password">Password</label>
    <input id="password" name="password" type="password" required>
    <button id="login" type="submit">Sign in</button>
    <p id="error" role="alert" hidden>Invalid credentials</p>
  </form>

  <section id="dashboard" hidden>
    <h2>Dashboard</h2>
    <form id="search-form">
      <label for="search">Product search</label>
      <input id="search" name="search">
      <button id="search-button" type="submit">Search</button>
    </form>
    <ul id="products"></ul>
    <p id="empty" hidden>No results</p>
    <button id="logout">Sign out</button>
  </section>

  <script>
    const $ = (id) => document.getElementById(id);
    const catalog = ["Mouse", "Keyboard", "Monitor"];
    function renderProducts(query = "") {
      const matches = catalog.filter(name =>
        name.toLowerCase().includes(query.trim().toLowerCase()));
      $("products").replaceChildren();
      for (const name of matches) {
        const item = document.createElement("li");
        item.dataset.testid = "product";
        item.textContent = name;
        $("products").append(item);
      }
      $("empty").hidden = matches.length !== 0;
    }
    $("login-form").addEventListener("submit", event => {
      event.preventDefault();
      const valid = $("username").value === "qa-user"
        && $("password").value === "demo-only";
      $("error").hidden = valid;
      if (valid) {
        $("login-form").hidden = true;
        $("dashboard").hidden = false;
        renderProducts();
      }
    });
    $("search-form").addEventListener("submit", event => {
      event.preventDefault();
      renderProducts($("search").value);
    });
    $("logout").addEventListener("click", () => {
      $("dashboard").hidden = true;
      $("login-form").hidden = false;
      $("login-form").reset();
      $("search-form").reset();
      $("error").hidden = true;
    });
  </script>
</body>
</html>
```

### 39.2 Dependencias y configuración

**requirements.txt**

```text
pytest
selenium
playwright
pytest-playwright
pytest-xdist
```

Después de comprobar compatibilidad, fija las versiones concretas con un mecanismo de lock o un archivo reproducible.

**pytest.ini**

```ini
[pytest]
testpaths = tests
markers =
    smoke: critical business scenarios
    regression: regression scenarios
    selenium: Selenium browser tests
    playwright: Playwright browser tests
```

**.gitignore**

```gitignore
.venv/
__pycache__/
.pytest_cache/
reports/
test-results/
.env
auth-state.json
```

**conftest.py**

```python
# file: conftest.py
from pathlib import Path
import os
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

@pytest.fixture(scope="session")
def app_url():
    return (Path(__file__).resolve().parent / "app" / "index.html").as_uri()

@pytest.fixture
def driver():
    options = Options()
    if os.getenv("SELENIUM_HEADED") != "1":
        options.add_argument("--headless=new")
    options.add_argument("--window-size=1440,900")
    browser = webdriver.Chrome(options=options)
    try:
        yield browser
    finally:
        browser.quit()
```

No definimos una fixture `page` manual: la proporciona pytest-playwright. Ambos frameworks usan la misma URL file:// y no necesitan un servidor HTTP para estos casos. Para tests de red, autenticación real, cookies, CORS o backend, usa una aplicación HTTP de pruebas.

## 40. Implementación Selenium

**pages/selenium_shop.py**

```python
# file: pages/selenium_shop.py
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class SeleniumShop:
    USERNAME = (By.ID, "username")
    PASSWORD = (By.ID, "password")
    LOGIN = (By.ID, "login")
    DASHBOARD = (By.CSS_SELECTOR, "#dashboard h2")
    ERROR = (By.ID, "error")
    SEARCH = (By.ID, "search")
    SEARCH_BUTTON = (By.ID, "search-button")
    PRODUCTS = (By.CSS_SELECTOR, '[data-testid="product"]')
    EMPTY = (By.ID, "empty")
    LOGOUT = (By.ID, "logout")

    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, timeout=10)

    def open(self, url):
        self.driver.get(url)
        self.wait.until(EC.visibility_of_element_located(self.USERNAME))

    def login(self, username, password):
        user = self.wait.until(EC.visibility_of_element_located(self.USERNAME))
        user.clear()
        user.send_keys(username)
        secret = self.driver.find_element(*self.PASSWORD)
        secret.clear()
        secret.send_keys(password)
        self.wait.until(EC.element_to_be_clickable(self.LOGIN)).click()

    def dashboard_text(self):
        return self.wait.until(EC.visibility_of_element_located(self.DASHBOARD)).text

    def error_text(self):
        return self.wait.until(EC.visibility_of_element_located(self.ERROR)).text

    def search(self, query):
        field = self.wait.until(EC.visibility_of_element_located(self.SEARCH))
        field.clear()
        field.send_keys(query)
        self.wait.until(EC.element_to_be_clickable(self.SEARCH_BUTTON)).click()

    def product_names(self):
        return [row.text for row in self.driver.find_elements(*self.PRODUCTS)]

    def wait_for_product_count(self, expected):
        self.wait.until(lambda driver:
            len(driver.find_elements(*self.PRODUCTS)) == expected)

    def empty_message(self):
        return self.wait.until(EC.visibility_of_element_located(self.EMPTY)).text

    def logout(self):
        self.wait.until(EC.element_to_be_clickable(self.LOGOUT)).click()

    def login_form_visible(self):
        return self.wait.until(EC.visibility_of_element_located(self.USERNAME)).is_displayed()
```

**tests/test_selenium.py**

```python
# file: tests/test_selenium.py
import pytest
from pages.selenium_shop import SeleniumShop

pytestmark = pytest.mark.selenium

@pytest.fixture
def shop(driver, app_url):
    instance = SeleniumShop(driver)
    instance.open(app_url)
    return instance

@pytest.mark.smoke
def test_valid_login(shop):
    shop.login("qa-user", "demo-only")
    assert shop.dashboard_text() == "Dashboard"
    shop.wait_for_product_count(3)
    assert shop.product_names() == ["Mouse", "Keyboard", "Monitor"]

@pytest.mark.regression
@pytest.mark.parametrize("username,password", [
    ("unknown", "demo-only"),
    ("qa-user", "wrong"),
])
def test_invalid_login(shop, username, password):
    shop.login(username, password)
    assert shop.error_text() == "Invalid credentials"

@pytest.mark.regression
def test_product_search(shop):
    shop.login("qa-user", "demo-only")
    shop.dashboard_text()
    shop.search("mouse")
    shop.wait_for_product_count(1)
    assert shop.product_names() == ["Mouse"]

@pytest.mark.regression
def test_no_products(shop):
    shop.login("qa-user", "demo-only")
    shop.dashboard_text()
    shop.search("missing")
    assert shop.empty_message() == "No results"
    assert shop.product_names() == []

@pytest.mark.regression
def test_logout(shop):
    shop.login("qa-user", "demo-only")
    shop.dashboard_text()
    shop.logout()
    assert shop.login_form_visible()
```

## 41. Implementación Playwright

**pages/playwright_shop.py**

```python
# file: pages/playwright_shop.py
from playwright.sync_api import Page

class PlaywrightShop:
    def __init__(self, page: Page):
        self.page = page
        self.username = page.get_by_label("Username")
        self.password = page.get_by_label("Password")
        self.login_button = page.get_by_role("button", name="Sign in")
        self.dashboard = page.get_by_role("heading", name="Dashboard")
        self.error = page.get_by_role("alert")
        self.search_input = page.get_by_label("Product search")
        self.search_button = page.get_by_role("button", name="Search")
        self.products = page.get_by_test_id("product")
        self.empty = page.get_by_text("No results", exact=True)
        self.logout_button = page.get_by_role("button", name="Sign out")

    def open(self, url):
        self.page.goto(url)

    def login(self, username, password):
        self.username.fill(username)
        self.password.fill(password)
        self.login_button.click()

    def search(self, query):
        self.search_input.fill(query)
        self.search_button.click()

    def logout(self):
        self.logout_button.click()
```

**tests/test_playwright.py**

```python
# file: tests/test_playwright.py
import pytest
from playwright.sync_api import Page, expect
from pages.playwright_shop import PlaywrightShop

pytestmark = pytest.mark.playwright

@pytest.fixture
def shop(page: Page, app_url):
    instance = PlaywrightShop(page)
    instance.open(app_url)
    return instance

@pytest.mark.smoke
def test_valid_login(shop):
    shop.login("qa-user", "demo-only")
    expect(shop.dashboard).to_be_visible()
    expect(shop.products).to_have_text(["Mouse", "Keyboard", "Monitor"])

@pytest.mark.regression
@pytest.mark.parametrize("username,password", [
    ("unknown", "demo-only"),
    ("qa-user", "wrong"),
])
def test_invalid_login(shop, username, password):
    shop.login(username, password)
    expect(shop.error).to_have_text("Invalid credentials")
    expect(shop.error).to_be_visible()

@pytest.mark.regression
def test_product_search(shop):
    shop.login("qa-user", "demo-only")
    expect(shop.dashboard).to_be_visible()
    shop.search("mouse")
    expect(shop.products).to_have_text(["Mouse"])

@pytest.mark.regression
def test_no_products(shop):
    shop.login("qa-user", "demo-only")
    expect(shop.dashboard).to_be_visible()
    shop.search("missing")
    expect(shop.empty).to_be_visible()
    expect(shop.products).to_have_count(0)

@pytest.mark.regression
def test_logout(shop):
    shop.login("qa-user", "demo-only")
    expect(shop.dashboard).to_be_visible()
    shop.logout()
    expect(shop.username).to_be_visible()
    expect(shop.dashboard).to_be_hidden()
```

### 41.1 Ejecutar el laboratorio

Desde la raíz `qa-lab/`:

```bash
python -m venv .venv
# Activar venv según OS.
python -m pip install -r requirements.txt
python -m playwright install chromium

python -m pytest -q tests/test_selenium.py
python -m pytest -q tests/test_playwright.py --browser chromium
python -m pytest -m smoke
python -m pytest -m regression
python -m pytest -q -n 2
python -m pytest tests/test_playwright.py --tracing retain-on-failure
```

**Resultado esperado, no resultado de ejecución observado:** cada implementación contiene seis casos (login válido, dos inválidos parametrizados, búsqueda, sin resultados y logout), para un total de doce al ejecutar ambos con un navegador por suite.

Para ejecutar Selenium visualmente configura `SELENIUM_HEADED=1` en tu shell; para Playwright utiliza `--headed`. Selenium y Playwright requieren un navegador operativo; el proyecto necesita sus dependencias instaladas.

### 41.2 Extiende el laboratorio

1. Agrega validación de campos vacíos y confirma si HTML required bloquea submit.
2. Agrega búsqueda case-insensitive y espacios.
3. Agrega fixture de casos a partir de JSON.
4. Agrega screenshot ante fallo.
5. Ejecuta tests Playwright en Firefox (instala navegador primero). En Selenium crea DriverFactory para Firefox.
6. Agrega una latencia controlada en la búsqueda; identifica qué condiciones aseguran que el resultado corresponde al query actual.
7. Añade prueba de reset tras logout/login sin dependencia de otros tests.

---

# Parte VI. Arquitectura, CI/CD y diagnóstico

## 42. Selenium vs Playwright: equivalencias para entrevistas

| Tarea | Selenium Python | Playwright Python |
|---|---|---|
| Navegar | driver.get(url) | page.goto(url) |
| Localizar | driver.find_element(By.ID, "login") | page.locator("#login") / get_by_role |
| Lista de elementos | find_elements(...) | locator(...) + count/all_inner_texts |
| Click | element.click() | locator.click() |
| Texto | element.text | locator.inner_text() |
| Ingresar texto | clear() + send_keys() | fill() |
| Esperar visible | WebDriverWait(...).until(EC.visibility_of_element_located(...)) | expect(locator).to_be_visible() |
| Esperar texto | EC.text_to_be_present_in_element | expect(locator).to_have_text(...) / to_contain_text |
| Timeout | Segundos | Milisegundos |
| Frame | driver.switch_to.frame(...) | page.frame_locator(...) |
| Tabs | handles + switch_to.window | page.expect_popup / context.expect_page |
| Alert | switch_to.alert | page.on/once("dialog", handler) |
| Screenshot | driver.save_screenshot(path) | page.screenshot(path=...) |
| Cerrar | driver.quit() | context.close(), browser.close() (plugin puede gestionar) |
| API | Cliente HTTP separado, p. ej. requests | APIRequestContext incorporado |
| Network mocking | Depende de protocolos/herramientas y soporte | page.route/context.route |
| Paralelismo | Pytest-xdist, Grid y sesiones aisladas | Pytest-xdist y contextos aislados |
| Reportes | JUnit XML, screenshots, logs | JUnit XML, screenshots, trace y video |

**Cuándo elegir:** Selenium es una buena opción con infraestructura WebDriver/Grid existente o necesidades amplias de ecosistema e integración legacy. Playwright es atractivo para aplicaciones web modernas, contextos ligeros, testabilidad de red y diagnóstico de UI. Evalúa navegador, lenguaje, costo de mantenimiento, competencias del equipo y naturaleza de aplicación. No prometas que una herramienta elimina todo flakiness.

## 43. Estructura escalable de framework

```text
qa-framework/
├── pyproject.toml / requirements.txt
├── pytest.ini
├── conftest.py
├── config/              # URLs, parámetros; sin secretos
├── pages/               # Page Object Model
├── components/          # componentes UI reutilizables
├── api/                 # clients / DTOs
├── test_data/           # synthetic fixtures
├── utils/               # narrow reusable helpers
├── tests/
│   ├── ui/
│   ├── api/
│   └── integration/
└── reports/             # generated
```

- **POM:** encapsula locators y operaciones; tests contienen assertions de negocio (o assertion helpers).
- **Factory:** decide navegador/cliente a partir de configuración.
- **Dependency Injection:** driver/page se pasa a una clase.
- **Builder:** genera datos de prueba de forma explícita.
- **Component Object:** modela un widget compartido (navbar, tabla, modal).
- **Fixture:** lifecycle y aislamiento de recursos.
- **BasePage:** solo comportamiento transversal justificado; evitar jerarquías profundas.

### 43.1 Ejemplo de configuración sin secretos hardcodeados

```python
import os
from dataclasses import dataclass

@dataclass(frozen=True)
class Settings:
    base_url: str
    username: str
    password: str

def load_settings() -> Settings:
    required = ("BASE_URL", "TEST_USER", "TEST_PASSWORD")
    missing = [name for name in required if not os.getenv(name)]
    if missing:
        raise RuntimeError("Missing settings: " + ", ".join(missing))
    return Settings(os.environ["BASE_URL"], os.environ["TEST_USER"], os.environ["TEST_PASSWORD"])
```

No imprimas settings completos si contienen secretos. Usa cuentas sintéticas, variables de entorno o secretos de CI y separa entornos.

## 44. Screenshots de Selenium solo ante fallo

Puedes añadir este hook y fixture al conftest.py del laboratorio, reemplazando la fixture anterior por esta versión. El hook guarda el informe de cada fase; la fixture captura el fallo de llamada antes de cerrar el navegador.

```python
import logging
from pathlib import Path
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    report = outcome.get_result()
    setattr(item, "rep_" + report.when, report)

@pytest.fixture
def driver(request, tmp_path):
    options = Options()
    options.add_argument("--headless=new")
    browser = webdriver.Chrome(options=options)
    try:
        yield browser
    finally:
        try:
            report = getattr(request.node, "rep_call", None)
            if report is not None and report.failed:
                captured = browser.save_screenshot(str(Path(tmp_path) / "failure.png"))
                if not captured:
                    logging.warning("Screenshot capture failed")
        except Exception:
            logging.exception("Diagnostic capture failed")
        finally:
            browser.quit()
```

`tmp_path` proporciona un directorio diferente por test. Para conservar screenshots en CI, copia de manera segura a un directorio de artifacts con nombre único (evita colisiones por workers); no expongas datos confidenciales. Este hook captura fallos de la fase call, no todos los fallos de setup/teardown. Para Playwright, utiliza los flags del plugin en vez de duplicar esta lógica.

## 45. Parallel execution y flaky tests

```bash
python -m pip install pytest-xdist
python -m pytest -n auto
```

- Una sesión Selenium por test o worker, según aislamiento.
- Contextos Playwright independientes, preferiblemente por caso.
- No compartas mutaciones de un usuario/producto de prueba.
- Session-scope de Pytest significa una instancia por proceso worker, no una única global.
- Determina si el error está en test, aplicación, datos o infraestructura.
- Usa retries limitados y reportados cuando exista razón explícita; nunca ocultes fallos.
- Si el test pasa tras retry, conservar evidencia y clasificar flakiness.
- Captura screenshot, trace, logs, request IDs y ambiente.
- Reproduce sin paralelo y con condiciones equivalentes.

### 45.1 Investigation checklist

| Síntoma | Investigación |
|---|---|
| Solo falla en CI | Browser/driver, headless, viewport, CPU, red, proxy, permisos, dependencias |
| Test pasa solo | Orden, shared state, datos persistentes, fixture scope |
| Stale Selenium | DOM reemplazado; relocalizar |
| Click Playwright timeout | Overlay, múltiples elementos, locator incorrecto, elemento deshabilitado |
| UI y API discrepan | Validar request, response, latencia, persistencia y estado visual |
| Login falla | URL, datos, configuración, cookies, roles y expiración |
| Tests pasan pero flujo incorrecto | Assertions débiles, mocks excesivos, bifurcación errónea |

## 46. Jenkins pipeline / GitHub Actions

Ejemplo Jenkins para entorno Linux preconfigurado con Python y Chrome (o driver gestionado) y repositorio con el laboratorio. Ajusta instalación de navegador a políticas del agente. El pipeline publica reportes JUnit incluso ante fallos.

```groovy
pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Dependencies') {
      steps {
        sh '''
          python3 -m venv .venv
          .venv/bin/python -m pip install -r requirements.txt
          .venv/bin/python -m playwright install chromium
        '''
      }
    }
    stage('Smoke') {
      steps {
        sh '''
          mkdir -p reports
          .venv/bin/python -m pytest -m smoke --junitxml=reports/smoke.xml
        '''
      }
    }
    stage('Regression') {
      steps {
        sh '.venv/bin/python -m pytest -m regression --tracing retain-on-failure --junitxml=reports/regression.xml'
      }
    }
  }
  post {
    always {
      junit testResults: 'reports/*.xml', allowEmptyResults: false
      archiveArtifacts artifacts: 'test-results/**', allowEmptyArchive: true
    }
  }
}
```

Ejemplo GitHub Actions centrado en Playwright. Las versiones de actions mostradas son ilustrativas; verifica las aprobadas por tu organización, preferiblemente fijadas a revisiones confiables.

```yaml
name: Playwright QA
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: python -m pip install -r requirements.txt
      - run: python -m playwright install --with-deps chromium
      - run: python -m pytest tests/test_playwright.py --tracing retain-on-failure --junitxml=reports/results.xml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: qa-results
          path: |
            reports/
            test-results/
```

Usa un directorio de trabajo actualizado y controla credenciales, permisos, secretos y retención de artifacts. Los ejemplos son plantillas de pipeline, no infraestructura desplegada.

# Parte VII. Entrevista técnica y coding challenges

## 47. Python interview questions

### Q1. What is the difference between a list and a tuple?

**Answer:** Both are ordered sequences that allow duplicates. A list is mutable, while a tuple is immutable with respect to its element references. I use lists for collections that change and tuples for fixed values such as Selenium locators or parameterized test data.

### Q2. What is the difference between a list, a set, and a dictionary?

**Answer:** A list stores positional elements and allows duplicates. A set stores unique hashable values with no guaranteed iteration order. A dictionary maps unique hashable keys to values and preserves insertion order. Sets and dictionary keys usually offer efficient membership lookup.

### Q3. What is mutable vs. immutable?

**Answer:** Mutable objects can change in place, such as lists and dictionaries. Immutable objects, such as strings and integers, cannot. This matters in test isolation because assigning a mutable object to another variable can share the same state.

### Q4. What is the difference between == and is?

**Answer:** == compares equality according to the object's type, while is checks whether both references point to the same object. I use is None to check for the absence of a value.

### Q5. What does *args and **kwargs mean?

**Answer:** *args collects additional positional arguments in a tuple, and **kwargs collects keyword arguments in a dictionary. Unpacking with * or ** can also pass values to functions.

### Q6. What is a list comprehension?

**Answer:** It is a concise way to create a new list from an iterable, optionally filtering elements. For example, [x for x in numbers if x % 2 == 0].

### Q7. What is the difference between append and extend?

**Answer:** append adds one object to a list, while extend iterates over another iterable and adds its elements individually.

### Q8. What is the difference between shallow and deep copy?

**Answer:** A shallow copy creates a new outer container but shares nested references. A deep copy recursively copies objects according to their copy behavior. In tests I use independent data to avoid cross-test mutation.

### Q9. How do you handle exceptions?

**Answer:** I catch specific expected exceptions, use finally or context managers for cleanup, raise meaningful errors, and let unexpected exceptions fail the test with useful evidence.

### Q10. What is a decorator? What is a generator?

**Answer:** A decorator wraps or modifies a function or class. A generator yields values lazily. Pytest uses decorators to declare fixtures and markers, and yield fixtures to manage resource lifetime.

### Q11. What is OOP?

**Answer:** Object-oriented programming organizes behavior and state into objects. Its core principles include encapsulation, abstraction, inheritance and polymorphism. I apply these with page objects and reusable service clients.

### Q12. Does Python support method overloading like Java?

**Answer:** Not by defining multiple methods with different signatures under the same name. The last definition replaces previous definitions. I can use optional parameters or appropriate dispatch patterns instead.

### Q13. What are type hints?

**Answer:** Type hints communicate expected types and support static analysis. They do not automatically enforce runtime types.

### Q14. What is a virtual environment?

**Answer:** A virtual environment isolates a project's Python packages from other projects. It helps manage reproducible dependencies and avoids version conflicts.

### Q15. How would you count duplicates in a list?

**Answer:** I use a dictionary to count occurrences in a single pass, or a set if I only need to know whether duplicates exist. This gives expected linear-time processing with additional memory for unique items.

### Q16. How does Python's GIL relate to parallel testing?

**Answer:** In standard GIL-enabled CPython builds, the Global Interpreter Lock limits simultaneous execution of Python bytecode within one process. I/O and process-based parallelism have different behavior. Pytest-xdist uses worker processes; browser and data isolation remain essential.

## 48. Pytest interview questions

### Q17. What is Pytest and why do you use it?

**Answer:** Pytest is a Python test framework with test discovery, straightforward assertions, fixtures, parameterization, markers, and a rich plugin ecosystem. I use it to build reusable and maintainable UI and API test suites.

### Q18. What are fixtures?

**Answer:** Fixtures provide reusable test dependencies and manage setup and teardown. I use function-scoped fixtures for browser sessions and data that must remain isolated, and broader scopes for safe reusable resources.

### Q19. What is conftest.py?

**Answer:** It defines local Pytest fixtures and hooks that tests can discover without explicitly importing each fixture.

### Q20. How do you handle teardown if a test fails?

**Answer:** I use yield fixtures and try/finally to release browser sessions and resources, even after a failed assertion. Cleanup must not hide the primary error.

### Q21. What if a fixture fails before yield?

**Answer:** Code after yield in that fixture is not executed because the fixture never yielded. I use try/finally around resources created earlier and rely on Pytest to tear down previously completed fixtures.

### Q22. How do you execute data-driven tests?

**Answer:** I use pytest.mark.parametrize to execute the same scenario with multiple inputs and expected outputs. Fixtures can prepare data when it needs lifecycle management.

### Q23. How do you run tests in parallel?

**Answer:** I use pytest-xdist and ensure independent browser sessions, test data, environment resources, and report paths. I assess whether the target environment can support the workers safely.

### Q24. What is the difference between skip and xfail?

**Answer:** skip prevents execution under specified conditions. xfail marks a known expected failure; strict mode detects an unexpected pass as a failure so the issue is reviewed.

### Q25. How do you generate reports?

**Answer:** I publish JUnit XML in CI and capture screenshots, logs, trace files and relevant evidence on failure. I protect sensitive data and distinguish failed, skipped, blocked, retried and flaky tests.

## 49. Selenium interview questions

### Q26. What is Selenium WebDriver?

**Answer:** Selenium WebDriver provides browser automation through standard WebDriver commands and integrations with browser drivers. I combine it with Pytest to create maintainable test workflows in Python.

### Q27. What is the difference between find_element and find_elements?

**Answer:** find_element returns the first matching WebElement or raises NoSuchElementException. find_elements returns a list that may be empty.

### Q28. What are implicit and explicit waits?

**Answer:** An implicit wait configures element-search timing. An explicit wait polls for a specific expected condition. I prefer explicit waits for meaningful states and avoid mixing the two.

### Q29. How do you handle StaleElementReferenceException?

**Answer:** I identify why the DOM changed and re-locate the element after the relevant state update. I avoid storing obsolete WebElement references across dynamic transitions.

### Q30. How do you handle ElementClickInterceptedException?

**Answer:** I investigate whether an overlay, animation or another element is intercepting the click. I wait for the legitimate interactive state rather than using JavaScript to bypass user-facing behavior.

### Q31. How do you manage windows and frames?

**Answer:** For windows, I capture handles, wait for the expected new one, switch explicitly, and return when finished. For frames, I wait for availability, switch into the frame, and restore the default context afterward.

### Q32. What is Page Object Model?

**Answer:** POM encapsulates page-specific locators and interactions into reusable classes. Tests can focus on business scenarios instead of repeating selector and interaction code.

### Q33. What is the difference between close and quit?

**Answer:** close closes the current browser window, whereas quit terminates the entire WebDriver session and its windows. I use quit for reliable teardown.

### Q34. How do you perform advanced UI actions?

**Answer:** I use ActionChains for hover, drag-and-drop, double-click and keyboard sequences, and standard element actions for ordinary interactions.

### Q35. Can Selenium automate every desktop application?

**Answer:** No. Selenium is designed for browser automation. Embedded browser content may be automatable in compatible applications, but native desktop controls usually require a dedicated desktop automation tool.

## 50. Playwright interview questions

### Q36. What is Playwright?

**Answer:** Playwright provides browser automation for Chromium, Firefox and WebKit, with resilient locators, actionability checks, isolated browser contexts, network interception and diagnostic artifacts.

### Q37. What is Browser, BrowserContext and Page?

**Answer:** Browser is the browser instance. BrowserContext is an isolated session with independent storage and cookies. Page represents a tab or window within a context.

### Q38. What is auto-waiting?

**Answer:** Playwright waits for relevant actionability conditions before performing supported actions. It also provides auto-retrying web assertions. I still need to validate business-specific readiness and outcomes.

### Q39. What is the difference between Locator and ElementHandle?

**Answer:** A Locator resolves elements when operations occur and supports retryability. An ElementHandle references a specific DOM node that may become detached. I prefer locators.

### Q40. How do you handle strict mode violations?

**Answer:** I identify why several elements match, use accessible roles, labels, test IDs and scoped locators to make the selection unambiguous. I avoid selecting the first match unless order is explicitly relevant.

### Q41. What is the difference between assert and expect?

**Answer:** A plain Python assert evaluates its condition immediately. Playwright expect assertions on locators and pages wait and retry as appropriate. For dynamic UI I prefer web-first assertions.

### Q42. How do you manage popups and iframes?

**Answer:** I register an expected popup before the triggering action and obtain the new Page. For frames I use frame_locator to find and interact with elements inside the intended iframe.

### Q43. How do you mock an API response?

**Answer:** I use page.route or context.route to fulfill an expected HTTP request with controlled data. This supports UI behavior and error-path testing, but does not replace real API integration tests.

### Q44. What is APIRequestContext?

**Answer:** It is Playwright's HTTP client for direct requests, test data setup, backend validation and cleanup. It can use an independent context or share cookies with a browser context.

### Q45. How do you debug a failing Playwright test?

**Answer:** I inspect the trace, screenshots, locator state, console messages and network requests, reproduce with equivalent conditions, and distinguish application, test, data and infrastructure problems.

### Q46. How do you reuse authentication?

**Answer:** I save authorized browser storage state and load it into new isolated contexts when appropriate. I protect authentication artifacts and avoid shared mutable user data. Dedicated login tests still exercise the login UI.

### Q47. What are sync and async Playwright?

**Answer:** The synchronous API executes operations through regular Python calls, while the asynchronous API uses coroutines and await. I choose according to the application's and test runner's execution model.

### Q48. What is pytest-playwright?

**Answer:** It is a Pytest plugin that supplies Playwright fixtures and command-line options such as browser selection, headed mode, tracing and screenshots.

### Q49. Selenium vs. Playwright: which is better?

**Answer:** It depends on requirements and existing infrastructure. Selenium offers a mature WebDriver ecosystem and Grid support. Playwright provides useful modern web automation capabilities including auto-waiting, isolated contexts, network routing and tracing. I evaluate maintainability, application compatibility and team skills rather than asserting that one always wins.

## 51. Framework and situational questions

### Q50. How do you build a Python automation framework from scratch?

**Answer:** I clarify scope and risk, select Selenium or Playwright and Pytest, create page objects and fixtures, externalize configuration, design independent test data, add reporting and integrate CI. I start with a small reliable smoke suite and expand based on risk.

### Q51. How do you reduce flaky tests?

**Answer:** I use stable locators, meaningful synchronization, isolated resources, reliable data, and reproducible environments. I diagnose failures using evidence and keep retries limited and visible.

### Q52. How do you prevent false results?

**Answer:** I assert real business outcomes, avoid suppressing failures, verify setup and environment conditions, design positive and negative scenarios, and review evidence. I also check that tests can detect known defects rather than passing regardless of behavior.

### Q53. How do you handle test preconditions and environments?

**Answer:** I validate environment configuration, provision unique data through approved APIs or fixtures, capture IDs, validate setup, execute the scenario and clean up owned resources. Secrets are external and environments are clearly separated.

### Q54. How do you integrate tests into CI/CD?

**Answer:** I execute critical smoke tests early, regression suites at appropriate stages, publish reports and failure artifacts, protect credentials, and make test results explicit quality signals. I investigate infrastructure failures separately from product defects.

### Q55. Tell me about your experience with Selenium and Playwright.

**Answer:** I've worked with Selenium WebDriver and Python-based Pytest automation, including reusable page objects and maintaining existing test flows. I've used Playwright with Python for smoke and regression testing and integrated automated suites into Jenkins pipelines. I'm also strengthening my Playwright skills in TypeScript.

### Q56. How do you leverage AI in test automation?

**Answer:** I've developed specialized agents for smoke and E2E test case generation and an orchestrator to coordinate them. I treat generated test cases and code as proposals that need requirement traceability, meaningful assertions and human review. I adapt AI workflows based on verified outputs and feedback.

### Q57. Describe a flaky test you solved.

**Answer template:** A test intermittently failed because of [real diagnosed cause]. I reproduced it with [evidence], changed [locator/wait/data/environment] based on the root cause, and validated [actual result]. I documented the change so the team could prevent similar failures.

**Nota:** completa esta respuesta con un incidente real, no inventes métricas ni herramientas.

## 52. Coding challenges resueltos (sin imports)

Los siguientes ejemplos usan estructuras built-in, sin librerías externas ni imports. Escribe primero tu propia solución; después compara. Supuestos: entradas válidas según cada función, texto sencillo y valores hashables donde se usa set/dict.

| Desafío | Entrada | Salida | Tiempo esperado / espacio auxiliar |
|---|---|---|---|
| Reverse string | "hello" | "olleh" | O(n) / O(n) |
| Palindrome | "Racecar" | True | O(n) / O(1) para ASCII |
| Count characters | "banana" | b:1 a:3 n:2 | O(n) / O(k) |
| First unique character | "swiss" | "w" | O(n) / O(k) |
| Second most frequent | "aaabbc" | "b" | O(n) / O(k) |
| Remove duplicates | [3,1,3,2,1] | [3,1,2] | O(n) / O(k) |
| Find product | ["Mouse","Keyboard"], "Mouse" | True | O(n) / O(1) |
| Two sum | [2,7,11,15], 9 | [0,1] | O(n) / O(n) |
| Min/max | [5,-1,3] | (-1,5) | O(n) / O(1) |
| Count names | ["Ana","Isaac","Ana"] | Ana:2, Isaac:1 | O(n) / O(k) |
| Missing and unexpected values | [1,2,3], [2,3,4] | ({1},{4}) | O(n+m) / O(n+m) |
| Validate duplicate IDs | [{"id":1},{"id":1}] | False | O(n) / O(n) |
| Fibonacci | 7 | 13 | O(n) / O(1), counting arithmetic as constant |
| Sum of digits | -123 | 6 | O(d) / O(1), counting arithmetic as constant |
| Group API records by status | [{"status":"UP"},{"status":"UP"}] | {"UP":2} | O(n) / O(k) |

k = número de valores distintos. n y m son tamaños de entradas y d número de dígitos. Para enteros Python muy grandes, el costo de aritmética crece con el tamaño.

Guarda como `coding_challenges.py`:

```python
# file: coding_challenges.py
def reverse(text):
    result = []
    for index in range(len(text) - 1, -1, -1):
        result.append(text[index])
    return "".join(result)


def palindrome(text):
    left, right = 0, len(text) - 1
    while left < right:
        if text[left].lower() != text[right].lower():
            return False
        left += 1
        right -= 1
    return True


def frequency(values):
    counts = {}
    for value in values:
        counts[value] = counts.get(value, 0) + 1
    return counts


def first_unique(text):
    counts = frequency(text)
    for character in text:
        if counts[character] == 1:
            return character
    return None


def second_most_frequent(text):
    # Second DISTINCT frequency; ties resolved by first appearance.
    counts = frequency(text)
    highest = second = 0
    for count in counts.values():
        if count > highest:
            highest, second = count, highest
        elif second < count < highest:
            second = count
    if second == 0:
        return None
    for character, count in counts.items():
        if count == second:
            return character
    return None


def remove_duplicates(values):
    seen = set()
    result = []
    for value in values:
        if value not in seen:
            seen.add(value)
            result.append(value)
    return result


def find_product(products, target):
    return target in products


def two_sum(values, target):
    seen = {}
    for index, value in enumerate(values):
        complement = target - value
        if complement in seen:
            return [seen[complement], index]
        seen.setdefault(value, index)
    return []


def min_max(values):
    if not values:
        raise ValueError("Empty input")
    minimum = maximum = values[0]
    for value in values:
        if value < minimum:
            minimum = value
        if value > maximum:
            maximum = value
    return minimum, maximum


def count_names(names):
    return frequency(names)


def compare_values(expected, actual):
    expected_set, actual_set = set(expected), set(actual)
    return expected_set - actual_set, actual_set - expected_set


def unique_ids(records):
    seen = set()
    for record in records:
        if "id" not in record or record["id"] is None:
            return False
        identifier = record["id"]
        if identifier in seen:
            return False
        seen.add(identifier)
    return True


def fibonacci(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a


def sum_digits(number):
    number = abs(number)
    result = 0
    while number:
        result += number % 10
        number //= 10
    return result


def group_by_status(records):
    return frequency(record["status"] for record in records)


if __name__ == "__main__":
    assert reverse("hello") == "olleh"
    assert reverse("") == ""
    assert palindrome("Racecar") and not palindrome("python")
    assert frequency("banana") == {"b": 1, "a": 3, "n": 2}
    assert first_unique("swiss") == "w"
    assert first_unique("aabb") is None
    assert second_most_frequent("aaabbc") == "b"
    assert second_most_frequent("aabb") is None
    assert remove_duplicates([3, 1, 3, 2, 1]) == [3, 1, 2]
    assert find_product(["Mouse", "Keyboard"], "Mouse")
    assert not find_product([], "Mouse")
    assert two_sum([2, 7, 11, 15], 9) == [0, 1]
    assert two_sum([3, 3], 6) == [0, 1]
    assert two_sum([3], 6) == []
    assert min_max([5, -1, 3]) == (-1, 5)
    assert count_names(["Ana", "Isaac", "Ana"]) == {"Ana": 2, "Isaac": 1}
    assert compare_values([1, 2, 3], [2, 3, 4]) == ({1}, {4})
    assert not unique_ids([{"id": 1}, {"id": 1}])
    assert unique_ids([{"id": 1}, {"id": 2}])
    assert not unique_ids([{}])
    assert fibonacci(7) == 13 and fibonacci(0) == 0
    assert sum_digits(-123) == 6 and sum_digits(0) == 0
    assert group_by_status([{"status": "UP"}, {"status": "UP"}]) == {"UP": 2}
    print("All coding challenge checks passed.")
```

```bash
python coding_challenges.py
```

**Follow-ups:**

- ¿Por qué Two Sum usa un dict? Reduce búsqueda duplicada de O(n²) a O(n) esperado.
- ¿Cómo configuras el empate en second most frequent? Confirma si pide segundo lugar o segunda frecuencia distinta, si acepta caracteres que aparecen una vez y cómo desempatar.
- ¿Cómo invertir un string en una línea? `text[::-1]`. Explica la versión manual si te piden no usar slicing.
- ¿Cómo validar que listas de IDs coinciden? Set equality si no importan orden ni duplicados; lista equality si ambos importan; frecuencia si importa multiplicidad pero no orden.
- ¿Cómo manejas vacío, nulo y valores inválidos? Definir contrato, después diseñar pruebas.

## 53. Simulaciones prácticas de entrevista

### Challenge A. Validar login con ambos frameworks

- Usa el laboratorio y POM.
- Login válido, inválido, campos vacíos.
- Asegura que estado exitoso y error sean excluyentes.
- Comprueba logout, no compartas sesiones.
- Explica de qué forma se manejan los waits y cómo se reporta un fallo.

### Challenge B. Tabla dinámica y listas

Dado un grid de resultados, extrae IDs, detecta duplicados y compara con datos esperados. Usa Selenium `find_elements()` o Playwright locator + `all_inner_texts()`. Asegura antes que la actualización de datos terminó. No ordenes automáticamente si el orden es requisito.

### Challenge C. API setup + UI

Crea datos sintéticos mediante API autorizada, captura ID, busca el registro en UI y confirma campos y permisos. Limpia el objeto en teardown. Usa APIRequestContext con Playwright o un cliente requests separado con Selenium; verifica el contrato y no confíes en orden de ejecución.

### Challenge D. Flakiness

Un click falla intermitentemente por overlay. Investiga evidencia, reproduce, espera el estado funcional, selecciona adecuadamente y verifica resultado. No uses sleep ni retries crecientes sin diagnóstico.

### Challenge E. Framework desde cero

Crea POM, conftest.py, fixture de environment config, markers, parametrización, screenshot o trace, pipeline y README. Explica decisiones, mantenibilidad, datos de prueba, aislamiento, manejo de secretos y ejecución paralela.

---

# Parte VIII. Plan de estudio y referencias

## 54. Plan de 10 días

| Día | Tema | Entregable práctico |
|---|---|---|
| 1 | Tipos, listas, tuplas, dict, set | Frecuencias, duplicados, payloads |
| 2 | Funciones, control de flujo, OOP | Clase simple, parámetros, manejo de errores |
| 3 | Python challenges | Resolver 8 ejercicios sin ayuda |
| 4 | Pytest | Fixtures, parametrización, markers y reportes |
| 5 | Selenium básico | Navegación, selectores, interacciones |
| 6 | Selenium avanzado | Waits, exceptions, frames y POM local |
| 7 | Playwright básico | BrowserContext, Locator, expect |
| 8 | Playwright avanzado | Popups, network mocking, API, tracing |
| 9 | Framework / CI | Ejecutar ambos laboratorios, tags, paralelo y reportes |
| 10 | Mock interview | 30 minutos Q&A en inglés y 30 minutos coding/test design |

## 55. Checklist para entrevista

- [ ] Diferencio list/tuple/dict/set y conozco sus métodos.
- [ ] Explico mutabilidad, shallow/deep copy, is vs ==.
- [ ] Escribo funciones claras y manejo excepciones sin ocultar errores.
- [ ] Entiendo OOP, self, __init__, herencia, composición y type hints.
- [ ] Escribo fixtures Pytest, yield, parametrización, markers.
- [ ] Explico Selenium find_element/find_elements, locators, waits y excepciones.
- [ ] Implemento POM con Selenium Python desde cero.
- [ ] Explico Playwright BrowserContext, Locator, auto-wait y expect.
- [ ] Manejo popup, frames, dialogs y archivo upload/download.
- [ ] Explico network mocking vs integración real y APIRequestContext.
- [ ] Implemento POM con Playwright Python.
- [ ] Comparo Selenium y Playwright con ejemplos equivalentes.
- [ ] Sé generar reportes y diagnosticar CI/flaky tests.
- [ ] Resuelvo coding challenges con diccionarios, sets y listas.
- [ ] Puedo explicar mi experiencia real y distinguir proyectos de estudio.

## 56. Referencias oficiales y verificación

Documentación de referencia para contrastar sintaxis y comportamiento. No es una lista de versiones fijadas.

- [Python 3.12 – Data structures](https://docs.python.org/3.12/tutorial/datastructures.html): estructuras, listas, tuplas, conjuntos y diccionarios.
- [Python – Tutorial](https://docs.python.org/3/tutorial/): fundamentos, funciones, clases y excepciones.
- [Pytest – How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html): scopes, dependencias, ciclo de vida y cleanup.
- [Pytest – Parametrize](https://docs.pytest.org/en/stable/how-to/parametrize.html).
- [Selenium – Waiting Strategies](https://www.selenium.dev/documentation/webdriver/waits/): tipos de espera y expected conditions.
- [Selenium – Expected Conditions](https://www.selenium.dev/documentation/webdriver/support_features/expected_conditions/).
- [Selenium – WebDriver](https://www.selenium.dev/documentation/webdriver/).
- [Playwright Python – Locators](https://playwright.dev/python/docs/locators).
- [Playwright Python – Actionability](https://playwright.dev/python/docs/actionability).
- [Playwright Python – Test assertions](https://playwright.dev/python/docs/test-assertions).
- [Playwright Python – Pytest Plugin Reference](https://playwright.dev/python/docs/test-runners).
- [Playwright Python – Trace Viewer](https://playwright.dev/python/docs/trace-viewer-intro).
- [Playwright Python – API testing](https://playwright.dev/python/docs/api-testing).
- [Playwright Python – Network](https://playwright.dev/python/docs/network).

**Alcance de QA de esta guía:** se ejecutaron 22 bloques independientes de fundamentos y todas las verificaciones del programa de 15 coding challenges con Python 3.12. También se comprobó la sintaxis de los 57 bloques Python y del JavaScript del laboratorio. No se ejecutaron los 12 casos UI end-to-end: el entorno de revisión no tenía Selenium ni Pytest instalados y el ejecutable de Chromium no estaba disponible de forma operativa. El laboratorio requiere instalar paquetes, navegadores y drivers según los pasos indicados. No se incluyen credenciales, APIs o cambios productivos reales.
