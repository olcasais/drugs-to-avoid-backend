# drugs-to-avoid-backend

REST API for Drugs to Avoid, an app listing the drugs that the French journal [Prescrire](https://www.prescrire.org/) recommends avoiding because their risks outweigh their benefits. The frontend is in a separate repository: [drugs-to-avoid-frontend](https://github.com/olcasais/drugs-to-avoid-frontend).

Built with Spring Boot 3.2, Spring Data JPA and MariaDB. It stores each drug with its ATC code, its texts in Spanish and English and any safety alerts, and exposes them under `/api`: `/api/drugs` and `/api/drug/{id}` for reading, and POST, PUT and DELETE on `/api/drug` and `/api/atc_code` for the admin panel.

## Running locally

Requires Java 19 or later (CI builds with Java 21) and MariaDB.

1. Load `distribuibles/BD_INICIAL.sql`. It creates the `isbalanced` database and user and fills in the initial data.
2. Check the connection settings in `src/main/resources/application.properties`.
3. Start the API:

```bash
git clone https://github.com/olcasais/drugs-to-avoid-backend.git
cd drugs-to-avoid-backend
./mvnw spring-boot:run
```

It listens on <http://localhost:8080>.

## Deploying on Windows

The installers and the built JAR are not included in the repository.

1. Install [MariaDB 11.4.2 for Windows x64 (MSI)](https://mariadb.org/download/?t=mariadb&p=mariadb&r=11.4.2&os=windows&cpu=x86_64&pkg=msi&m=fe) and load `distribuibles/BD_INICIAL.sql`.
2. Build the JAR with `./mvnw clean package`.
3. Run it with `java -jar target/API-isbalanced-0.0.1-SNAPSHOT.jar`.
