# 🌸 Literalura - Descubriendo la Magia de los Libros ✨

![Java](https://img.shields.io/badge/Java-FFB6C1?style=for-the-badge&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-D8BFD8?style=for-the-badge&logo=spring-boot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ADD8E6?style=for-the-badge&logo=postgresql&logoColor=white)

## Acerca del Proyecto

¡Bienvenida a *Literalura! 📖 Esta es una aplicación de consola construida en Java con Spring Boot, diseñada para ser tu asistente de biblioteca personal. La aplicación se conecta con la API pública de **Gutendex* para explorar el mundo de los libros clásicos, traduciendo toda esa información y guardándola cuidadosamente en una base de datos relacional *PostgreSQL*.

Este proyecto fue desarrollado con mucho cariño y dedicación como parte del challenge final de la especialización Backend del programa Oracle Next Education (ONE). 💻☕

##  ¿Qué puede hacer Literalura?

La aplicación cuenta con un menú súper intuitivo que permite realizar las siguientes acciones:

1. *🔍 Buscar libros mágicos:* Ingresa un título y el programa viajará a la API de Gutendex para traer la información y guardarla (junto con su autor) en tu base de datos local, creando las relaciones automáticamente.
2. *📚 Ver tu colección:* Muestra una lista detallada de todos los libros que ya has guardado en el sistema.
3. *✒️ Conocer a los autores:* Despliega todos los escritores registrados en tu base de datos con sus respectivas fechas de nacimiento y fallecimiento.
4. *⏳ Viajar en el tiempo:* Ingresa un año y descubre qué autores estaban vivos en esa época utilizando Derived Queries de Spring Data.
5. *📊 Estadísticas por idioma:* Filtra tus libros favoritos por idioma (inglés, español, etc.) y genera estadísticas precisas (como la cantidad total y el promedio de descargas) aprovechando el poder de *Java Streams*.

##  Herramientas y Tecnologías

* *Java 17+* ☕
* *Spring Boot* 
* *Spring Data JPA / Hibernate* 
* *PostgreSQL* 🐘
* *Jackson (ObjectMapper)*  (Para transformar los JSON complejos en objetos manejables)
* *Gutendex API* 

##  Cómo probarlo en tu computadora

### Lo que necesitas tener instalado:
* Java JDK (17 o superior)
* Maven
* PostgreSQL y tu gestor de base de datos favorito (como pgAdmin)

### Pasitos a seguir:
1. Clona este repositorio en tu computadora.
2. Ábrelo en tu IDE favorito (como IntelliJ IDEA).
3. Ve al archivo src/main/resources/application.properties y configura tu conexión a la base de datos de esta forma:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/tu_base_de_datos
   spring.datasource.username=tu_usuario
   spring.datasource.password=tu_contraseña
    Ejecuta el archivo principal LiteraluraApplication.java.

¡Disfruta explorando libros desde la consola! 


Desarrollado por: Daniela Suárez Matamoros.