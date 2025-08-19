# LiterAlura 📖

Una aplicación de consola desarrollada con Spring Boot que permite gestionar una biblioteca digital mediante la integración con APIs externas y almacenamiento en base de datos.

## 📋 Descripción del Proyecto

LiterAlura es una aplicación de consola que facilita la búsqueda, almacenamiento y consulta de información sobre libros y autores. La aplicación consume datos de APIs externas y los almacena en una base de datos local para consultas posteriores.

## ✨ Funcionalidades Principales

### 🔍 Búsqueda de Libros
- Buscar libros por título mediante consulta a API externa
- Registro automático de la información en base de datos
- Validación y normalización de datos

### 📚 Gestión de Biblioteca
- **Listado de libros registrados**: Visualización de todos los libros almacenados
- **Catálogo de autores**: Presentación de autores registrados (formato: Apellido, Nombre)
- **Filtrado por idioma**: Búsqueda de libros por idioma específico (ES, EN, etc.)

### 👥 Consultas de Autores
- **Autores por período**: Búsqueda de autores vivos en un año específico
- **Información biográfica**: Datos de nacimiento y fallecimiento cuando están disponibles

## 🛠️ Tecnologías Utilizadas

- **Java** - Lenguaje de programación principal
- **Spring Boot** - Framework para desarrollo de aplicaciones
- **Spring Data JPA** - Para persistencia de datos
- **Base de datos** - Almacenamiento de información de libros y autores
- **API REST** - Consumo de servicios externos para obtención de datos

## 🚀 Instalación y Uso

### Prerrequisitos
- Java 11 o superior
- Maven 3.6 o superior
- IDE (recomendado: IntelliJ IDEA)
- Base de datos configurada

### Pasos de instalación
1. Clona este repositorio
   ```bash
   git clone [URL_DEL_REPOSITORIO]
   ```

2. Navega al directorio del proyecto
   ```bash
   cd literalura
   ```

3. Configura la base de datos en `application.properties`

4. Ejecuta la aplicación
   ```bash
   mvn spring-boot:run
   ```

## 📁 Estructura del Proyecto

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── literalura/
│   │           ├── model/          # Entidades de datos
│   │           ├── repository/     # Repositorios JPA
│   │           ├── service/        # Lógica de negocio
│   │           └── LiterAluraApplication.java
│   └── resources/
│       └── application.properties  # Configuración
```

## 🎯 Ejemplos de Uso

### Buscar un libro
```
Seleccione una opción:
1. Buscar libro por título
> Don Quijote de la Mancha

Libro encontrado y registrado exitosamente.
```

### Listar autores vivos en un año
```
Seleccione una opción:
4. Listar autores vivos en un año determinado
> Ingrese el año: 1600

Autores vivos en 1600:
- Cervantes Saavedra, Miguel de
- Shakespeare, William
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para contribuir:

1. Haz fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Agrega nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request


## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.

