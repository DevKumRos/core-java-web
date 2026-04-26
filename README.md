# core-java-web

Minimal Maven WAR sample using Java 21, Jakarta Servlets/JSP and plain JDBC (no ORM).

Prerequisites
- Java 21 (JDK 21)
- Apache Maven
- Servlet container supporting Jakarta Servlet 6 / Tomcat 11 / Jetty 11

Build

```bash
mvn clean package
```

Run locally (Jetty plugin)

```bash
mvn jetty:run
# open http://localhost:8080/
```

Deploy
- Copy `target/core-java-web.war` to your servlet container (Tomcat 11, Jetty 11, etc.).

JDBC
- This project uses plain JDBC via `com.example.util.DBUtil`.
- By default the project uses an embedded H2 in-memory database for local testing (no external DB required). The default in-memory URL is `jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;MODE=PostgreSQL` with user `sa` and empty password.
- To use a different database, set system properties or environment variables:
  - `jdbc.url` or `JDBC_URL`
  - `jdbc.user` or `JDBC_USER`
  - `jdbc.password` or `JDBC_PASSWORD`
  - Optional `jdbc.driver` to override driver class (the POM includes drivers for H2, PostgreSQL and MySQL as runtime dependencies).

Files
- `src/main/java/com/example/servlet/HelloServlet.java` — example servlet
- `src/main/webapp/index.jsp` — JSP entry
- `src/main/java/com/example/util/DBUtil.java` — simple DriverManager-based utility
 
Database setup

- The example DDL for creating the `users` table is in `sql/create_table.sql`. The DDL is compatible with H2 (in-memory) and common RDBMS.

Run locally with embedded H2 (no DB props required):

```bash
mvn jetty:run
# open http://localhost:8080/
```

Run with an external database (example PostgreSQL):

```bash
mvn -Djdbc.url=jdbc:postgresql://localhost:5432/mydb -Djdbc.user=dbuser -Djdbc.password=secret jetty:run
```

Run with Tomcat via Maven plugin (Tomcat 10/11)

```bash
# start an embedded Tomcat via the Maven plugin
mvn tomcat10:run
# run on a different port (example)
mvn tomcat10:run -Dtomcat.port=9090
```

Deploy to local Tomcat 11 (manual)

- Build the WAR:

```bash
mvn clean package
```

- Copy the WAR to your Tomcat `webapps/` directory and start Tomcat:

Windows (startup script):

```powershell
Copy-Item -Path target\core-java-web.war -Destination "C:\Users\KumarN\Downloads\apache-tomcat-11.0.21-windows-x64\apache-tomcat-11.0.21\webapps\" -Force
& "C:\Users\KumarN\Downloads\apache-tomcat-11.0.21-windows-x64\apache-tomcat-11.0.21\bin\startup.bat"
```

- After Tomcat starts, open:

```
http://localhost:8080/core-java-web/
```
