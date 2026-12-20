# SDET Coding Exercises — Python 3.8

**Preparado para José Isaac Flores Castillo**  
**Fuente:** SDET_Exercises_Java17_Java21(1).md, basado en SDET_exercises.pdf (36 páginas).  
**Cobertura:** 43 ejercicios: 10 numéricos, 20 strings, 12 listas y 1 de igualdad/hash.

## Cómo utilizar esta guía

Cada ejercicio mantiene su ID, título y referencia a la página del PDF; incluye enunciado, ejemplo, razonamiento, complejidad Big O, un script autónomo con función o clase, pruebas de casos límite y salida de ejemplo. Los resultados se adaptan a la sintaxis Python (True/False, diccionarios, tuplas). Las funciones manuales sirven para entrevista y las alternativas idiomáticas para el código de producción. No hay dependencias externas; typing, dataclasses y las funciones usadas ya existen en Python 3.8.

1. Copia un bloque completo en el archivo sugerido.
2. Ejecuta con Python 3.8 (sin el flag -O, para que se ejecuten los assert).
3. Intenta resolver primero sin consultar la respuesta; después compara y explica el algoritmo.

```bash
python3.8 --version
python3.8 odd_even.py
```

En un equipo Windows con Python Launcher, también se puede utilizar `py -3.8 odd_even.py`. Las pruebas se ejecutan solo bajo `if __name__ == "__main__":`, de modo que puedes importar las funciones sin lanzar las pruebas.

### Java 17/21 → Python 3.8: equivalencias para entrevista

| Java | Python 3.8 | Consideraciones |
|---|---|---|
| int / long / BigInteger | int | Enteros de precisión arbitraria; memoria y operaciones crecen con el tamaño. |
| boolean / true / false | bool / True / False | bool es una subclase de int. |
| String / char | str | Inmutables; no hay tipo char separado. Python indexa por puntos de código, Java por unidades UTF-16. |
| int[] / ArrayList | list | Lista dinámica, mutable y ordenada. |
| record / retorno múltiple | tuple o dataclass | tuple es inmutable en sus posiciones; dataclass(frozen=True) protege asignaciones de campos. |
| HashMap / LinkedHashMap | dict | Conserva orden de inserción desde Python 3.7; claves hashables. |
| HashSet | set | Búsquedas rápidas; no garantiza orden de iteración. |
| TreeSet o TreeMap | sorted(set(...)) / sorted(dict) | Ordena explícitamente; no es un árbol balanceado. |
| StringBuilder | list de fragmentos + ''.join(...) | Evita concatenaciones repetidas cuando se recorre una cadena. |
| for tradicional | for value in iterable / range() | range es perezoso y excluye el extremo final. |
| int división | // | Redondea hacia menos infinito; usar abs() en algoritmos de dígitos. |
| equals / hashCode | __eq__ / __hash__ | Igualdad de valor y contrato para sets/dicts. |
| try/catch | try/except | ValueError, TypeError, etc. |
| null | None | Se compara normalmente con is None. |
| TestNG / JUnit assertions | assert / unittest / pytest | assert simple sirve para ejercicios; pytest es externo. |

**Compatibilidad específica:** en Python 3.8 utiliza `typing.List`, `typing.Dict`, `typing.Tuple` y `typing.Optional` al anotar colecciones y valores opcionales. No se usan generic aliases nativos como `list[int]` (3.9), unions con `|` (3.10), match/case (3.10), ni otros recursos posteriores.

### Contratos y notas

- Los ejemplos reproducen las correcciones de la guía Java: N03 genera F(0)..F(n), S04 contempla frecuencias de caracteres y palabras, S16 incluye separación ordenada y estable, S18–S19 mueven ceros de forma estable y A04–A05 devuelven orden ascendente.
- Se usan entradas de los tipos indicados; salvo donde se documenta, no se valida cada posible tipo incorrecto. Las anotaciones no imponen tipos en tiempo de ejecución.
- Big O: n es cantidad de elementos/caracteres, m longitud de segunda entrada o nombre, k cantidad de distintos, d cantidad de dígitos y L longitud de token. Se distingue memoria de salida de memoria auxiliar. Las complejidades numéricas expresan el modelo común de entrevistas (operaciones enteras a costo unitario); para enteros arbitrariamente grandes, el costo de bits y memoria de los valores aumenta.
- Python 3.8 representa Unicode por puntos de código, no grafemas; los conjuntos de whitespace o letras Unicode pueden diferir de Java. Los ejemplos ASCII coinciden.

## Índice

### 1. Números

- N01 — Odd or even number (p. 1)
- N02 — Prime number (p. 1)
- N03 — Fibonacci series (p. 2)
- N04 — Swap two numbers without a third variable (p. 2)
- N05 — Factorial (p. 3)
- N06 — Reverse number (p. 3)
- N07 — Armstrong number (p. 4)
- N08 — Number of digits (p. 4)
- N09 — Palindrome number (p. 5)
- N10 — Sum of digits (p. 6)

### 2. Strings

- S01 — Reverse a string (p. 7)
- S02 — Reverse each word of a string (p. 7)
- S03 — Duplicate characters (p. 8)
- S04 — Count occurrences of characters / words (p. 9)
- S05 — Count words in a string (p. 9)
- S06 — All permutations of a string (p. 10)
- S07 — String palindrome (p. 11)
- S08 — Two strings are anagrams (p. 12)
- S09 — Count vowels and consonants (p. 13)
- S10 — Print unique characters (distinct) (p. 14)
- S11 — Even indexed characters (p. 15)
- S12 — Remove spaces (p. 16)
- S13 — Double characters (p. 17)
- S14 — Swap strings without a third variable (p. 18)
- S15 — Run-length encoding (p. 19)
- S16 — Separate lowercase and uppercase (p. 20)
- S17 — Separate letters and digits (p. 21)
- S18 — Move zeros to the end (p. 22)
- S19 — Move zeros to the beginning (p. 22)
- S20 — Longest substring without repeating characters (p. 23)

### 3. Lists (arrays / ArrayList)

- A01 — Common elements between two arrays (p. 24)
- A02 — First and last elements of ArrayList (p. 25)
- A03 — Sort without built-in method (p. 26)
- A04 — Remove duplicates from array (p. 27)
- A05 — Remove duplicates from ArrayList (p. 28)
- A06 — Find missing number (p. 29)
- A07 — Largest and smallest in an array (p. 30)
- A08 — Linear search (p. 31)
- A09 — Sum integers and ignore other elements (p. 32)
- A10 — Find minimum and maximum separately (p. 33)
- A11 — Count odd and even numbers (p. 34)
- A12 — Find non-repeated array elements (p. 35)

### 4. POO y hashing

- O01 — Implement hashCode and equals (p. 36)

---

## 1. Números

### N01. Odd or even number

**Referencia:** p. 1 · **Archivo:** `odd_even.py`

**Entrada de ejemplo (guía Java):** 7, 10  
**Resultado esperado (guía Java):** odd, even

**Lógica y contrato:** El módulo % determina si un entero es divisible entre 2. Cero y negativos también funcionan. Devuelve texto, como el ejemplo del documento Java.

**Complejidad (tiempo / espacio):** O(1) / O(1).

#### Python 3.8

```python
def odd_even(number: int) -> str:
    return "even" if number % 2 == 0 else "odd"


if __name__ == "__main__":
    assert odd_even(7) == "odd"
    assert odd_even(10) == "even"
    assert odd_even(0) == "even"
    assert odd_even(-3) == "odd"
    print(odd_even(7), odd_even(10))
```

**Salida al ejecutar:**

```text
odd even
```

### N02. Prime number

**Referencia:** p. 1 · **Archivo:** `prime_number.py`

**Entrada de ejemplo (guía Java):** 29, 25  
**Resultado esperado (guía Java):** true, false

**Lógica y contrato:** Un número primo es mayor o igual a 2 y no tiene divisores propios. Basta buscar hasta la raíz; se usa i*i <= n. Python no tiene el overflow de int de Java.

**Complejidad (tiempo / espacio):** O(√n) / O(1).

#### Python 3.8

```python
def is_prime(number: int) -> bool:
    if number < 2:
        return False
    divisor = 2
    while divisor * divisor <= number:
        if number % divisor == 0:
            return False
        divisor += 1
    return True


if __name__ == "__main__":
    assert is_prime(29)
    assert not is_prime(25)
    assert is_prime(2)
    assert all(not is_prime(n) for n in (-5, 0, 1, 4, 49))
    print(is_prime(29), is_prime(25))
```

**Salida al ejecutar:**

```text
True False
```

### N03. Fibonacci series

**Referencia:** p. 2 · **Archivo:** `fibonacci_series.py`

**Entrada de ejemplo (guía Java):** n = 6 (índice máximo)  
**Resultado esperado (guía Java):** [0, 1, 1, 2, 3, 5, 8]

**Lógica y contrato:** Se conserva n como índice máximo: n=6 produce siete términos desde F(0). La asignación múltiple actualiza ambos valores con los anteriores. Python admite enteros por encima de F(92).

**Complejidad (tiempo / espacio):** O(n) pasos / O(n) resultado, O(1) variables adicionales (tamaño de enteros aparte).

#### Python 3.8

```python
from typing import List

def fibonacci(n: int) -> List[int]:
    if n < 0:
        raise ValueError("n must be non-negative")
    result = []
    a, b = 0, 1
    for _ in range(n + 1):
        result.append(a)
        a, b = b, a + b
    return result


if __name__ == "__main__":
    assert fibonacci(6) == [0, 1, 1, 2, 3, 5, 8]
    assert fibonacci(0) == [0]
    assert fibonacci(100)[-1] == 354224848179261915075
    try:
        fibonacci(-1)
    except ValueError:
        pass
    else:
        raise AssertionError("Expected ValueError")
    print(fibonacci(6))
```

**Salida al ejecutar:**

```text
[0, 1, 1, 2, 3, 5, 8]
```

### N04. Swap two numbers without a third variable

**Referencia:** p. 2 · **Archivo:** `swap_numbers.py`

**Entrada de ejemplo (guía Java):** a = 5, b = 10  
**Resultado esperado (guía Java):** a = 10, b = 5

**Lógica y contrato:** La asignación múltiple desempaqueta valores, sin declarar una tercera variable. Devuelve una tupla; reasignar parámetros dentro de la función no modifica las variables del llamador.

**Complejidad (tiempo / espacio):** O(1) / O(1).

#### Python 3.8

```python
from typing import Tuple

def swap_numbers(a: int, b: int) -> Tuple[int, int]:
    a, b = b, a
    return a, b

def swap_with_xor(a: int, b: int) -> Tuple[int, int]:
    a ^= b
    b ^= a
    a ^= b
    return a, b


if __name__ == "__main__":
    assert swap_numbers(5, 10) == (10, 5)
    assert swap_numbers(-1, 0) == (0, -1)
    assert swap_with_xor(5, 10) == (10, 5)
    assert swap_with_xor(-1, 0) == (0, -1)
    assert swap_with_xor(7, 7) == (7, 7)
    print(swap_numbers(5, 10))
```

**Salida al ejecutar:**

```text
(10, 5)
```

**Nota para entrevista:** La versión XOR es equivalente al algoritmo Java y solo tiene sentido para enteros. La asignación múltiple es la solución idiomática de Python.

### N05. Factorial

**Referencia:** p. 3 · **Archivo:** `factorial_number.py`

**Entrada de ejemplo (guía Java):** 5!  
**Resultado esperado (guía Java):** 120

**Lógica y contrato:** Factorial n! es el producto de 1 a n. 0! = 1. Se rechazan negativos; a diferencia de long, los enteros Python no se limitan a 20!.

**Complejidad (tiempo / espacio):** O(n) multiplicaciones / O(1) variables, sin contar el tamaño creciente del entero.

#### Python 3.8

```python
def factorial(n: int) -> int:
    if n < 0:
        raise ValueError("n must be non-negative")
    result = 1
    for value in range(2, n + 1):
        result *= value
    return result


if __name__ == "__main__":
    assert factorial(5) == 120
    assert factorial(0) == 1
    assert factorial(21) == 51090942171709440000
    try:
        factorial(-1)
    except ValueError:
        pass
    else:
        raise AssertionError("Expected ValueError")
    print(factorial(5))
```

**Salida al ejecutar:**

```text
120
```

**Nota para entrevista:** La biblioteca estándar también proporciona math.factorial(n), pero el bucle muestra el algoritmo durante live coding.

### N06. Reverse number

**Referencia:** p. 3 · **Archivo:** `reverse_number.py`

**Entrada de ejemplo (guía Java):** 15786  
**Resultado esperado (guía Java):** 68751

**Lógica y contrato:** Extraemos los dígitos usando módulo 10 y división entera //, preservando el signo. Los ceros a la izquierda del resultado numérico desaparecen.

**Complejidad (tiempo / espacio):** O(d) iteraciones / O(1) variables.

#### Python 3.8

```python
def reverse_number(number: int) -> int:
    sign = -1 if number < 0 else 1
    value = abs(number)
    result = 0
    while value:
        result = result * 10 + value % 10
        value //= 10
    return sign * result


if __name__ == "__main__":
    assert reverse_number(15786) == 68751
    assert reverse_number(-120) == -21
    assert reverse_number(0) == 0
    assert reverse_number(2147483647) == 7463847412
    print(reverse_number(15786))
```

**Salida al ejecutar:**

```text
68751
```

**Nota para entrevista:** También se puede invertir str(abs(number))[::-1], convertir con int() y restaurar el signo; requiere O(d) espacio.

### N07. Armstrong number

**Referencia:** p. 4 · **Archivo:** `armstrong_number.py`

**Entrada de ejemplo (guía Java):** 153, 9474, 154  
**Resultado esperado (guía Java):** true, true, false

**Lógica y contrato:** Un Armstrong es igual a la suma de sus dígitos elevados a la cantidad de dígitos. 0 cumple; negativos no. Se generaliza a cualquier número de cifras.

**Complejidad (tiempo / espacio):** O(d log d) multiplicaciones con exponenciación rápida / O(d) espacio para el texto, aparte de enteros grandes.

#### Python 3.8

```python
def is_armstrong(number: int) -> bool:
    if number < 0:
        return False
    digits = str(number)
    power = len(digits)
    total = 0
    for digit in digits:
        total += int(digit) ** power
    return total == number


if __name__ == "__main__":
    assert is_armstrong(153)
    assert is_armstrong(9474)
    assert is_armstrong(0)
    assert not is_armstrong(154)
    assert not is_armstrong(-153)
    print(is_armstrong(153), is_armstrong(9474), is_armstrong(154))
```

**Salida al ejecutar:**

```text
True True False
```

### N08. Number of digits

**Referencia:** p. 4 · **Archivo:** `number_of_digits.py`

**Entrada de ejemplo (guía Java):** 15786; 0; -2147483648  
**Resultado esperado (guía Java):** 5; 1; 10

**Lógica y contrato:** Cuenta cifras del valor absoluto. Cero tiene una cifra; el signo no cuenta. No necesita conversión a cadena.

**Complejidad (tiempo / espacio):** O(d) iteraciones / O(1) variables.

#### Python 3.8

```python
def number_of_digits(number: int) -> int:
    number = abs(number)
    count = 1
    while number >= 10:
        number //= 10
        count += 1
    return count


if __name__ == "__main__":
    assert number_of_digits(15786) == 5
    assert number_of_digits(0) == 1
    assert number_of_digits(-2147483648) == 10
    print(number_of_digits(15786), number_of_digits(0),
          number_of_digits(-2147483648))
```

**Salida al ejecutar:**

```text
5 1 10
```

**Nota para entrevista:** Alternativa idiomática: len(str(abs(number))) usa O(d) memoria.

### N09. Palindrome number

**Referencia:** p. 5 · **Archivo:** `palindrome_number.py`

**Entrada de ejemplo (guía Java):** 1001, 123  
**Resultado esperado (guía Java):** true, false

**Lógica y contrato:** Un entero no negativo es palíndromo cuando coincide con sus cifras invertidas. Por contrato los negativos no son palíndromos.

**Complejidad (tiempo / espacio):** O(d) iteraciones / O(1) variables.

#### Python 3.8

```python
def is_palindrome_number(number: int) -> bool:
    if number < 0:
        return False
    value = number
    reversed_value = 0
    while value:
        reversed_value = reversed_value * 10 + value % 10
        value //= 10
    return number == reversed_value


if __name__ == "__main__":
    assert is_palindrome_number(1001)
    assert not is_palindrome_number(123)
    assert is_palindrome_number(0)
    assert not is_palindrome_number(-121)
    assert not is_palindrome_number(10)
    print(is_palindrome_number(1001), is_palindrome_number(123))
```

**Salida al ejecutar:**

```text
True False
```

### N10. Sum of digits

**Referencia:** p. 6 · **Archivo:** `sum_of_digits.py`

**Entrada de ejemplo (guía Java):** 12345  
**Resultado esperado (guía Java):** 15

**Lógica y contrato:** Descompone el valor absoluto con módulo y división entera; el signo se ignora.

**Complejidad (tiempo / espacio):** O(d) iteraciones / O(1) variables.

#### Python 3.8

```python
def sum_of_digits(number: int) -> int:
    number = abs(number)
    total = 0
    while number:
        total += number % 10
        number //= 10
    return total


if __name__ == "__main__":
    assert sum_of_digits(12345) == 15
    assert sum_of_digits(-90) == 9
    assert sum_of_digits(0) == 0
    print(sum_of_digits(12345))
```

**Salida al ejecutar:**

```text
15
```

---

## 2. Strings

### S01. Reverse a string

**Referencia:** p. 7 · **Archivo:** `reverse_string.py`

**Entrada de ejemplo (guía Java):** "hello"  
**Resultado esperado (guía Java):** "olleh"

**Lógica y contrato:** La solución manual recorre índices desde el último al primero y usa join para evitar concatenación cuadrática. Slicing [::-1] invierte con una sola expresión.

**Complejidad (tiempo / espacio):** O(n) / O(n) incluyendo salida.

#### Python 3.8

```python
def reverse_string(text: str) -> str:
    chars = []
    for index in range(len(text) - 1, -1, -1):
        chars.append(text[index])
    return "".join(chars)

def reverse_string_slice(text: str) -> str:
    return text[::-1]


if __name__ == "__main__":
    for method in (reverse_string, reverse_string_slice):
        assert method("hello") == "olleh"
        assert method("") == ""
        assert method("a😊b") == "b😊a"
    print(reverse_string("hello"))
```

**Salida al ejecutar:**

```text
olleh
```

**Nota para entrevista:** Python indexa cadenas por puntos de código Unicode, no por unidades UTF-16 de Java; los grafemas compuestos aún pueden separarse.

### S02. Reverse each word of a string

**Referencia:** p. 7 · **Archivo:** `reverse_each_word.py`

**Entrada de ejemplo (guía Java):** "Java is good programming langauges"  
**Resultado esperado (guía Java):** "avaJ si doog gnimmargorp seguagnal"

**Lógica y contrato:** Invierte cada palabra, pero conserva separadores, espacios repetidos, tabs, y el orden de las palabras. Se mantienen los ejemplos y el typo langauges del documento Java.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
def reverse_each_word(text: str) -> str:
    parts = []
    word = []
    for char in text:
        if char.isspace():
            if word:
                parts.append("".join(reversed(word)))
                word.clear()
            parts.append(char)
        else:
            word.append(char)
    if word:
        parts.append("".join(reversed(word)))
    return "".join(parts)


if __name__ == "__main__":
    assert reverse_each_word("Java is good programming langauges") == (
        "avaJ si doog gnimmargorp seguagnal"
    )
    assert reverse_each_word(" ab  cd\t") == " ba  dc\t"
    assert reverse_each_word("") == ""
    print(reverse_each_word("Java is good programming langauges"))
```

**Salida al ejecutar:**

```text
avaJ si doog gnimmargorp seguagnal
```

**Nota para entrevista:** split() y join() normalmente pierden los separadores originales; por eso no se usan aquí.

### S03. Duplicate characters

**Referencia:** p. 8 · **Archivo:** `duplicate_characters.py`

**Entrada de ejemplo (guía Java):** "Learn Java Programming"  
**Resultado esperado (guía Java):** {a=4, g=2, m=2, n=2, r=3}

**Lógica y contrato:** Contar con un diccionario, omitir whitespace, distinguir mayúsculas y minúsculas, y devolver solo frecuencias mayores que uno. Ordenar claves para replicar el resultado Java.

**Complejidad (tiempo / espacio):** O(n + k log k) esperado / O(k).

#### Python 3.8

```python
from typing import Dict

def duplicate_characters(text: str) -> Dict[str, int]:
    frequencies = {}
    for char in text:
        if not char.isspace():
            frequencies[char] = frequencies.get(char, 0) + 1
    return {
        char: frequencies[char]
        for char in sorted(frequencies)
        if frequencies[char] > 1
    }


if __name__ == "__main__":
    assert duplicate_characters("Learn Java Programming") == {
        "a": 4, "g": 2, "m": 2, "n": 2, "r": 3
    }
    assert list(duplicate_characters("bbaa").keys()) == ["a", "b"]
    assert duplicate_characters("Aa  \t") == {}
    print(duplicate_characters("Learn Java Programming"))
```

**Salida al ejecutar:**

```text
{'a': 4, 'g': 2, 'm': 2, 'n': 2, 'r': 3}
```

### S04. Count occurrences of characters / words

**Referencia:** p. 9 · **Archivo:** `count_occurrences.py`

**Entrada de ejemplo (guía Java):** "Test Automation Java Automation"  
**Resultado esperado (guía Java):** Palabras: {Test=1, Automation=2, Java=1}; caracteres de "aba": {a=2, b=1}

**Lógica y contrato:** El título antiguo pide caracteres y el ejemplo palabras, por ello se incluyen ambos métodos. split() separa palabras por whitespace; caracteres incluye espacios. dict conserva el orden de inserción en Python 3.8.

**Complejidad (tiempo / espacio):** O(n) esperado / O(n) peor caso, incluidos los tokens.

#### Python 3.8

```python
from typing import Dict

def count_characters(text: str) -> Dict[str, int]:
    counts = {}
    for char in text:
        counts[char] = counts.get(char, 0) + 1
    return counts

def count_words(text: str) -> Dict[str, int]:
    counts = {}
    for word in text.split():
        counts[word] = counts.get(word, 0) + 1
    return counts


if __name__ == "__main__":
    assert count_words("Test Automation Java Automation") == {
        "Test": 1, "Automation": 2, "Java": 1
    }
    assert count_characters("aba") == {"a": 2, "b": 1}
    assert count_characters("a a") == {"a": 2, " ": 1}
    assert count_words("  \t") == {}
    print(count_words("Test Automation Java Automation"))
    print(count_characters("aba"))
```

**Salida al ejecutar:**

```text
{'Test': 1, 'Automation': 2, 'Java': 1}
{'a': 2, 'b': 1}
```

**Nota para entrevista:** collections.Counter(text) y Counter(text.split()) son alternativas de la biblioteca estándar.

### S05. Count words in a string

**Referencia:** p. 9 · **Archivo:** `word_count.py`

**Entrada de ejemplo (guía Java):** "Welcome to Java World"  
**Resultado esperado (guía Java):** 4

**Lógica y contrato:** Contar transiciones de whitespace a no whitespace evita almacenar todos los tokens. Para la solución corta, split() ya elimina separadores repetidos.

**Complejidad (tiempo / espacio):** O(n) / O(1) extra; split() O(n) espacio.

#### Python 3.8

```python
def word_count(text: str) -> int:
    count = 0
    inside_word = False
    for char in text:
        if char.isspace():
            inside_word = False
        elif not inside_word:
            count += 1
            inside_word = True
    return count

def word_count_split(text: str) -> int:
    return len(text.split())


if __name__ == "__main__":
    for method in (word_count, word_count_split):
        assert method("Welcome to Java World") == 4
        assert method("  a\tb  ") == 2
        assert method("") == 0
        assert method(" \n") == 0
    print(word_count("Welcome to Java World"))
```

**Salida al ejecutar:**

```text
4
```

### S06. All permutations of a string

**Referencia:** p. 10 · **Archivo:** `string_permutations.py`

**Entrada de ejemplo (guía Java):** "abc"  
**Resultado esperado (guía Java):** [abc, acb, bac, bca, cab, cba]

**Lógica y contrato:** Backtracking con índices usados: elegir, explorar y deshacer. Un set por nivel impide generar resultados repetidos para caracteres duplicados. Una cadena vacía tiene una permutación vacía.

**Complejidad (tiempo / espacio):** O(n·n!) peor caso / O(n·n!) salida, O(n²) auxiliar por sets y pila.

#### Python 3.8

```python
from typing import List

def permutations(text: str) -> List[str]:
    result = []
    path = []
    used = [False] * len(text)

    def backtrack():
        if len(path) == len(text):
            result.append("".join(path))
            return
        seen = set()
        for i, char in enumerate(text):
            if used[i] or char in seen:
                continue
            seen.add(char)
            used[i] = True
            path.append(char)
            backtrack()
            path.pop()
            used[i] = False

    backtrack()
    return result


if __name__ == "__main__":
    assert permutations("abc") == ["abc", "acb", "bac", "bca", "cab", "cba"]
    assert permutations("aab") == ["aab", "aba", "baa"]
    assert permutations("") == [""]
    print(permutations("abc"))
```

**Salida al ejecutar:**

```text
['abc', 'acb', 'bac', 'bca', 'cab', 'cba']
```

**Nota para entrevista:** itertools.permutations genera tuplas de caracteres, pero repite resultados cuando la cadena contiene letras repetidas. Para n grande, evita materializar todas las permutaciones.

### S07. String palindrome

**Referencia:** p. 11 · **Archivo:** `string_palindrome.py`

**Entrada de ejemplo (guía Java):** "madam"  
**Resultado esperado (guía Java):** true

**Lógica y contrato:** Dos punteros comparan extremos hacia el centro sin crear otra cadena. Comparación exacta, sensible a espacios, signos y mayúsculas.

**Complejidad (tiempo / espacio):** O(n) / O(1) extra; slicing O(n) memoria.

#### Python 3.8

```python
def is_palindrome(text: str) -> bool:
    left, right = 0, len(text) - 1
    while left < right:
        if text[left] != text[right]:
            return False
        left += 1
        right -= 1
    return True

def is_palindrome_slice(text: str) -> bool:
    return text == text[::-1]


if __name__ == "__main__":
    for method in (is_palindrome, is_palindrome_slice):
        assert method("madam")
        assert method("")
        assert not method("Madam")
        assert not method("hello")
    print(is_palindrome("madam"))
```

**Salida al ejecutar:**

```text
True
```

### S08. Two strings are anagrams

**Referencia:** p. 12 · **Archivo:** `anagrams.py`

**Entrada de ejemplo (guía Java):** "listen", "silent"  
**Resultado esperado (guía Java):** true

**Lógica y contrato:** Dos cadenas son anagramas si tienen idénticas frecuencias de caracteres, incluidos espacios y case. El diccionario cuenta una y descuenta la otra.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k); sorting O(n log n) / O(n).

#### Python 3.8

```python
def are_anagrams(first: str, second: str) -> bool:
    if len(first) != len(second):
        return False
    counts = {}
    for char in first:
        counts[char] = counts.get(char, 0) + 1
    for char in second:
        if counts.get(char, 0) == 0:
            return False
        counts[char] -= 1
    return True

def are_anagrams_sorted(first: str, second: str) -> bool:
    return sorted(first) == sorted(second)


if __name__ == "__main__":
    for method in (are_anagrams, are_anagrams_sorted):
        assert method("listen", "silent")
        assert method("", "")
        assert method("a b", "b a")
        assert not method("Listen", "silent")
        assert not method("aab", "abb")
        assert not method("ab", "abc")
    print(are_anagrams("listen", "silent"))
```

**Salida al ejecutar:**

```text
True
```

**Nota para entrevista:** Counter(first) == Counter(second) es una opción de biblioteca estándar. Si el requisito es ignorar acentos o case, se necesita una normalización explícita.

### S09. Count vowels and consonants

**Referencia:** p. 13 · **Archivo:** `vowel_consonant_count.py`

**Entrada de ejemplo (guía Java):** "Hello World"  
**Resultado esperado (guía Java):** Vowels: 3; Consonants: 7

**Lógica y contrato:** Conserva el contrato ASCII del documento Java: solo A-Z y a-z son letras; números, símbolos y acentos quedan fuera. El retorno es una tupla (vocales, consonantes).

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Python 3.8

```python
from typing import Tuple

def vowel_consonant_count(text: str) -> Tuple[int, int]:
    vowels = consonants = 0
    for char in text:
        if "a" <= char <= "z" or "A" <= char <= "Z":
            if char.lower() in "aeiou":
                vowels += 1
            else:
                consonants += 1
    return vowels, consonants


if __name__ == "__main__":
    assert vowel_consonant_count("Hello World") == (3, 7)
    assert vowel_consonant_count("123 !á") == (0, 0)
    assert vowel_consonant_count("AEIOU") == (5, 0)
    print(vowel_consonant_count("Hello World"))
```

**Salida al ejecutar:**

```text
(3, 7)
```

### S10. Print unique characters (distinct)

**Referencia:** p. 14 · **Archivo:** `unique_characters.py`

**Entrada de ejemplo (guía Java):** "Java Automation"  
**Resultado esperado (guía Java):** "Jav Automin" (se conserva el espacio)

**Lógica y contrato:** Unique significa distinct: una aparición por carácter en el orden original; conserva incluso los espacios. Un set registra cuáles se vieron, y una lista preserva el orden.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k).

#### Python 3.8

```python
def unique_characters(text: str) -> str:
    seen = set()
    result = []
    for char in text:
        if char not in seen:
            seen.add(char)
            result.append(char)
    return "".join(result)

def unique_characters_dict(text: str) -> str:
    return "".join(dict.fromkeys(text))


if __name__ == "__main__":
    for method in (unique_characters, unique_characters_dict):
        assert method("Java Automation") == "Jav Automin"
        assert method("banana") == "ban"
        assert method("") == ""
    print(unique_characters("Java Automation"))
```

**Salida al ejecutar:**

```text
Jav Automin
```

**Nota para entrevista:** dict.fromkeys conserva orden de inserción; un set por sí solo no ofrece esa garantía.

### S11. Even indexed characters

**Referencia:** p. 15 · **Archivo:** `even_indexed_characters.py`

**Entrada de ejemplo (guía Java):** "Automation"  
**Resultado esperado (guía Java):** "Atmto"

**Lógica y contrato:** Los índices inician en cero. Slicing con salto 2 equivale a recorrer range(0, len(text), 2).

**Complejidad (tiempo / espacio):** O(n) / O(n) salida.

#### Python 3.8

```python
def even_indexed_characters(text: str) -> str:
    return text[::2]


if __name__ == "__main__":
    assert even_indexed_characters("Automation") == "Atmto"
    assert even_indexed_characters("a") == "a"
    assert even_indexed_characters("") == ""
    print(even_indexed_characters("Automation"))
```

**Salida al ejecutar:**

```text
Atmto
```

### S12. Remove spaces

**Referencia:** p. 16 · **Archivo:** `remove_spaces.py`

**Entrada de ejemplo (guía Java):** "Welcome to Java World"  
**Resultado esperado (guía Java):** "WelcometoJavaWorld"

**Lógica y contrato:** Se eliminan solo caracteres de espacio literal, como el contrato de Java. Los tabs y saltos de línea se conservan.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
def remove_spaces(text: str) -> str:
    return text.replace(" ", "")


if __name__ == "__main__":
    assert remove_spaces("Welcome to Java World") == "WelcometoJavaWorld"
    assert remove_spaces(" a\tb ") == "a\tb"
    assert remove_spaces("   ") == ""
    print(remove_spaces("Welcome to Java World"))
```

**Salida al ejecutar:**

```text
WelcometoJavaWorld
```

**Nota para entrevista:** Para quitar todos los whitespace: "".join(char for char in text if not char.isspace()).

### S13. Double characters

**Referencia:** p. 17 · **Archivo:** `double_characters.py`

**Entrada de ejemplo (guía Java):** "hello"  
**Resultado esperado (guía Java):** "hheelllloo"

**Lógica y contrato:** Multiplica cada carácter por dos, incluyendo espacios, y une los fragmentos.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
def double_characters(text: str) -> str:
    return "".join(char * 2 for char in text)


if __name__ == "__main__":
    assert double_characters("hello") == "hheelllloo"
    assert double_characters("a ") == "aa  "
    assert double_characters("") == ""
    print(double_characters("hello"))
```

**Salida al ejecutar:**

```text
hheelllloo
```

### S14. Swap strings without a third variable

**Referencia:** p. 18 · **Archivo:** `swap_strings.py`

**Entrada de ejemplo (guía Java):** "Hello", "World"  
**Resultado esperado (guía Java):** ["World", "Hello"]

**Lógica y contrato:** Asignación múltiple para intercambiar referencias a strings inmutables, sin variable auxiliar explícita. La alternativa por concatenación y slicing reproduce el ejercicio Java.

**Complejidad (tiempo / espacio):** O(1) / O(1) para intercambio de referencias; O(n+m) / O(n+m) para concatenación.

#### Python 3.8

```python
from typing import Tuple

def swap_strings(a: str, b: str) -> Tuple[str, str]:
    a, b = b, a
    return a, b

def swap_strings_concat(a: str, b: str) -> Tuple[str, str]:
    a = a + b
    b = a[:len(a) - len(b)]
    a = a[len(b):]
    return a, b


if __name__ == "__main__":
    for method in (swap_strings, swap_strings_concat):
        assert method("Hello", "World") == ("World", "Hello")
        assert method("a", "xyz") == ("xyz", "a")
        assert method("", "a") == ("a", "")
        assert method("a", "") == ("", "a")
    print(swap_strings("Hello", "World"))
```

**Salida al ejecutar:**

```text
('World', 'Hello')
```

### S15. Run-length encoding

**Referencia:** p. 19 · **Archivo:** `run_length_encoding.py`

**Entrada de ejemplo (guía Java):** "aabbcccdd"  
**Resultado esperado (guía Java):** "a2b2c3d2"

**Lógica y contrato:** Comprime repeticiones consecutivas, no frecuencias globales. Cada grupo incluye su longitud aun si es uno. No se garantiza decodificación inequívoca si los símbolos también son dígitos.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
def run_length_encode(text: str) -> str:
    if not text:
        return ""
    parts = []
    current = text[0]
    count = 1
    for index in range(1, len(text)):
        char = text[index]
        if char == current:
            count += 1
        else:
            parts.append(current + str(count))
            current = char
            count = 1
    parts.append(current + str(count))
    return "".join(parts)


if __name__ == "__main__":
    assert run_length_encode("aabbcccdd") == "a2b2c3d2"
    assert run_length_encode("abaa") == "a1b1a2"
    assert run_length_encode("") == ""
    assert run_length_encode("a" * 12) == "a12"
    print(run_length_encode("aabbcccdd"))
```

**Salida al ejecutar:**

```text
a2b2c3d2
```

### S16. Separate lowercase and uppercase

**Referencia:** p. 20 · **Archivo:** `separate_case.py`

**Entrada de ejemplo (guía Java):** "aBACbcEDed"  
**Resultado esperado (guía Java):** Sin ordenar: ["abced", "BACED"]; ordenado: ["abcde", "ABCDE"]

**Lógica y contrato:** Separa letras minúsculas y mayúsculas con islower/isupper, descartando otros caracteres. El modo ordenado reproduce el encabezado original; el modo estable conserva orden de aparición.

**Complejidad (tiempo / espacio):** O(n) estable; O(n log n) ordenado / O(n).

#### Python 3.8

```python
from typing import Tuple

def separate_case(text: str, sort_letters: bool = False) -> Tuple[str, str]:
    lower, upper = [], []
    for char in text:
        if char.islower():
            lower.append(char)
        elif char.isupper():
            upper.append(char)
    if sort_letters:
        lower.sort()
        upper.sort()
    return "".join(lower), "".join(upper)


if __name__ == "__main__":
    assert separate_case("aBACbcEDed") == ("abced", "BACED")
    assert separate_case("aBACbcEDed", True) == ("abcde", "ABCDE")
    assert separate_case("z1A !") == ("z", "A")
    assert separate_case("") == ("", "")
    print(separate_case("aBACbcEDed"))
    print(separate_case("aBACbcEDed", True))
```

**Salida al ejecutar:**

```text
('abced', 'BACED')
('abcde', 'ABCDE')
```

### S17. Separate letters and digits

**Referencia:** p. 21 · **Archivo:** `separate_alphanumeric.py`

**Entrada de ejemplo (guía Java):** "Subbu123raj"  
**Resultado esperado (guía Java):** ["Subburaj", "123"]

**Lógica y contrato:** Separa letras y dígitos decimales manteniendo orden; se ignoran símbolos. isalpha() e isdecimal() permiten Unicode y son próximos a Character.isLetter/isDigit.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
from typing import Tuple

def separate_alphanumeric(text: str) -> Tuple[str, str]:
    letters, digits = [], []
    for char in text:
        if char.isalpha():
            letters.append(char)
        elif char.isdecimal():
            digits.append(char)
    return "".join(letters), "".join(digits)


if __name__ == "__main__":
    assert separate_alphanumeric("Subbu123raj") == ("Subburaj", "123")
    assert separate_alphanumeric("a-1!b2") == ("ab", "12")
    assert separate_alphanumeric("") == ("", "")
    print(separate_alphanumeric("Subbu123raj"))
```

**Salida al ejecutar:**

```text
('Subburaj', '123')
```

### S18. Move zeros to the end

**Referencia:** p. 22 · **Archivo:** `zeros_to_end.py`

**Entrada de ejemplo (guía Java):** "32400121200"  
**Resultado esperado (guía Java):** "32412120000"

**Lógica y contrato:** Separar los ceros de los demás caracteres y añadir tantos ceros como aparecían originalmente. Tratar como string evita perder ceros iniciales.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
def zeros_to_end(text: str) -> str:
    nonzero = []
    zeros = 0
    for char in text:
        if char == "0":
            zeros += 1
        else:
            nonzero.append(char)
    return "".join(nonzero) + "0" * zeros


if __name__ == "__main__":
    assert zeros_to_end("32400121200") == "32412120000"
    assert zeros_to_end("00102") == "12000"
    assert zeros_to_end("000") == "000"
    assert zeros_to_end("") == ""
    print(zeros_to_end("32400121200"))
```

**Salida al ejecutar:**

```text
32412120000
```

### S19. Move zeros to the beginning

**Referencia:** p. 22 · **Archivo:** `zeros_to_beginning.py`

**Entrada de ejemplo (guía Java):** "32400121200"  
**Resultado esperado (guía Java):** "00003241212"

**Lógica y contrato:** Contar ceros e insertarlos antes de los caracteres restantes, conservando su orden y longitud. No equivale a zfill(), que solo rellena.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Python 3.8

```python
def zeros_to_beginning(text: str) -> str:
    nonzero = []
    zeros = 0
    for char in text:
        if char == "0":
            zeros += 1
        else:
            nonzero.append(char)
    return "0" * zeros + "".join(nonzero)


if __name__ == "__main__":
    assert zeros_to_beginning("32400121200") == "00003241212"
    assert zeros_to_beginning("1020") == "0012"
    assert zeros_to_beginning("000") == "000"
    assert zeros_to_beginning("") == ""
    print(zeros_to_beginning("32400121200"))
```

**Salida al ejecutar:**

```text
00003241212
```

### S20. Longest substring without repeating characters

**Referencia:** p. 23 · **Archivo:** `longest_unique_substring.py`

**Entrada de ejemplo (guía Java):** "abcabcbb", "bbbbb", "pwwkew", ""  
**Resultado esperado (guía Java):** 3, 1, 3, 0

**Lógica y contrato:** Sliding window: avanzar derecha, eliminar duplicados desplazando izquierda, guardar primer máximo. Devuelve tupla (substring, longitud). Alternativa con dict salta directamente al último índice repetido.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k), donde k es cantidad de caracteres distintos.

#### Python 3.8

```python
from typing import Tuple

def longest_unique_substring(text: str) -> Tuple[str, int]:
    window = set()
    left = best_start = best_length = 0
    for right, char in enumerate(text):
        while char in window:
            window.remove(text[left])
            left += 1
        window.add(char)
        size = right - left + 1
        if size > best_length:
            best_start, best_length = left, size
    return text[best_start:best_start + best_length], best_length

def longest_unique_last_seen(text: str) -> Tuple[str, int]:
    last_seen = {}
    left = best_start = best_length = 0
    for right, char in enumerate(text):
        if char in last_seen:
            left = max(left, last_seen[char] + 1)
        last_seen[char] = right
        size = right - left + 1
        if size > best_length:
            best_start, best_length = left, size
    return text[best_start:best_start + best_length], best_length


if __name__ == "__main__":
    for method in (longest_unique_substring, longest_unique_last_seen):
        assert method("abcabcbb") == ("abc", 3)
        assert method("bbbbb") == ("b", 1)
        assert method("pwwkew") == ("wke", 3)
        assert method("") == ("", 0)
        assert method("abba") == ("ab", 2)
    for text in ("abcabcbb", "bbbbb", "pwwkew", ""):
        print(longest_unique_substring(text))
```

**Salida al ejecutar:**

```text
('abc', 3)
('b', 1)
('wke', 3)
('', 0)
```

---

## 3. Lists (arrays / ArrayList)

### A01. Common elements between two arrays

**Referencia:** p. 24 · **Archivo:** `common_elements.py`

**Entrada de ejemplo (guía Java):** [1,2,3,4,5], [4,5,6,7,8]  
**Resultado esperado (guía Java):** [4, 5]

**Lógica y contrato:** Intersección de valores distintos de dos listas, conservando el orden en que aparecen en la segunda. Set para búsquedas y otro para evitar repeticiones en salida.

**Complejidad (tiempo / espacio):** O(n+m) esperado / O(n+k), incluida salida.

#### Python 3.8

```python
from typing import List

def common_elements(first: List[int], second: List[int]) -> List[int]:
    available = set(first)
    seen = set()
    result = []
    for value in second:
        if value in available and value not in seen:
            seen.add(value)
            result.append(value)
    return result


if __name__ == "__main__":
    assert common_elements([1, 2, 3, 4, 5], [4, 5, 6, 7, 8]) == [4, 5]
    assert common_elements([1, 2, 2], [2, 2, 1]) == [2, 1]
    assert common_elements([], [1]) == []
    print(common_elements([1, 2, 3, 4, 5], [4, 5, 6, 7, 8]))
```

**Salida al ejecutar:**

```text
[4, 5]
```

**Nota para entrevista:** set(first) & set(second) es más corto, pero no preserva el orden exigido.

### A02. First and last elements of ArrayList

**Referencia:** p. 25 · **Archivo:** `first_last_elements.py`

**Entrada de ejemplo (guía Java):** ["Apple","Banana","Cherry","Date","Elderberry"]  
**Resultado esperado (guía Java):** ["Apple","Elderberry"]

**Lógica y contrato:** Python list equivale a ArrayList para acceso por índice y crecimiento dinámico. El índice -1 apunta al último elemento. Se rechaza explícitamente la lista vacía.

**Complejidad (tiempo / espacio):** O(1) / O(1).

#### Python 3.8

```python
from typing import List

def first_last(values: List[str]) -> List[str]:
    if not values:
        raise ValueError("Empty list")
    return [values[0], values[-1]]


if __name__ == "__main__":
    fruits = ["Apple", "Banana", "Cherry", "Date", "Elderberry"]
    assert first_last(fruits) == ["Apple", "Elderberry"]
    assert first_last(["Apple"]) == ["Apple", "Apple"]
    try:
        first_last([])
    except ValueError:
        pass
    else:
        raise AssertionError("Expected ValueError")
    print(first_last(fruits))
```

**Salida al ejecutar:**

```text
['Apple', 'Elderberry']
```

### A03. Sort without built-in method

**Referencia:** p. 26 · **Archivo:** `selection_sort.py`

**Entrada de ejemplo (guía Java):** [5,2,9,1,6]  
**Resultado esperado (guía Java):** [1,2,5,6,9]

**Lógica y contrato:** Selection sort: buscar el mínimo del segmento no ordenado e intercambiarlo con la posición actual. Modifica la lista original in-place; no usa sort() ni sorted().

**Complejidad (tiempo / espacio):** O(n²) / O(1).

#### Python 3.8

```python
from typing import List

def selection_sort(values: List[int]) -> None:
    for i in range(len(values) - 1):
        min_index = i
        for j in range(i + 1, len(values)):
            if values[j] < values[min_index]:
                min_index = j
        values[i], values[min_index] = values[min_index], values[i]


if __name__ == "__main__":
    values = [5, 2, 9, 1, 6]
    selection_sort(values)
    assert values == [1, 2, 5, 6, 9]
    duplicates = [3, -1, 3]
    selection_sort(duplicates)
    assert duplicates == [-1, 3, 3]
    empty = []
    selection_sort(empty)
    assert empty == []
    print(values)
```

**Salida al ejecutar:**

```text
[1, 2, 5, 6, 9]
```

**Nota para entrevista:** Como list.sort(), el retorno es None: el objetivo es mutar la lista. Si no se quiere modificar la original, copiarla antes del ordenamiento.

### A04. Remove duplicates from array

**Referencia:** p. 27 · **Archivo:** `deduplicate_array.py`

**Entrada de ejemplo (guía Java):** [5,2,9,1,6,2,5]  
**Resultado esperado (guía Java):** [1,2,5,6,9]

**Lógica y contrato:** La lista Python representa el array del ejemplo. Se eliminan duplicados y se ordena ascendentemente para conservar exactamente la salida Java.

**Complejidad (tiempo / espacio):** O(n + k log k) esperado / O(k).

#### Python 3.8

```python
from typing import List

def deduplicate_array(values: List[int]) -> List[int]:
    return sorted(set(values))


if __name__ == "__main__":
    assert deduplicate_array([5, 2, 9, 1, 6, 2, 5]) == [1, 2, 5, 6, 9]
    assert deduplicate_array([3, 3, -1]) == [-1, 3]
    assert deduplicate_array([]) == []
    print(deduplicate_array([5, 2, 9, 1, 6, 2, 5]))
```

**Salida al ejecutar:**

```text
[1, 2, 5, 6, 9]
```

**Nota para entrevista:** Un set no garantiza orden. sorted() devuelve una lista nueva, no modifica la original.

### A05. Remove duplicates from ArrayList

**Referencia:** p. 28 · **Archivo:** `deduplicate_list.py`

**Entrada de ejemplo (guía Java):** [5,2,9,1,6,2,5]  
**Resultado esperado (guía Java):** [1,2,5,6,9]

**Lógica y contrato:** Se conserva este ejercicio del PDF aunque array y ArrayList tengan aquí el mismo equivalente Python (list). Incluye una implementación manual y una variante que preserva orden de aparición.

**Complejidad (tiempo / espacio):** O(n + k log k) esperado / O(k); estable O(n) esperado / O(k).

#### Python 3.8

```python
from typing import List

def deduplicate_list(values: List[int]) -> List[int]:
    seen = set()
    result = []
    for value in values:
        if value not in seen:
            seen.add(value)
            result.append(value)
    return sorted(result)

def deduplicate_in_order(values: List[int]) -> List[int]:
    return list(dict.fromkeys(values))


if __name__ == "__main__":
    values = [5, 2, 9, 1, 6, 2, 5]
    assert deduplicate_list(values) == [1, 2, 5, 6, 9]
    assert deduplicate_in_order(values) == [5, 2, 9, 1, 6]
    assert deduplicate_list([]) == []
    assert deduplicate_in_order([]) == []
    assert values == [5, 2, 9, 1, 6, 2, 5]
    print(deduplicate_list(values))
```

**Salida al ejecutar:**

```text
[1, 2, 5, 6, 9]
```

### A06. Find missing number

**Referencia:** p. 29 · **Archivo:** `missing_number.py`

**Entrada de ejemplo (guía Java):** [1,2,4,5,6]  
**Resultado esperado (guía Java):** 3

**Lógica y contrato:** El rango válido es 1..n, falta un único valor y no existen duplicados. Restar suma real de n(n+1)//2. No valida el contrato completo; si se necesita, verificar los números con un set.

**Complejidad (tiempo / espacio):** O(n) / O(1) variables.

#### Python 3.8

```python
from typing import List

def missing_number(values: List[int]) -> int:
    n = len(values) + 1
    expected_sum = n * (n + 1) // 2
    actual_sum = 0
    for value in values:
        actual_sum += value
    return expected_sum - actual_sum


if __name__ == "__main__":
    assert missing_number([1, 2, 4, 5, 6]) == 3
    assert missing_number([2, 3, 4]) == 1
    assert missing_number([1, 2, 3]) == 4
    assert missing_number([]) == 1
    print(missing_number([1, 2, 4, 5, 6]))
```

**Salida al ejecutar:**

```text
3
```

**Nota para entrevista:** sum(values) sustituye el bucle manual en código de producción.

### A07. Largest and smallest in an array

**Referencia:** p. 30 · **Archivo:** `largest_smallest.py`

**Entrada de ejemplo (guía Java):** [5,2,9,1,6,3]  
**Resultado esperado (guía Java):** [1,9]

**Lógica y contrato:** Encontrar ambos extremos con un único recorrido. Inicializar con el primer elemento funciona también con números negativos. Devuelve lista [mínimo, máximo], como el documento Java.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Python 3.8

```python
from typing import List

def largest_smallest(values: List[int]) -> List[int]:
    if not values:
        raise ValueError("Empty list")
    minimum = maximum = values[0]
    for value in values:
        if value < minimum:
            minimum = value
        if value > maximum:
            maximum = value
    return [minimum, maximum]


if __name__ == "__main__":
    assert largest_smallest([5, 2, 9, 1, 6, 3]) == [1, 9]
    assert largest_smallest([-8, -2, -5]) == [-8, -2]
    assert largest_smallest([3]) == [3, 3]
    try:
        largest_smallest([])
    except ValueError:
        pass
    else:
        raise AssertionError("Expected ValueError")
    print(largest_smallest([5, 2, 9, 1, 6, 3]))
```

**Salida al ejecutar:**

```text
[1, 9]
```

**Nota para entrevista:** Evitar values[1:] para recorrer el resto si se busca O(1) memoria adicional: slicing crea una lista nueva.

### A08. Linear search

**Referencia:** p. 31 · **Archivo:** `linear_search.py`

**Entrada de ejemplo (guía Java):** [5,2,9,1,6,3], target 6 y 10  
**Resultado esperado (guía Java):** 4, -1

**Lógica y contrato:** Recorrer con enumerate para obtener índice y valor. Devuelve el primer índice encontrado o -1 sin requerir que la lista esté ordenada.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Python 3.8

```python
from typing import List

def linear_search(values: List[int], target: int) -> int:
    for index, value in enumerate(values):
        if value == target:
            return index
    return -1


if __name__ == "__main__":
    values = [5, 2, 9, 1, 6, 3]
    assert linear_search(values, 6) == 4
    assert linear_search(values, 10) == -1
    assert linear_search([2, 2], 2) == 0
    assert linear_search([], 2) == -1
    print(linear_search(values, 6), linear_search(values, 10))
```

**Salida al ejecutar:**

```text
4 -1
```

**Nota para entrevista:** list.index(target) devuelve el primer índice, pero lanza ValueError si no existe.

### A09. Sum integers and ignore other elements

**Referencia:** p. 32 · **Archivo:** `sum_integers.py`

**Entrada de ejemplo (guía Java):** ["5","2","9","a","1","6","#","3"]  
**Resultado esperado (guía Java):** 26

**Lógica y contrato:** Reproduce el contrato Java para tokens ASCII: admite signo opcional, dígitos sin espacios y rango int de 32 bits, ignorando otros. También se muestra una versión Python que admite enteros de precisión arbitraria manteniendo formato estricto. int() directamente admite espacios y underscores, por lo que no equivale exactamente a Integer.parseInt.

**Complejidad (tiempo / espacio):** O(total de caracteres) bajo modelo de operaciones elementales / O(1) variables en modo estricto de 32 bits; con enteros arbitrarios, O(L) dígitos para el acumulador de un token, aparte del tamaño de la suma total.

#### Python 3.8

```python
from typing import Iterable, Optional

def parse_integer(value: str, limit_java_int: bool) -> Optional[int]:
    if not isinstance(value, str) or not value:
        return None
    start = 1 if value[0] in "+-" else 0
    if start == len(value):
        return None
    number = 0
    negative = value[0] == "-"
    for index in range(start, len(value)):
        char = value[index]
        if not "0" <= char <= "9":
            return None
        number = number * 10 + ord(char) - ord("0")
        if limit_java_int and number > (2147483648 if negative else 2147483647):
            return None
    return -number if negative else number

def sum_integers(values: Iterable[str], limit_java_int: bool = True) -> int:
    total = 0
    for value in values:
        parsed = parse_integer(value, limit_java_int)
        if parsed is not None:
            total += parsed
    return total


if __name__ == "__main__":
    values = ["5", "2", "9", "a", "1", "6", "#", "3"]
    assert sum_integers(values) == 26
    assert sum_integers(["-5", "+2", "a", "2147483648"]) == -3
    assert sum_integers([" 2", "1_0", "+", "5.0", "0"]) == 0
    assert sum_integers(["-2147483648", "2147483647"]) == -1
    assert sum_integers(["2147483648"], False) == 2147483648
    assert sum_integers([]) == 0
    print(sum_integers(values))
```

**Salida al ejecutar:**

```text
26
```

**Nota para entrevista:** Para un requisito Python que permita espacios, signos y underscores, basta try: total += int(value) / except ValueError: ...; no es el mismo contrato del documento Java. Java también acepta ciertos dígitos Unicode; esta implementación conserva el dominio ASCII de los ejemplos.

### A10. Find minimum and maximum separately

**Referencia:** p. 33 · **Archivo:** `min_max_separate.py`

**Entrada de ejemplo (guía Java):** [5,2,9,1,6,3]  
**Resultado esperado (guía Java):** Minimum: 1; Maximum: 9

**Lógica y contrato:** Mismo problema que A07, pero con métodos independientes, como en el documento Java. Ambos rechazan lista vacía.

**Complejidad (tiempo / espacio):** O(n) / O(1) por recorrido.

#### Python 3.8

```python
from typing import List

def find_minimum(values: List[int]) -> int:
    if not values:
        raise ValueError("Empty list")
    minimum = values[0]
    for value in values:
        if value < minimum:
            minimum = value
    return minimum

def find_maximum(values: List[int]) -> int:
    if not values:
        raise ValueError("Empty list")
    maximum = values[0]
    for value in values:
        if value > maximum:
            maximum = value
    return maximum


if __name__ == "__main__":
    values = [5, 2, 9, 1, 6, 3]
    assert find_minimum(values) == 1
    assert find_maximum(values) == 9
    assert find_minimum([-3, -8]) == -8
    assert find_maximum([-3, -8]) == -3
    for method in (find_minimum, find_maximum):
        assert method([7]) == 7
        try:
            method([])
        except ValueError:
            pass
        else:
            raise AssertionError("Expected ValueError")
    print("Minimum:", find_minimum(values))
    print("Maximum:", find_maximum(values))
```

**Salida al ejecutar:**

```text
Minimum: 1
Maximum: 9
```

**Nota para entrevista:** Las funciones integradas min(values) y max(values) son la alternativa idiomática.

### A11. Count odd and even numbers

**Referencia:** p. 34 · **Archivo:** `count_odd_even.py`

**Entrada de ejemplo (guía Java):** [1,2,3,4,5,6,7,8,9]  
**Resultado esperado (guía Java):** Odd: 5; Even: 4

**Lógica y contrato:** Recorrer una lista y contar según value % 2. El resultado conserva orden [impares, pares]. Cero y negativos se clasifican correctamente.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Python 3.8

```python
from typing import List

def count_odd_even(values: List[int]) -> List[int]:
    odd = even = 0
    for value in values:
        if value % 2 == 0:
            even += 1
        else:
            odd += 1
    return [odd, even]


if __name__ == "__main__":
    assert count_odd_even([1, 2, 3, 4, 5, 6, 7, 8, 9]) == [5, 4]
    assert count_odd_even([-3, -2, 0, 1]) == [2, 2]
    assert count_odd_even([]) == [0, 0]
    odd, even = count_odd_even([1, 2, 3, 4, 5, 6, 7, 8, 9])
    print("Odd:", odd, "Even:", even)
```

**Salida al ejecutar:**

```text
Odd: 5 Even: 4
```

### A12. Find non-repeated array elements

**Referencia:** p. 35 · **Archivo:** `non_repeated_elements.py`

**Entrada de ejemplo (guía Java):** [1,1,2,2,3,4,5,5,6,6]  
**Resultado esperado (guía Java):** [3,4]

**Lógica y contrato:** Seleccionar elementos cuya frecuencia es exactamente uno. A diferencia de deduplicar, se eliminan completamente los valores repetidos. dict conserva el orden original.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k).

#### Python 3.8

```python
from typing import List

def non_repeated_elements(values: List[int]) -> List[int]:
    frequencies = {}
    for value in values:
        frequencies[value] = frequencies.get(value, 0) + 1
    return [value for value in frequencies if frequencies[value] == 1]


if __name__ == "__main__":
    assert non_repeated_elements([1, 1, 2, 2, 3, 4, 5, 5, 6, 6]) == [3, 4]
    assert non_repeated_elements([4, 2, 4, 3]) == [2, 3]
    assert non_repeated_elements([1, 1]) == []
    assert non_repeated_elements([]) == []
    print(non_repeated_elements([1, 1, 2, 2, 3, 4, 5, 5, 6, 6]))
```

**Salida al ejecutar:**

```text
[3, 4]
```

**Nota para entrevista:** collections.Counter(values) permite contar con un método de la biblioteca estándar.

---

## 4. POO y hashing

### O01. Implement hashCode and equals

**Referencia:** p. 36 · **Archivo:** `student_equality.py`

**Entrada de ejemplo (guía Java):** (1,Alice), (2,Bob), (1,Alice)  
**Resultado esperado (guía Java):** equals: false, true; hashes de iguales coinciden

**Lógica y contrato:** Equivalente de equals/hashCode: __eq__ implementa igualdad por valor y __hash__ debe coincidir para objetos iguales. __eq__ devuelve NotImplemented para otros tipos. Las instancias son inmutables por contrato; dataclass(frozen=True) genera igualdad por valor y hash por campos como un record Java. Se ilustra una versión con métodos explícitos y otra generada.

**Complejidad (tiempo / espacio):** Igualdad y hash O(m) peor caso por nombre de m caracteres; O(1) espacio extra (campos fijos).

#### Python 3.8

```python
from dataclasses import dataclass

@dataclass(frozen=True, eq=False)
class Student:
    student_id: int
    name: str

    def __eq__(self, other):
        if self is other:
            return True
        if type(self) is not type(other):
            return NotImplemented
        return (self.student_id, self.name) == (other.student_id, other.name)

    def __hash__(self) -> int:
        return hash((self.student_id, self.name))

@dataclass(frozen=True)
class StudentRecord:
    student_id: int
    name: str


if __name__ == "__main__":
    for cls in (Student, StudentRecord):
        a, b, c = cls(1, "Alice"), cls(2, "Bob"), cls(1, "Alice")
        d = cls(1, "Alice")
        assert a != b and a == c and c == a
        assert c == d and a == d
        assert a == a and a != None
        assert a is not c
        assert hash(a) == hash(c)
        assert len({a, b, c}) == 2
        assert {a: "found"}[c] == "found"
        try:
            a.name = "Changed"
        except AttributeError:
            pass
        else:
            raise AssertionError("Expected immutable instance")
    a, b, c = Student(1, "Alice"), Student(2, "Bob"), Student(1, "Alice")
    print(a == b, a == c, hash(a) == hash(c))
```

**Salida al ejecutar:**

```text
False True True
```

**Nota para entrevista:** No comparar el número concreto del hash entre procesos: Python aleatoriza por defecto el hash de cadenas. No usar is para comparar valores. Si se sobrescribe __eq__ sin implementar un __hash__ adecuado, normalmente el objeto se vuelve no hashable.

---

## 5. Preguntas de seguimiento para entrevista (English)

| Question | Suggested answer |
|---|---|
| What is the difference between a list, tuple and set? | A list is ordered and mutable; a tuple is ordered and immutable in its positions; a set stores distinct hashable elements and does not guarantee iteration order. |
| What is the difference between a list and a dictionary? | A list uses positional indexes while a dictionary associates unique hashable keys with values. Dict preserves insertion order. |
| Why use a dictionary for frequencies? | Dictionary lookup and update are expected O(1), allowing one pass over the input. |
| Why join a list of strings? | Strings are immutable, so repeatedly concatenating growing strings can involve extra allocations and quadratic copying. Join builds the final string efficiently. |
| What is the difference between is and ==? | is checks object identity; == checks equality according to the object's comparison behavior. |
| How do you swap two variables in Python? | Use tuple-style unpacking: a, b = b, a. |
| What does slicing [::-1] do? | It traverses the sequence backwards, producing a reversed sequence. For a string it returns a string. |
| What is the difference between sort and sorted? | list.sort() sorts a list in place and returns None. sorted() returns a new sorted list from an iterable. |
| What is the difference between distinct and non-repeated elements? | Distinct keeps one occurrence of each value; non-repeated keeps only values with frequency exactly one. |
| What is sliding window? | It maintains a contiguous range and adjusts its boundaries to satisfy a condition instead of restarting the scan for every position. |
| Why do equal objects need equal hashes? | Hash-based collections need equal keys to share the same hash. Equal hash values do not imply equality. |
| Why avoid mutable fields in dictionary keys? | Mutating state that determines equality or hash can break lookup invariants. |
| How are exceptions handled? | With try/except, catching specific expected errors instead of swallowing all exceptions. |
| What is a generator expression? | It produces its items lazily when consumed, rather than building an entire list up front. |
| What is the difference between / and //? | / performs true division and // performs floor division. |
| How do you validate a coding exercise? | Cover normal values, zero, negatives, empty and single-element inputs, duplicate elements, first/last indexes, missing results and invalid inputs according to contract. |

## 6. Plan de práctica

| Sesión | Ejercicios | Enfoque |
|---|---|---|
| 1 | N01–N10 | Bucles, módulo, enteros, casos límite. |
| 2 | S01–S10 | Slicing, strings, diccionarios y sets. |
| 3 | S11–S20 | Manipulación estable, backtracking y sliding window. |
| 4 | A01–A12 | Listas, ordenamiento, búsqueda, frecuencias. |
| 5 | O01 y ejercicios al azar | Igualdad/hash, complejidad y explicación en inglés. |

## 7. Verificación técnica

- Los 43 scripts se analizaron con la gramática de Python 3.8 mediante ast.parse(feature_version=(3,8)) y se ejecutaron individualmente con Python 3.12.16. Todos los asserts finalizaron sin errores. Se revisaron las anotaciones y APIs utilizadas para evitar características posteriores a 3.8.
- El entorno no incluye un intérprete Python 3.8; el análisis sintáctico y la ejecución en una versión posterior no sustituyen una prueba de ejecución en 3.8. Para confirmar plenamente la compatibilidad, ejecuta los scripts con Python 3.8 real.
