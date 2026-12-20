# SDET Coding Exercises — Java 17 & Java 21

**Preparado para José Isaac Flores Castillo**  
**Fuente:** SDET_exercises.pdf, 36 páginas. **Cobertura:** 43 ejercicios; 10 numéricos, 20 strings, 12 arrays/ArrayList y 1 equals/hashCode.

## Cómo usar esta guía

Cada ejercicio tiene un enunciado reconstruido del PDF, referencia de página, ejemplo esperado, lógica, complejidad Big O y clase completa con `main` y verificaciones explícitas. Los ejemplos conservan las entradas y resultados del PDF cuando son coherentes. Para los ejercicios que piden entrada interactiva pero no facilitan dato, se usa una entrada de práctica en main para que puedas ejecutar directamente; reemplázala con Scanner si lo solicita el entrevistador.

**Java 17 vs Java 21:** ambas versiones admiten los algoritmos clásicos. Cuando existe una diferencia útil, se muestran dos clases completas (mismo nombre; guarda en carpetas separadas). Las secciones marcadas **Java 17 y Java 21** tienen una sola implementación válida para ambas, no una solución ausente. Las otras alternativas no necesariamente son features exclusivas de Java 21: se indica cuándo también están disponibles en 17. La diferencia real de API aquí es SequencedCollection (List.getFirst/getLast). No se usan dependencias externas ni preview features.

Para cada bloque, guarda con el nombre de la clase pública y ejecuta con el JDK correspondiente:

```bash
# Con JDK 17 o un JDK 21 que compile hacia Java 17:
javac --release 17 OddEven.java
java OddEven
# Con JDK 21:
javac --release 21 OddEven.java
java OddEven
```

Las verificaciones check lanzan AssertionError incluso sin -ea. En una entrevista, explica el contrato, la solución simple, las pruebas límite y la complejidad. Los métodos de strings se plantean para los ejemplos ASCII del PDF y, salvo indicación explícita, por unidades de código char UTF-16; para texto Unicode complejo confirma code points y normalización. Se presupone entrada no nula salvo validación indicada. En Big O: n es número de elementos/caracteres, k cantidad de distintos, d dígitos, m tamaño de segunda entrada o nombre. Los espacios de retorno se incluyen cuando se indican.

### Correcciones importantes de la fuente

| Ejercicio | Observación |
|---|---|
| N02 | 0, 1 y negativos no son primos. |
| N03 | n=6 imprime siete términos, F(0)..F(6), no Fibonacci hasta valor 6. |
| N07 | Armstrong general usa potencia igual al número de dígitos. |
| S03 | La salida impresa omite espacios, aunque el código los cuenta. Se excluye whitespace. |
| S04 | El título pide caracteres; el resultado cuenta palabras. Incluye ambos. |
| S10 | Unique significa distintos, no solo frecuencia 1. |
| S16 | El encabezado pide ordenar; el código separa en orden de aparición y la salida inferior también difiere. Incluye las dos variantes. |
| S18 / S19 | Ni separar dígitos/no dígitos ni formatear con %011d mueve ceros. Se implementa partición estable de ceros. |
| A04 / A05 | El PDF muestra orden ascendente, pero un HashSet no garantiza orden. Se produce orden ascendente explícito. |
| A07 / A10 | Dos ejercicios distintos del PDF sobre min/max; se conservan ambos. |

## Índice por ejercicio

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

### 3. Arrays y ArrayList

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

### 4. OOP — equals/hashCode

- O01 — Implement hashCode and equals (p. 36)

---

## 1. Números

### N01. Odd or even number

**Referencia:** p. 1 · **Clase:** `OddEven.java`

**Entrada de ejemplo:** 7, 10  
**Resultado esperado:** odd, even

**Lógica y contrato:** El residuo de dividir entre 2 es cero para pares, incluidos el cero y los negativos.

**Complejidad (tiempo / espacio):** O(1) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class OddEven {
    static boolean isEven(int n) {
        return n % 2 == 0;
    }

    public static void main(String[] args) {
        check(!isEven(7));
        check(isEven(10) && isEven(0) && isEven(-2));
        System.out.println(isEven(7) ? "even" : "odd");
        System.out.println(isEven(10) ? "even" : "odd");
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N02. Prime number

**Referencia:** p. 1 · **Clase:** `PrimeNumber.java`

**Entrada de ejemplo:** 29, 25  
**Resultado esperado:** true, false

**Lógica y contrato:** Un primo es mayor o igual a 2. Basta probar divisores hasta la raíz; n / i evita overflow de i*i. El PDF no rechaza correctamente 0, 1 y negativos.

**Complejidad (tiempo / espacio):** O(√n) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class PrimeNumber {
    static boolean isPrime(int n) {
        if (n < 2) return false;
        if (n == 2) return true;
        if (n % 2 == 0) return false;
        for (int i = 3; i <= n / i; i += 2) {
            if (n % i == 0) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        check(isPrime(29) && !isPrime(25));
        check(isPrime(2) && !isPrime(1) && !isPrime(0) && !isPrime(-7));
        System.out.println(isPrime(29));
        System.out.println(isPrime(25));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N03. Fibonacci series

**Referencia:** p. 2 · **Clase:** `FibonacciSeries.java`

**Entrada de ejemplo:** n = 6 (índice máximo)  
**Resultado esperado:** [0, 1, 1, 2, 3, 5, 8]

**Lógica y contrato:** El bucle original imprime F(0) a F(6), siete términos. No significa valores <= 6. Se preserva esa salida; si se pide cantidad de términos, pasa cantidad-1. long admite hasta F(92).

**Complejidad (tiempo / espacio):** O(n) / O(n) resultado (O(1) extra).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class FibonacciSeries {
    static List<Long> fibonacci(int maxIndex) {
        if (maxIndex < 0 || maxIndex > 92)
            throw new IllegalArgumentException("Index must be 0..92");
        List<Long> values = new ArrayList<>();
        long a = 0, b = 1;
        for (int i = 0; i <= maxIndex; i++) {
            values.add(a);
            if (i == maxIndex) break;
            long previous = a;
            a = b;
            // No calcular F(93) si el último valor solicitado es F(92).
            if (i + 1 < maxIndex) b = Math.addExact(previous, b);
        }
        return values;
    }

    public static void main(String[] args) {
        check(fibonacci(6).equals(List.of(0L,1L,1L,2L,3L,5L,8L)));
        check(fibonacci(0).equals(List.of(0L)));
        check(fibonacci(92).get(92) == 7540113804746346429L);
        System.out.println(fibonacci(6));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N04. Swap two numbers without a third variable

**Referencia:** p. 2 · **Clase:** `SwapNumbers.java`

**Entrada de ejemplo:** a = 5, b = 10  
**Resultado esperado:** a = 10, b = 5

**Lógica y contrato:** XOR intercambia enteros sin tercera variable ni overflow aritmético. Java pasa parámetros por valor; por eso se devuelve un arreglo, o se realiza el intercambio en el mismo scope.

**Complejidad (tiempo / espacio):** O(1) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SwapNumbers {
    static int[] swap(int a, int b) {
        a ^= b;
        b ^= a;
        a ^= b;
        return new int[]{a, b};
    }

    public static void main(String[] args) {
        check(Arrays.equals(swap(5,10),new int[]{10,5}));
        check(Arrays.equals(swap(Integer.MIN_VALUE,Integer.MAX_VALUE),
            new int[]{Integer.MAX_VALUE,Integer.MIN_VALUE}));
        check(Arrays.equals(swap(7,7),new int[]{7,7}));
        System.out.println(Arrays.toString(swap(5,10)));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N05. Factorial

**Referencia:** p. 3 · **Clase:** `FactorialNumber.java`

**Entrada de ejemplo:** 5!  
**Resultado esperado:** 120

**Lógica y contrato:** 0! = 1. Se usa long con validación 0..20; 21! desborda long. BigInteger es opción si se requieren factoriales mayores.

**Complejidad (tiempo / espacio):** O(n) / O(1) con long.

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class FactorialNumber {
    static long factorial(int n) {
        if (n < 0 || n > 20)
            throw new IllegalArgumentException("n must be 0..20");
        long result = 1;
        for (int i = 2; i <= n; i++) result *= i;
        return result;
    }

    public static void main(String[] args) {
        check(factorial(5)==120 && factorial(0)==1);
        check(factorial(20)==2432902008176640000L);
        System.out.println(factorial(5));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N06. Reverse number

**Referencia:** p. 3 · **Clase:** `ReverseNumber.java`

**Entrada de ejemplo:** 15786  
**Resultado esperado:** 68751

**Lógica y contrato:** Extraer dígitos con % 10 y / 10; el retorno long evita desbordar al invertir un int. Se conserva signo; los ceros iniciales del resultado numérico se pierden.

**Complejidad (tiempo / espacio):** O(d) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class ReverseNumber {
    static long reverse(int number) {
        long value = number, reversed = 0;
        while (value != 0) {
            reversed = reversed * 10 + value % 10;
            value /= 10;
        }
        return reversed;
    }

    public static void main(String[] args) {
        check(reverse(15786)==68751);
        check(reverse(-120)==-21 && reverse(0)==0);
        check(reverse(Integer.MIN_VALUE)==-8463847412L);
        System.out.println(reverse(15786));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N07. Armstrong number

**Referencia:** p. 4 · **Clase:** `ArmstrongNumber.java`

**Entrada de ejemplo:** 153, 9474, 154  
**Resultado esperado:** true, true, false

**Lógica y contrato:** Generalizamos la fórmula a d dígitos: suma de cada dígito elevado a d. El original solo cubre cubos de números de tres cifras. 0 es Armstrong; los negativos no.

**Complejidad (tiempo / espacio):** O(d²) / O(d), potencia por multiplicaciones y conversión temporal a String.

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class ArmstrongNumber {
    static boolean isArmstrong(int n) {
        if (n < 0) return false;
        int digits = String.valueOf(n).length();
        int value = n;
        long sum = 0;
        do {
            int digit = value % 10;
            long power = 1;
            for (int i = 0; i < digits; i++) power *= digit;
            sum += power;
            value /= 10;
        } while (value != 0);
        return sum == n;
    }

    public static void main(String[] args) {
        check(isArmstrong(153) && isArmstrong(9474));
        check(!isArmstrong(154) && isArmstrong(0) && !isArmstrong(-153));
        System.out.println(isArmstrong(153));
        System.out.println(isArmstrong(9474));
        System.out.println(isArmstrong(154));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N08. Number of digits

**Referencia:** p. 4 · **Clase:** `NumberOfDigits.java`

**Entrada de ejemplo:** 15786; 0; -2147483648  
**Resultado esperado:** 5; 1; 10

**Lógica y contrato:** El signo no cuenta como dígito. Ampliar a long antes de abs evita que abs(Integer.MIN_VALUE) siga siendo negativo.

**Complejidad (tiempo / espacio):** O(d) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class NumberOfDigits {
    static int countDigits(int n) {
        long value = Math.abs((long)n);
        int count = 1;
        while (value >= 10) {
            value /= 10;
            count++;
        }
        return count;
    }

    public static void main(String[] args) {
        check(countDigits(15786)==5 && countDigits(0)==1);
        check(countDigits(Integer.MIN_VALUE)==10);
        System.out.println(countDigits(15786));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N09. Palindrome number

**Referencia:** p. 5 · **Clase:** `PalindromeNumber.java`

**Entrada de ejemplo:** 1001, 123  
**Resultado esperado:** true, false

**Lógica y contrato:** Comparamos contra el entero invertido. Se define negativo como no palíndromo por su signo y se usa long para invertir sin overflow.

**Complejidad (tiempo / espacio):** O(d) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class PalindromeNumber {
    static boolean isPalindrome(int n) {
        if (n < 0) return false;
        long value = n, reversed = 0;
        while (value > 0) {
            reversed = reversed * 10 + value % 10;
            value /= 10;
        }
        return reversed == n;
    }

    public static void main(String[] args) {
        check(isPalindrome(1001) && !isPalindrome(123));
        check(isPalindrome(0) && !isPalindrome(-121));
        System.out.println(isPalindrome(1001));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### N10. Sum of digits

**Referencia:** p. 6 · **Clase:** `SumOfDigits.java`

**Entrada de ejemplo:** 12345  
**Resultado esperado:** 15

**Lógica y contrato:** Se suman los dígitos del valor absoluto, conservando soporte para Integer.MIN_VALUE.

**Complejidad (tiempo / espacio):** O(d) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SumOfDigits {
    static int sumDigits(int n) {
        long value = Math.abs((long)n);
        int sum = 0;
        while (value != 0) {
            sum += (int)(value % 10);
            value /= 10;
        }
        return sum;
    }

    public static void main(String[] args) {
        check(sumDigits(12345)==15 && sumDigits(-123)==6);
        check(sumDigits(0)==0 && sumDigits(Integer.MIN_VALUE)==47);
        System.out.println(sumDigits(12345));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

---

## 2. Strings

### S01. Reverse a string

**Referencia:** p. 7 · **Clase:** `ReverseString.java`

**Entrada de ejemplo:** "hello"  
**Resultado esperado:** "olleh"

**Lógica y contrato:** El bucle manual evita concatenaciones repetidas O(n²). La variante StringBuilder.reverse() ya existe en Java 17; la mostramos como alternativa de Java 21, no como API nueva. Los ejemplos de bucle trabajan con unidades UTF-16 y texto sencillo.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17

```java
import java.util.*;

public class ReverseString {
    static String reverse(String text) {
        StringBuilder result = new StringBuilder(text.length());
        for (int i = text.length() - 1; i >= 0; i--) result.append(text.charAt(i));
        return result.toString();
    }

    public static void main(String[] args) {
        check(reverse("hello").equals("olleh"));
        check(reverse("").isEmpty());
        System.out.println(reverse("hello"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa concisa (también disponible en 17); reverse() conserva pares sustitutos Unicode válidos.

```java
import java.util.*;

public class ReverseString {
    static String reverse(String text) {
        return new StringBuilder(text).reverse().toString();
    }

    public static void main(String[] args) {
        check(reverse("hello").equals("olleh"));
        check(reverse("").isEmpty());
        System.out.println(reverse("hello"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S02. Reverse each word of a string

**Referencia:** p. 7 · **Clase:** `ReverseEachWord.java`

**Entrada de ejemplo:** "Java is good programming langauges"  
**Resultado esperado:** "avaJ si doog gnimmargorp seguagnal"

**Lógica y contrato:** Conservar el orden de palabras y los separadores. Se mantiene el typo langauges del ejemplo. Se invierte por unidades UTF-16 en el bucle; esta práctica usa texto ASCII.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class ReverseEachWord {
    static String reverseWords(String text) {
        StringBuilder result = new StringBuilder();
        int start = 0;
        while (start < text.length()) {
            if (Character.isWhitespace(text.charAt(start))) {
                result.append(text.charAt(start++));
            } else {
                int end = start;
                while (end < text.length() && !Character.isWhitespace(text.charAt(end))) end++;
                for (int i = end - 1; i >= start; i--) result.append(text.charAt(i));
                start = end;
            }
        }
        return result.toString();
    }

    public static void main(String[] args) {
        check(reverseWords("Java is good programming langauges")
            .equals("avaJ si doog gnimmargorp seguagnal"));
        check(reverseWords("ab  cd	").equals("ba  dc	"));
        System.out.println(reverseWords("Java is good programming langauges"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S03. Duplicate characters

**Referencia:** p. 8 · **Clase:** `DuplicateCharacters.java`

**Entrada de ejemplo:** "Learn Java Programming"  
**Resultado esperado:** {a=4, g=2, m=2, n=2, r=3}

**Lógica y contrato:** El resultado impreso en el PDF omite espacios aunque su código los cuenta. Aquí se excluye whitespace, se distingue mayúscula/minúscula y se ordena por carácter para obtener exactamente las letras mostradas.

**Complejidad (tiempo / espacio):** O(n log k) / O(k), TreeMap.

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class DuplicateCharacters {
    static Map<Character,Integer> duplicates(String text) {
        Map<Character,Integer> counts = new TreeMap<>();
        for (int i = 0; i < text.length(); i++) {
            char c = text.charAt(i);
            if (!Character.isWhitespace(c)) counts.merge(c,1,Integer::sum);
        }
        counts.entrySet().removeIf(entry -> entry.getValue() < 2);
        return counts;
    }

    public static void main(String[] args) {
        check(duplicates("Learn Java Programming").equals(Map.of('a',4,'g',2,'m',2,'n',2,'r',3)));
        check(duplicates("a A ").isEmpty());
        System.out.println(duplicates("Learn Java Programming"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S04. Count occurrences of characters / words

**Referencia:** p. 9 · **Clase:** `CountOccurrences.java`

**Entrada de ejemplo:** "Test Automation Java Automation"  
**Resultado esperado:** Palabras: {Test=1, Automation=2, Java=1}; caracteres de "aba": {a=2, b=1}

**Lógica y contrato:** El título pide caracteres, pero el código y salida del PDF cuentan palabras. Incluimos ambos métodos. Palabras separadas por whitespace; caracteres cuentan todos, incluido espacio, distinguen mayúsculas. El orden de HashMap de la fuente no es contractual; usamos orden de aparición.

**Complejidad (tiempo / espacio):** O(n) esperado / O(n) en peor caso, incluyendo tokens.

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class CountOccurrences {
    static Map<String,Integer> countWords(String text) {
        Map<String,Integer> counts = new LinkedHashMap<>();
        if (!text.isBlank()) {
            for (String word : text.strip().split("\\p{javaWhitespace}+"))
                counts.merge(word,1,Integer::sum);
        }
        return counts;
    }

    static Map<Character,Integer> countCharacters(String text) {
        Map<Character,Integer> counts = new LinkedHashMap<>();
        for (int i = 0; i < text.length(); i++)
            counts.merge(text.charAt(i),1,Integer::sum);
        return counts;
    }

    public static void main(String[] args) {
        check(countWords("Test Automation Java Automation")
            .equals(Map.of("Test",1,"Automation",2,"Java",1)));
        check(countCharacters("aba").equals(Map.of('a',2,'b',1)));
        check(countWords("  ").isEmpty());
        System.out.println(countWords("Test Automation Java Automation"));
        System.out.println(countCharacters("aba"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S05. Count words in a string

**Referencia:** p. 9 · **Clase:** `WordCount.java`

**Entrada de ejemplo:** "Welcome to Java World"  
**Resultado esperado:** 4

**Lógica y contrato:** Se cuenta transición de separador a palabra, por lo que el texto vacío, espacios iniciales/finales y tabs funcionan. Una palabra es una secuencia de caracteres no whitespace.

**Complejidad (tiempo / espacio):** O(n) / O(1) bucle; alternativa split O(n) memoria.

#### Java 17

```java
import java.util.*;

public class WordCount {
    static int countWords(String text) {
        int count = 0;
        boolean inWord = false;
        for (int i = 0; i < text.length(); i++) {
            if (Character.isWhitespace(text.charAt(i))) {
                inWord = false;
            } else if (!inWord) {
                count++;
                inWord = true;
            }
        }
        return count;
    }

    public static void main(String[] args) {
        check(countWords("Welcome to Java World")==4);
        check(countWords("  QA	Automation  ")==2 && countWords(" ")==0 && countWords("")==0);
        System.out.println(countWords("Welcome to Java World"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Versión basada en String API (también funciona en 17).

```java
import java.util.*;

public class WordCount {
    static int countWords(String text) {
        return text.isBlank() ? 0 : text.strip().split("\\p{javaWhitespace}+").length;
    }

    public static void main(String[] args) {
        check(countWords("Welcome to Java World")==4);
        check(countWords("  QA	Automation  ")==2 && countWords(" ")==0 && countWords("")==0);
        System.out.println(countWords("Welcome to Java World"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S06. All permutations of a string

**Referencia:** p. 10 · **Clase:** `StringPermutations.java`

**Entrada de ejemplo:** "abc"  
**Resultado esperado:** [abc, acb, bac, bca, cab, cba]

**Lógica y contrato:** Backtracking: elegir cada carácter restante, recurrir y deshacer. Se omiten permutaciones repetidas si la entrada repite caracteres; el string vacío tiene una permutación vacía.

**Complejidad (tiempo / espacio):** O(n·n!) peor caso / O(n·n!) resultado, O(n²) extra por conjuntos por nivel.

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class StringPermutations {
    static List<String> permutations(String text) {
        List<String> result = new ArrayList<>();
        backtrack(text.toCharArray(), new boolean[text.length()], new StringBuilder(), result);
        return result;
    }

    static void backtrack(char[] chars, boolean[] used, StringBuilder prefix, List<String> result) {
        if (prefix.length() == chars.length) {
            result.add(prefix.toString());
            return;
        }
        Set<Character> seen = new HashSet<>();
        for (int i = 0; i < chars.length; i++) {
            if (used[i] || !seen.add(chars[i])) continue;
            used[i] = true;
            prefix.append(chars[i]);
            backtrack(chars, used, prefix, result);
            prefix.deleteCharAt(prefix.length() - 1);
            used[i] = false;
        }
    }

    public static void main(String[] args) {
        check(permutations("abc").equals(List.of("abc","acb","bac","bca","cab","cba")));
        check(permutations("aab").equals(List.of("aab","aba","baa")));
        check(permutations("").equals(List.of("")));
        System.out.println(permutations("abc"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S07. String palindrome

**Referencia:** p. 11 · **Clase:** `StringPalindrome.java`

**Entrada de ejemplo:** "madam"  
**Resultado esperado:** true

**Lógica y contrato:** Comparación exacta, sensible a mayúsculas, espacios y puntuación, como el PDF. Dos punteros sin construir otro string.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class StringPalindrome {
    static boolean isPalindrome(String text) {
        int left = 0, right = text.length()-1;
        while (left < right) {
            if (text.charAt(left++) != text.charAt(right--)) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        check(isPalindrome("madam") && !isPalindrome("Java"));
        check(isPalindrome("") && !isPalindrome("Madam"));
        System.out.println(isPalindrome("madam"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S08. Two strings are anagrams

**Referencia:** p. 12 · **Clase:** `Anagrams.java`

**Entrada de ejemplo:** "listen", "silent"  
**Resultado esperado:** true

**Lógica y contrato:** Dos strings son anagramas si tienen las mismas frecuencias exactas, incluyendo mayúsculas y espacios. Evitamos el límite 256 del arreglo del PDF. char considera unidades UTF-16; para Unicode completo definir normalización/code points.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k); alternativa sort O(n log n) / O(n).

#### Java 17

```java
import java.util.*;

public class Anagrams {
    static boolean areAnagrams(String a, String b) {
        if (a.length() != b.length()) return false;
        Map<Character,Integer> counts = new HashMap<>();
        for (int i=0; i<a.length(); i++) {
            counts.merge(a.charAt(i),1,Integer::sum);
            counts.merge(b.charAt(i),-1,Integer::sum);
        }
        return counts.values().stream().allMatch(n -> n == 0);
    }

    public static void main(String[] args) {
        check(areAnagrams("listen","silent") && !areAnagrams("ab","aa"));
        check(!areAnagrams("a","A") && areAnagrams("",""));
        System.out.println(areAnagrams("listen","silent"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa de ordenamiento (disponible en ambas versiones).

```java
import java.util.*;

public class Anagrams {
    static boolean areAnagrams(String a, String b) {
        if (a.length() != b.length()) return false;
        char[] first = a.toCharArray(), second = b.toCharArray();
        Arrays.sort(first);
        Arrays.sort(second);
        return Arrays.equals(first,second);
    }

    public static void main(String[] args) {
        check(areAnagrams("listen","silent") && !areAnagrams("ab","aa"));
        check(!areAnagrams("a","A") && areAnagrams("",""));
        System.out.println(areAnagrams("listen","silent"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S09. Count vowels and consonants

**Referencia:** p. 13 · **Clase:** `VowelConsonantCount.java`

**Entrada de ejemplo:** "Hello World"  
**Resultado esperado:** Vowels: 3; Consonants: 7

**Lógica y contrato:** Solo letras ASCII a-z/A-Z; ignora espacios y símbolos, como el PDF. Para español y acentos se necesitaría otra definición de vocales.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class VowelConsonantCount {
    static int[] count(String text) {
        int vowels=0, consonants=0;
        for (int i=0;i<text.length();i++) {
            char c=Character.toLowerCase(text.charAt(i));
            if (c >= 'a' && c <= 'z') {
                if ("aeiou".indexOf(c)>=0) vowels++;
                else consonants++;
            }
        }
        return new int[]{vowels,consonants};
    }

    public static void main(String[] args) {
        check(Arrays.equals(count("Hello World"),new int[]{3,7}));
        check(Arrays.equals(count("123 !"),new int[]{0,0}));
        System.out.println(Arrays.toString(count("Hello World")));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S10. Print unique characters (distinct)

**Referencia:** p. 14 · **Clase:** `UniqueCharacters.java`

**Entrada de ejemplo:** "Java Automation"  
**Resultado esperado:** "Jav Automin" (se conserva el espacio)

**Lógica y contrato:** Unique en el PDF significa distinct (primera aparición, incluso el espacio), no frecuencia exactamente 1. El retorno concatena caracteres sin añadir separadores: J,a,v,espacio,A,u,t,o,m,i,n.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k).

#### Java 17

```java
import java.util.*;

public class UniqueCharacters {
    static String unique(String text) {
        Set<Character> seen = new LinkedHashSet<>();
        StringBuilder result = new StringBuilder();
        for (int i=0;i<text.length();i++) {
            char c=text.charAt(i);
            if (seen.add(c)) result.append(c);
        }
        return result.toString();
    }

    public static void main(String[] args) {
        check(unique("Java Automation").equals("Jav Automin"));
        check(unique("aaa").equals("a") && unique("").isEmpty());
        System.out.println(unique("Java Automation"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con IntStream.distinct, disponible desde Java 8.

```java
import java.util.*;

public class UniqueCharacters {
    static String unique(String text) {
        StringBuilder result = new StringBuilder();
        text.chars().distinct().forEachOrdered(c -> result.append((char)c));
        return result.toString();
    }

    public static void main(String[] args) {
        check(unique("Java Automation").equals("Jav Automin"));
        check(unique("aaa").equals("a") && unique("").isEmpty());
        System.out.println(unique("Java Automation"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S11. Even indexed characters

**Referencia:** p. 15 · **Clase:** `EvenIndexedCharacters.java`

**Entrada de ejemplo:** "Automation"  
**Resultado esperado:** "Atmto"

**Lógica y contrato:** Índice base cero: 0, 2, 4, 6, 8. Evitamos verificar módulo en cada posición.

**Complejidad (tiempo / espacio):** O(n) / O(n) resultado.

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class EvenIndexedCharacters {
    static String evenIndices(String text) {
        StringBuilder result=new StringBuilder();
        for(int i=0;i<text.length();i+=2) result.append(text.charAt(i));
        return result.toString();
    }

    public static void main(String[] args) {
        check(evenIndices("Automation").equals("Atmto"));
        check(evenIndices("").isEmpty() && evenIndices("a").equals("a"));
        System.out.println(evenIndices("Automation"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S12. Remove spaces

**Referencia:** p. 16 · **Clase:** `RemoveSpaces.java`

**Entrada de ejemplo:** "Welcome to Java World"  
**Resultado esperado:** "WelcometoJavaWorld"

**Lógica y contrato:** El PDF quita espacios literales ' ', no todos los separadores. Se preservan tabs; usar Character.isWhitespace si se solicita quitar whitespace.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17

```java
import java.util.*;

public class RemoveSpaces {
    static String removeSpaces(String text) {
        StringBuilder result=new StringBuilder();
        for(int i=0;i<text.length();i++)
            if(text.charAt(i)!=' ') result.append(text.charAt(i));
        return result.toString();
    }

    public static void main(String[] args) {
        check(removeSpaces("Welcome to Java World").equals("WelcometoJavaWorld"));
        check(removeSpaces(" a	b ").equals("a	b"));
        System.out.println(removeSpaces("Welcome to Java World"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa literal String.replace(), también en Java 17.

```java
import java.util.*;

public class RemoveSpaces {
    static String removeSpaces(String text) {
        return text.replace(" ", "");
    }

    public static void main(String[] args) {
        check(removeSpaces("Welcome to Java World").equals("WelcometoJavaWorld"));
        check(removeSpaces(" a	b ").equals("a	b"));
        System.out.println(removeSpaces("Welcome to Java World"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S13. Double characters

**Referencia:** p. 17 · **Clase:** `DoubleCharacters.java`

**Entrada de ejemplo:** "hello"  
**Resultado esperado:** "hheelllloo"

**Lógica y contrato:** Agregar cada carácter dos veces a un StringBuilder. Se duplica también espacio si existe, igual que el código original.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class DoubleCharacters {
    static String doubleCharacters(String text) {
        StringBuilder result=new StringBuilder();
        for(int i=0;i<text.length();i++) {
            char c=text.charAt(i);
            result.append(c).append(c);
        }
        return result.toString();
    }

    public static void main(String[] args) {
        check(doubleCharacters("hello").equals("hheelllloo"));
        check(doubleCharacters("a ").equals("aa  "));
        System.out.println(doubleCharacters("hello"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S14. Swap strings without a third variable

**Referencia:** p. 18 · **Clase:** `SwapStrings.java`

**Entrada de ejemplo:** "Hello", "World"  
**Resultado esperado:** ["World", "Hello"]

**Lógica y contrato:** Concatenar, extraer la primera parte a b y el resto a a. No se usa una tercera variable para intercambio; el array solo devuelve ambos resultados. String es inmutable y hay asignaciones de memoria.

**Complejidad (tiempo / espacio):** O(n+m) / O(n+m).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SwapStrings {
    static String[] swap(String a, String b) {
        a = a + b;
        b = a.substring(0,a.length()-b.length());
        a = a.substring(b.length());
        return new String[]{a,b};
    }

    public static void main(String[] args) {
        check(Arrays.equals(swap("Hello","World"),new String[]{"World","Hello"}));
        check(Arrays.equals(swap("","abc"),new String[]{"abc",""}));
        System.out.println(Arrays.toString(swap("Hello","World")));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S15. Run-length encoding

**Referencia:** p. 19 · **Clase:** `CharacterRuns.java`

**Entrada de ejemplo:** "aabbcccdd"  
**Resultado esperado:** "a2b2c3d2"

**Lógica y contrato:** Cuenta repeticiones consecutivas, no frecuencia global: abaa produce a1b1a2. El conteo siempre se añade, incluso 1.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class CharacterRuns {
    static String encode(String text) {
        if(text.isEmpty()) return "";
        StringBuilder result=new StringBuilder();
        int count=1;
        for (int i=1;i<=text.length();i++) {
            if(i<text.length() && text.charAt(i)==text.charAt(i-1)) count++;
            else {
                result.append(text.charAt(i-1)).append(count);
                count=1;
            }
        }
        return result.toString();
    }

    public static void main(String[] args) {
        check(encode("aabbcccdd").equals("a2b2c3d2"));
        check(encode("abaa").equals("a1b1a2") && encode("").isEmpty());
        System.out.println(encode("aabbcccdd"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S16. Separate lowercase and uppercase

**Referencia:** p. 20 · **Clase:** `SeparateCase.java`

**Entrada de ejemplo:** "aBACbcEDed"  
**Resultado esperado:** Sin ordenar: ["abced", "BACED"]; ordenado: ["abcde", "ABCDE"]

**Lógica y contrato:** El encabezado pide letras ordenadas; el resultado inferior muestra abced y ABCED, pero el orden real de mayúsculas en la entrada es BACED. Implementamos las dos variantes (estable y ordenada), descartando caracteres que no son letras con case.

**Complejidad (tiempo / espacio):** O(n) estable; O(n log n) ordenado / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SeparateCase {
    static String[] separate(String text, boolean sorted) {
        StringBuilder lower=new StringBuilder(), upper=new StringBuilder();
        for(int i=0;i<text.length();i++) {
            char c=text.charAt(i);
            if(Character.isLowerCase(c)) lower.append(c);
            else if(Character.isUpperCase(c)) upper.append(c);
        }
        if (!sorted) return new String[]{lower.toString(),upper.toString()};
        char[] l=lower.toString().toCharArray(), u=upper.toString().toCharArray();
        Arrays.sort(l); Arrays.sort(u);
        return new String[]{new String(l),new String(u)};
    }

    public static void main(String[] args) {
        check(Arrays.equals(separate("aBACbcEDed",false),new String[]{"abced","BACED"}));
        check(Arrays.equals(separate("aBACbcEDed",true),new String[]{"abcde","ABCDE"}));
        System.out.println(Arrays.toString(separate("aBACbcEDed",false)));
        System.out.println(Arrays.toString(separate("aBACbcEDed",true)));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S17. Separate letters and digits

**Referencia:** p. 21 · **Clase:** `SeparateAlphaNumeric.java`

**Entrada de ejemplo:** "Subbu123raj"  
**Resultado esperado:** ["Subburaj", "123"]

**Lógica y contrato:** Separar letras y dígitos sin modificar su orden. Los símbolos se ignoran (como en el código del PDF). No se trata de lower/uppercase pese a las etiquetas de salida del PDF.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SeparateAlphaNumeric {
    static String[] separate(String input) {
        StringBuilder letters=new StringBuilder(), digits=new StringBuilder();
        for(int i=0;i<input.length();i++) {
            char c=input.charAt(i);
            if(Character.isLetter(c)) letters.append(c);
            else if(Character.isDigit(c)) digits.append(c);
        }
        return new String[]{letters.toString(),digits.toString()};
    }

    public static void main(String[] args) {
        check(Arrays.equals(separate("Subbu123raj"),new String[]{"Subburaj","123"}));
        check(Arrays.equals(separate("a-1!"),new String[]{"a","1"}));
        System.out.println(Arrays.toString(separate("Subbu123raj")));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S18. Move zeros to the end

**Referencia:** p. 22 · **Clase:** `ZerosToEnd.java`

**Entrada de ejemplo:** "32400121200"  
**Resultado esperado:** "32412120000"

**Lógica y contrato:** El resultado requiere mover los ceros manteniendo el orden de los dígitos no cero; el código de la fuente solo separa dígitos y no dígitos, por lo que no produce esa salida. Tratamos la entrada como string para preservar ceros.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class ZerosToEnd {
    static String moveZeros(String input) {
        StringBuilder nonzero=new StringBuilder();
        int zeros=0;
        for(int i=0;i<input.length();i++) {
            char c=input.charAt(i);
            if(c=='0') zeros++;
            else if(c>='1' && c<='9') nonzero.append(c);
            else throw new IllegalArgumentException("Expected digits");
        }
        return nonzero.append("0".repeat(zeros)).toString();
    }

    public static void main(String[] args) {
        check(moveZeros("32400121200").equals("32412120000"));
        check(moveZeros("000").equals("000") && moveZeros("").isEmpty());
        System.out.println(moveZeros("32400121200"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S19. Move zeros to the beginning

**Referencia:** p. 22 · **Clase:** `ZerosToBeginning.java`

**Entrada de ejemplo:** "32400121200"  
**Resultado esperado:** "00003241212"

**Lógica y contrato:** El formato %011d del PDF rellena si el número es corto, pero no mueve ceros internos. Contamos cada cero y anteponemos exactamente esa cantidad, conservando orden y longitud.

**Complejidad (tiempo / espacio):** O(n) / O(n).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class ZerosToBeginning {
    static String moveZeros(String input) {
        StringBuilder nonzero=new StringBuilder();
        int zeros=0;
        for(int i=0;i<input.length();i++) {
            char c=input.charAt(i);
            if(c=='0') zeros++;
            else if(c>='1' && c<='9') nonzero.append(c);
            else throw new IllegalArgumentException("Expected digits");
        }
        return "0".repeat(zeros)+nonzero;
    }

    public static void main(String[] args) {
        check(moveZeros("32400121200").equals("00003241212"));
        check(moveZeros("0010").equals("0001") && moveZeros("").isEmpty());
        System.out.println(moveZeros("32400121200"));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### S20. Longest substring without repeating characters

**Referencia:** p. 23 · **Clase:** `LongestUniqueSubstring.java`

**Entrada de ejemplo:** "abcabcbb", "bbbbb", "pwwkew", ""  
**Resultado esperado:** 3, 1, 3, 0

**Lógica y contrato:** Sliding window: conjunto de caracteres de ventana actual, desplazar izquierda hasta eliminar el duplicado. Devolvemos longitud y substring (primer empate) porque el PDF menciona ambos. Un substring es contiguo.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k).

#### Java 17

```java
import java.util.*;

public class LongestUniqueSubstring {
    record Result(String substring, int length) {}
    static Result longest(String text) {
        Set<Character> window=new HashSet<>();
        int left=0, bestStart=0, bestLength=0;
        for(int right=0;right<text.length();right++) {
            char c=text.charAt(right);
            while(window.contains(c)) window.remove(text.charAt(left++));
            window.add(c);
            int size=right-left+1;
            if(size>bestLength) { bestLength=size; bestStart=left; }
        }
        return new Result(text.substring(bestStart,bestStart+bestLength),bestLength);
    }

    public static void main(String[] args) {
        check(longest("abcabcbb").equals(new Result("abc",3)));
        check(longest("bbbbb").equals(new Result("b",1)));
        check(longest("pwwkew").equals(new Result("wke",3)));
        check(longest("").equals(new Result("",0)));
        for(String input:List.of("abcabcbb","bbbbb","pwwkew","")) System.out.println(longest(input));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa sliding window con último índice, record disponible desde Java 16.

```java
import java.util.*;

public class LongestUniqueSubstring {
    record Result(String substring, int length) {}
    static Result longest(String text) {
        Map<Character,Integer> lastSeen=new HashMap<>();
        int left=0,bestStart=0,bestLength=0;
        for(int right=0;right<text.length();right++) {
            Integer previous=lastSeen.put(text.charAt(right),right);
            if(previous!=null) left=Math.max(left,previous+1);
            int size=right-left+1;
            if(size>bestLength) { bestStart=left; bestLength=size; }
        }
        return new Result(text.substring(bestStart,bestStart+bestLength),bestLength);
    }

    public static void main(String[] args) {
        check(longest("abcabcbb").equals(new Result("abc",3)));
        check(longest("bbbbb").equals(new Result("b",1)));
        check(longest("pwwkew").equals(new Result("wke",3)));
        check(longest("").equals(new Result("",0)));
        for(String input:List.of("abcabcbb","bbbbb","pwwkew","")) System.out.println(longest(input));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

---

## 3. Arrays y ArrayList

### A01. Common elements between two arrays

**Referencia:** p. 24 · **Clase:** `CommonElements.java`

**Entrada de ejemplo:** [1,2,3,4,5], [4,5,6,7,8]  
**Resultado esperado:** [4, 5]

**Lógica y contrato:** Intersección de valores distintos, en orden de primera aparición del segundo array. HashSet para búsquedas y LinkedHashSet para orden de salida.

**Complejidad (tiempo / espacio):** O(n+m) esperado / O(n+k).

#### Java 17

```java
import java.util.*;

public class CommonElements {
    static Set<Integer> common(int[] a, int[] b) {
        Set<Integer> lookup=new HashSet<>();
        Set<Integer> result=new LinkedHashSet<>();
        for(int value:a) lookup.add(value);
        for(int value:b) if(lookup.contains(value)) result.add(value);
        return result;
    }

    public static void main(String[] args) {
        check(common(new int[]{1,2,3,4,5},new int[]{4,5,6,7,8}).equals(Set.of(4,5)));
        check(common(new int[]{2,2},new int[]{2,2}).size()==1);
        System.out.println(common(new int[]{1,2,3,4,5},new int[]{4,5,6,7,8}));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con streams, también compatible con Java 17.

```java
import java.util.*;

public class CommonElements {
    static Set<Integer> common(int[] a, int[] b) {
        Set<Integer> lookup=Arrays.stream(a).boxed().collect(java.util.stream.Collectors.toSet());
        return Arrays.stream(b).boxed().filter(lookup::contains)
            .collect(java.util.stream.Collectors.toCollection(LinkedHashSet::new));
    }

    public static void main(String[] args) {
        check(common(new int[]{1,2,3,4,5},new int[]{4,5,6,7,8}).equals(Set.of(4,5)));
        check(common(new int[]{2,2},new int[]{2,2}).size()==1);
        System.out.println(common(new int[]{1,2,3,4,5},new int[]{4,5,6,7,8}));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A02. First and last elements of ArrayList

**Referencia:** p. 25 · **Clase:** `FirstLastElements.java`

**Entrada de ejemplo:** ["Apple","Banana","Cherry","Date","Elderberry"]  
**Resultado esperado:** ["Apple","Elderberry"]

**Lógica y contrato:** Primero y último de una lista no vacía; se rechaza vacío explícitamente (la fuente imprime error). En Java 21 List implementa SequencedCollection y permite getFirst/getLast. Ambos son O(1) para ArrayList.

**Complejidad (tiempo / espacio):** O(1) / O(1) para ArrayList.

#### Java 17

```java
import java.util.*;

public class FirstLastElements {
    static List<String> firstLast(List<String> values) {
        if(values.isEmpty()) throw new IllegalArgumentException("Empty list");
        return List.of(values.get(0),values.get(values.size()-1));
    }

    public static void main(String[] args) {
        List<String> values=new ArrayList<>(List.of("Apple","Banana","Cherry","Date","Elderberry"));
        check(firstLast(values).equals(List.of("Apple","Elderberry")));
        check(firstLast(List.of("Apple")).equals(List.of("Apple","Apple")));
        try { firstLast(List.of()); throw new AssertionError("Expected empty-list error"); }
        catch(IllegalArgumentException expected) {}
        System.out.println(firstLast(values));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Java 21 específico: getFirst/getLast de SequencedCollection; no disponible en List de Java 17.

```java
import java.util.*;

public class FirstLastElements {
    static List<String> firstLast(List<String> values) {
        if(values.isEmpty()) throw new IllegalArgumentException("Empty list");
        return List.of(values.getFirst(),values.getLast());
    }

    public static void main(String[] args) {
        List<String> values=new ArrayList<>(List.of("Apple","Banana","Cherry","Date","Elderberry"));
        check(firstLast(values).equals(List.of("Apple","Elderberry")));
        check(firstLast(List.of("Apple")).equals(List.of("Apple","Apple")));
        try { firstLast(List.of()); throw new AssertionError("Expected empty-list error"); }
        catch(IllegalArgumentException expected) {}
        System.out.println(firstLast(values));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A03. Sort without built-in method

**Referencia:** p. 26 · **Clase:** `SelectionSort.java`

**Entrada de ejemplo:** [5,2,9,1,6]  
**Resultado esperado:** [1,2,5,6,9]

**Lógica y contrato:** Selection sort, como el PDF: en cada posición encontrar mínimo del resto y hacer swap. No se usa Arrays.sort, Collections.sort ni Stream.sorted. Bubble sort es otra alternativa, pero se conserva selection sort.

**Complejidad (tiempo / espacio):** O(n²) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SelectionSort {
    static void sort(int[] array) {
        for(int i=0;i<array.length-1;i++) {
            int minIndex=i;
            for(int j=i+1;j<array.length;j++)
                if(array[j]<array[minIndex]) minIndex=j;
            int temp=array[i];
            array[i]=array[minIndex];
            array[minIndex]=temp;
        }
    }

    public static void main(String[] args) {
        int[] values={5,2,9,1,6};
        sort(values);
        check(Arrays.equals(values,new int[]{1,2,5,6,9}));
        int[] duplicate={3,-1,3}; sort(duplicate);
        check(Arrays.equals(duplicate,new int[]{-1,3,3}));
        sort(new int[]{});
        System.out.println(Arrays.toString(values));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A04. Remove duplicates from array

**Referencia:** p. 27 · **Clase:** `DeduplicateArray.java`

**Entrada de ejemplo:** [5,2,9,1,6,2,5]  
**Resultado esperado:** [1,2,5,6,9]

**Lógica y contrato:** El PDF usa HashSet pero muestra valores ordenados; HashSet no garantiza orden. Para respetar la salida se usa TreeSet (si se pide mantener orden de aparición, LinkedHashSet).

**Complejidad (tiempo / espacio):** O(n log k) / O(k); stream O(n+k log k) esperado / O(k).

#### Java 17

```java
import java.util.*;

public class DeduplicateArray {
    static int[] uniqueSorted(int[] input) {
        Set<Integer> values=new TreeSet<>();
        for(int value:input) values.add(value);
        int[] result=new int[values.size()];
        int i=0;
        for(int value:values) result[i++]=value;
        return result;
    }

    public static void main(String[] args) {
        check(Arrays.equals(uniqueSorted(new int[]{5,2,9,1,6,2,5}),new int[]{1,2,5,6,9}));
        check(Arrays.equals(uniqueSorted(new int[]{0,-1,0}),new int[]{-1,0}));
        System.out.println(Arrays.toString(uniqueSorted(new int[]{5,2,9,1,6,2,5})));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con streams, también disponible en 17.

```java
import java.util.*;

public class DeduplicateArray {
    static int[] uniqueSorted(int[] input) {
        return Arrays.stream(input).distinct().sorted().toArray();
    }

    public static void main(String[] args) {
        check(Arrays.equals(uniqueSorted(new int[]{5,2,9,1,6,2,5}),new int[]{1,2,5,6,9}));
        check(Arrays.equals(uniqueSorted(new int[]{0,-1,0}),new int[]{-1,0}));
        System.out.println(Arrays.toString(uniqueSorted(new int[]{5,2,9,1,6,2,5})));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A05. Remove duplicates from ArrayList

**Referencia:** p. 28 · **Clase:** `DeduplicateArrayList.java`

**Entrada de ejemplo:** [5,2,9,1,6,2,5]  
**Resultado esperado:** [1,2,5,6,9]

**Lógica y contrato:** Salida ordenada reproducible mediante TreeSet; se retorna ArrayList mutable. Si se requiere orden original, new ArrayList<>(new LinkedHashSet<>(input)).

**Complejidad (tiempo / espacio):** O(n log k) / O(k); stream O(n+k log k) esperado / O(k).

#### Java 17

```java
import java.util.*;

public class DeduplicateArrayList {
    static ArrayList<Integer> uniqueSorted(List<Integer> input) {
        return new ArrayList<>(new TreeSet<>(input));
    }

    public static void main(String[] args) {
        check(uniqueSorted(List.of(5,2,9,1,6,2,5)).equals(List.of(1,2,5,6,9)));
        check(uniqueSorted(List.of()).isEmpty());
        System.out.println(uniqueSorted(List.of(5,2,9,1,6,2,5)));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con streams; se evita toList() porque retorna lista no modificable.

```java
import java.util.*;

public class DeduplicateArrayList {
    static ArrayList<Integer> uniqueSorted(List<Integer> input) {
        return input.stream().distinct().sorted()
            .collect(java.util.stream.Collectors.toCollection(ArrayList::new));
    }

    public static void main(String[] args) {
        check(uniqueSorted(List.of(5,2,9,1,6,2,5)).equals(List.of(1,2,5,6,9)));
        check(uniqueSorted(List.of()).isEmpty());
        System.out.println(uniqueSorted(List.of(5,2,9,1,6,2,5)));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A06. Find missing number

**Referencia:** p. 29 · **Clase:** `MissingNumber.java`

**Entrada de ejemplo:** [1,2,4,5,6]  
**Resultado esperado:** 3

**Lógica y contrato:** Contrato: rango 1..n, exactamente un valor faltante, sin duplicados ni fuera de rango. No se verifica todo el contrato en este algoritmo O(1) extra. Suma matemática usando long evita overflow de int.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Java 17

```java
import java.util.*;

public class MissingNumber {
    static int missing(int[] values) {
        long n=(long)values.length+1;
        long total=n*(n+1)/2;
        for(int value:values) total-=value;
        return Math.toIntExact(total);
    }

    public static void main(String[] args) {
        check(missing(new int[]{1,2,4,5,6})==3);
        check(missing(new int[]{})==1 && missing(new int[]{2,3})==1);
        System.out.println(missing(new int[]{1,2,4,5,6}));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa XOR, compatible con 17 y sin suma acumulada.

```java
import java.util.*;

public class MissingNumber {
    static int missing(int[] values) {
        int result=Math.addExact(values.length,1);
        for(int i=0;i<values.length;i++) result^=(i+1)^values[i];
        return result;
    }

    public static void main(String[] args) {
        check(missing(new int[]{1,2,4,5,6})==3);
        check(missing(new int[]{})==1 && missing(new int[]{2,3})==1);
        System.out.println(missing(new int[]{1,2,4,5,6}));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A07. Largest and smallest in an array

**Referencia:** p. 30 · **Clase:** `LargestSmallest.java`

**Entrada de ejemplo:** [5,2,9,1,6,3]  
**Resultado esperado:** [1,9]

**Lógica y contrato:** Una sola pasada, ambos valores en un arreglo [min,max]. Rechaza null/vacío; inicializar con el primer elemento funciona con negativos.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Java 17

```java
import java.util.*;

public class LargestSmallest {
    static int[] minMax(int[] values) {
        if(values==null || values.length==0) throw new IllegalArgumentException("Empty array");
        int min=values[0],max=values[0];
        for(int value:values) {
            if(value<min) min=value;
            if(value>max) max=value;
        }
        return new int[]{min,max};
    }

    public static void main(String[] args) {
        check(Arrays.equals(minMax(new int[]{5,2,9,1,6,3}),new int[]{1,9}));
        check(Arrays.equals(minMax(new int[]{-5,-1}),new int[]{-5,-1}));
        System.out.println(Arrays.toString(minMax(new int[]{5,2,9,1,6,3})));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa IntSummaryStatistics (Java 8+).

```java
import java.util.*;

public class LargestSmallest {
    static int[] minMax(int[] values) {
        if(values==null || values.length==0) throw new IllegalArgumentException("Empty array");
        IntSummaryStatistics stats=Arrays.stream(values).summaryStatistics();
        return new int[]{stats.getMin(),stats.getMax()};
    }

    public static void main(String[] args) {
        check(Arrays.equals(minMax(new int[]{5,2,9,1,6,3}),new int[]{1,9}));
        check(Arrays.equals(minMax(new int[]{-5,-1}),new int[]{-5,-1}));
        System.out.println(Arrays.toString(minMax(new int[]{5,2,9,1,6,3})));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A08. Linear search

**Referencia:** p. 31 · **Clase:** `LinearSearch.java`

**Entrada de ejemplo:** [5,2,9,1,6,3], target 6 y 10  
**Resultado esperado:** 4, -1

**Lógica y contrato:** Recorre de izquierda a derecha y devuelve el primer índice o -1; no requiere array ordenado.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Java 17

```java
import java.util.*;

public class LinearSearch {
    static int search(int[] values,int target) {
        for(int i=0;i<values.length;i++) if(values[i]==target) return i;
        return -1;
    }

    public static void main(String[] args) {
        int[] values={5,2,9,1,6,3};
        check(search(values,6)==4 && search(values,10)==-1);
        check(search(new int[]{7,7},7)==0 && search(new int[]{},7)==-1);
        System.out.println(search(values,6));
        System.out.println(search(values,10));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con IntStream (Java 8+).

```java
import java.util.*;

public class LinearSearch {
    static int search(int[] values,int target) {
        return java.util.stream.IntStream.range(0,values.length)
            .filter(i -> values[i]==target).findFirst().orElse(-1);
    }

    public static void main(String[] args) {
        int[] values={5,2,9,1,6,3};
        check(search(values,6)==4 && search(values,10)==-1);
        check(search(new int[]{7,7},7)==0 && search(new int[]{},7)==-1);
        System.out.println(search(values,6));
        System.out.println(search(values,10));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A09. Sum integers and ignore other elements

**Referencia:** p. 32 · **Clase:** `SumIntegers.java`

**Entrada de ejemplo:** ["5","2","9","a","1","6","#","3"]  
**Resultado esperado:** 26

**Lógica y contrato:** Se suman strings interpretables como int por Integer.parseInt (signos admitidos; espacios y valores fuera de rango no). Retorno long evita overflow de sumas de int; se ignoran solo valores no parseables.

**Complejidad (tiempo / espacio):** O(total de caracteres) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class SumIntegers {
    static long sumIntegers(String[] values) {
        long sum=0;
        for(String value:values) {
            try { sum+=Integer.parseInt(value); }
            catch(NumberFormatException ignored) { /* not an int */ }
        }
        return sum;
    }

    public static void main(String[] args) {
        String[] values={"5","2","9","a","1","6","#","3"};
        check(sumIntegers(values)==26);
        check(sumIntegers(new String[]{"-5","+2","a","2147483648"})==-3);
        System.out.println(sumIntegers(values));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A10. Find minimum and maximum separately

**Referencia:** p. 33 · **Clase:** `MinMaxSeparate.java`

**Entrada de ejemplo:** [5,2,9,1,6,3]  
**Resultado esperado:** Minimum: 1; Maximum: 9

**Lógica y contrato:** El PDF incluye este ejercicio por separado aunque sea equivalente a A07. Se conservan dos métodos independientes; se valida null/vacío.

**Complejidad (tiempo / espacio):** O(n) / O(1) por recorrido.

#### Java 17

```java
import java.util.*;

public class MinMaxSeparate {
    static int minimum(int[] values) {
        if(values==null || values.length==0) throw new IllegalArgumentException("Empty array");
        int min=values[0];
        for(int value:values) if(value<min) min=value;
        return min;
    }
    static int maximum(int[] values) {
        if(values==null || values.length==0) throw new IllegalArgumentException("Empty array");
        int max=values[0];
        for(int value:values) if(value>max) max=value;
        return max;
    }

    public static void main(String[] args) {
        int[] values={5,2,9,1,6,3};
        check(minimum(values)==1 && maximum(values)==9);
        check(maximum(new int[]{-7})==-7 && minimum(new int[]{-7})==-7);
        System.out.println("Minimum: "+minimum(values));
        System.out.println("Maximum: "+maximum(values));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con OptionalInt y streams, compatible con 17.

```java
import java.util.*;

public class MinMaxSeparate {
    static int minimum(int[] values) {
        if(values==null) throw new IllegalArgumentException("Null array");
        return Arrays.stream(values).min()
            .orElseThrow(() -> new IllegalArgumentException("Empty array"));
    }
    static int maximum(int[] values) {
        if(values==null) throw new IllegalArgumentException("Null array");
        return Arrays.stream(values).max()
            .orElseThrow(() -> new IllegalArgumentException("Empty array"));
    }

    public static void main(String[] args) {
        int[] values={5,2,9,1,6,3};
        check(minimum(values)==1 && maximum(values)==9);
        check(maximum(new int[]{-7})==-7 && minimum(new int[]{-7})==-7);
        System.out.println("Minimum: "+minimum(values));
        System.out.println("Maximum: "+maximum(values));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A11. Count odd and even numbers

**Referencia:** p. 34 · **Clase:** `CountOddEven.java`

**Entrada de ejemplo:** [1,2,3,4,5,6,7,8,9]  
**Resultado esperado:** Odd: 5; Even: 4

**Lógica y contrato:** Devolver [odd,even], igual que los índices del código fuente, y contar correctamente cero y negativos.

**Complejidad (tiempo / espacio):** O(n) / O(1).

#### Java 17 y Java 21 — misma solución

```java
import java.util.*;

public class CountOddEven {
    static int[] count(int[] values) {
        int odd=0, even=0;
        for(int value:values) {
            if(value%2==0) even++;
            else odd++;
        }
        return new int[]{odd,even};
    }

    public static void main(String[] args) {
        check(Arrays.equals(count(new int[]{1,2,3,4,5,6,7,8,9}),new int[]{5,4}));
        check(Arrays.equals(count(new int[]{-3,0,-2}),new int[]{1,2}));
        System.out.println(Arrays.toString(count(new int[]{1,2,3,4,5,6,7,8,9})));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

### A12. Find non-repeated array elements

**Referencia:** p. 35 · **Clase:** `NonRepeatedElements.java`

**Entrada de ejemplo:** [1,1,2,2,3,4,5,5,6,6]  
**Resultado esperado:** [3,4]

**Lógica y contrato:** Seleccionar elementos con frecuencia exactamente 1, no deduplicar todos. LinkedHashMap mantiene orden de aparición.

**Complejidad (tiempo / espacio):** O(n) esperado / O(k).

#### Java 17

```java
import java.util.*;

public class NonRepeatedElements {
    static List<Integer> nonRepeated(int[] values) {
        Map<Integer,Integer> counts=new LinkedHashMap<>();
        for(int value:values) counts.merge(value,1,Integer::sum);
        List<Integer> result=new ArrayList<>();
        for(var entry:counts.entrySet())
            if(entry.getValue()==1) result.add(entry.getKey());
        return result;
    }

    public static void main(String[] args) {
        check(nonRepeated(new int[]{1,1,2,2,3,4,5,5,6,6}).equals(List.of(3,4)));
        check(nonRepeated(new int[]{7,8,7,9}).equals(List.of(8,9)));
        System.out.println(nonRepeated(new int[]{1,1,2,2,3,4,5,5,6,6}));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Alternativa con groupingBy y Stream.toList (disponible en 17, lista no modificable).

```java
import java.util.*;

public class NonRepeatedElements {
    static List<Integer> nonRepeated(int[] values) {
        Map<Integer,Long> counts=Arrays.stream(values).boxed()
            .collect(java.util.stream.Collectors.groupingBy(
                java.util.function.Function.identity(),LinkedHashMap::new,
                java.util.stream.Collectors.counting()));
        return counts.entrySet().stream().filter(e -> e.getValue()==1L)
            .map(Map.Entry::getKey).toList();
    }

    public static void main(String[] args) {
        check(nonRepeated(new int[]{1,1,2,2,3,4,5,5,6,6}).equals(List.of(3,4)));
        check(nonRepeated(new int[]{7,8,7,9}).equals(List.of(8,9)));
        System.out.println(nonRepeated(new int[]{1,1,2,2,3,4,5,5,6,6}));
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

---

## 4. OOP — equals/hashCode

### O01. Implement hashCode and equals

**Referencia:** p. 36 · **Clase:** `StudentEquality.java`

**Entrada de ejemplo:** (1,Alice), (2,Bob), (1,Alice)  
**Resultado esperado:** equals: false, true; hashes de iguales coinciden

**Lógica y contrato:** Contrato de equals reflexivo, simétrico, transitivo, consistente y false con null; dos iguales deben tener mismo hashCode, no necesariamente inverso. Campos finales evitan cambiar hash dentro de colecciones. No se exige un valor numérico de hash específico si se cumple contrato.

**Complejidad (tiempo / espacio):** O(1) para id, O(m) peor caso por longitud de nombre / O(1) extra.

#### Java 17

```java
import java.util.*;

public class StudentEquality {
    static final class Student {
        private final int id;
        private final String name;
        Student(int id,String name) { this.id=id; this.name=name; }

        @Override public boolean equals(Object obj) {
            if(this==obj) return true;
            if(!(obj instanceof Student other)) return false;
            return id==other.id && Objects.equals(name,other.name);
        }

        @Override public int hashCode() {
            return Objects.hash(id,name);
        }
    }

    public static void main(String[] args) {
        Student a=new Student(1,"Alice"), b=new Student(2,"Bob"), c=new Student(1,"Alice");
        check(!a.equals(b) && a.equals(c) && c.equals(a));
        check(a.hashCode()==c.hashCode() && !a.equals(null));
        check(new HashSet<>(List.of(a,b,c)).size()==2);
        System.out.println(a.equals(b));
        System.out.println(a.equals(c));
        System.out.println(a.hashCode()==c.hashCode());
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

#### Java 21

Record genera equals/hashCode según componentes; disponible en Java 17 y 21. Es una alternativa para value objects, no reemplazo de clases cuyas reglas de igualdad sean diferentes.

```java
import java.util.*;

public class StudentEquality {
    record Student(int id,String name) {}

    public static void main(String[] args) {
        Student a=new Student(1,"Alice"), b=new Student(2,"Bob"), c=new Student(1,"Alice");
        check(!a.equals(b) && a.equals(c) && c.equals(a));
        check(a.hashCode()==c.hashCode() && !a.equals(null));
        check(new HashSet<>(List.of(a,b,c)).size()==2);
        System.out.println(a.equals(b));
        System.out.println(a.equals(c));
        System.out.println(a.hashCode()==c.hashCode());
    }

    private static void check(boolean condition) {
        if (!condition) throw new AssertionError("Unexpected result");
    }
}
```

---

## 5. Preguntas de seguimiento para entrevista

| Question | Answer |
|---|---|
| Why use StringBuilder? | It avoids repeated creation of immutable strings during concatenation in a loop. |
| What does HashMap offer? | Expected constant-time lookup and updates with good hashing. LinkedHashMap preserves encounter order. |
| Difference between unique and non-repeated? | Distinct values appear once in the output; non-repeated values occur exactly once in the original input. |
| Why use a long for integer reversal? | Reversing the digits of an int can exceed the int range. |
| How does sliding window work? | Maintain a contiguous range with the required condition, expanding right and moving left as needed. |
| Why does HashSet not guarantee output order? | Its iteration order depends on internal hashing, not insertion or numerical ordering. |
| What changed for first/last list access in Java 21? | List supports getFirst and getLast through SequencedCollection. In Java 17 use indexes. |
| Why override equals and hashCode together? | Equal objects must have equal hash codes for correct behavior in hash-based collections. |
| Do records require Java 21? | No. Records became final in Java 16 and work in Java 17 and 21. |
| What edge cases should you test? | Empty, zero, negatives, duplicates, missing result, overflow, singleton, ties and invalid input according to contract. |

## 6. Verificación

- 43 ejercicios identificados y contrastados con las 36 páginas del PDF.
- 27 soluciones compartidas entre ambas versiones y 16 ejercicios con una segunda implementación comparativa.
- 43 clases compiladas con nivel de lenguaje y destino de bytecode 17 (major version 61), y 43 con nivel y destino 21 (major version 65).
- Se ejecutaron los 86 métodos main y sus verificaciones explícitas en OpenJDK 21; todos finalizaron correctamente.
- **Alcance de la validación:** este entorno dispone de OpenJDK 21, pero no de JDK 17 ni del archivo de firmas de API histórica necesario para --release 17. La compilación se hizo mediante la API del compilador con -source 17 -target 17 y -source 21 -target 21, respectivamente. Las soluciones destinadas a Java 17 usan APIs disponibles en esa versión; sin embargo, no se realizó una ejecución en una JVM 17 ni una comprobación automática de su API histórica. Para completar esa comprobación, ejecutar los ejemplos en un JDK 17 real o con --release 17 en un JDK que incluya ct.sym.
