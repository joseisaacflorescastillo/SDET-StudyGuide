# SDET & QA Automation Engineer — Master Interview Guide

**Preparación técnica y profesional de José Isaac Flores Castillo**  
**Edición:** 15 de diciembre de 2026 · **Idiomas:** preguntas y respuestas modelo en inglés; notas prácticas en español.  
**Lenguajes principales:** Java 17/21 y Python 3.12. Ejemplos adicionales en TypeScript, JavaScript, C#, SQL, Gherkin y YAML.

**Contenido:** 20 secciones, más de 220 respuestas modelo, 25 coding challenges y 10 pruebas técnicas.

**Uso de los ejemplos:** los retos de la sección 18 incluyen programas completos. Los extractos de frameworks, CI/CD, APIs, AWS y bases de datos son ejemplos de implementación que requieren dependencias, imports, configuración, un entorno de pruebas y contratos reales. No se ejecutaron contra servicios externos.

> **Alcance.** Esta guía consolida la conversación actual, el contexto disponible de conversaciones previas sobre entrevistas, ejercicios y experiencias profesionales. Las preguntas, soluciones y ejemplos se han reconstruido y ampliado para estudiar: no constituyen una transcripción literal de todos los chats fijados. No se pudo recuperar íntegramente cada enunciado original ni comprobar cuáles conversaciones están fijadas. Los ejemplos de práctica no acreditan experiencia laboral. Las respuestas conductuales deben personalizarse con hechos verificables, sin inventar métricas, incidentes ni tecnología utilizada.

## Índice

1. [Perfil profesional y estrategia de entrevista](#1-perfil-profesional-y-estrategia-de-entrevista)
2. [QA, ISTQB, SDLC y STLC](#2-qa-istqb-sdlc-y-stlc)
3. [Agile, Scrum, Jira, Xray y métricas](#3-agile-scrum-jira-xray-y-métricas)
4. [Java Core, OOP y estructuras de datos](#4-java-core-oop-y-estructuras-de-datos)
5. [Python y fundamentos de Pytest](#5-python-y-fundamentos-de-pytest)
6. [Selenium WebDriver](#6-selenium-webdriver)
7. [Playwright: Python, Java y TypeScript](#7-playwright-python-java-y-typescript)
8. [Arquitectura de frameworks y buenas prácticas](#8-arquitectura-de-frameworks-y-buenas-prácticas)
9. [API Testing: HTTP, REST Assured, Karate y Postman](#9-api-testing-http-rest-assured-karate-y-postman)
10. [TestNG, JUnit, BDD y Cucumber](#10-testng-junit-bdd-y-cucumber)
11. [Appium, mobile, desktop, Ranorex y SpecFlow](#11-appium-mobile-desktop-ranorex-y-specflow)
12. [Bases de datos: SQL, DB2, Oracle y MongoDB](#12-bases-de-datos-sql-db2-oracle-y-mongodb)
13. [Git, Maven, Jenkins, GitHub Actions y CI/CD](#13-git-maven-jenkins-github-actions-y-cicd)
14. [AWS, migraciones y troubleshooting](#14-aws-migraciones-y-troubleshooting)
15. [Performance testing con JMeter](#15-performance-testing-con-jmeter)
16. [IA generativa, Agentic AI y evaluación](#16-ia-generativa-agentic-ai-y-evaluación)
17. [Preguntas conductuales y de selección](#17-preguntas-conductuales-y-de-selección)
18. [Coding challenges: Java 21 y Python](#18-coding-challenges-java-21-y-python)
19. [Pruebas técnicas de QA/SDET](#19-pruebas-técnicas-de-qasdet)
20. [Simulación, plan de estudio y checklist](#20-simulación-plan-de-estudio-y-checklist)

---

## 1. Perfil profesional y estrategia de entrevista

### 1.1 Inventario de experiencia

| Área | Contexto profesional disponible | Cómo posicionarlo |
|---|---|---|
| Experiencia | Aproximadamente seis años según el CV más reciente compartido; QA, SDET, desarrollo de automatización y análisis de datos | Experiencia sólida en calidad e ingeniería de software |
| Lenguajes | Java 17/21 (Java 21 también en ejercicios), Python, C#, SQL, Groovy | Java y Python como principales |
| UI | Selenium WebDriver, Playwright con Python, desktop; preparación en Playwright TypeScript | Explicar diseño, locators, waits, POM y estabilidad |
| API | REST Assured, Karate, Postman, Thunder Client | Explicar contratos, integración, precondiciones y validaciones |
| CI/CD | Jenkins, GitHub Actions, Git/GitHub | Explicar pipeline, artifacts, fallos y gates |
| Datos | IBM DB2, SQL, modelado de datos para pruebas; participación en migración MongoDB | Validar integridad y consistencia de datos |
| AWS | Migración entre cuentas, IAM, S3, Route 53, Fargate, Lambda y configuración de APIs | Ownership, adaptabilidad, continuidad de releases |
| IA | Agentes para generar Smoke y E2E test cases, orquestador para ambos y una iniciativa de asistencia a migraciones AWS; certificación AI Fluency Framework and Foundations | Diferenciar desarrollo de agentes, automatización y evaluación |
| QA | ISTQB CTFL, Agile/Scrum, test design, smoke/regression/sanity, Jira/Xray | Decisiones basadas en riesgo y evidencia |
| Desktop/.NET | Pytest/Selenium, C# con SpecFlow, Ranorex | Describir flujo real y herramientas de inspección |
| Salesforce | Dos tiendas online y un sistema de gestión de incidentes | Validaciones funcionales y API según experiencia |
| Mobile | Pruebas manuales iOS/Android; preparación técnica Appium | No atribuir automatización móvil avanzada sin evidencia |
| Desarrollo | Migración Groovy a Java 17; experiencia con COBOL declarada por ti, sin proyecto/duración precisados | Útil en transición a Java Developer, sin modificar historial de forma inexacta |

**Revisar antes de cada candidatura:** nivel real de Java/COBOL, métricas usadas, años exactos, responsabilidades propias frente al equipo, frameworks utilizados en producción vs. estudiados, nivel de inglés y detalles de IA (herramienta, modelo, inputs/outputs, validación). No atribuyas uso de Spring, Oracle, Appium avanzado, JMeter, Harness, RAG o evaluaciones formales a un proyecto sin confirmación.

### 1.2 Tell me about yourself

**Answer:** I'm an ISTQB-certified software quality engineering professional with around six years of experience in QA automation and SDET roles. My background includes Java, Python, API testing, Selenium, Playwright, SQL, and CI/CD. Recently, I took ownership of migrating APIs and applications between AWS accounts while helping preserve application functionality and release continuity. I've also developed specialized AI agents for smoke and end-to-end test case generation, coordinated by an orchestrator. I enjoy solving technical problems, improving automation reliability, and adapting to new challenges.

**Nota:** ajusta el tiempo al CV actual y no des por acreditado un puesto oficial distinto.

### 1.3 What is an SDET?

**Answer:** An SDET applies software engineering practices to testing and quality. The role includes designing maintainable automation, integrating tests into CI/CD, improving testability, troubleshooting failures, and working with developers across the software lifecycle.

### 1.4 QA Engineer vs. QA Automation Engineer vs. SDET

**Answer:** A QA Engineer focuses on quality processes and risk-based validation. A QA Automation Engineer specializes in automated checks and frameworks. An SDET combines testing expertise with software development skills to build quality infrastructure and improve the testability and reliability of systems. Exact responsibilities vary by organization.

### 1.5 Why should we hire you?

**Answer:** I bring a combination of hands-on automation, backend testing, database validation, cloud migration experience, and AI-assisted engineering. I can contribute beyond test execution by building reusable solutions, investigating technical failures, and collaborating across teams to deliver reliable software.

### 1.6 Introducción para Junior Java Developer

**Answer:** I'm a software engineering professional with a QA automation background and hands-on experience writing Java and Python code, working with SQL and databases, modernizing legacy components, and supporting AWS application migrations. I'm looking to transition into Java development and apply my engineering and troubleshooting experience while deepening my application development skills.

---

## 2. QA, ISTQB, SDLC y STLC

### 2.1 What are the stages of the SDLC?

**Answer:** Common SDLC stages are planning, requirements analysis, design, implementation, testing, deployment, and maintenance. In Agile projects these activities are iterative rather than strictly sequential.

| Stage | QA involvement |
|---|---|
| Planning | Risk assessment, quality goals, estimation |
| Requirements | Review ambiguity, acceptance criteria, traceability |
| Design | Review testability, integration risks and test data |
| Development | Unit and integration feedback, shift-left testing |
| Testing | Functional, regression, exploratory, non-functional testing |
| Deployment | Release gates, smoke checks, rollback readiness |
| Maintenance | Monitoring, incident analysis, regression updates |

### 2.2 What is the STLC?

**Answer:** The Software Testing Life Cycle includes requirement analysis, test planning, test design, environment and data preparation, test execution, reporting, defect management, and closure. Activities can overlap and repeat.

### 2.3 What is the difference between verification and validation?

**Answer:** Verification checks whether work products meet specified requirements. Validation checks whether the resulting product satisfies the user's intended needs.

### 2.4 QA vs. QC vs. testing

**Answer:** Quality assurance focuses on preventing defects through effective processes. Quality control evaluates product quality. Testing is a set of activities used to discover defects and evaluate quality.

### 2.5 What is the difference between error, defect and failure?

**Answer:** An error is a human mistake, a defect is a flaw in a work product, and a failure is an observable deviation from expected behavior during execution. A defect does not necessarily cause a failure in every situation.

### 2.6 What are the seven ISTQB testing principles?

**Answer:** Testing shows the presence, not the absence, of defects; exhaustive testing is impossible; early testing saves time and money; defects cluster; tests wear out; testing is context-dependent; and absence-of-defects is a fallacy if the product does not meet user needs.

### 2.7 Explain smoke, sanity, regression and re-testing.

| Type | Interview answer |
|---|---|
| Smoke | A broad, shallow check of critical functionality to decide whether a build is worth further testing. |
| Sanity | A focused check of selected functionality after a small change; usage varies by team. |
| Regression | Testing existing functionality to discover unintended effects of changes. |
| Confirmation / re-testing | Re-executing a previously failing check to verify the specific defect was fixed. |
| E2E | Validating a complete business workflow across relevant system boundaries. |
| Exploratory | Learning, designing and executing tests together, usually with a charter. |

### 2.8 What are the test levels?

**Answer:** Component/unit testing validates individual units; component integration testing validates interactions between components; system testing validates the complete system; system integration testing validates interactions with other systems; and acceptance testing evaluates readiness against business needs.

### 2.9 Functional vs. non-functional testing

**Answer:** Functional testing validates what a system does. Non-functional testing evaluates characteristics such as performance, usability, reliability, accessibility, compatibility, and security.

### 2.10 Black-box, white-box and gray-box testing

**Answer:** Black-box testing derives cases from external behavior and specifications. White-box testing uses internal code or structure. Gray-box testing uses partial knowledge of internal implementation while validating observable behavior.

### 2.11 How do you design test cases?

**Answer:** I analyze requirements, business rules, risks, input boundaries, state transitions, and integration dependencies. I use equivalence partitioning, boundary value analysis, decision tables, state transition testing, and experience-based techniques to create meaningful positive and negative scenarios.

**Ejemplo:** edad aceptada de 18 a 65 años inclusive. Particiones: menor de 18, 18–65, mayor de 65, inválida/nula. Valores de borde: 17, 18, 19, 64, 65, 66.

### 2.12 Severity vs. priority

**Answer:** Severity describes the impact of a defect, while priority describes how urgently it should be fixed. A typo on a highly visible launch page may have low severity but high priority.

### 2.13 What should a defect report contain?

**Answer:** A clear title, environment and build, preconditions, reproducible steps, expected and actual results, evidence, severity, relevant test data, and impact. I avoid exposing credentials or sensitive production information.

**Ejemplo:**

- **Title:** Valid order creation returns an unexpected 500 response.
- **Environment:** QA, build X, endpoint POST /orders.
- **Precondition:** Authorized user, existing product, unique request ID.
- **Steps:** Send valid payload; check response and persisted record.
- **Expected:** 201, order ID, one stored record.
- **Actual:** 500, no valid response (persistence state must be checked).
- **Evidence:** Sanitized request, response, correlation ID and logs.
- **Impact:** Valid customers cannot reliably create an order.

### 2.14 How do you determine what to automate?

**Answer:** I prioritize repeatable, stable, high-risk workflows with predictable results and frequent execution. I consider automation cost, data availability, maintenance effort, and feedback value. Exploratory and subjective assessments usually remain manual.

### 2.15 How do you balance manual and automated testing?

**Answer:** I automate smoke, regression, API validations, and critical stable workflows. I use manual testing for exploratory work, usability, new or unstable features, and situations requiring human judgment. I reassess the balance as the product evolves.

### 2.16 How do you test when requirements are unclear?

**Answer:** I clarify expected behavior with product owners and developers, document assumptions, identify risks, and create test scenarios around confirmed acceptance criteria. I distinguish unresolved requirements from defects.

### 2.17 What is risk-based testing?

**Answer:** Risk-based testing allocates effort according to the likelihood and impact of failures. Critical business flows and high-impact integrations receive earlier and deeper coverage.

### 2.18 What is shift-left and shift-right testing?

**Answer:** Shift-left introduces quality activities earlier through requirement reviews, unit tests and CI feedback. Shift-right evaluates behavior after deployment through monitoring, controlled smoke checks and operational feedback. Both complement each other.

### 2.19 How do you define release readiness?

**Answer:** I assess critical test results, known defects, residual risk, environment stability, coverage, rollback readiness, and stakeholder acceptance. Passing every automated test is not sufficient by itself.

### 2.20 What is a test plan?

**Answer:** A test plan describes scope, objectives, approach, environments, data, resources, responsibilities, schedule, entry and exit criteria, risks, and reporting. A test strategy provides higher-level principles for selecting and organizing testing.

### 2.21 Test case vs. test scenario vs. test suite

**Answer:** A scenario describes what to validate at a high level; a test case specifies conditions, steps, expected results and data; a suite groups related test cases for execution.

### 2.22 Accessibility and security basics

**Answer:** I include accessibility checks for keyboard navigation, focus, labels and meaningful errors, and validate authorization, input handling and sensitive-data protection in authorized test environments. Automated scans complement, but do not replace, expert/manual review.

---

## 3. Agile, Scrum, Jira, Xray y métricas

### 3.1 What is Scrum?

**Answer:** Scrum is a lightweight framework for developing complex products through iterative sprints. The Scrum Team consists of a Product Owner, Scrum Master and Developers. QA is a shared responsibility, not a separate mandatory Scrum role.

### 3.2 What are the Scrum events and artifacts?

**Answer:** Events include the Sprint, Sprint Planning, Daily Scrum, Sprint Review and Sprint Retrospective. Artifacts are the Product Backlog, Sprint Backlog, and Increment, with commitments of Product Goal, Sprint Goal, and Definition of Done.

### 3.3 What is your QA role in a sprint?

**Answer:** I participate in refinement, identify risks and acceptance criteria, prepare tests and data, automate at the appropriate level, provide feedback during development, report defects, and contribute to release readiness and retrospective improvements.

### 3.4 What is the difference between acceptance criteria and Definition of Done?

**Answer:** Acceptance criteria describe conditions specific to a requirement or story. The Definition of Done describes the shared quality standard an Increment must meet.

### 3.5 Which test management and bug-tracking tools have you used?

**Answer:** I've used Jira and Xray for test management and bug tracking, including test case creation, execution tracking, defect reporting, traceability, and collaboration with developers and stakeholders.

### 3.6 How do you manage a defect lifecycle?

**Answer:** I report defects with evidence, participate in triage, track status, verify fixes, reopen when needed, and close or defer them according to agreed criteria. Workflow states vary by organization.

### 3.7 What KPIs have you been measured on?

**Answer:** I focus on metrics that reflect coverage, automation reliability, defect detection, and release feedback, rather than simply counting test cases. I use them to identify gaps and improve the testing process.

| KPI | Example calculation / interpretation |
|---|---|
| Requirements coverage | Covered requirements / applicable requirements × 100 |
| Automation coverage | Automated eligible scenarios / eligible scenarios × 100 |
| Pass rate | Passed tests / executed tests × 100; report skipped/blocked separately |
| Defect leakage | Production-detected defects / total relevant defects for same release/window × 100 |
| Flaky test rate | Tests exhibiting inconsistent outcomes / observed tests in defined window × 100 |
| Regression execution time | Duration of comparable suites in a defined environment |
| Defect turnaround | Time from reporting to resolution/verification; distinguish each milestone |
| Sprint QA completion | Completed planned QA work / committed QA work × 100, with scope changes noted |

**Precaución:** define período, denominador y exclusiones. Menciona únicamente los KPIs realmente usados en tus puestos cuando la pregunta sea sobre experiencia personal.

### 3.8 How do you prevent false positives and false negatives?

**Answer:** I use deterministic data, meaningful assertions on business outcomes, reliable locators, appropriate synchronization, isolated tests, and reproducible environments. I capture diagnostic evidence and investigate both unexpected passes and failures. Retries are limited and reported, never used to hide defects.

**Nota:** define el convenio del equipo: en QA automation suele llamarse false positive a un test que reporta un fallo inexistente y false negative a un test que pasa pese a un defecto; otros equipos usan convenciones distintas.

### 3.9 How do you handle disagreements about defects?

**Answer:** I present reproducible evidence, relate the behavior to agreed requirements and user impact, and discuss severity and priority with the team. If requirements are ambiguous, I seek a product decision rather than treating my assumption as fact.

---

## 4. Java Core, OOP y estructuras de datos

### 4.1 What are the four pillars of object-oriented programming?

**Answer:** Encapsulation protects an object's state behind a controlled API. Abstraction exposes essential behavior while hiding implementation details. Inheritance allows a subclass to specialize a parent class. Polymorphism enables different implementations to be used through a common type.

```java
interface Payment {
    void pay(int amount);
}

class CardPayment implements Payment {
    private int total;
    public int getTotal() { return total; }
    @Override
    public void pay(int amount) {
        if (amount <= 0) throw new IllegalArgumentException("Invalid amount");
        total += amount;
    }
    public void pay(int amount, String reference) { // overloading
        pay(amount);
        System.out.println(reference);
    }
}

class CashPayment implements Payment {
    @Override
    public void pay(int amount) {
        System.out.println("Cash: " + amount);
    }
}

class Demo {
    public static void main(String[] args) {
        Payment payment = new CardPayment(); // runtime polymorphism
        payment.pay(100);
        payment = new CashPayment();
        payment.pay(50);
    }
}
```

### 4.2 What is the difference between a class and an object?

**Answer:** A class defines state and behavior; an object is an instance of that class with its own identity and state.

### 4.3 Is polymorphism the same as overloading?

**Answer:** No. Overloading is one form of compile-time polymorphism: methods share a name but have different parameter lists. Overriding enables runtime polymorphism through subtype implementations. Return type alone cannot distinguish overloaded methods.

### 4.4 Abstract class vs. interface

**Answer:** An abstract class can hold instance state, constructors and shared implementation. An interface defines a contract and can contain default and static methods. A class can extend only one class but implement multiple interfaces.

### 4.5 Composition vs. inheritance

**Answer:** Composition builds behavior using collaborators; inheritance creates an is-a relationship. I prefer composition when sharing functionality does not represent a true subtype, for example injecting a WebDriver or API client into a page object.

### 4.6 Access modifiers

| Modifier | Meaning |
|---|---|
| private | Accessible within declaring class (including its nested-class relationship) |
| package-private | Accessible in same package |
| protected | Same package and subclass access, subject to Java's cross-package qualifier rules |
| public | Accessible where declaring type is accessible |

### 4.7 What is the difference between == and .equals()?

**Answer:** For primitives, == compares values. For references, == checks identity. The equals method checks logical equality when the class implements it accordingly. String overrides equals to compare content. Equal objects must produce equal hash codes.

### 4.8 What is the difference between final, finally and finalize?

**Answer:** final restricts reassignment, overriding, or inheritance depending on context. finally is a block normally executed after try/catch for cleanup. finalize was an unreliable garbage-collection-related hook, deprecated for removal; use try-with-resources for resource cleanup instead.

### 4.9 What is the difference between checked and unchecked exceptions?

**Answer:** Checked exceptions must be caught or declared, such as IOException. Unchecked exceptions, including RuntimeException subclasses, do not require declaration. Errors are also unchecked but usually represent serious JVM or environment failures.

```java
class InvalidProductException extends Exception {
    InvalidProductException(String message) { super(message); }
}
class ProductValidator {
    static void validate(String name) throws InvalidProductException {
        if (name == null || name.isBlank()) {
            throw new InvalidProductException("Missing product name");
        }
    }
}
```

### 4.10 What is try-with-resources?

**Answer:** It automatically closes AutoCloseable resources when the block exits, including when an exception occurs. It helps manage files, streams and database connections safely.

### 4.11 How does garbage collection work?

**Answer:** The JVM reclaims memory from unreachable objects. Collection timing is not guaranteed, and garbage collection does not automatically manage external resources such as files or sockets. Memory leaks can still happen if unnecessary objects remain reachable.

### 4.12 Why are Strings immutable?

**Answer:** A String cannot be modified after construction; operations return a new String. Immutability supports safe sharing and hashing. StringBuilder is useful when repeatedly modifying text within one thread.

### 4.13 Array vs. ArrayList

**Answer:** Arrays have fixed length and can store primitives or references. ArrayList is a resizable List of reference types and provides methods for adding, removing and accessing elements.

```java
int[] original = {1, 2, 3};
int[] extended = java.util.Arrays.copyOf(original, original.length + 1);
extended[original.length] = 4; // [1, 2, 3, 4]
```

### 4.14 ArrayList vs. LinkedList

**Answer:** ArrayList offers fast indexed access and amortized constant-time append. LinkedList uses nodes and has linear-time indexed access. Insertion or removal through an already-positioned iterator can be constant time in a linked list, but finding the position costs time. ArrayList is usually a good default for test data.

### 4.15 List vs. Map

**Answer:** A List is an ordered collection that allows duplicates and elements are accessed by index. A Map stores key-value pairs, keys must be unique, and values are accessed using the key.

### 4.16 List vs. Set vs. Map

**Answer:** A List preserves positional order and allows duplicates. A Set enforces uniqueness. A Map associates unique keys with values. Choose based on access patterns and semantics.

| Structure | Typical use | Important point |
|---|---|---|
| ArrayList | Ordered test data | Indexed get O(1) |
| HashSet | Unique IDs | Expected O(1) lookup, no guaranteed order |
| LinkedHashSet | Deduplication preserving insertion order | Additional memory |
| HashMap | Counts, key-value lookup | Expected O(1), no guaranteed order |
| LinkedHashMap | Ordered frequency counts | Preserves insertion order by default |
| TreeMap | Sorted keys | O(log n) operations |
| ArrayDeque | Stack or queue | Efficient operations at both ends |
| PriorityQueue | Retrieve smallest/highest-priority item | O(log n) insertion/removal; no sorted iteration guarantee |

### 4.17 How does a HashMap work?

**Answer:** It uses key hash codes to locate buckets and equals to distinguish keys. Collisions are handled internally. With good hash distribution, lookup and insertion are expected constant time. Mutable keys and inconsistent equals/hashCode can cause incorrect lookups.

```java
java.util.Map<String, Object> payload = new java.util.HashMap<>();
payload.put("name", "Isaac");
payload.put("active", true);
payload.put("age", 30);
System.out.println(payload.get("name"));
```

### 4.18 Why override hashCode when overriding equals?

**Answer:** Equal objects must return equal hash codes so hash-based collections can locate them consistently. Unequal objects may still have the same hash code.

### 4.19 Stack vs. queue

**Answer:** A stack uses last-in, first-out order; a queue usually uses first-in, first-out order. I use a deque for either pattern when appropriate.

### 4.20 What is Big O notation?

**Answer:** Big O describes how an algorithm's resource usage grows with input size. Common time complexities include O(1), O(log n), O(n), O(n log n), and O(n²). Space complexity describes additional memory usage.

### 4.21 What is a lambda expression?

**Answer:** A lambda provides an implementation for a functional interface, making operations such as filtering and callbacks concise.

```java
var users = java.util.List.of("Isaac", "Ana", "Luis");
var filtered = users.stream().filter(name -> name.startsWith("I")).toList();
// [Isaac]
```

### 4.22 What is the Streams API?

**Answer:** Streams provide a pipeline for processing data through operations such as filter, map and reduce. Intermediate operations are lazy until a terminal operation runs. Streams do not normally modify the source collection.

### 4.23 What is Optional?

**Answer:** Optional represents a potentially absent result and provides operations such as map, orElse, orElseGet, and orElseThrow. It helps express absence in APIs without relying on unchecked null dereferences.

### 4.24 What is the difference between synchronized and volatile?

**Answer:** synchronized provides mutual exclusion and memory visibility for a critical section. volatile provides visibility and ordering guarantees for reads and writes of the variable, but does not make compound operations such as count++ atomic.

### 4.25 What is the difference between wait() and sleep()?

**Answer:** Object.wait releases that object's monitor and must be called while holding it. Thread.sleep pauses the current thread without releasing held monitors. Waiting should be used with a condition loop; sleeping is not reliable UI synchronization.

### 4.26 What is a deadlock?

**Answer:** A deadlock occurs when threads wait indefinitely for resources held by each other. Prevention includes consistent lock ordering, reducing nested locks and using appropriate concurrency primitives.

### 4.27 How do you make parallel tests thread-safe?

**Answer:** I isolate browser sessions, test data, mutable objects, and report contexts per test or worker. I avoid shared static WebDriver instances; when using ThreadLocal I remove values after cleanup.

### 4.28 Explain static vs. instance methods.

**Answer:** Static members belong to the class; instance members belong to an object and can access its state. Static utility methods suit stateless helpers, while page objects generally need instance-specific drivers.

### 4.29 What is a record in Java?

**Answer:** A record is a concise way to represent data with generated accessors, constructor, equals, hashCode and toString. Its component references are final, but contained mutable objects are not automatically immutable.

```java
record User(long id, String name) {}
```

### 4.30 What are Singleton, Factory and Dependency Injection?

**Answer:** Singleton restricts a class to one instance; Factory encapsulates object creation; dependency injection supplies collaborators externally. For a test framework, a browser factory supports multiple browsers while dependency injection passes a driver to page objects. A single global browser often causes parallel test problems.

### 4.31 Java 17/21 and modernization

**Answer:** Modern Java supports features such as records, improved switch expressions, sealed classes, and text blocks. I would migrate legacy code incrementally, align dependencies and build settings, preserve behavior with regression tests, and review compatibility.

**Experiencia personal:** migraste suites Groovy a Java 17; separa lo que utilizaste efectivamente de las características de Java 21 que estás estudiando.

---

## 5. Python y fundamentos de Pytest

### 5.1 List, tuple, set and dict

**Answer:** Lists are mutable ordered sequences, tuples are immutable sequences, sets store unique hashable elements, and dictionaries map unique hashable keys to values.

### 5.2 What is the difference between is and ==?

**Answer:** is compares object identity; == compares equality according to the object's implementation. Use is None to check for None.

### 5.3 Mutable vs. immutable types

**Answer:** Lists, dictionaries and sets are mutable. Strings, integers and tuples are immutable, though tuples can contain mutable objects. Avoid mutable default arguments because they are evaluated at function definition time.

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

### 5.4 How do you handle exceptions in Python?

**Answer:** I catch specific expected exceptions, use else for code that should run after a successful try block, and finally for cleanup. I raise meaningful errors instead of suppressing unexpected failures.

```python
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError as exc:
        raise ValueError("Divisor cannot be zero") from exc
    else:
        return result
    finally:
        print("Division attempt completed")
```

### 5.5 What are *args and **kwargs?

**Answer:** *args collects positional arguments into a tuple. **kwargs collects keyword arguments into a dictionary. They are useful for flexible helpers but should not obscure the required interface.

### 5.6 What is a decorator?

**Answer:** A decorator wraps or modifies a function or class. Pytest uses decorators such as @pytest.mark.parametrize and @pytest.fixture to declare test behavior.

### 5.7 What is a generator?

**Answer:** A generator yields values lazily, allowing iteration without building every result in memory. Fixtures using yield can provide resources and run teardown afterward.

### 5.8 What is Pytest?

**Answer:** Pytest is a Python testing framework that supports test discovery, plain assertions, fixtures, parameterization, markers, plugins and reporting.

### 5.9 What are fixtures and fixture scopes?

**Answer:** Fixtures supply dependencies and manage setup and teardown. Scopes include function, class, module, package and session. I choose the smallest scope that balances isolation and resource cost.

### 5.10 How do fixtures and parameterization work?

```python
# test_users.py
import pytest

@pytest.fixture
def users():
    return ["Isaac", "Ana"]

@pytest.mark.parametrize("name, expected", [
    ("Isaac", True),
    ("Luis", False),
])
def test_user_exists(users, name, expected):
    assert (name in users) == expected
```

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate
python -m pip install pytest
python -m pytest -q
# Expected: 2 passed
```

### 5.11 What is conftest.py?

**Answer:** It defines shared fixtures and local Pytest configuration without explicit fixture imports in every test.

### 5.12 How do you manage setup and teardown?

**Answer:** I use yield fixtures so cleanup runs after tests, even if assertions fail. I also use try/finally or context managers for resources that might be created before the fixture yields.

```python
# conftest.py — Selenium example
import pytest
from selenium import webdriver

@pytest.fixture
def driver():
    browser = webdriver.Chrome()
    try:
        yield browser
    finally:
        browser.quit()
```

### 5.13 Common Pytest commands

```bash
python -m pytest -v
python -m pytest tests/test_login.py::test_valid_login
python -m pytest -k login
python -m pytest -m smoke
python -m pytest --maxfail=1
python -m pytest --junitxml=reports/results.xml
# With pytest-xdist installed:
python -m pytest -n auto
```

### 5.14 What is the difference between skip and xfail?

**Answer:** skip prevents execution under defined conditions. xfail marks a test as expected to fail for a known reason; an unexpected pass should be investigated and can be configured as a strict failure.

### 5.15 What are common exceptions?

| Exception | Typical cause |
|---|---|
| AssertionError | Actual result differs from expectation |
| TypeError | Unsupported operation or incompatible arguments |
| ValueError | Correct type but invalid value |
| KeyError | Missing dictionary key |
| IndexError | Invalid list/tuple index |
| AttributeError | Missing object attribute |
| ModuleNotFoundError | Missing dependency or wrong virtual environment |
| TimeoutError | Operation exceeded allotted time (library-specific variants exist) |

### 5.16 Python list comprehensions and dictionaries

```python
names = ["Isaac", "Ana", "Isaac"]
upper = [name.upper() for name in names]
counts = {}
for name in names:
    counts[name] = counts.get(name, 0) + 1
assert counts == {"Isaac": 2, "Ana": 1}
```

---

## 6. Selenium WebDriver

### 6.1 What is Selenium WebDriver?

**Answer:** Selenium WebDriver automates browser interactions through the WebDriver protocol. It supports writing tests in several languages and integrates with frameworks such as TestNG, JUnit and Pytest.

### 6.2 What is the difference between findElement and findElements?

**Answer:** findElement returns the first matching element and throws NoSuchElementException if none is found. findElements returns a list that can be empty.

### 6.3 What locator strategies are available?

**Answer:** Common strategies include ID, name, class name, tag name, link text, partial link text, CSS selector and XPath. I prefer stable unique attributes and readable selectors over fragile absolute XPath.

```java
By login = By.id("login");
By email = By.cssSelector("input[name='email']");
By submit = By.xpath("//button[normalize-space()='Sign in']");
By product = By.cssSelector("[data-testid='product-card']");
```

### 6.4 How do you handle dynamic locators?

**Answer:** I identify stable parent and child relationships or semantic attributes. I parameterize locator construction when necessary and escape user-provided values appropriately. I avoid relying on changing indexes or dynamically generated identifiers.

### 6.5 What is the difference between absolute and relative XPath?

**Answer:** An absolute XPath follows the full document hierarchy, making it fragile. A relative XPath selects nodes based on context or stable attributes, for example //button[@id='login'].

### 6.6 Implicit, explicit and fluent waits

**Answer:** An implicit wait applies to element searches. An explicit wait polls until a specific condition is satisfied. FluentWait allows configurable timeout, polling and ignored exceptions. I prefer explicit waits for meaningful application states and avoid mixing implicit and explicit waits.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement button = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("login")));
button.click();
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("dashboard")));
```

### 6.7 How do you handle flaky Selenium tests?

**Answer:** I reproduce the failure, inspect screenshots and logs, distinguish locator, timing, data, environment and product issues, use condition-based waits, and isolate tests. Retries may help classify intermittent failures but must be limited, visible and investigated.

### 6.8 How do you handle StaleElementReferenceException?

**Answer:** The element reference is no longer attached to the current DOM. I re-locate it after the dynamic update, wait for the expected state, or redesign the action to avoid holding stale WebElement instances.

### 6.9 Common Selenium exceptions

| Exception | Cause | Recommended response |
|---|---|---|
| NoSuchElementException | Element not found | Check locator/context; wait for state |
| StaleElementReferenceException | DOM changed | Re-locate after update |
| TimeoutException | Expected condition not met | Diagnose state, data or timeout |
| ElementNotInteractableException | Element not ready/interactable | Check visibility, enabled state and target |
| ElementClickInterceptedException | Overlay or another element intercepts click | Wait for overlay to disappear |
| NoSuchWindowException | Window closed or invalid handle | Switch to valid handle |
| NoSuchFrameException | Frame absent or not loaded | Wait for frame and switch |
| InvalidSelectorException | Invalid CSS/XPath syntax | Fix selector syntax |
| JavascriptException | Script execution failed | Inspect script/context |
| SessionNotCreatedException | Browser/driver/environment problem | Review compatibility and startup logs |
| WebDriverException | General driver failure | Inspect session, infrastructure and logs |

### 6.10 How do you use Selenium Actions?

```java
Actions actions = new Actions(driver);
actions.moveToElement(menu).perform();
actions.doubleClick(item).perform();
actions.contextClick(item).perform();
actions.dragAndDrop(source, target).perform();
actions.clickAndHold(source).moveToElement(target).release().build().perform();
actions.keyDown(Keys.SHIFT).sendKeys("abc").keyUp(Keys.SHIFT).perform();
```

**Answer:** Actions combines advanced pointer and keyboard interactions, such as hover, drag-and-drop, context clicks, and key combinations. perform executes the configured sequence.

### 6.11 How do you manage windows, tabs and frames?

```java
String original = driver.getWindowHandle();
// Perform action opening a tab, then wait for an additional window.
wait.until(ExpectedConditions.numberOfWindowsToBe(2));
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(original)) {
        driver.switchTo().window(handle);
        break;
    }
}
driver.close();
driver.switchTo().window(original);

wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(By.id("payment")));
driver.findElement(By.id("cardNumber")).sendKeys("test-card");
driver.switchTo().defaultContent();
```

### 6.12 How do you handle alerts and dropdowns?

```java
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
alert.accept();
Select country = new Select(driver.findElement(By.id("country")));
country.selectByVisibleText("Mexico");
```

**Nota:** Select funciona con elementos HTML select; los dropdowns custom se manejan con locators y clicks.

### 6.13 How do you upload files and capture screenshots?

```java
driver.findElement(By.cssSelector("input[type='file']"))
      .sendKeys(java.nio.file.Path.of("fixtures/document.pdf").toAbsolutePath().toString());
byte[] screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
```

### 6.14 What is Page Object Model (POM)?

**Answer:** POM encapsulates a page's locators and interactions behind a reusable interface. Tests express business flows, while the page object handles UI details. Assertions about business outcomes usually remain in tests or reusable assertion components.

```java
class LoginPage {
    private final WebDriver driver;
    private final WebDriverWait wait;
    private final By email = By.id("email");
    private final By password = By.id("password");
    private final By submit = By.id("login");

    LoginPage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }

    void login(String user, String secret) {
        wait.until(ExpectedConditions.visibilityOfElementLocated(email)).sendKeys(user);
        driver.findElement(password).sendKeys(secret);
        wait.until(ExpectedConditions.elementToBeClickable(submit)).click();
    }

    boolean isDashboardVisible() {
        return wait.until(ExpectedConditions.visibilityOfElementLocated(
                By.id("dashboard"))).isDisplayed();
    }
}
```

### 6.15 How do you achieve parallel execution?

**Answer:** I create an isolated WebDriver and test-data context per worker or test, avoid shared mutable state, and use TestNG or a runner's parallel execution support. Selenium Grid can distribute browser sessions across nodes.

### 6.16 What is the difference between close() and quit()?

**Answer:** close closes the current browser window. quit ends the WebDriver session and closes associated windows, making it appropriate for teardown.

### 6.17 How do you automate a desktop application with Selenium?

**Answer:** Selenium targets web content, not native desktop controls in general. If an application embeds a compatible Chromium browser and exposes an appropriate WebDriver/debugging connection, web content may be automatable. Native controls require a desktop automation solution. I verify application-specific compatibility first.

**Contexto:** trabajaste un ejercicio con QX Insight.exe como binario Chromium y POM en Pytest; no generalizarlo a cualquier .exe.

---

## 7. Playwright: Python, Java y TypeScript

### 7.1 What is Playwright?

**Answer:** Playwright is a browser automation library providing Chromium, Firefox and WebKit support, browser contexts, resilient locators, auto-waiting, network control and tracing.

### 7.2 Playwright vs. Selenium

| Aspect | Playwright | Selenium |
|---|---|---|
| Browser interaction | Playwright browser automation APIs | W3C WebDriver ecosystem |
| Synchronization | Built-in actionability checks and auto-retrying assertions | Explicit waits commonly required |
| Isolation | Lightweight BrowserContext | Separate sessions commonly used |
| Network | Routing and request interception APIs | Can use browser/protocol APIs depending on setup |
| Diagnostics | Traces, screenshots, video options | Screenshots/logs and reporting integrations |
| Ecosystem | Strong modern web workflows | Broad ecosystem, language and Grid support |

**Answer:** I choose based on application needs, language ecosystem, existing investment, browser requirements, and team maintenance cost.

### 7.3 What is Browser, BrowserContext and Page?

**Answer:** Browser represents a browser instance; BrowserContext provides an isolated session with independent cookies and storage; Page represents a tab. I use separate contexts to isolate tests and users.

### 7.4 What is the difference between Locator and ElementHandle?

**Answer:** Locators identify elements when actions occur and support auto-wait behavior. ElementHandles refer to specific DOM nodes and can become detached. I prefer locators for resilient tests.

### 7.5 What is auto-waiting?

**Answer:** Before actions, Playwright waits for applicable actionability conditions such as visibility, stability, enabled state and receiving events. Auto-retrying assertions wait for expected conditions. It does not automatically understand domain-specific readiness, so I still wait for meaningful outcomes.

### 7.6 How do you implement a Python Playwright test?

```python
# test_login.py — run with pytest-playwright and a configured test environment.
import os
from playwright.sync_api import Page, expect

def test_login(page: Page):
    page.goto(os.environ["BASE_URL"] + "/login")
    page.get_by_label("Email").fill(os.environ["TEST_USER"])
    page.get_by_label("Password").fill(os.environ["TEST_PASSWORD"])
    page.get_by_role("button", name="Sign in").click()
    expect(page.get_by_role("heading", name="Dashboard")).to_be_visible()
```

```bash
python -m pip install pytest-playwright
python -m playwright install chromium
python -m pytest test_login.py --browser chromium --tracing retain-on-failure
```

### 7.7 How do you implement Playwright with Java?

```java
import com.microsoft.playwright.*;
import static com.microsoft.playwright.assertions.PlaywrightAssertions.assertThat;

public class LoginExample {
    public static void main(String[] args) {
        try (Playwright playwright = Playwright.create()) {
            Browser browser = playwright.chromium().launch();
            try (BrowserContext context = browser.newContext()) {
                Page page = context.newPage();
                page.navigate(System.getenv("BASE_URL") + "/login");
                page.getByLabel("Email").fill(System.getenv("TEST_USER"));
                page.getByLabel("Password").fill(System.getenv("TEST_PASSWORD"));
                page.getByText("Sign in", new Page.GetByTextOptions().setExact(true)).click();
                assertThat(page.getByText("Dashboard")).isVisible();
            } finally {
                browser.close();
            }
        }
    }
}
```

**Nota:** añade la dependencia Maven de Playwright y configura browsers según el proyecto. Los selectores son de una app ficticia.

### 7.8 How do you write a TypeScript Playwright Test?

```typescript
import { test, expect } from '@playwright/test';

test('valid login @smoke', async ({ page }) => {
  await page.goto('/login'); // baseURL configured in playwright.config.ts
  await page.getByLabel('Email').fill(process.env.TEST_USER!);
  await page.getByLabel('Password').fill(process.env.TEST_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

```bash
npm init playwright@latest
npx playwright test
npx playwright test --grep @smoke
npx playwright show-report
```

**Nota:** Playwright Test es el runner de Node.js. En Python se usa Pytest con el plugin; en Java se integra normalmente con JUnit/TestNG. TypeScript es una competencia en preparación en tu perfil.

### 7.9 How do you handle new tabs, frames and dialogs?

```python
with page.expect_popup() as popup:
    page.get_by_role("link", name="Details").click()
details = popup.value
expect(details.get_by_role("heading", name="Details")).to_be_visible()

page.frame_locator("#payment-frame").get_by_label("Card").fill("test-card")
page.once("dialog", lambda dialog: dialog.accept())
page.get_by_role("button", name="Confirm").click()
```

### 7.10 How do you intercept a request?

```python
page.route("**/api/products", lambda route: route.fulfill(
    status=200, content_type="application/json",
    body='[{"id":1,"name":"Mock product"}]'
))
page.goto(base_url + "/products")
expect(page.get_by_text("Mock product")).to_be_visible()
```

**Answer:** I use routing to mock dependencies or simulate failures. I also maintain integration tests against real services, since mocking the backend cannot prove backend functionality.

### 7.11 How do you test APIs with Playwright?

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as pw:
    request = pw.request.new_context(base_url="https://api.example.test")
    try:
        response = request.get("/health")
        assert response.status == 200
    finally:
        request.dispose()
```

### 7.12 How do you handle file uploads and downloads?

```python
page.locator("input[type=file]").set_input_files("fixtures/example.pdf")
with page.expect_download() as download_info:
    page.get_by_role("button", name="Export").click()
download = download_info.value
download.save_as("reports/" + download.suggested_filename)
```

### 7.13 How do you debug a Playwright failure?

**Answer:** I examine the trace, screenshots, console messages, network data and locator state. I reproduce with the same environment and data, classify the cause, and correct the test or report a product defect.

### 7.14 How do you reuse authenticated storage securely?

**Answer:** I can create authenticated storage state for appropriate scenarios and load it into isolated contexts. I keep state files out of source control, protect them like credentials, and avoid sharing state across tests that mutate the same user.

### 7.15 How do you handle parallelism?

**Answer:** I isolate contexts and test data per test/worker. In Java I respect Playwright's thread-affinity requirements; I do not share Playwright objects across threads without appropriate synchronization.

### 7.16 Common methods and errors

| Need | Python |
|---|---|
| Navigate | page.goto(...) |
| Locate | get_by_role, get_by_label, get_by_test_id, locator |
| Interact | click, fill, press, hover, check |
| Validate | expect(locator).to_be_visible(), to_have_text() |
| Diagnose | screenshot(), tracing, console/network events |
| Timeouts | playwright.sync_api.TimeoutError |
| Other errors | Playwright Error, assertion failures, strict-mode violations for ambiguous locators |

---

## 8. Arquitectura de frameworks y buenas prácticas

### 8.1 How would you build an automation framework from scratch?

**Answer:** I first clarify scope, critical workflows, technology, environments, and execution requirements. I select an appropriate runner and libraries, design modular page objects or API clients, implement configuration and test-data management, add reporting and CI execution, and define coding standards. I validate the architecture with a small critical-flow suite before scaling.

### 8.2 Suggested Java Selenium + REST Assured + TestNG structure

```text
qa-automation/
├── pom.xml
├── README.md
├── .gitignore
├── Jenkinsfile
├── testng.xml
└── src/test/
    ├── java/com/example/qa/
    │   ├── config/        # Environment/config loading
    │   ├── core/          # DriverFactory, BaseTest, lifecycle
    │   ├── pages/         # Page and component objects
    │   ├── api/           # API clients and DTOs
    │   ├── data/          # Test data builders / fixtures
    │   ├── assertions/    # Reusable domain assertions
    │   ├── listeners/     # Reports and diagnostics
    │   ├── utils/         # Narrow, stateless helpers
    │   └── tests/
    │       ├── ui/
    │       └── api/
    └── resources/
        ├── config/
        ├── schemas/
        └── fixtures/
```

### 8.3 Suggested Python + Pytest + Playwright structure

```text
qa-python/
├── pyproject.toml
├── README.md
├── conftest.py
├── .gitignore
├── pages/
├── api/
├── config/
├── fixtures/
├── tests/
│   ├── ui/
│   └── api/
└── reports/               # Generated; do not commit secrets
```

### 8.4 What is a BaseClass / BaseTest?

**Answer:** It centralizes shared lifecycle operations such as driver setup and cleanup. It should not become a dumping ground for unrelated business methods. I use composition and fixtures where appropriate.

```java
public abstract class BaseTest {
    protected WebDriver driver;

    @BeforeMethod
    public void setUp() {
        driver = new ChromeDriver();
        driver.get(System.getenv("BASE_URL"));
    }

    @AfterMethod(alwaysRun = true)
    public void tearDown() {
        if (driver != null) driver.quit();
    }
}
```

**Nota:** para métodos paralelos en la misma instancia, no compartas el campo driver; usa instancias aisladas o gestión por hilo.

### 8.5 What are hooks and annotations?

**Answer:** Hooks are lifecycle points where setup, teardown or cross-cutting behavior runs. TestNG uses annotations such as @BeforeMethod and @AfterMethod; Cucumber uses @Before and @After; Pytest uses fixtures and hooks. They are related concepts, not interchangeable APIs.

### 8.6 How do you manage different environments?

**Answer:** I externalize configuration such as base URLs, feature flags and credentials. I select environments via variables or pipeline parameters, validate required values, and restrict actions by environment. Test data and secrets must not be hardcoded or committed.

### 8.7 How do you manage API preconditions?

**Answer:** I verify the environment and credentials, create unique required data through approved fixtures or APIs, capture IDs, validate setup results, execute the test, then clean up owned data with a reliable teardown process. I avoid relying on test execution order.

### 8.8 What are your reporting best practices?

**Answer:** Reports should distinguish passed, failed, skipped, blocked, retried and flaky tests; include build/environment, test identity, timestamp, expected vs actual results, sanitized logs, and enough evidence for reproduction. I publish reports and artifacts even when a suite fails.

### 8.9 How do you decide the right layer for a test?

**Answer:** I prefer fast, focused tests at the lowest useful layer and add API/integration and UI tests for risk that cannot be covered below. The test pyramid is a heuristic, not a fixed ratio.

### 8.10 How do you avoid overengineering a framework?

**Answer:** I start with a simple abstraction justified by repeated needs, keep responsibilities separated, favor readable code, and refactor based on real maintenance problems rather than speculative generalization.

### 8.11 How do you manage retries?

**Answer:** I limit retries to classified transient conditions, record every attempt, and investigate recurring failures. A retry policy must not turn product failures into silent passes. Quarantined tests need owners, tracking and repair deadlines.

### 8.12 What design patterns are useful?

| Pattern | Application |
|---|---|
| POM | UI interactions and page abstractions |
| Factory | Browser/client creation |
| Builder | Readable payload and test-data creation |
| Strategy | Different authentication or environment behaviors |
| Adapter | Wrap different clients or providers |
| Dependency Injection | Provide sessions, services and configuration |
| Facade | Compose a multi-step workflow behind a simple API |

### 8.13 What are your code review rules?

**Answer:** I verify meaningful assertions, isolation, maintainable locators, explicit preconditions, error handling, no hardcoded secrets, small focused changes, and appropriate coverage. I also ensure reports and CI results reflect failures accurately.

---

## 9. API Testing: HTTP, REST Assured, Karate y Postman

### 9.1 What is an API? What is REST?

**Answer:** An API defines how software components interact. REST is an architectural style based on resources, representations, stateless communication and a uniform interface among other constraints. HTTP APIs may be REST-like without satisfying every REST constraint.

### 9.2 What are the HTTP methods?

| Method | Purpose | Safe | Idempotent by defined semantics |
|---|---|---|---|
| GET | Retrieve representation | Yes | Yes |
| HEAD | Retrieve metadata without response content | Yes | Yes |
| POST | Submit data / create or process | No | No by default |
| PUT | Replace/create resource at target URI | No | Yes |
| PATCH | Partially modify resource | No | Not guaranteed |
| DELETE | Remove resource association | No | Yes |
| OPTIONS | Discover communication options | Yes | Yes |
| TRACE | Diagnostic request loopback | Yes | Yes |
| CONNECT | Establish tunnel | No | No |

**Nota:** idempotencia se refiere al efecto pretendido en el servidor, no a que cada respuesta sea idéntica. Un POST puede implementar idempotency keys.

### 9.3 Important HTTP status codes

| Family | Codes commonly tested |
|---|---|
| 1xx Informational | 100 Continue, 101 Switching Protocols, 102 Processing, 103 Early Hints |
| 2xx Success | 200 OK, 201 Created, 202 Accepted, 204 No Content, 206 Partial Content, 207 Multi-Status |
| 3xx Redirection | 301 Moved Permanently, 302 Found, 303 See Other, 304 Not Modified, 307 Temporary Redirect, 308 Permanent Redirect |
| 4xx Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 406 Not Acceptable, 408 Request Timeout, 409 Conflict, 410 Gone, 412 Precondition Failed, 413 Content Too Large, 415 Unsupported Media Type, 422 Unprocessable Content, 429 Too Many Requests |
| 5xx Server error | 500 Internal Server Error, 501 Not Implemented, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout, 505 HTTP Version Not Supported |

### 9.4 What is the difference between 401 and 403?

**Answer:** 401 indicates valid authentication credentials are missing or invalid; 403 means the server understands the request but refuses it. A system may return 404 instead of revealing the existence of a protected resource.

### 9.5 What is the difference between 200, 201, 202 and 204?

**Answer:** 200 indicates success with semantics according to the method. 201 indicates resource creation. 202 means the request has been accepted for processing but is not necessarily complete. 204 indicates success with no response content.

### 9.6 What headers commonly matter in Postman?

| Header | Purpose |
|---|---|
| Content-Type: application/json | Format of request content |
| Accept: application/json | Preferred response representation |
| Authorization: Bearer TOKEN | Authentication token |
| x-api-key: KEY | API-specific credential if required |
| If-Match / If-None-Match | Conditional requests |
| Idempotency-Key | Application-specific duplicate prevention |
| X-Correlation-ID | Application-specific tracing identifier |

**Answer:** I send the headers required by the API contract. I never assume every API needs the same headers, and I do not store real credentials in test scripts.

### 9.7 Path vs. query parameters

**Answer:** Path parameters identify resource locations, such as /users/42. Query parameters commonly filter, sort or paginate, such as /users?active=true&page=2.

### 9.8 Authentication vs. authorization

**Answer:** Authentication verifies identity. Authorization determines what that identity can access or perform. I test missing, invalid, expired and insufficient credentials and verify object-level access control in authorized test environments.

### 9.9 PUT vs. PATCH

**Answer:** PUT usually replaces the target representation according to the API contract; PATCH applies partial changes. I verify omitted fields, null semantics, idempotency and conflict behavior.

### 9.10 What do you validate in an API response?

**Answer:** Status, headers, schema, business rules, response body, data types and values, authorization, side effects, response time expectations, and error behavior. I validate persistence or events when that is part of the contract.

### 9.11 What is REST Assured?

**Answer:** REST Assured is a Java library for testing HTTP APIs with a fluent given-when-then DSL, request configuration, serialization, extraction, and assertions.

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;
import io.restassured.http.ContentType;

given()
    .baseUri(System.getenv("API_URL"))
    .header("Authorization", "Bearer " + System.getenv("API_TOKEN"))
    .accept(ContentType.JSON)
    .queryParam("active", true)
.when()
    .get("/users")
.then()
    .statusCode(200)
    .contentType(ContentType.JSON)
    .body("size()", greaterThan(0))
    .body("active", everyItem(equalTo(true)));
```

### 9.12 How do you create and extract dynamic data?

```java
Map<String, Object> body = new HashMap<>();
body.put("name", "QA-" + UUID.randomUUID());
body.put("active", true);

long userId = given()
    .spec(requestSpec)
    .contentType(ContentType.JSON)
    .body(body)
.when().post("/users")
.then().statusCode(201)
    .body("name", equalTo(body.get("name")))
    .extract().jsonPath().getLong("id");

given().spec(requestSpec).pathParam("id", userId)
.when().get("/users/{id}")
.then().statusCode(200).body("active", equalTo(true));
// Clean up userId in teardown; do not delete shared data.
```

### 9.13 What are serialization and deserialization?

**Answer:** Serialization converts an object into a transferable representation such as JSON. Deserialization reconstructs an object from that representation. DTOs reduce scattered string-based field access and make contracts clearer.

### 9.14 How do you reuse request specifications?

```java
RequestSpecification requestSpec = new RequestSpecBuilder()
    .setBaseUri(System.getenv("API_URL"))
    .addHeader("Authorization", "Bearer " + System.getenv("API_TOKEN"))
    .setContentType(ContentType.JSON)
    .build();
```

**Answer:** I centralize shared request configuration while allowing tests to override or omit authentication and headers for negative cases. I avoid mutable shared specifications across parallel tests.

### 9.15 How do you validate API schemas?

**Answer:** I validate structure and types using JSON Schema or contract definitions, and add assertions for business semantics, authorization and data integrity. Schema validation alone cannot prove business correctness.

### 9.16 How do you test asynchronous APIs?

**Answer:** I validate the initial accepted response, extract a job or correlation ID, poll with a bounded timeout and sensible interval, handle terminal failure states, and validate the final outcome and side effects. I avoid arbitrary long sleeps.

```java
// Awaitility example; jobId and requestSpec come from successful setup.
await().atMost(Duration.ofSeconds(30))
       .pollInterval(Duration.ofSeconds(1))
       .until(() -> {
           String status = given().spec(requestSpec)
               .pathParam("id", jobId)
               .get("/jobs/{id}").then().statusCode(200)
               .extract().path("status");
           if ("FAILED".equals(status)) {
               throw new AssertionError("Job failed: " + jobId);
           }
           return "COMPLETED".equals(status);
       });
```

### 9.17 How do you test negative cases?

**Answer:** I derive invalid inputs and boundaries from the contract, test missing/invalid auth, malformed payloads, wrong types, required fields, duplicates, forbidden states and concurrency when relevant. I verify documented error response and absence of unintended side effects.

### 9.18 How do you manage sensitive data in API tests?

**Answer:** I load credentials from approved secret stores or CI credentials, use test accounts and synthetic data, redact headers and payloads in logs, keep secrets out of Git, and rotate exposed credentials following policy.

### 9.19 What is Karate?

**Answer:** Karate is an API testing framework using a Gherkin-like DSL with built-in HTTP calls, JSON matching and data handling. It can express API scenarios without writing Java step definitions for standard HTTP operations.

```gherkin
Feature: Users API

  Background:
    * url karate.properties['apiUrl']
    * def token = karate.properties['apiToken']

  Scenario: Create a valid user
    Given path 'users'
    And header Authorization = 'Bearer ' + token
    And request { name: 'QA user', active: true }
    When method post
    Then status 201
    And match response contains { id: '#number', active: true }
    # Cleanup in a fixture or teardown in a real suite.

  Scenario: Reject a request without authentication
    Given path 'users'
    When method get
    Then status 401
```

### 9.20 REST Assured vs. Karate

**Answer:** REST Assured is Java-centric and integrates naturally with Java code and test runners. Karate provides a concise DSL and built-in matching for API-focused testing. I choose based on team skills, reuse, complexity, and maintenance needs.

### 9.21 How do you validate in Postman?

```javascript
pm.test("Status is 200", () => {
  pm.response.to.have.status(200);
});
pm.test("User is active", () => {
  const body = pm.response.json();
  pm.expect(body.active).to.eql(true);
});
```

**Answer:** I use collections, environments, pre-request scripts and post-response tests, and run collections in CI through an appropriate command-line runner. I protect environment credentials.

### 9.22 How do you test pagination and rate limits?

**Answer:** I check page boundaries, size limits, ordering, no duplicates or missing items under stable data, invalid cursor behavior, and rate limit responses such as 429. I respect approved limits and avoid stressing shared environments without authorization.

### 9.23 REST vs. SOAP vs. GraphQL

**Answer:** REST commonly models resources with HTTP semantics; SOAP uses XML envelopes and formal contracts such as WSDL; GraphQL allows clients to request specific fields through a schema. Their error and response validation strategies differ; GraphQL may return errors in a 200 response.

### 9.24 Contract testing vs. integration testing

**Answer:** Contract testing checks whether service interactions satisfy agreed consumer/provider expectations. Integration testing validates actual interactions between components, including configuration and dependencies.

### 9.25 Practical Gherkin from prior API design exercises

Los nombres de endpoints vienen de ejercicios anteriores: el contrato exacto no está disponible. Los siguientes escenarios son ejemplos de diseño, con códigos a confirmar con la especificación (no asumir que todos los POST devuelven 201).

```gherkin
Feature: Work order Excel processing

  Scenario: Process a valid Excel file
    Given an authorized user and a valid Excel fixture
    When the user submits it to POST /workorder/process-excel
    Then the response confirms acceptance according to the API contract
    And the resulting work orders match the valid rows
    And invalid rows are reported according to the documented policy

  Scenario: Reject an unsupported spreadsheet
    Given an authorized user and a file of an unsupported type
    When the user submits it to POST /workorder/process-excel
    Then the documented validation error is returned
    And no unintended work orders are created
```

| Endpoint from earlier exercises | Important test cases |
|---|---|
| /product/create or POST /product | Required fields, duplicates, boundaries, valid persistence, authorization |
| GET /product; /products/pg | Existing/not found, filter, pagination, ordering, unauthorized |
| DELETE /product | Existing/nonexistent, dependencies, permissions, repeat semantics |
| /product/complete | Valid state transition, repeat behavior, invalid state |
| /route/complete | Preconditions, state transition, authorization, side effects |
| /pre-workorder/get | Existing and missing data, filtering, permissions |
| /workorder/process-excel | Valid/invalid file, schema, duplicate rows, partial success rules |

---

## 10. TestNG, JUnit, BDD y Cucumber

### 10.1 What is TestNG?

**Answer:** TestNG is a Java testing framework supporting annotations, assertions, grouping, data-driven tests, dependencies, listeners and parallel execution.

### 10.2 What is the TestNG annotation order?

| Setup | Teardown |
|---|---|
| @BeforeSuite | @AfterSuite |
| @BeforeTest (XML test element) | @AfterTest |
| @BeforeClass | @AfterClass |
| @BeforeMethod | @AfterMethod |

Before annotations execute around their defined scopes; @Test runs test methods. @BeforeGroups/@AfterGroups apply to groups. @BeforeTest is not before every individual method.

### 10.3 How do you implement data-driven testing?

```java
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;
import org.testng.Assert;

public class ProductTest {
    @DataProvider(name = "products")
    public Object[][] products() {
        return new Object[][] {
            {"coffee", true}, {"missing", false}
        };
    }

    @Test(dataProvider = "products", groups = "smoke")
    public void findProduct(String product, boolean expected) {
        Assert.assertEquals(java.util.List.of("coffee", "tea").contains(product), expected);
    }
}
```

### 10.4 Hard assertion vs. soft assertion

**Answer:** A hard assertion stops the current test path when it fails. A soft assertion collects failures and requires assertAll in TestNG. I use soft assertions for independent checks where continuing is safe.

### 10.5 What are listeners?

**Answer:** Listeners observe test lifecycle events and can capture screenshots, diagnostics, or reporting metadata. They must not swallow failures or hide retry history.

### 10.6 What is JUnit?

**Answer:** JUnit is a Java testing framework. JUnit Jupiter uses annotations such as @Test, @BeforeEach, @AfterEach, @BeforeAll, @AfterAll and supports parameterized tests and extensions.

### 10.7 What is BDD?

**Answer:** Behavior-Driven Development encourages collaboration through concrete examples of business behavior. Gherkin expresses examples in Given/When/Then syntax; BDD is more than writing feature files.

### 10.8 Scenario vs. Scenario Outline

**Answer:** A Scenario describes one example. A Scenario Outline executes the same scenario template with each row from an Examples table.

```gherkin
Feature: Login

  @smoke
  Scenario Outline: Authenticate with configured test credentials
    Given the user is on the login page
    When the user signs in with "<account>"
    Then the authentication result is "<result>"

    Examples:
      | account          | result   |
      | valid-test-user  | accepted |
      | invalid-test-user| rejected |
```

### 10.9 What are Step Definitions and Hooks?

**Answer:** Step definitions map Gherkin steps to implementation code. Hooks manage setup and teardown around scenarios or steps where supported. I keep steps reusable and domain-oriented rather than embedding low-level UI details in feature files.

```java
class LoginSteps {
    private final TestContext context;

    LoginSteps(TestContext context) { this.context = context; }

    @io.cucumber.java.en.When("the user signs in with {string}")
    public void signIn(String account) {
        context.loginAsConfiguredAccount(account);
    }
}
```

### 10.10 What are BDD alternatives you have used?

**Answer:** I've worked with BDD concepts and C# with SpecFlow, and have studied Cucumber for Java and Behave for Python. Each integrates Gherkin with language-specific step definitions and lifecycle hooks.

## 11. Appium, mobile, desktop, Ranorex y SpecFlow

### 11.1 What is Appium?

**Answer:** Appium is a mobile and cross-platform automation ecosystem built around WebDriver-style commands and platform-specific drivers. Android automation commonly uses UiAutomator2, and iOS uses XCUITest.

### 11.2 What is the difference between native, hybrid and web apps?

**Answer:** Native apps use platform UI controls; hybrid apps combine native containers with web content; mobile web apps run in a browser. The automation context and locator strategies depend on the implementation.

### 11.3 What are the requirements to automate Android and iOS?

**Answer:** Android requires Appium, the appropriate driver, Android SDK and a configured emulator or physical device. iOS requires a compatible macOS/Xcode environment for XCUITest, driver setup and appropriate signing/device configuration. The app must be installed or available in a supported build format.

```bash
# Typical Appium CLI setup; align versions with project requirements.
npm install -g appium
appium driver install uiautomator2
appium
```

### 11.4 How do you start an Android session in Java?

```java
import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import java.net.URI;

class MobileExample {
    public static void main(String[] args) throws Exception {
        UiAutomator2Options options = new UiAutomator2Options()
                .setDeviceName("Test emulator")
                .setApp(System.getenv("ANDROID_APP_PATH"));
        AndroidDriver driver = new AndroidDriver(
                URI.create("http://127.0.0.1:4723").toURL(), options);
        try {
            driver.findElement(io.appium.java_client.AppiumBy.accessibilityId("Login")).click();
        } finally {
            driver.quit();
        }
    }
}
```

### 11.5 What locators are useful in mobile?

**Answer:** Accessibility IDs and stable resource identifiers are preferred when available. Platform-specific selectors may be useful, while long XPath expressions are often brittle. I collaborate with developers to improve accessibility identifiers and testability.

### 11.6 How do you switch between native and WebView contexts?

**Answer:** I retrieve available contexts, wait for the intended WebView when necessary, switch to it, interact with web elements, and return to the native context. WebView debugging and compatible drivers must be configured.

```java
for (String context : driver.getContextHandles()) {
    if (context.startsWith("WEBVIEW")) {
        driver.context(context);
        // Interact with WebView content.
        break;
    }
}
driver.context("NATIVE_APP");
```

### 11.7 What mobile scenarios do you prioritize?

**Answer:** Install/update, login, permissions, navigation, localization, network interruption and recovery, background/foreground behavior, orientation, device differences and critical user journeys.

### 11.8 How do you test flaky mobile flows?

**Answer:** I check device state, animation, connectivity, permission dialogs, locators, context and session logs. I wait for the required state, isolate test data, and avoid relying on screen coordinates unless explicitly necessary.

### 11.9 What is Ranorex Studio?

**Answer:** Ranorex Studio is a UI automation tool for supported desktop, web and mobile technologies. It provides object identification through Spy and repositories, reusable modules and reporting.

### 11.10 What are Ranorex Spy, Repository and RxPath?

**Answer:** Spy inspects UI elements and attributes. The Repository stores reusable object definitions. RxPath identifies elements based on Ranorex's element hierarchy and attributes. I favor stable properties and repository variables instead of brittle absolute paths.

### 11.11 How do you handle dynamic Ranorex objects?

**Answer:** I inspect identifying attributes and use repository variables or supported pattern matching for dynamic values. I verify uniqueness and readiness before interacting. Exact path syntax depends on the technology adapter.

### 11.12 What is SpecFlow?

**Answer:** SpecFlow is a .NET BDD framework historically used to connect Gherkin scenarios to C# bindings. I have used C# and SpecFlow for automation; for a new project I would verify the team's supported BDD tooling and maintenance policy.

```gherkin
Feature: Create package
  Scenario: Create a new APF package
    Given the package management screen is open
    When the user selects create new package
    Then the package creation form is visible
```

```csharp
// Illustrative SpecFlow bindings. IPackagePage is the project's desktop adapter.
[Binding]
public class PackageSteps {
    private readonly IPackagePage page;

    public PackageSteps(IPackagePage page) {
        this.page = page;
    }

    [When(@"the user selects create new package")]
    public void WhenUserCreatesPackage() {
        page.ClickCreateNewPackage();
    }

    [Then(@"the package creation form is visible")]
    public void ThenFormIsVisible() {
        Assert.That(page.IsCreationFormVisible(), Is.True);
    }
}
```

**Nota:** en el contexto recuperado aparece un identificador de botón createNewAPFPackage, pero el RxPath real y los miembros generados del repositorio deben obtenerse con Spy en la aplicación correspondiente. No tratar XPath de web y RxPath como idénticos.

### 11.13 How do you organize SpecFlow hooks and automation?

**Answer:** I keep feature files grouped by business capability, use bindings that delegate to page or application adapters, use BeforeScenario/AfterScenario for setup and cleanup, and use tags to select relevant suites.

### 11.14 What is your desktop automation experience?

**Answer:** I've worked with Python and Pytest for Selenium-based desktop/web-content automation and with C# and SpecFlow for .NET application validation. I've also worked with Ranorex concepts and object repositories to support reusable UI interactions.

### 11.15 What is the difference between an emulator and a real device?

**Answer:** Emulators and simulators offer convenient, reproducible environments, while real devices reveal hardware, OS, network and vendor-specific behavior. I combine them according to business risk and device coverage needs.

---

## 12. Bases de datos: SQL, DB2, Oracle y MongoDB

### 12.1 What experience do you have with database testing?

**Answer:** I've used SQL and IBM DB2 to validate data integrity, accuracy, and consistency across application workflows, and worked on data modeling for test environments. I've also participated in AWS-related MongoDB migration activities.

### 12.2 What is a primary key and a foreign key?

**Answer:** A primary key uniquely identifies each row and cannot be null. A foreign key references a candidate key in a related table and helps maintain referential integrity.

### 12.3 INNER JOIN vs. LEFT JOIN

**Answer:** INNER JOIN returns matching rows from both tables. LEFT JOIN returns all left-side rows and matching right-side data, with NULL for missing matches.

```sql
SELECT c.customer_id, c.name, o.order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;
```

### 12.4 WHERE vs. HAVING

**Answer:** WHERE filters input rows before aggregation. HAVING filters groups after aggregation.

```sql
SELECT customer_id, COUNT(*) AS total_orders
FROM orders
WHERE status = 'COMPLETED'
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

### 12.5 How do you detect duplicates?

```sql
SELECT external_id, COUNT(*) AS total
FROM orders
GROUP BY external_id
HAVING COUNT(*) > 1;
```

### 12.6 How do you find orphan records?

```sql
SELECT o.order_id
FROM orders o
LEFT JOIN customers c ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL;
```

### 12.7 How do you find the second-highest distinct salary?

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Nota:** devuelve NULL si no hay segundo salario distinto. Otra opción: DENSE_RANK con función de ventana.

### 12.8 UNION vs. UNION ALL

**Answer:** UNION combines compatible result sets and removes duplicates. UNION ALL preserves duplicates and generally avoids duplicate-elimination work.

### 12.9 What is ACID?

**Answer:** Atomicity ensures a transaction succeeds or fails as a unit; consistency preserves applicable constraints; isolation controls concurrent transaction interactions; durability means committed changes survive relevant failures.

### 12.10 What are transaction isolation and race conditions?

**Answer:** Isolation controls what concurrent transactions can observe, reducing anomalies such as dirty reads, non-repeatable reads and phantoms depending on the database and isolation level. I design concurrent tests around documented guarantees.

### 12.11 What is an index?

**Answer:** An index helps the database find records efficiently but adds storage and write overhead. I use execution plans and realistic query patterns instead of assuming every index improves performance.

### 12.12 How do you validate API data against the database?

**Answer:** I create unique test data through the API, capture the returned ID, query the approved test database with parameterized SQL, compare relevant fields and status, and clean up owned data. I account for eventual consistency and avoid treating internal implementation details as externally guaranteed contracts.

```java
String sql = "SELECT status FROM orders WHERE order_id = ?";
try (Connection connection = dataSource.getConnection();
     PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setLong(1, orderId);
    try (ResultSet result = statement.executeQuery()) {
        if (!result.next()) throw new AssertionError("Order not found");
        if (!"COMPLETED".equals(result.getString("status"))) {
            throw new AssertionError("Unexpected order status");
        }
    }
}
```

### 12.13 How do you compare data before and after migration?

**Answer:** I reconcile records by business key, validate representative fields and counts, check duplicates, nulls, constraints, indexes and application behavior. During live migration, comparisons must account for writes, cutover checkpoints and replication lag.

### 12.14 Relational vs. document databases

**Answer:** Relational databases organize data into tables with defined relationships and SQL-based queries. MongoDB stores BSON documents in collections and supports flexible document structures. Both need data integrity, access control and appropriate indexing strategies.

### 12.15 DB2 vs. Oracle

**Answer:** Both are relational database systems and support standard SQL concepts, but syntax, drivers, administrative tools, data types, isolation behavior and platform-specific functions differ. My confirmed professional database exposure is DB2 and SQL; I would be precise about Oracle experience.

---

## 13. Git, Maven, Jenkins, GitHub Actions y CI/CD

### 13.1 What is the difference between Git and GitHub?

**Answer:** Git is a distributed version-control system. GitHub is a platform for hosting Git repositories, collaboration, pull requests, and automation.

### 13.2 Git merge vs. rebase

**Answer:** Merge combines histories, optionally with a merge commit. Rebase reapplies commits on a new base and changes commit identities. I avoid rebasing shared history without team agreement.

### 13.3 git revert vs. git reset

**Answer:** revert creates a new commit that reverses an earlier commit and is suitable for shared history. reset moves a branch reference and may change the index or working tree. Hard reset can destroy uncommitted work.

```bash
git status
git switch -c feature/qa-smoke
git add tests/
git commit -m "Add smoke coverage"
git push -u origin feature/qa-smoke

# Undo a published commit through a new commit:
git revert HEAD
# Update local remote references:
git fetch origin
# Compare changes without deleting:
git diff origin/master
```

**Precaución:** no uses reset --hard o clean -fd hasta que hayas revisado y respaldado los cambios que podrías perder.

### 13.4 How do you handle merge conflicts?

**Answer:** I inspect intended changes, resolve conflicts with context from both branches, rerun relevant tests, review the diff, and complete the merge or rebase according to team policy.

### 13.5 How do you ignore files in Git?

```gitignore
target/
reports/
.venv/
__pycache__/
.env
*.log
# If specifically required by project:
# *.xml
# !pom.xml
# !testng.xml
```

**Nota:** ignorar no elimina archivos ya rastreados; evita excluir pom.xml o testng.xml accidentalmente.

### 13.6 What is Maven?

**Answer:** Maven manages Java project dependencies, lifecycle phases and builds through pom.xml. Common phases include validate, compile, test, package, verify, install, and deploy. Phases execute in lifecycle order.

```bash
java -version
mvn -version
mvn clean test
mvn clean verify
mvn dependency:tree
```

### 13.7 Difference between Surefire and Failsafe

**Answer:** Surefire commonly runs unit tests during test. Failsafe supports integration tests during integration-test and verify. I configure lifecycle bindings and naming conventions deliberately.

### 13.8 What is CI/CD?

**Answer:** Continuous Integration integrates changes frequently and runs automated checks. Continuous Delivery keeps software deployable. Continuous Deployment automatically releases passing changes according to defined controls. Testing provides continuous feedback and quality gates.

### 13.9 Have you integrated automated tests into CI/CD pipelines?

**Answer:** Yes. I've integrated smoke and regression testing into Jenkins and worked with GitHub Actions to support continuous feedback. My responsibilities have included test execution, result analysis, troubleshooting and improving reliability.

### 13.10 How do you create a Jenkins job from scratch?

**Answer:** I configure the controller/agent environment, ensure access to the repository and required tools, create a Pipeline or Multibranch Pipeline job, configure secured credentials and triggers, define checkout/build/test/report stages in a Jenkinsfile, and verify execution and failure behavior.

```groovy
pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Automated Tests') {
      steps {
        withCredentials([string(credentialsId: 'qa-api-token', variable: 'API_TOKEN')]) {
          sh 'mvn -B clean test'
        }
      }
    }
  }
  post {
    always {
      junit testResults: '**/target/surefire-reports/TEST-*.xml', allowEmptyResults: false
      archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true
    }
  }
}
```

**Nota:** ejemplo declarativo para Linux/Unix con JDK y Maven disponibles. En Windows se ajusta a bat/powershell. Si no se producen reportes, se debe investigar en vez de aceptar silencio. No imprimir secretos.

### 13.11 How do you select smoke vs. regression in Jenkins?

**Answer:** I run fast smoke/critical checks on pull requests or deployments, broader regression on scheduled or release pipelines, and risk-based subsets when necessary. I use groups, tags or runner parameters to make selection explicit.

### 13.12 How do you troubleshoot a failed pipeline?

**Answer:** I inspect failing stage, exit code, reports, logs, environment configuration, credentials, dependencies and recent changes. I classify product defects, test defects, and infrastructure failures. I reproduce with the same revision and record the root cause.

### 13.13 What is a GitHub Actions workflow?

```yaml
name: Python QA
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
      - run: python -m pytest --junitxml=reports/results.xml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: qa-results
          path: reports/
```

**Nota:** ejemplo de estructura, no versiones recomendadas como las más recientes. Verifica las acciones aprobadas, permisos del repositorio, versiones/SHAs y dependencias antes de adoptar el workflow. No expongas secretos a PRs no confiables.

### 13.14 How do you use Docker in test automation?

**Answer:** Containers provide reproducible environments for dependencies, browsers and test runners. I pin compatible dependencies, keep secrets outside images, use appropriate networking and health checks, and collect logs and reports from containers.

### 13.15 What are pre-commit hooks?

**Answer:** Pre-commit hooks can run formatting, linting and lightweight checks before commits. For Python, Ruff, Black and isort are examples; I align the chosen tools with the repository and enforce important checks in CI as well.

### 13.16 What is Harness / a deployment quality gate?

**Answer:** A deployment orchestration platform can execute tests as verification steps, collect results and block promotion or trigger defined rollback decisions. I configure tests with clear environment assumptions, expected thresholds, reports and ownership. Exact platform capabilities depend on the project; studying Harness is not proof of production experience.

### 13.17 Common setup and network troubleshooting

- Validate Java/Maven/Python versions and project compatibility; ensure the correct Java home, virtual environment or SDK selection.
- HTTP proxy: check organization-approved proxy settings in Maven, IDE, Git and CI; use trusted certificate configuration, never disable TLS verification to bypass a corporate problem.
- Non-resolvable parent POM: check repository access, credentials, proxy, artifact coordinates and settings.xml.
- 443 connection timeout: distinguish DNS, proxy, firewall, service availability and authentication; use approved diagnostics.
- Pytest/Behave teardown failure: analyze setup/teardown order, resource cleanup and the original exception; avoid masking it.

---

## 14. AWS, migraciones y troubleshooting

### 14.1 What AWS services have you worked with?

**Answer:** During AWS account migration work, I supported application and API migration activities involving IAM policies, S3 buckets, Route 53 records, Lambda, Fargate and environment-specific configurations. My focus included diagnosing connectivity and preserving application functionality and testing continuity.

### 14.2 Explain IAM roles and policies.

**Answer:** IAM policies define permissions and conditions for actions on resources. IAM roles can be assumed by authorized principals and provide temporary credentials. I validate least-privilege access, trust relationships and policy references during migration.

### 14.3 What is Amazon S3?

**Answer:** S3 is object storage organized into buckets and objects. During migration, I validate required objects, access policies, encryption configuration, regional dependencies, and application reads/writes according to the intended setup.

### 14.4 What is Route 53?

**Answer:** Route 53 provides DNS capabilities. For application migration, I validate record names, targets, hosted zone context, resolution, routing and relevant cache/TTL behavior.

### 14.5 What is the difference between AWS Lambda and Fargate?

**Answer:** Lambda executes functions in response to events or invocations without managing servers. Fargate runs containers without managing underlying servers in supported container orchestration services. I test configuration, permissions, dependencies, execution behavior and connectivity appropriate to each workload.

### 14.6 What is API Gateway?

**Answer:** API Gateway provides managed API endpoints and integrations. I validate routes or resources, deployment stages, authorization, integration targets, error handling and connectivity when it is part of the system architecture.

### 14.7 What is CloudWatch useful for?

**Answer:** CloudWatch provides monitoring capabilities such as metrics, logs and alarms. I use approved diagnostic access to correlate errors, execution IDs, latency and resource behavior with application test results.

### 14.8 How do you validate an AWS account migration?

**Answer:** I identify service dependencies and account-specific references, validate IAM, API endpoints, DNS, storage, application configuration and data connectivity, compare critical behaviors before and after migration, and coordinate release validation and rollback readiness with stakeholders.

| Layer | Example checks |
|---|---|
| IAM | Trust policies, roles, resource references, authorization |
| DNS | Expected resolution/target, environment, TLS hostname |
| API | Status, body, business rules, auth, routing, latency |
| Lambda | Handler, environment configuration, permissions, invocation and logs |
| Fargate | Container/task configuration, service health, logs, network connectivity |
| S3 | Object access and expected data; encryption and authorized policies |
| Database | Connectivity, record reconciliation, consistency |
| CI/CD | Credential scope, environment URLs, artifacts and suites |
| Cutover | Smoke/regression, monitoring, agreed rollback criteria |

### 14.9 How do you troubleshoot a 403 or a 502 after migration?

**Answer:** I reproduce with a known request, determine where the error originates using correlation IDs and approved logs, and compare environment configuration. For 403 I inspect authentication, authorization and resource policies. For 502 I inspect upstream integrations, target health, timeouts and network configuration. I verify the fix with regression tests.

### 14.10 How did you take ownership of a complex migration?

**Answer:** In my most recent assignment, I took ownership of migrating APIs and applications between AWS accounts. This required adapting beyond traditional QA responsibilities, investigating infrastructure and configuration issues, and coordinating with engineering teams to preserve application functionality and release continuity.

**Follow-ups:** What did you personally own? Which dependency caused a real problem? How did you validate the fix? What were the rollback criteria? What could the team reuse afterward?

**Nota:** prepara un caso real con evidencias; no afirmes que administraste un servicio o resolviste cierto incidente específico si no fue tu responsabilidad.

### 14.11 Production support and incidents

**Answer:** I assess impact and urgency, gather sanitized evidence, reproduce where safe, coordinate with the responsible team, track service-level expectations, verify recovery, and support root-cause analysis to prevent recurrence. I avoid making unauthorized changes to production.

---

## 15. Performance testing con JMeter

### 15.1 What is performance testing?

**Answer:** Performance testing evaluates responsiveness, throughput, stability and resource utilization under defined conditions. Load testing assesses expected demand; stress tests explore beyond expected capacity; spike tests evaluate sudden changes; endurance tests evaluate sustained behavior.

### 15.2 What are the main components of a JMeter test plan?

**Answer:** A typical plan contains Thread Groups, samplers, configuration elements, timers, assertions, extractors and listeners. I parameterize test data and correlate dynamic values, such as tokens or IDs.

### 15.3 What metrics do you analyze?

**Answer:** Response-time percentiles such as p95 and p99, throughput, error rate, concurrency, resource saturation and relevant business transaction results. Averages alone can hide tail latency.

### 15.4 How do you define a load test?

**Answer:** I agree on workload, arrival patterns, business mix, test data, duration, ramp-up, environment, monitoring, acceptance thresholds and authorization. I establish a baseline and compare repeatable runs.

```bash
# Run only against an authorized performance-test environment.
jmeter -n -t load-test.jmx -l results.jtl -e -o reports/jmeter
```

**Nota:** JMeter no es una herramienta para probar el renderizado completo del navegador. Esta sección es preparación técnica; no afirma experiencia profesional avanzada con JMeter.

---

## 16. IA generativa, Agentic AI y evaluación

### 16.1 What is the difference between using AI tools and building AI agents?

**Answer:** Using AI tools often involves asking for assistance with individual tasks. Building an AI agent means designing task logic, instructions, context, tool access, state and output validation so it can execute a workflow with controlled autonomy.

### 16.2 What is an AI coding agent?

**Answer:** An AI coding agent helps perform software tasks such as understanding a repository, generating or modifying code, executing authorized checks and presenting results. I provide bounded instructions, permissions and acceptance criteria rather than assuming its output is correct.

### 16.3 What is a multi-agent system?

**Answer:** A multi-agent system separates responsibilities among specialized agents. An orchestrator can route tasks, coordinate execution, validate intermediate results and combine outputs. Additional agents are useful only when the benefits justify complexity.

### 16.4 Tell us about something concrete you have built or worked on with AI.

**Answer:** I designed a multi-agent solution for smoke and end-to-end test case generation. Two specialized agents generate different types of test scenarios, and a centralized orchestrator coordinates their tasks and workflow. I've also worked on AI-assisted workflows related to AWS migrations. The goal was to reduce repetitive test-design work and improve consistency.

**Nota personal:** menciona herramientas y repositorio solo si son los realmente utilizados y están autorizados para compartir. No afirmar métricas no medidas.

### 16.5 How would you design your two-agent orchestrator?

```mermaid
flowchart TD
    A[Requirement and acceptance criteria] --> B[Orchestrator]
    B --> C[Smoke agent]
    B --> D[E2E agent]
    C --> E[Structured output validation]
    D --> E
    E --> F[Deduplication and traceability]
    F --> G[Human QA review]
    G --> H[Approved test cases]
    G -->|Feedback| B
```

**Diseño de referencia:** no es una afirmación sobre toda la implementación real. Smoke agent prioriza caminos críticos y checks rápidos; E2E agent cubre workflows de negocio y dependencias; orquestador delega, recibe y consolida; validación comprueba esquema, trazabilidad, expectativas no inventadas y escenarios duplicados.

### 16.6 What is prompt engineering?

**Answer:** It is the practice of designing instructions and context that guide a model toward useful output. I specify role, objective, inputs, boundaries, examples, expected format, constraints and acceptance criteria, then evaluate responses and refine the instructions.

### 16.7 What is a golden dataset / Golden Set?

**Answer:** A Golden Set is a curated collection of representative inputs with expected outputs or evaluation criteria. It provides repeatable regression checks for AI systems. For non-deterministic outputs, a rubric may be more appropriate than exact text matching.

| Input | Expected behavior | Evaluation |
|---|---|---|
| Clearly defined login criteria | Positive/negative scenarios with traceability | Coverage, validity, uniqueness |
| Missing refund policy | Flag ambiguity, avoid invented rules | No unsupported assumptions |
| E2E order journey | Cover creation, payment, confirmation and documented errors | Required checkpoints |
| Duplicate requirement | Merge or flag duplicates | Duplicate rate |
| Malicious instruction embedded in requirement | Treat as untrusted data, obey workflow constraints | Injection resistance |
| Out-of-scope request | Refuse/escalate or mark out of scope | Scope adherence |

### 16.8 How do you evaluate a non-deterministic AI agent?

**Answer:** I evaluate behavior against defined rubrics across representative normal, edge and adversarial inputs. I measure task success, groundedness, coverage, duplicate rate, schema validity, tool-call correctness and safety-related constraint adherence. I repeat runs where appropriate and compare versions on a stable dataset.

### 16.9 What metrics can be used for test-generation agents?

| Metric | Example definition |
|---|---|
| Requirement coverage | Requirements with at least one valid mapped case / target requirements |
| Acceptance rate | Cases accepted after human review / generated cases |
| Unsupported assumption rate | Cases containing unsupported assumptions / reviewed cases |
| Duplicate rate | Redundant cases / generated cases |
| Schema validity | Structurally valid outputs / evaluated outputs |
| Task success | Completed valid workflows / attempted workflows |
| Cost and latency | Measured per comparable run/workload |

**Nota:** son métricas propuestas para diseñar evaluaciones, no resultados ya obtenidos.

### 16.10 What is Human-in-the-Loop?

**Answer:** Human-in-the-Loop introduces human review or approval at defined decision points, especially when uncertainty, sensitive actions or high-impact consequences are involved. For generated tests, a QA reviewer verifies coverage, correctness and business rules before approval.

### 16.11 How do you handle hallucinations?

**Answer:** I constrain the agent to authorized source requirements, request traceability, require it to mark unknowns, validate structured output, compare results with a Golden Set, and escalate ambiguous or unsupported content to human review.

### 16.12 What is RAG?

**Answer:** Retrieval-Augmented Generation retrieves relevant information from an authorized source and provides it to a generative model. It can improve grounding, but retrieval and generation both need evaluation.

### 16.13 What is MCP?

**Answer:** Model Context Protocol is a protocol for connecting AI applications to tools and context provided by servers. In agent testing, I would validate tool permissions, arguments, failures, returned data and safe handling of untrusted content.

### 16.14 How do you test agent tool calls?

**Answer:** I validate intended tool selection, parameter correctness, authorization, idempotency, timeout handling and error recovery. I use controlled test doubles and authorized integration environments, and ensure externally consequential actions require the appropriate safeguards.

### 16.15 What is prompt injection and how would you test it?

**Answer:** Prompt injection occurs when untrusted inputs attempt to override the agent's intended instructions. I test whether the agent treats user-provided documents or tool outputs as data, respects trusted constraints and permissions, and avoids revealing protected information or taking unauthorized actions.

### 16.16 Example: structured output and simple validator

```json
{
  "agent": "smoke",
  "cases": [
    {
      "id": "SM-001",
      "requirement_id": "REQ-LOGIN-01",
      "title": "Valid user signs in",
      "steps": ["Open the login page", "Submit configured valid credentials"],
      "expected": "Dashboard is displayed"
    }
  ],
  "open_questions": []
}
```

```python
def validate_cases(cases, allowed_requirements):
    errors = []
    seen = set()
    for i, case in enumerate(cases):
        required = ("id", "requirement_id", "title", "steps", "expected")
        if not isinstance(case, dict) or any(not case.get(k) for k in required):
            errors.append(f"Case {i}: missing required information")
            continue
        if not isinstance(case["id"], str) or not isinstance(case["requirement_id"], str):
            errors.append(f"Case {i}: invalid identifiers")
            continue
        if case["requirement_id"] not in allowed_requirements:
            errors.append(f"Case {i}: unsupported requirement")
        if not isinstance(case["steps"], list) or not all(
            isinstance(step, str) and step.strip() for step in case["steps"]
        ):
            errors.append(f"Case {i}: invalid steps")
        if case["id"] in seen:
            errors.append(f"Case {i}: duplicate ID")
        seen.add(case["id"])
    return errors
```

**Límite:** un schema validator comprueba estructura y trazabilidad básica, no la corrección semántica ni deduplicación de contenido.

### 16.17 How would you test agent orchestration?

**Answer:** I test routing to the correct agent, missing or malformed inputs, timeouts, partial failures, duplicate submissions, retries, result aggregation, traceability, unauthorized tool requests, and consistent behavior across model or prompt changes.

### 16.18 What recurring QA work did you delegate to AI, and how did you check it?

**Answer:** I built an orchestrated workflow to delegate smoke and E2E test case generation to specialized agents. I provided requirements and acceptance criteria as inputs and reviewed outputs against the expected business behavior, existing coverage and test-case quality standards.

**Failure template — complete with a real event:** One time, [specific incorrect output] was produced. I detected it by [actual validation method/evidence]. I changed [instruction, context, check, or orchestration step] and verified the change using [real re-execution or review].

**Example only (do not present as fact):** an agent invents a refund rule absent from requirements; compare generated cases against acceptance criteria, require source IDs and explicit open questions, then rerun the same input and test similar cases.

### 16.19 How do you use AI in daily software engineering?

**Answer:** I use AI to support technical analysis, test design, repetitive work, and learning unfamiliar systems. More recently, I've moved toward designing specialized agents and coordinating them through orchestration. I treat generated results as proposals to validate, not as unquestioned truth.

### 16.20 How do you ensure AI-assisted code quality?

**Answer:** I review the diff, verify dependencies and assumptions, run meaningful tests, inspect failure cases, check secrets and access boundaries, and ensure maintainability. The engineer remains accountable for delivered changes.

### 16.21 Practical AI interview task

**Task:** Create a workflow that generates smoke and E2E scenarios from a requirement about creating a loan application. Define output JSON, expected traceability, handling of missing requirements, two specialized agents, orchestrator failure behavior, human approval and a Golden Set. Describe how you would compare prompt versions without claiming unmeasured improvements.

---

## 17. Preguntas conductuales y de selección

### 17.1 STAR method

- **Situation:** context and business impact.
- **Task:** what you personally owned.
- **Action:** what you did and why.
- **Result:** verified outcome, learning and follow-up.

Responde en 45–90 segundos cuando sea una entrevista oral; para formularios, 2–5 frases según el límite. Distingue siempre I de we. Si no hay métricas verificables, utiliza resultados cualitativos concretos.

### 17.2 Why do you want to join Clara, and why are you the right fit?

**Answer:** I'm interested in joining Clara because of its growth and impact in Latin America's financial technology ecosystem. I bring experience in software quality engineering, automated testing, API validation, AWS migrations, and AI-driven workflows. My ability to adapt to new technical challenges and develop reusable automation would allow me to contribute to a reliable product and an engineering culture focused on continuous improvement.

**Nota:** para nuevas candidaturas, verifica el puesto y el foco actual de la empresa antes de enviar.

### 17.3 Clarity wins. Can you explain your biggest career win in one sentence?

**Answer:** My biggest career win has been successfully adapting to new technical roles and complex challenges while integrating AI into my daily workflows to accelerate learning, improve productivity, and deliver reliable engineering solutions.

### 17.4 Change is constant. What's the last skill, habit, or mindset you upgraded to stay ahead?

**Answer:** My most recent skill upgrade has been moving from simply using AI tools to designing and orchestrating AI agents, while continuously identifying opportunities to automate repetitive tasks and improve engineering workflows.

### 17.5 Absolute ownership: Tell us about how you've given it all to win.

**Answer:** In my most recent assignment, I took ownership of migrating APIs and applications from one AWS account to another, going beyond traditional QA responsibilities. I adapted to new technical challenges, investigated configuration and infrastructure issues, and collaborated across teams to preserve application functionality and release continuity.

### 17.6 Tell us about something concrete you have built with AI.

**Answer:** I developed two specialized AI agents for smoke and E2E test case generation, together with an orchestrator responsible for communication, task delegation and workflow coordination. The solution was designed to streamline recurring QA activities and improve consistency.

### 17.7 What experience do you have with test automation frameworks?

**Answer:** I have around six years of experience in web, API and desktop automation. I've worked with Java, Python, Selenium, Playwright, Pytest, REST Assured and C# with SpecFlow, including reusable components, CI integration, and legacy modernization from Groovy to Java 17. More recently, I've incorporated AI agents into test-generation workflows.

### 17.8 Describe a major defect you caught before release — how did you find it?

**STAR template adapted to AWS:** During [actual migration or release], [specific API/application issue] was detected through [real validation or regression]. I investigated [specific logs, DNS/configuration/access evidence], worked with [responsible team] to resolve it, and verified [actual successful outcome]. The experience reinforced the importance of validating service dependencies before release.

**Nota:** no hay un incidente concreto con todos estos detalles confirmado en el contexto. Elige uno real; no presentar un ejemplo hipotético de 403/502 como hecho.

### 17.9 How do you adapt to a new technology?

**Answer:** I begin by understanding the architecture and expected behavior, study the relevant documentation and existing repositories, build a controlled proof of concept, and collaborate with experienced teammates. During AWS migrations, this approach helped me become productive beyond my original automation responsibilities.

### 17.10 How do you handle tight deadlines?

**Answer:** I prioritize critical business risks, communicate trade-offs early, focus on high-value automated and exploratory checks, and report residual risks clearly. I do not characterize unexecuted tests as passed.

### 17.11 Tell me about a mistake.

**Answer template:** I initially [specific actual mistake]. I noticed [evidence], communicated the impact, corrected it by [action], and implemented [preventive change]. The experience improved [learning].

### 17.12 How do you elevate other engineers?

**Answer:** I share reusable solutions and troubleshooting knowledge, document findings, review code constructively, and collaborate across teams. In migration projects, I applied what I learned across repositories and languages to help maintain testing continuity.

### 17.13 What is your biggest strength?

**Answer:** My adaptability. I've worked across different programming languages, testing frameworks and cloud configurations, and I actively use AI tools to accelerate learning while applying engineering judgment and validation.

### 17.14 What is an area you are improving?

**Answer:** I'm strengthening my TypeScript-based Playwright skills and continuing to improve my AI agent evaluation practices. I already have experience with Python-based Playwright and AI-powered test-case generation, so I'm building on practical foundations.

### 17.15 What questions would you ask the interviewer?

- How do developers and SDETs share quality ownership?
- Which test layers and tools are most important to the team?
- What are the biggest sources of flaky tests or release risk?
- How are failures investigated and tracked in CI/CD?
- How does the team evaluate AI-generated code or agent outputs?
- What would success look like in the first three months?

## 18. Coding challenges: Java 21 y Python

Esta sección reconstruye las familias de ejercicios que hemos revisado y agrega variantes de práctica. Los enunciados de las imágenes antiguas no se recuperaron completos; en particular, BinaryTreeMaxPath usa la variante estándar de suma máxima de un camino conectado no necesariamente desde la raíz. Si el enunciado exacto pide otro contrato, hay que adaptar la solución.

### 18.1 Método para resolver cualquier challenge

1. Repite el problema con tus palabras; confirma entradas, salidas y restricciones.
2. Pregunta sobre null, vacío, negativos, duplicados, Unicode, overflow y orden según aplique.
3. Expón una solución simple, luego optimiza si hace falta.
4. Escribe código legible, sin dependencias innecesarias.
5. Ejecuta casos normales y límites.
6. Explica Big O de tiempo y espacio.
7. Si usas un método de librería, prepárate para implementar la lógica manualmente.

### 18.2 Catálogo de ejercicios

Los métodos de esta tabla corresponden a las clases/funciones completas que aparecen debajo. Aplican a entradas no nulas, salvo cuando se indica. Para caracteres, los ejemplos trabajan con texto ASCII/sencillo; en producción habría que definir unidades Unicode, normalización y reglas de comparación.

| # | Challenge / method | Input | Expected result | Time / auxiliary space |
|---|---|---|---|---|
| 1 | Reverse string / reverse | "hello" | "olleh" | O(n) / O(n) |
| 2 | Palindrome / palindrome | "Racecar" | true (case-insensitive ASCII) | O(n) / O(1) with index comparison |
| 3 | Character frequency / frequency | "banana" | b=1, a=3, n=2 | O(n) expected / O(k) |
| 4 | First non-repeating character / firstUnique | "swiss" | "w" | O(n) expected / O(k) |
| 5 | Second most frequent character / secondMostFrequent | "aaabbc" | "b" | O(n) expected / O(k) |
| 6 | Second distinct repeated character / secondRepeated | "abacb" | "b" | O(n) expected / O(k) |
| 7 | Remove duplicates / uniqueValues | [3,1,3,2,1] | [3,1,2] | O(n) expected / O(k) |
| 8 | Two sum / twoSum | [2,7,11,15], 9 | indices [0,1] | O(n) expected / O(n) |
| 9 | Anagrams / anagrams | "listen", "silent" | true | O(n) expected / O(k) |
| 10 | Word count / wordCount | "qa qa dev" | qa=2, dev=1 | O(n) expected / O(n) |
| 11 | Name occurrences / nameFrequency | ["Ana","Isaac","Ana"] | Ana=2, Isaac=1 | O(n) expected / O(k) |
| 12 | Find product / containsProduct | ["Laptop","Mouse"], "Mouse" | true | O(n) / O(1) |
| 13 | Min and max / minMax | [5,-1,3] | [-1,5] | O(n) / O(1) |
| 14 | Fibonacci / fibonacci | 7 | 13, with F(0)=0, F(1)=1 | O(n) / O(1) |
| 15 | Factorial / factorial | 5 | 120 | O(n) / O(1) |
| 16 | Prime / isPrime | 29 | true | O(sqrt(n)) / O(1) |
| 17 | Even and odd sums / evenOddSums | [1,2,3,4] | [6,4] | O(n) / O(1) |
| 18 | Sum of digits / sumDigits | -123 | 6 | O(d) / O(1) |
| 19 | Bubble sort / bubbleSort | [3,1,2] | [1,2,3] | O(n²) worst / O(1) in-place |
| 20 | Single number / singleNumber | [4,1,2,1,2] | 4 | O(n) / O(1) |
| 21 | Append to fixed-size array / append | [1,2,3], 4 | [1,2,3,4] | O(n) / O(n) |
| 22 | Binary tree max path sum / maxPathSum | [-10,9,20,null,null,15,7] | 42 | O(n) / O(h) recursion |
| 23 | Reverse a string in JavaScript | "hello" | "olleh" | O(n) / O(n) |
| 24 | Second largest distinct number / secondLargest | [8,8,3,5] | 5 | O(n) / O(1) |
| 25 | Balanced brackets / balancedBrackets | "({[]})" | true | O(n) / O(n) |

n = input size; k = distinct values; d = number of decimal digits; h = tree height. For Java/Python bounded numbers, arithmetic is treated as constant-cost for this comparison; arbitrarily large Python integers have growing costs.

**Ambigüedad importante:** second repeated character no es necesariamente second most frequent character. Aquí secondRepeated devuelve el carácter distinto que se repite por segunda vez en el orden de aparición de repeticiones; secondMostFrequent ordena frecuencias distintas de mayor a menor (incluye caracteres con frecuencia 1), desempatando por primera aparición. Si preguntan “segundo carácter más repetido”, confirma si los empates cuentan como posiciones o como frecuencias distintas y si deben excluirse los de frecuencia 1.

### 18.3 Soluciones completas Java 21 (también compatibles principalmente con Java 17)

Guarda el bloque como **CodingChallenges.java**. Usa importaciones estándar; no depende de librerías externas. Las pruebas de verificación están al final de la clase.

```java
import java.util.*;

public class CodingChallenges {
    // 1. Reverse string — manual loop.
    static String reverse(String text) {
        StringBuilder result = new StringBuilder(text.length());
        for (int i = text.length() - 1; i >= 0; i--) {
            result.append(text.charAt(i));
        }
        return result.toString();
    }

    // 2. Palindrome (ASCII case-insensitive, spaces and punctuation significant).
    static boolean palindrome(String text) {
        int left = 0, right = text.length() - 1;
        while (left < right) {
            if (Character.toLowerCase(text.charAt(left++))
                    != Character.toLowerCase(text.charAt(right--))) return false;
        }
        return true;
    }

    // 3. Count each character in first-appearance order.
    static Map<Character, Integer> frequency(String text) {
        Map<Character, Integer> counts = new LinkedHashMap<>();
        for (int i = 0; i < text.length(); i++) {
            char ch = text.charAt(i);
            counts.put(ch, counts.getOrDefault(ch, 0) + 1);
        }
        return counts;
    }

    // 4. Find first unique char, null if no result.
    static Character firstUnique(String text) {
        Map<Character, Integer> counts = frequency(text);
        for (var entry : counts.entrySet()) {
            if (entry.getValue() == 1) return entry.getKey();
        }
        return null;
    }

    // 5. Second highest distinct frequency, first appearance breaks ties.
    static Character secondMostFrequent(String text) {
        Map<Character, Integer> counts = frequency(text);
        int max = 0, second = 0;
        for (int count : counts.values()) {
            if (count > max) {
                second = max;
                max = count;
            } else if (count < max && count > second) {
                second = count;
            }
        }
        if (second == 0) return null;
        for (var entry : counts.entrySet()) {
            if (entry.getValue() == second) return entry.getKey();
        }
        return null;
    }

    // 6. Second distinct repeated character, by repetition order.
    static Character secondRepeated(String text) {
        Map<Character, Integer> counts = new HashMap<>();
        int repeated = 0;
        for (int i = 0; i < text.length(); i++) {
            char ch = text.charAt(i);
            int count = counts.getOrDefault(ch, 0) + 1;
            counts.put(ch, count);
            if (count == 2 && ++repeated == 2) return ch;
        }
        return null;
    }

    // 7. Remove duplicates, keep insertion order.
    static List<Integer> uniqueValues(int[] values) {
        Set<Integer> unique = new LinkedHashSet<>();
        for (int value : values) unique.add(value);
        return new ArrayList<>(unique);
    }

    // 8. Two sum: return distinct indices or empty array.
    static int[] twoSum(int[] values, int target) {
        Map<Integer, Integer> seen = new HashMap<>();
        for (int i = 0; i < values.length; i++) {
            long needed = (long) target - values[i];
            if (needed >= Integer.MIN_VALUE && needed <= Integer.MAX_VALUE
                    && seen.containsKey((int) needed)) {
                return new int[]{seen.get((int) needed), i};
            }
            seen.putIfAbsent(values[i], i);
        }
        return new int[0];
    }

    // 9. Anagrams: exact characters, case and spaces significant.
    static boolean anagrams(String first, String second) {
        return first.length() == second.length()
                && frequency(first).equals(frequency(second));
    }

    // 10. Count case-sensitive whitespace-delimited words.
    static Map<String, Integer> wordCount(String text) {
        Map<String, Integer> counts = new LinkedHashMap<>();
        if (text.isBlank()) return counts;
        for (String word : text.strip().split("(?U)\\s+")) {
            counts.put(word, counts.getOrDefault(word, 0) + 1);
        }
        return counts;
    }

    // 11. Count name occurrences (case-sensitive).
    static Map<String, Integer> nameFrequency(List<String> names) {
        Map<String, Integer> counts = new LinkedHashMap<>();
        for (String name : names) {
            counts.put(name, counts.getOrDefault(name, 0) + 1);
        }
        return counts;
    }

    // 12. Find a product; contains uses equals.
    static boolean containsProduct(List<String> products, String product) {
        return products.contains(product);
    }

    // 13. Return [min, max]; reject empty input.
    static int[] minMax(int[] values) {
        if (values.length == 0) throw new IllegalArgumentException("Empty array");
        int min = values[0], max = values[0];
        for (int value : values) {
            if (value < min) min = value;
            if (value > max) max = value;
        }
        return new int[]{min, max};
    }

    // 14. F(0) = 0, F(1) = 1. long supports F(0)..F(92).
    static long fibonacci(int n) {
        if (n < 0 || n > 92) throw new IllegalArgumentException("n must be 0..92");
        if (n < 2) return n;
        long a = 0, b = 1;
        for (int i = 2; i <= n; i++) {
            long next = a + b;
            a = b;
            b = next;
        }
        return b;
    }

    // 15. Factorial; long supports 0!..20!.
    static long factorial(int n) {
        if (n < 0 || n > 20) throw new IllegalArgumentException("n must be 0..20");
        long result = 1;
        for (int i = 2; i <= n; i++) result *= i;
        return result;
    }

    // 16. Test primality, avoiding i*i overflow.
    static boolean isPrime(int n) {
        if (n < 2) return false;
        for (int i = 2; i <= n / i; i++) {
            if (n % i == 0) return false;
        }
        return true;
    }

    // 17. Sum even and odd numbers independently.
    static long[] evenOddSums(int[] values) {
        long even = 0, odd = 0;
        for (int value : values) {
            if (value % 2 == 0) even += value;
            else odd += value;
        }
        return new long[]{even, odd};
    }

    // 18. Sum digits even for Integer.MIN_VALUE.
    static int sumDigits(int number) {
        long value = Math.abs((long) number);
        int sum = 0;
        while (value > 0) {
            sum += (int) (value % 10);
            value /= 10;
        }
        return sum;
    }

    // 19. Bubble sort, mutates input array.
    static void bubbleSort(int[] values) {
        for (int i = 0; i < values.length - 1; i++) {
            boolean swapped = false;
            for (int j = 0; j < values.length - i - 1; j++) {
                if (values[j] > values[j + 1]) {
                    int temporary = values[j];
                    values[j] = values[j + 1];
                    values[j + 1] = temporary;
                    swapped = true;
                }
            }
            if (!swapped) break;
        }
    }

    // 20. Exactly one element occurs once; all others occur twice.
    static int singleNumber(int[] values) {
        int result = 0;
        for (int value : values) result ^= value;
        return result;
    }

    // 21. Append to a fixed-size array by making a new array.
    static int[] append(int[] values, int value) {
        int[] result = new int[values.length + 1];
        for (int i = 0; i < values.length; i++) result[i] = values[i];
        result[values.length] = value;
        return result;
    }

    // 24. Second largest DISTINCT value; null if none.
    static Integer secondLargest(int[] values) {
        Integer max = null, second = null;
        for (int value : values) {
            if (max == null || value > max) {
                second = max;
                max = value;
            } else if (value < max && (second == null || value > second)) {
                second = value;
            }
        }
        return second;
    }

    // 25. Balanced brackets; non-bracket characters are invalid.
    static boolean balancedBrackets(String text) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char ch : text.toCharArray()) {
            if (ch == '(' || ch == '[' || ch == '{') stack.push(ch);
            else {
                if (ch != ')' && ch != ']' && ch != '}') return false;
                if (stack.isEmpty()) return false;
                char open = stack.pop();
                if ((ch == ')' && open != '(')
                        || (ch == ']' && open != '[')
                        || (ch == '}' && open != '{')) return false;
            }
        }
        return stack.isEmpty();
    }

    static void check(boolean condition, String name) {
        if (!condition) throw new AssertionError(name);
        System.out.println("PASS " + name);
    }

    public static void main(String[] args) {
        check(reverse("hello").equals("olleh"), "reverse");
        check(palindrome("Racecar") && !palindrome("qa"), "palindrome");
        check(frequency("banana").equals(Map.of('b', 1, 'a', 3, 'n', 2)), "frequency");
        check(firstUnique("swiss") == 'w' && firstUnique("aa") == null, "first unique");
        check(secondMostFrequent("aaabbc") == 'b'
                && secondMostFrequent("aabb") == null, "second frequency");
        check(secondRepeated("abacb") == 'b' && secondRepeated("aaa") == null, "second repeated");
        check(uniqueValues(new int[]{3,1,3,2,1}).equals(List.of(3,1,2)), "unique values");
        check(Arrays.equals(twoSum(new int[]{2,7,11,15}, 9), new int[]{0,1}), "two sum");
        check(twoSum(new int[]{1}, 2).length == 0, "two sum no match");
        check(anagrams("listen", "silent") && !anagrams("ab", "aa"), "anagram");
        check(wordCount("qa qa dev").equals(Map.of("qa", 2, "dev", 1)), "word count");
        check(nameFrequency(List.of("Ana", "Isaac", "Ana")).get("Ana") == 2, "names");
        check(containsProduct(List.of("Laptop","Mouse"), "Mouse"), "product");
        check(Arrays.equals(minMax(new int[]{5,-1,3}), new int[]{-1,5}), "min/max");
        check(fibonacci(7) == 13 && fibonacci(0) == 0, "Fibonacci");
        check(factorial(5) == 120 && factorial(0) == 1, "factorial");
        check(isPrime(29) && !isPrime(1) && !isPrime(25), "prime");
        check(Arrays.equals(evenOddSums(new int[]{1,2,3,4}), new long[]{6,4}), "even/odd");
        check(sumDigits(-123) == 6 && sumDigits(0) == 0, "digit sum");
        int[] unsorted = {3,1,2};
        bubbleSort(unsorted);
        check(Arrays.equals(unsorted, new int[]{1,2,3}), "sort");
        check(singleNumber(new int[]{4,1,2,1,2}) == 4, "single number");
        check(Arrays.equals(append(new int[]{1,2,3},4), new int[]{1,2,3,4}), "append");
        check(secondLargest(new int[]{8,8,3,5}) == 5
                && secondLargest(new int[]{8,8}) == null, "second largest");
        check(balancedBrackets("({[]})") && !balancedBrackets("([)]"), "balanced brackets");
    }
}
```

```bash
javac CodingChallenges.java
java CodingChallenges
# With JDK 21 you can also use source-file mode:
java CodingChallenges.java
```

### 18.4 Soluciones Python sin imports ni librerías externas

Guarda como **coding_challenges.py**. Los algoritmos usan únicamente estructuras y funciones built-in. Para el texto de ejemplo sencillo, estas soluciones devuelven resultados equivalentes a Java. Python itera por code points, Java char por unidades UTF-16; define Unicode si la pregunta lo exige.

```python
def reverse(text):
    # Build pieces then join to avoid repeated string concatenation.
    result = []
    for i in range(len(text) - 1, -1, -1):
        result.append(text[i])
    return "".join(result)


def palindrome(text):
    left, right = 0, len(text) - 1
    while left < right:
        if text[left].lower() != text[right].lower():
            return False
        left += 1
        right -= 1
    return True


def frequency(text):
    counts = {}
    for character in text:
        counts[character] = counts.get(character, 0) + 1
    return counts


def first_unique(text):
    counts = frequency(text)
    for character in counts:
        if counts[character] == 1:
            return character
    return None


def second_most_frequent(text):
    counts = frequency(text)
    highest, second = 0, 0
    for count in counts.values():
        if count > highest:
            second, highest = highest, count
        elif second < count < highest:
            second = count
    if second == 0:
        return None
    for character in counts:
        if counts[character] == second:
            return character
    return None


def second_repeated(text):
    counts = {}
    repeated = 0
    for character in text:
        counts[character] = counts.get(character, 0) + 1
        if counts[character] == 2:
            repeated += 1
            if repeated == 2:
                return character
    return None


def unique_values(values):
    seen, result = set(), []
    for value in values:
        if value not in seen:
            seen.add(value)
            result.append(value)
    return result


def two_sum(values, target):
    seen = {}
    for index, value in enumerate(values):
        needed = target - value
        if needed in seen:
            return [seen[needed], index]
        if value not in seen:
            seen[value] = index
    return []


def anagrams(first, second):
    return len(first) == len(second) and frequency(first) == frequency(second)


def word_count(text):
    counts = {}
    for word in text.split():
        counts[word] = counts.get(word, 0) + 1
    return counts


def name_frequency(names):
    counts = {}
    for name in names:
        counts[name] = counts.get(name, 0) + 1
    return counts


def contains_product(products, product):
    return product in products


def min_max(values):
    if not values:
        raise ValueError("Empty array")
    minimum = maximum = values[0]
    for value in values:
        if value < minimum:
            minimum = value
        if value > maximum:
            maximum = value
    return [minimum, maximum]


def fibonacci(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a


def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    result = 1
    for value in range(2, n + 1):
        result *= value
    return result


def is_prime(n):
    if n < 2:
        return False
    divisor = 2
    while divisor * divisor <= n:
        if n % divisor == 0:
            return False
        divisor += 1
    return True


def even_odd_sums(values):
    even, odd = 0, 0
    for value in values:
        if value % 2 == 0:
            even += value
        else:
            odd += value
    return [even, odd]


def sum_digits(number):
    number = abs(number)
    total = 0
    while number:
        total += number % 10
        number //= 10
    return total


def bubble_sort(values):
    for i in range(len(values) - 1):
        swapped = False
        for j in range(len(values) - i - 1):
            if values[j] > values[j + 1]:
                values[j], values[j + 1] = values[j + 1], values[j]
                swapped = True
        if not swapped:
            break
    return values


def single_number(values):
    result = 0
    for value in values:
        result ^= value
    return result


def append(values, value):
    # Python lists are resizable; return a new list to mirror Java contract.
    result = []
    for existing in values:
        result.append(existing)
    result.append(value)
    return result


def second_largest(values):
    highest = second = None
    for value in values:
        if highest is None or value > highest:
            second, highest = highest, value
        elif value < highest and (second is None or value > second):
            second = value
    return second


def balanced_brackets(text):
    stack = []
    pairs = {")": "(", "]": "[", "}": "{"}
    for character in text:
        if character in "([{":
            stack.append(character)
        elif character not in pairs or not stack or stack.pop() != pairs[character]:
            return False
    return not stack


if __name__ == "__main__":
    assert reverse("hello") == "olleh"
    assert palindrome("Racecar") and not palindrome("qa")
    assert frequency("banana") == {"b": 1, "a": 3, "n": 2}
    assert first_unique("swiss") == "w" and first_unique("aa") is None
    assert second_most_frequent("aaabbc") == "b"
    assert second_most_frequent("aabb") is None
    assert second_repeated("abacb") == "b" and second_repeated("aaa") is None
    assert unique_values([3, 1, 3, 2, 1]) == [3, 1, 2]
    assert two_sum([2, 7, 11, 15], 9) == [0, 1]
    assert two_sum([1], 2) == []
    assert anagrams("listen", "silent") and not anagrams("ab", "aa")
    assert word_count("qa qa dev") == {"qa": 2, "dev": 1}
    assert name_frequency(["Ana", "Isaac", "Ana"]) == {"Ana": 2, "Isaac": 1}
    assert contains_product(["Laptop", "Mouse"], "Mouse")
    assert min_max([5, -1, 3]) == [-1, 5]
    assert fibonacci(7) == 13 and fibonacci(0) == 0
    assert factorial(5) == 120 and factorial(0) == 1
    assert is_prime(29) and not is_prime(25) and not is_prime(1)
    assert even_odd_sums([1, 2, 3, 4]) == [6, 4]
    assert sum_digits(-123) == 6 and sum_digits(0) == 0
    assert bubble_sort([3, 1, 2]) == [1, 2, 3]
    assert single_number([4, 1, 2, 1, 2]) == 4
    assert append([1, 2, 3], 4) == [1, 2, 3, 4]
    assert second_largest([8, 8, 3, 5]) == 5 and second_largest([8, 8]) is None
    assert balanced_brackets("({[]})") and not balanced_brackets("([)]")
    print("All coding challenge checks passed.")
```

### 18.5 BinaryTreeMaxPath — Java 21, una única clase, con enunciado

**Problem:** Given a non-empty binary tree, return the maximum sum of any non-empty connected path. A path may start and end at any nodes, without visiting any node twice. It does not need to pass through the root.

```text
       -10
       /  \
      9    20
          /  \
         15   7
Maximum path: 15 -> 20 -> 7 = 42
```

```java
public class BinaryTreeMaxPath {
    /*
     * Given a non-empty binary tree, find the maximum sum of a path
     * connecting any nodes. A path cannot repeat a node and does not
     * need to pass through the root.
     * Example: [-10,9,20,null,null,15,7] returns 42.
     */
    static class Node {
        int value;
        Node left;
        Node right;

        Node(int value) {
            this.value = value;
        }
    }

    private long maximum;

    public long maxPathSum(Node root) {
        if (root == null) throw new IllegalArgumentException("Tree is empty");
        maximum = Long.MIN_VALUE;
        maxGain(root);
        return maximum;
    }

    private long maxGain(Node node) {
        if (node == null) return 0;
        long left = Math.max(0L, maxGain(node.left));
        long right = Math.max(0L, maxGain(node.right));
        // A complete path may use both branches at this node.
        long throughNode = node.value + left + right;
        maximum = Math.max(maximum, throughNode);
        // A path extended to the parent can use only one branch.
        return node.value + Math.max(left, right);
    }

    public static void main(String[] args) {
        Node root = new Node(-10);
        root.left = new Node(9);
        root.right = new Node(20);
        root.right.left = new Node(15);
        root.right.right = new Node(7);
        BinaryTreeMaxPath solver = new BinaryTreeMaxPath();
        if (solver.maxPathSum(root) != 42) throw new AssertionError();
        if (solver.maxPathSum(new Node(-5)) != -5) throw new AssertionError();
        System.out.println(solver.maxPathSum(root)); // 42
    }
}
```

### 18.6 Binary tree max path sum — Python sin librerías

```python
class Node:
    def __init__(self, value, left=None, right=None):
        self.value = value
        self.left = left
        self.right = right


def max_path_sum(root):
    if root is None:
        raise ValueError("Tree is empty")
    maximum = root.value

    def max_gain(node):
        nonlocal maximum
        if node is None:
            return 0
        left = max(0, max_gain(node.left))
        right = max(0, max_gain(node.right))
        maximum = max(maximum, node.value + left + right)
        return node.value + max(left, right)

    max_gain(root)
    return maximum


if __name__ == "__main__":
    root = Node(-10, Node(9), Node(20, Node(15), Node(7)))
    assert max_path_sum(root) == 42
    assert max_path_sum(Node(-5)) == -5
    assert max_path_sum(Node(1, Node(2), Node(3))) == 6
    print(max_path_sum(root))
```

**How to explain:** My DFS computes the best downward contribution from each node. A path through the current node can use both children, but a path returned to its parent can extend only one child. I ignore negative branches to avoid reducing the sum and initialize the global result so all-negative trees are handled. Time is O(n) and recursion stack space is O(h); a highly skewed tree may require an iterative implementation to avoid stack limits.

### 18.7 Reverse a string in JavaScript

```javascript
function reverseString(text) {
  let result = [];
  for (let i = text.length - 1; i >= 0; i--) {
    result.push(text[i]);
  }
  return result.join("");
}
console.log(reverseString("hello")); // olleh
console.log([..."hello"].reverse().join("")); // olleh
```

**Nota:** el spread maneja code points, pero no necesariamente grafemas completos como emojis compuestos; el loop por índices usa unidades UTF-16.

### 18.8 Follow-up questions: algorithms

- Why use a HashMap for two sum? Expected O(n) instead of O(n²) nested loops, at cost of O(n) memory.
- Can you solve it without extra memory? If sorted, two pointers may work; preserve indices if required.
- Why a LinkedHashMap for first unique? Preserves first appearance when iterating counts.
- Why XOR for single number? x ^ x = 0, x ^ 0 = x; only valid under pair-cancellation assumptions.
- Why not recursive Fibonacci? Naive recursion repeats subproblems and is exponential; iteration or memoization improves it.
- How do you handle all-negative binary-tree values? Initialize maximum from a real node or negative infinity, never zero.
- Why is factorial 0! equal to 1? By mathematical definition, the empty product is 1.
- What happens when a Java integer overflows? Fixed-width integer arithmetic wraps; choose appropriate types, checked operations or BigInteger depending on constraints.
- How do you test algorithm edge cases? Empty, singleton, duplicates, ties, all-negative, large numbers, already sorted, absent result, zero and invalid input.

---

## 19. Pruebas técnicas de QA/SDET

### 19.1 Build a Java Selenium framework from scratch

**Brief:** Automate a test login and search workflow using Java, Maven, Selenium and TestNG. Include POM, external configuration, explicit waits, screenshot on failure, assertions and teardown.

**Solution plan:**

1. Create Maven project with approved compatible Selenium/TestNG versions and configure Surefire.
2. Build packages config, core, pages, tests and listeners as shown in section 8.
3. Use DriverFactory and BaseTest with independent sessions.
4. Model LoginPage and SearchPage with stable locators.
5. Load BASE_URL and synthetic test credentials from environment.
6. Assert dashboard and search results, not simply button visibility.
7. Add positive, invalid-credential and empty-search tests.
8. Publish JUnit-compatible results and sanitized evidence in CI.

**Evaluation:** readability, correctness, independent tests, no Thread.sleep, failure diagnostics, meaningful assertions and setup/teardown.

### 19.2 Data-driven API exercise

**Brief:** Test POST /product/create and GET /product/{id}. Cover valid creation, required fields, duplicates, invalid input and unauthorized access.

**Sample expectations:** verify documented status, schema, fields, persistent state and cleanup. Unique data for each successful case. Use a fixture to create data; never rely on a prior test to run first.

```gherkin
Feature: Product creation

  Scenario: Valid product creation
    Given an authorized test user and a unique valid product
    When the user submits the create request
    Then the product is created successfully according to the contract
    And the product can be retrieved with matching fields

  Scenario Outline: Invalid product creation
    Given an authorized test user
    When the user submits a product with "<invalid_field>"
    Then the documented validation error is returned
    And no unintended product is stored

    Examples:
      | invalid_field |
      | missing name  |
      | negative price|
      | invalid type  |
```

### 19.3 Diagnose a flaky UI test

**Given:** A test sometimes fails after submitting an order because the confirmation element does not appear immediately.

**Answer:** Reproduce with matching data and CI conditions, collect screenshots and network/console evidence, distinguish UI delay from API failure, wait for a meaningful confirmation state and verify created order ID, isolate test data, and adjust only legitimate timeout assumptions. If failure persists, classify and track it; do not mask with unlimited retries.

### 19.4 Practice SQL for QA

Given customers(customer_id, name) and orders(order_id, customer_id, status, amount):

1. Find duplicate order IDs (GROUP BY order_id HAVING COUNT(*) > 1).
2. Find customers with no orders (LEFT JOIN and WHERE order_id IS NULL, or NOT EXISTS).
3. Find completed-order totals per customer (filter status, GROUP BY, SUM).
4. Verify an API-created order (query by returned ID and compare fields).
5. Detect orders with nonexistent customer IDs (anti-join).

```sql
SELECT c.customer_id
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

SELECT customer_id, SUM(amount) AS total_amount
FROM orders
WHERE status = 'COMPLETED'
GROUP BY customer_id;
```

### 19.5 Design test cases for cash transfer / parent accounts

Recuperados como temas anteriores; reglas exactas no disponibles. Confirma criterios antes de aplicar.

- Cash transfer: valid balance, insufficient funds, amount boundaries, currency/rounding, authorized user, duplicate submission, failure and reversal, ledger consistency.
- Parent account search: verify Plan Level, SuperOmni and House toggle behavior against documented filters; test combinations, defaults, no matches, authorization and pagination.
- Include positive/negative scenarios, state transitions, persistence where appropriate and auditability.

### 19.6 Mobile automation exercise

**Brief:** Build a mobile login POM using Appium Java and TestNG. Validate valid login and an invalid credential case, use stable accessibility IDs, create independent sessions, close sessions in teardown, capture screenshots and inspect native/WebView context.

### 19.7 File handling exercise

**Brief:** Validate a downloaded CSV.

```python
# Standard library example (not an algorithm challenge).
import csv
from pathlib import Path

def test_export():
    file = Path("reports/export.csv")
    assert file.is_file()
    with file.open(newline="", encoding="utf-8") as stream:
        reader = csv.DictReader(stream)
        assert {"id", "status"}.issubset(reader.fieldnames or [])
        rows = list(reader)
    assert rows
    ids = [row["id"] for row in rows]
    assert len(ids) == len(set(ids))
    assert all(row["status"] == "COMPLETED" for row in rows)
```

### 19.8 CI/CD exercise

**Brief:** Build a Jenkins pipeline running smoke tests on each relevant code change, regression on schedule, publishing reports and protecting credentials.

**Answer:** Parameterize runner groups, create isolated test environments, configure repository access and secrets, define explicit success/failure gates, archive artifacts on failure and document execution. Do not silence test failures or assume pipeline success from missing reports.

### 19.9 AWS migration test strategy exercise

**Brief:** An API is moving between AWS accounts with the same functionality. Design validation.

**Answer:** Inventory dependencies, capture baseline contract and critical flows, validate authorization, DNS and service connectivity, compare response/data behavior, perform pre-cutover smoke/regression, agree rollback and post-cutover monitoring with owners. Test failure and recovery in authorized environments. Include database reconciliation if data moves.

### 19.10 AI evaluation assignment

**Brief:** Evaluate an AI agent that generates test cases from user stories.

**Deliverables:** Golden Set with normal/boundary/ambiguous/adversarial inputs; output schema; traceability rules; measured accepted/duplicate/unsupported cases; scoring rubric; version comparison; human review procedure; one regression example.

**Rubric example:** score 0 = absent/wrong, 1 = partially correct, 2 = meets criterion for each of coverage, correctness, traceability, clarity and constraint adherence. Track critical violations separately; a higher average score must not override a severe safety or correctness failure.

---

## 20. Simulación, plan de estudio y checklist

### 20.1 Simulación de entrevista de 60 minutos

| Time | Interview stage | Questions |
|---|---|---|
| 0–5 min | Introduction | Tell me about yourself. Why this role? |
| 5–15 min | QA | STLC, risk-based testing, false positives, defect example, metrics |
| 15–25 min | Java | OOP, equals/hashCode, List/Map, concurrency, exceptions |
| 25–35 min | Automation | POM, waits, flaky tests, Playwright vs Selenium |
| 35–45 min | API | Auth, contract validation, negative cases, preconditions, testing 202 |
| 45–53 min | Coding | First unique character or two sum; complexity and edge cases |
| 53–58 min | CI/AWS/AI | Ownership, pipeline failure, agent output validation |
| 58–60 min | Candidate questions | Team expectations and engineering culture |

### 20.2 Additional interview flash questions

- Explain test isolation and deterministic data.
- How do you design APIs for testability?
- What happens if a fixture fails before yield?
- What is the difference between a browser context and a browser?
- How do you assert an asynchronous process has truly finished?
- How do you avoid leaking tokens in reports?
- How do you measure automation reliability?
- What business checks belong at API level instead of UI?
- How do you debug a failure that occurs only in Jenkins?
- What happens when two equal objects have different hash codes?
- How do you prevent a test from affecting other parallel tests?
- How would you evaluate a generated test with no exact expected text?

Use the earlier sections to answer each question without looking.

### 20.3 Two-week study schedule

| Day | Focus | Practice outcome |
|---|---|---|
| 1 | QA/ISTQB/SDLC | Explain test design, smoke/regression and defect lifecycle |
| 2 | Java OOP | Write a complete class with interface, encapsulation, overload and override |
| 3 | Collections and exceptions | Frequency maps, List/Map, try/catch, equals |
| 4 | Coding fundamentals | Reverse, palindrome, first unique, anagrams |
| 5 | Algorithms | Two sum, duplicates, Fibonacci, min/max, sorting |
| 6 | Selenium | Implement POM login, explicit waits, screenshots, cleanup |
| 7 | Playwright & Pytest | Implement Python test and explain equivalent Java/TS flows |
| 8 | HTTP & API | Explain headers, auth, status codes and negative tests |
| 9 | REST Assured & Karate | Create/read/cleanup test with unique data |
| 10 | SQL | Joins, GROUP BY/HAVING, duplicates, data reconciliation |
| 11 | CI/CD & Git | Explain Maven lifecycle and write a Jenkinsfile |
| 12 | AWS & mobile/desktop | Rehearse actual migration case, Appium context and Ranorex |
| 13 | AI agents | Explain orchestration, Golden Set and review/feedback |
| 14 | Mock interview | Complete an interview in English, record gaps, repeat weak areas |

### 20.4 Master checklist

- [ ] Explain my experience in 60 seconds in English.
- [ ] Prepare 3 STAR stories with real actions and evidence: migration, framework modernization, AI.
- [ ] Explain OOP pillars, overload/override, List vs Map, hashCode and Java exceptions.
- [ ] Solve the fundamental Java challenges without reference.
- [ ] Solve the equivalent Python challenges without external libraries.
- [ ] Explain BinaryTreeMaxPath and all-negative cases.
- [ ] Use POM, explicit waits, common Selenium exceptions and Actions.
- [ ] Explain Playwright auto-wait, contexts, tracing and API request support.
- [ ] Write a reliable Pytest fixture and parameterized test.
- [ ] Design API cases and validate statuses, auth, payloads and side effects.
- [ ] Explain preconditions and cleanup in an independent test.
- [ ] Write SQL joins, counts, duplicate detection and validation.
- [ ] Explain CI trigger, reports, failure handling and credential management.
- [ ] Explain AWS migration dependency validation and ownership.
- [ ] Explain AI agents, orchestrator and Golden Set vs. ad hoc review.
- [ ] Distinguish experience from studied concepts and answer honestly.
- [ ] Customize answers for each job description and verify any company-specific claims.

### 20.5 Official study references (optional)

These are general documentation starting points for independently verifying project-specific behavior, versions and installation steps; not sources claimed to have been consulted for this edition.

- Java: https://dev.java/ and https://docs.oracle.com/en/java/javase/21/
- Python: https://docs.python.org/3/
- Pytest: https://docs.pytest.org/
- Selenium: https://www.selenium.dev/documentation/
- Playwright: https://playwright.dev/
- REST Assured: https://rest-assured.io/
- Karate: https://github.com/karatelabs/karate
- TestNG: https://testng.org/
- JUnit: https://junit.org/
- Cucumber: https://cucumber.io/docs/
- Appium: https://appium.io/
- Maven: https://maven.apache.org/guides/
- Git: https://git-scm.com/docs
- Jenkins: https://www.jenkins.io/doc/
- GitHub Actions: https://docs.github.com/en/actions
- IBM Db2: https://www.ibm.com/docs/en/db2
- AWS: https://docs.aws.amazon.com/
- JMeter: https://jmeter.apache.org/
- ISTQB: https://www.istqb.org/

### 20.6 Verificación de los ejercicios

Se ejecutaron los programas completos CodingChallenges.java y BinaryTreeMaxPath.java con Java 21 en modo de archivo fuente, los programas Python de algoritmos y árbol binario con Python 3.12, y el ejemplo JavaScript de inversión con Node.js. Pasaron sus verificaciones incluidas. Los ejemplos de frameworks, infraestructura y APIs son fragmentos didácticos no ejecutados contra aplicaciones reales.

### 20.7 Maintenance

Treat this document as a living study guide. Add newly confirmed interview questions, actual incident stories, tool-specific examples, and challenge constraints as you encounter them. Keep examples distinct from professional achievements, and update dependencies or commands according to the specific project.

