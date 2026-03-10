# 📚 Biblioteca Digital UNTEC
**Proyecto Final – Módulo 5: Desarrollo de aplicaciones web dinámicas en Java**

---

## ¿De qué trata este proyecto?

Este es mi proyecto final del Módulo 5, donde construí una aplicación web completa usando Java EE. La idea fue modernizar el sistema de biblioteca de la Universidad UNTEC, que antes manejaba todo en papel o de forma manual.

La app permite:
- Iniciar sesión como administrador o estudiante
- Ver y gestionar el catálogo de libros
- Registrar préstamos y devoluciones
- Ver un panel con estadísticas generales

---

## ¿Qué aprendí construyendo esto?

Este proyecto me ayudó a entender cómo funciona una aplicación web real por dentro. Los conceptos que apliqué:

| Lección | Lo que aprendí | Dónde lo usé |
|---------|---------------|--------------|
| L1 – JEE y su entorno | Configurar un proyecto Maven con Tomcat | `pom.xml`, estructura de carpetas |
| L2 – Java Server Pages | Crear vistas dinámicas con JSP y JSTL | `views/*.jsp` |
| L3 – Servlets | Recibir y procesar peticiones HTTP | `controller/*.java` |
| L4 – Capa DAO | Conectar la app a una base de datos con JDBC | `dao/*.java` |
| L5 – Patrón MVC | Separar correctamente modelo, vista y controlador | Toda la arquitectura |
| L6 – Despliegue | Generar un WAR y desplegarlo en Tomcat | `web.xml`, `mvn package` |

---

## Tecnologías que usé

- **Java 17** — lenguaje principal
- **Jakarta EE 5 / Servlets** — para manejar las peticiones web
- **JSP + JSTL 2.0** — para las vistas (HTML dinámico)
- **JDBC + H2 Database** — para guardar y consultar datos
- **Apache Tomcat 10** — servidor donde corre la app
- **Maven** — para gestionar dependencias y compilar
- **IntelliJ IDEA / Eclipse** — IDE de desarrollo

---

## Cómo correr el proyecto

### Lo que necesitas tener instalado

- Java JDK 17 o superior → [descargar](https://adoptium.net/)
- Apache Tomcat 10 → [descargar](https://tomcat.apache.org/download-10.cgi)
- Maven 3.8+ (o usar el Maven que viene con el IDE)
- IntelliJ IDEA o Eclipse Enterprise Edition

---

### Pasos para ejecutarlo

**1. Descargar o clonar el proyecto**

Si lo tienes en ZIP, descomprimirlo en una carpeta local.

**2. Importar en el IDE**

*En IntelliJ:*
- `File → Open` → seleccionar la carpeta del proyecto
- IntelliJ detecta el `pom.xml` automáticamente y descarga las dependencias

*En Eclipse:*
- `File → Import → Maven → Existing Maven Projects`
- Seleccionar la carpeta y hacer clic en Finish

**3. Configurar Tomcat**

*En IntelliJ:*
- `Run → Edit Configurations → + → Tomcat Server → Local`
- En `Application server` apuntar a la carpeta de Tomcat
- En la pestaña `Deployment` → `+` → `Artifact` → seleccionar el WAR
- En `Application context` escribir `/biblioteca-untec`

*En Eclipse:*
- `Window → Preferences → Server → Runtime Environments → Add`
- Seleccionar Apache Tomcat v10 y apuntar a la carpeta de instalación

**4. Correr la aplicación**

- Hacer clic en ▶️ o presionar `Shift + F10`
- Abrir el navegador en: `http://localhost:8080/biblioteca-untec/`

---

### Usuarios de prueba

La base de datos se crea automáticamente con estos usuarios al iniciar la app:

| Rol | Email | Contraseña |
|-----|-------|------------|
| Administrador | admin@untec.cl | admin123 |
| Estudiante | juan@untec.cl | 1234 |

> No necesitas instalar ninguna base de datos. El proyecto usa H2 en modo embebido, que se crea solo en `~/biblioteca_untec` la primera vez que corre.

---

## Estructura del proyecto

```
src/
└── main/
    ├── java/com/untec/biblioteca/
    │   ├── model/          → Clases de datos (Libro, Usuario, Prestamo)
    │   ├── dao/            → Acceso a la base de datos (JDBC)
    │   └── controller/     → Servlets que manejan las peticiones
    └── webapp/
        ├── WEB-INF/
        │   ├── views/      → Páginas JSP (lo que ve el usuario)
        │   └── web.xml     → Configuración del servidor
        └── css/
            └── style.css   → Estilos de la interfaz
```

---

## Generar el archivo WAR para entregar

```bash
# Desde la carpeta raíz del proyecto:
mvn clean package
```

El archivo `.WAR` listo para desplegar se genera en:
```
target/biblioteca-untec.war
```

---

## Dificultades que encontré

- Entender el ciclo de vida de un Servlet y cómo se conecta con los JSP fue lo más complejo al principio.
- Configurar correctamente el `web.xml` y los context paths en Tomcat tomó varios intentos.
- Las transacciones JDBC para que el préstamo y la disponibilidad del libro se actualicen juntos fue un desafío interesante de resolver.

---

## Posibles mejoras futuras

- Agregar búsqueda de libros por título o autor
- Implementar paginación en la tabla de libros
- Enviar recordatorios por email cuando un préstamo está por vencer
- Migrar de H2 a MySQL para un entorno de producción real

---

*Proyecto desarrollado como evaluación final del Módulo 5 – Bootcamp Java Trainee 2026 · Alkemy*
