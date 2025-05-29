# 🧪 drugs-to-avoid-backend

Backend del proyecto Drugs to Avoid, desarrollado como parte del Grado en Ingeniería Informática.
## 🧾 Descripción

Este backend proporciona servicios RESTful para una aplicación que informa sobre medicamentos con balance riesgo-beneficio negativo, basándose en informes de [Prescrire](https://www.prescrire.org/). Permite consultar y gestionar información sobre medicamentos que deberían evitarse en la práctica clínica.
## 📁 Estructura del proyecto

   - src/main: Código fuente principal en Java.
   - db.sql: Script para la creación de la base de datos.
   - pom.xml: Archivo de configuración de Maven.

## 🛠 Requisitos

   - Java 11 o superior.
   - Maven 3.6 o superior.
   - Base de datos compatible (por ejemplo, MySQL o PostgreSQL).

## 🚀 Ejecución

1. Clona el repositorio:
```
git clone https://github.com/megahelio/drugs-to-avoid-backend.git
cd drugs-to-avoid-backend
```
2. Compila y ejecuta la aplicación:
```
mvn clean install
mvn spring-boot:run
```
