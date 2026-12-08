# spring-deploy-cargo

Przykład (javastart) wdrożenia aplikacji Spring Boot jako WAR na Tomcat 8 przez `cargo-maven2-plugin`.

```bash
./mvnw package
./mvnw cargo:deploy -Dcatalina.base=/ścieżka/do/tomcata
```
