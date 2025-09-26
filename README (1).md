

## 🐘 Levantar el contenedor de PostgreSQL
```bash
docker run --name postgres-db   -e POSTGRES_PASSWORD=fernando   -p 5432:5432   -d postgres
```

## 📂 Importar la base de datos Chinook
Coloca el archivo `Chinook_PostgreSql.sql` en tu máquina y ejecuta:

```bash
docker exec -i postgres-db psql -U postgres -d postgres < Chinook_PostgreSql.sql
```

Esto creará la base de datos `chinook` con sus tablas y datos.

Verifica que las tablas existen:

```bash
docker exec -it postgres-db psql -U postgres -d chinook -c "\dt"
```

## 📋 Consultas de ejemplo (SQL)

### 1. Seleccionar todas las columnas de una tabla
```sql
SELECT * FROM album;
```

### 2. Seleccionar solo algunas columnas de una tabla
```sql
SELECT "FirstName", "LastName", "Country"
FROM customer;
```

### 3. Seleccionar registros de diferentes tablas sin filtros
```sql
-- De artistas
SELECT "ArtistId", "Name" FROM artist;

-- De géneros
SELECT "GenreId", "Name" FROM genre;
```

### 4. Usar LIMIT para mostrar solo algunos resultados
```sql
SELECT * FROM track LIMIT 10;
```

### 5. Seleccionar todas las filas de una tabla utilizando *
```sql
SELECT * FROM invoice_line;
```

