# Post-contenido — Unidad 1: Fundamentos de Patrones de Diseño y Buenas Prácticas

## Descripción

Repositorio del post-contenido de la Unidad 1 de Patrones de Diseño de Software. Contiene dos
partes: refactorización SOLID de un God Object (`parte-1-refactorizacion-solid/`) y análisis
de patrones GoF en Spring Framework (`parte-2-analisis-gof-spring/`).

## Parte 1 — Refactorización SOLID

Proyecto Maven que refactoriza `OrderProcessor` (una clase con múltiples responsabilidades)
aplicando SRP, OCP y DIP. Ver [`parte-1-refactorizacion-solid/`](parte-1-refactorizacion-solid/).

Los principios aplicados en la refactorización son:

- SRP (Single Responsibility Principle)
- OCP (Open/Closed Principle)
- DIP (Dependency Inversion Principle)

### Análisis de Violaciones SOLID

| Principio | Método/Sección afectada | Descripción de la violación |
|-----------|------------------------|-----------------------------|
| SRP | calculateTotal, applyDiscount, saveOrder, sendEmail, printReport | La clase `OrderProcessor` tiene múltiples responsabilidades: cálculo de totales, aplicación de descuentos, persistencia de órdenes, envío de correos y generación de reportes. Esto viola el principio de responsabilidad única, ya que una clase debería tener una sola razón para cambiar. |
| OCP | applyDiscount | El método utiliza múltiples condiciones `if/else` basadas en el tipo de cliente. Si se desea agregar un nuevo tipo de cliente o descuento, se debe modificar el código existente, lo cual viola el principio Open/Closed. |
| DIP | Toda la clase | La clase depende directamente de implementaciones concretas y maneja todas las operaciones internamente sin utilizar abstracciones ni inyección de dependencias, generando un alto acoplamiento entre responsabilidades. |

### Ejecución del proyecto

```
cd parte-1-refactorizacion-solid
mvn compile
mvn exec:java
```

<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/7234b8ba-d8ec-4b0c-953c-9d015f54e341" />

## Parte 2 — Análisis de Patrones GoF en Spring

| # | Patrón | Categoría | Clase en Spring |
|---|--------|-----------|-----------------|
| 1 | Singleton | Creacional | `org.springframework.beans.factory.support.DefaultSingletonBeanRegistry` |
| 2 | Facade | Estructural | `org.springframework.jdbc.core.JdbcTemplate` |
| 3 | Template Method | Comportamiento | `org.springframework.jdbc.core.JdbcTemplate#execute` |

Ver [`parte-2-analisis-gof-spring/documento-analisis.md`](parte-2-analisis-gof-spring/documento-analisis.md).

## Herramientas utilizadas

- Java 17, Apache Maven, VS Code, Git, GitHub
- Código fuente de Spring Framework (investigación)

## Conclusiones

La refactorización de `OrderProcessor` mostró cómo separar responsabilidades y depender de
abstracciones reduce el acoplamiento y facilita la extensión sin modificar código existente.
El análisis de Spring Framework confirmó que los patrones GoF no son solo teoría académica,
sino herramientas activamente usadas para resolver problemas reales de gestión de ciclo de
vida, simplificación de APIs complejas y reutilización de algoritmos, siempre en conexión
directa con los principios SOLID.
