# Análisis de Patrones de Diseño GoF en Spring Framework

**Nombre:** Diego Armando Marquez Rigaud
**Código:** [completar código de estudiante]
**Curso:** Patrones de Diseño de Software
**Unidad:** 1 — Fundamentos de Patrones de Diseño y Buenas Prácticas
**Fecha:** 25 de agosto de 2026

---

## Introducción

El presente documento analiza el uso de patrones de diseño GoF (Gang of Four) dentro del
código fuente de Spring Framework, uno de los frameworks Java más utilizados en el desarrollo
de aplicaciones empresariales. Spring Boot, construido sobre Spring Framework, resuelve
problemas recurrentes de configuración, gestión del ciclo de vida de objetos y acceso a
recursos externos mediante un conjunto de abstracciones cuidadosamente diseñadas. El objetivo
de este análisis es identificar, en el código fuente real del framework, tres patrones GoF de
categorías distintas — Creacional, Estructural y de Comportamiento —, describir el problema
concreto que cada uno resuelve dentro del contenedor de inversión de control (IoC) y del
soporte de acceso a datos de Spring, y conectar cada patrón con el principio SOLID que refuerza
en ese contexto. El análisis se apoya en fragmentos de código extraídos del repositorio oficial
de Spring Framework, disponibles en la carpeta `evidencia/` de este mismo repositorio.

---

## Análisis de Patrón 1 — Singleton (Creacional)

El patrón Singleton pertenece a la categoría Creacional y tiene como propósito garantizar que
una clase tenga una única instancia accesible desde un punto de acceso global, evitando la
creación repetida de objetos costosos de instanciar o que deben compartir estado.

En Spring Framework este patrón aparece en la clase
`org.springframework.beans.factory.support.DefaultSingletonBeanRegistry`, ubicada en el módulo
`spring-beans`, de la cual hereda `DefaultListableBeanFactory`, la implementación por defecto
del contenedor IoC. Esta clase mantiene un mapa interno (`singletonObjects`) que asocia cada
nombre de bean con su instancia ya creada.

El problema que resuelve en este contexto es evitar que, cada vez que una parte de la
aplicación solicita un bean mediante `getBean("nombre")`, se cree una nueva instancia desde
cero, lo que sería costoso (por ejemplo, si el bean encapsula un pool de conexiones o un
cliente HTTP) y además rompería la consistencia del estado compartido entre componentes. A
diferencia del Singleton clásico de GoF, que usa un campo estático y un constructor privado
para forzar una única instancia por JVM, Spring implementa un "Singleton por contenedor": la
unicidad de la instancia se garantiza por `beanName` dentro de un `ApplicationContext`
concreto, no por JVM. Esto le da al framework la flexibilidad de tener múltiples contextos
(por ejemplo, en pruebas) sin que compartan estado entre sí.

Como evidencia (ver `evidencia/evidencia-patrones.md`, sección 1), el método
`getSingleton(String, ObjectFactory<?>)` primero busca la instancia en el mapa
`singletonObjects`; solo si no existe, invoca la fábrica (`singletonFactory.getObject()`) para
crearla y la registra para reutilización futura. Toda la lógica está sincronizada para
garantizar thread-safety en entornos concurrentes.

Este patrón refuerza principalmente el principio de **Responsabilidad Única (SRP)**: la
responsabilidad de controlar el ciclo de vida y la unicidad de los beans queda centralizada en
el registro (`DefaultSingletonBeanRegistry`), separada de la lógica de negocio de las clases
que se registran como beans, que no necesitan preocuparse por cómo ni cuántas veces son
instanciadas.

---

## Análisis de Patrón 2 — Facade (Estructural)

El patrón Facade pertenece a la categoría Estructural y su propósito es proporcionar una
interfaz simplificada y unificada a un subsistema complejo, ocultando los detalles de
coordinación entre sus componentes internos.

En Spring Framework este patrón se observa claramente en la clase
`org.springframework.jdbc.core.JdbcTemplate`, del módulo `spring-jdbc`. Esta clase expone
métodos como `queryForObject`, `update` o `execute`, que internamente coordinan la obtención de
una `Connection` desde el `DataSource`, la creación de un `PreparedStatement`, la ejecución de
la sentencia SQL, el mapeo del `ResultSet` a objetos Java y, finalmente, el cierre ordenado de
todos los recursos JDBC, incluso ante excepciones.

El problema específico que resuelve es la enorme cantidad de código repetitivo (boilerplate)
que la API JDBC estándar exige para cada operación: abrir conexión, manejar
`try/catch/finally` para cerrar recursos en el orden correcto, y traducir `SQLException`
(excepción verificada) a un tipo de excepción manejable. Sin esta fachada, cada desarrollador
que use JDBC directamente tendría que reimplementar ese manejo de recursos y de errores en
cada punto de acceso a datos, con alto riesgo de fugas de conexiones o de tratamiento
inconsistente de errores. `JdbcTemplate` resuelve esto mejor que una alternativa directa
porque centraliza esa complejidad una sola vez, exponiendo al desarrollador una API de alto
nivel enfocada solo en la sentencia SQL y el mapeo de resultados.

Como evidencia (ver `evidencia/evidencia-patrones.md`, sección 2), el método
`queryForObject(String sql, RowMapper<T> rowMapper, Object... args)` delega en `query(...)`,
que a su vez orquesta todo el ciclo JDBC internamente, devolviendo al llamador únicamente el
resultado ya mapeado.

Este patrón refuerza el principio de **Responsabilidad Única (SRP)** y, en menor medida, el de
**Inversión de Dependencias (DIP)**: las clases de acceso a datos (repositorios) dependen de la
abstracción `JdbcTemplate`/`JdbcOperations` en lugar de manejar directamente los detalles de
bajo nivel de `java.sql`, lo que separa la responsabilidad de "orquestar JDBC" de la
responsabilidad de "definir qué consulta ejecutar".

---

## Análisis de Patrón 3 — Template Method (Comportamiento)

El patrón Template Method pertenece a la categoría de Comportamiento y consiste en definir en
una clase (o método) el esqueleto invariable de un algoritmo, delegando a subclases o a
colaboradores inyectados los pasos que sí pueden variar.

En Spring Framework este patrón se encuentra, nuevamente, dentro de
`org.springframework.jdbc.core.JdbcTemplate` (módulo `spring-jdbc`), en particular en el método
`execute(StatementCallback<T> action)`. El esqueleto fijo del algoritmo —obtener la conexión,
crear el `Statement`, aplicar configuraciones, manejar advertencias SQL, traducir excepciones y
liberar la conexión— siempre se ejecuta en el mismo orden. El paso variable, es decir, qué
operación concreta se realiza con el `Statement`, se delega al parámetro `action`, una
implementación de la interfaz funcional `StatementCallback`.

El problema que resuelve es evitar que cada operación JDBC distinta (una consulta, una
actualización, una llamada a procedimiento almacenado) tenga que reimplementar el manejo de
recursos y errores, que es idéntico en todos los casos. Solo cambia "qué se hace" con el
`Statement` ya preparado. Frente a la alternativa de duplicar ese manejo de recursos en cada
método público de la clase, el Template Method permite escribirlo una única vez.

Es importante notar que Spring usa una variante moderna de este patrón: en lugar de que las
subclases sobrescriban un método abstracto (como en el Template Method clásico de GoF basado en
herencia), el paso variable se inyecta como un objeto callback (composición), lo cual es
coherente con el estilo de diseño basado en interfaces funcionales e inyección que promueve el
propio framework.

Como evidencia (ver `evidencia/evidencia-patrones.md`, sección 3), el bloque
`try { ... action.doInStatement(stmt) ... } finally { ... }` muestra el esqueleto fijo del
algoritmo, con el punto de extensión claramente delimitado en la invocación al callback.

Este patrón refuerza el principio de **Abierto/Cerrado (OCP)**: es posible introducir nuevas
operaciones JDBC (nuevas implementaciones de `StatementCallback`) sin modificar el código de
`JdbcTemplate.execute`, que permanece cerrado a modificación pero abierto a extensión mediante
nuevos callbacks.

---

## Conclusiones

El análisis de estas tres clases de Spring Framework evidencia que el uso de patrones GoF en un
framework maduro no es incidental, sino una decisión de diseño sistemática orientada a resolver
problemas recurrentes de forma reutilizable: el Singleton centraliza y controla el ciclo de
vida de los beans, el Facade oculta la complejidad del acceso a datos JDBC, y el Template
Method evita la duplicación del manejo de recursos entre operaciones similares. En los tres
casos, el patrón está directamente conectado con uno o más principios SOLID, lo que confirma
que ambos niveles de diseño —patrones y principios— no son conceptos aislados, sino
herramientas complementarias. La lección más relevante para el diseño propio es que, antes de
resolver un problema de acoplamiento o duplicación con una solución ad-hoc, conviene reconocer
si corresponde a un problema ya resuelto por un patrón conocido, y aplicar ese patrón de forma
consciente en función del principio SOLID que se busca reforzar.

---

## Referencias

- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of
  Reusable Object-Oriented Software*. Addison-Wesley.
- VMware Tanzu / Spring Team. (2024). *Spring Framework Documentation — Core Technologies
  (IoC Container)*. https://docs.spring.io/spring-framework/reference/core/beans.html
- VMware Tanzu / Spring Team. (2024). *Spring Boot Reference Documentation*.
  https://docs.spring.io/spring-boot/reference/
- Spring Team. (2024). *spring-framework* [Repositorio de código fuente]. GitHub.
  https://github.com/spring-projects/spring-framework
