# Refactorización de God Object aplicando principios SOLID

## Descripción

Este laboratorio tiene como objetivo identificar violaciones a los principios SOLID en una clase con múltiples responsabilidades (`OrderProcessor`) y refactorizar el código aplicando buenas prácticas de diseño.

Los principios aplicados en la refactorización son:

- SRP (Single Responsibility Principle)
- OCP (Open Closed Principle)
- DIP (Dependency Inversion Principle)

---

# Análisis de Violaciones SOLID

| Principio | Método/Sección afectada | Descripción de la violación |
|-----------|------------------------|-----------------------------|
| SRP | calculateTotal, applyDiscount, saveOrder, sendEmail, printReport | La clase `OrderProcessor` tiene múltiples responsabilidades: cálculo de totales, aplicación de descuentos, persistencia de órdenes, envío de correos y generación de reportes. Esto viola el principio de responsabilidad única, ya que una clase debería tener una sola razón para cambiar. |
| OCP | applyDiscount | El método utiliza múltiples condiciones `if/else` basadas en el tipo de cliente. Si se desea agregar un nuevo tipo de cliente o descuento, se debe modificar el código existente, lo cual viola el principio Open/Closed. |
| DIP | Toda la clase | La clase depende directamente de implementaciones concretas y maneja todas las operaciones internamente sin utilizar abstracciones ni inyección de dependencias, generando un alto acoplamiento entre responsabilidades. |

---

# Ejecución del proyecto

Para compilar el proyecto:

<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/7234b8ba-d8ec-4b0c-953c-9d015f54e341" />

