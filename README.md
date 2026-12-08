# spring-deploy-cargo

Prosta aplikacja WAR (Spring Boot 1.4, Thymeleaf) pokazująca wdrożenie na istniejący Tomcat przez wtyczkę Cargo (kontekst `cargo`). Projekt szkoleniowy (JavaStart).

## Budowanie
```bash
./mvnw clean package          # target/*.war
./mvnw cargo:deploy -Dcatalina.base=/sciezka/do/tomcata   # wdrożenie
```
Uwaga: Spring Boot 1.4.3 jest od dawna niewspierany — projekt do celów demonstracyjnych, nie produkcyjnych.
