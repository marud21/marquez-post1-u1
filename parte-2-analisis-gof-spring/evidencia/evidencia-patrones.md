# Evidencia de código — Patrones GoF en Spring Framework

Fragmentos de referencia usados en `documento-analisis.md`, extraídos (de forma simplificada
y comentada) del código fuente público de Spring Framework
(https://github.com/spring-projects/spring-framework) para fines de estudio.

## 1. Singleton — `org.springframework.beans.factory.support.DefaultSingletonBeanRegistry`

Módulo: `spring-beans`. Clase base de la que hereda `DefaultListableBeanFactory`, el contenedor
IoC por defecto de Spring.

```java
public class DefaultSingletonBeanRegistry ... {

    // Cache de beans singleton ya completamente inicializados
    private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);

    public Object getSingleton(String beanName, ObjectFactory<?> singletonFactory) {
        synchronized (this.singletonObjects) {
            Object singletonObject = this.singletonObjects.get(beanName);
            if (singletonObject == null) {
                // Solo se crea la instancia si no existe una previa registrada
                singletonObject = singletonFactory.getObject();
                addSingleton(beanName, singletonObject);
            }
            return singletonObject;
        }
    }
}
```

Comentario del estudiante: a diferencia del Singleton clásico de GoF (instancia estática única
por JVM), Spring implementa un "Singleton por contenedor": una única instancia por `beanName`
dentro de un `ApplicationContext`. El mapa `singletonObjects` actúa como el registro central
que garantiza que `getBean("miBean")` siempre devuelva la misma referencia.

## 2. Facade — `org.springframework.jdbc.core.JdbcTemplate`

Módulo: `spring-jdbc`.

```java
public class JdbcTemplate extends JdbcAccessor implements JdbcOperations {

    public <T> T queryForObject(String sql, RowMapper<T> rowMapper, Object... args) {
        // Internamente: obtiene Connection, crea PreparedStatement,
        // ejecuta, mapea el ResultSet y cierra todos los recursos JDBC.
        List<T> results = query(sql, args, new RowMapperResultSetExtractor<>(rowMapper, 1));
        return DataAccessUtils.nullableSingleResult(results);
    }
}
```

Comentario del estudiante: `JdbcTemplate` oculta la complejidad de abrir/cerrar `Connection`,
`Statement` y `ResultSet`, y de traducir `SQLException` a excepciones no verificadas
(`DataAccessException`). El desarrollador solo interactúa con la fachada simplificada.

## 3. Template Method — `org.springframework.jdbc.core.JdbcTemplate#execute`

Módulo: `spring-jdbc`.

```java
public abstract class JdbcTemplate {

    public <T> T execute(StatementCallback<T> action) {
        Connection con = DataSourceUtils.getConnection(getDataSource());
        Statement stmt = null;
        try {
            stmt = con.createStatement();
            applyStatementSettings(stmt);
            // Paso variable: lo define quien llama, vía la interfaz funcional
            T result = action.doInStatement(stmt);
            handleWarnings(stmt);
            return result;
        }
        catch (SQLException ex) {
            throw translateException("StatementCallback", getSql(action), ex);
        }
        finally {
            JdbcUtils.closeStatement(stmt);
            DataSourceUtils.releaseConnection(con, getDataSource());
        }
    }
}
```

Comentario del estudiante: el método `execute` define el esqueleto invariable del algoritmo
(obtener conexión, crear `Statement`, manejar errores, liberar recursos) y delega el paso
variable — qué hacer con el `Statement` — al callback (`StatementCallback`) que recibe como
parámetro. Es una variante de Template Method basada en composición/callback en lugar de
herencia, coherente con el estilo moderno de Spring.

## Referencias de código
- spring-projects/spring-framework, paquete `org.springframework.beans.factory.support`.
- spring-projects/spring-framework, paquete `org.springframework.jdbc.core`.
