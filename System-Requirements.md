# Overview
Campsys3 merupakan sebuah system engine yang dibundle menjadi suatu kumpulan function Stored Procedure pada database dengan Java Spring Framework sebagai interfacenya. Oleh karena itu, seluruh logic perhitungan, pemrosesan dan penyimpanan data dilakukan pada level database, dan logic penampilan data dilakukan pada leve web application.

Untuk memudahkan pengelolaan administratif dari data tersebut, engine ini menggunakan interface Web Application portal yang berbasis Java Spring framework. Dan sebagai input data yang digunakan oleh system, engine ini juga dilengkapi dengan 2 jenis metode integrasi, yang pertama adalah module service integrasi dengan metode JSon REST API dan yang kedua adalah modul service integrasi dengan file processing secara bulk. 

Berikut adalah komponen penyusun dari system Campsys3.
* `PostgreSQL Database Management System` sebagai Data Storage
* `PL/pgSQL - SQL Procedural Language` sebagai System Processing Engine
* `campsys-app.war` sebagai Web Application Portal
* `service-api.war` sebagai Service JSon REST API Handler 
* `service-batch.war` sebagai Service Batch File Processing
***


# Running Environment
Seluruh komponen system kompatible untuk berjalan di beberapa jenis sistem operasi baik Unix/Windows/Mac selama aplikasi penunjang berikut dapat terinstall pada OS tersebut. Aplikasi penunjang tersebut antara lain adalah, Java Runtime Environment, PostgreSQL Database, Application Server, dn Docker Application (Optional).

## Database & System Engine
   * [Postgre SQL](https://www.postgresql.org)
   * Version: [9.6](https://www.postgresql.org/docs/9.6/index.html)
   * Installed `PL/pgSQL` - SQL Procedural Language
   * Installed `PgAdmin III` for administration & development tools
   * Exposed `Port: 5432`
   * Natively running under Unix/Windows or Docker Container

## Web Aplication Portal
   * `campsys-app.war`
   * [Apache Tomcat](http://tomcat.apache.org)
   * Version: [9.0](https://tomcat.apache.org/download-90.cgi)
   * Exposed `Port: 80/8080`
   * Natively running under Unix/Windows or Docker Container

## Integration Service
Service integrasi terbagi menjadi 2 komponen yaitu API based integration untuk pemrorsesan secara realtime, dan File based integration untuk pemrosesan secara batch sheduler.

### System Integration Service
   * `service-api.war`
   * [Apache Tomcat](http://tomcat.apache.org)
   * Version: [9.0](https://tomcat.apache.org/download-90.cgi)
   * Natively running under Unix/Windows or Docker Container
   * Exposed `Port: 8080`
   * Support `JSON` Format Message

### Batch Processing Service
   * `service-batch.war`
   * [Apache Tomcat](http://tomcat.apache.org)
   * Version: [9.0](https://tomcat.apache.org/download-90.cgi)
   * Natively running under Unix/Windows or Docker Container
   * `SFTP Server` with Exposed `Port: 22`
***


# Development Environment