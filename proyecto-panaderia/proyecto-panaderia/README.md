# Panadería y Pastelería (Caso 6) – Proyecto tipo prueba 3 POO

Mantenedor JavaFX + Oracle con herencia (`Producto` → `Pan` / `Pastel`), organizado igual que el proyecto de referencia (`com.duoc.gamestore`).

## Ejecución

1. Levantar Oracle: `docker compose up -d` (esperar a que el contenedor esté *healthy*).
2. Crear la tabla (una de las dos opciones):
   - `docker exec -i oracle-free sqlplus system/TuPassword123@//localhost:1521/FREEPDB1 < sql/crear_tabla.sql`
   - o descomentar `ConexionDB.crearTablaProductos()` en el `main` de `ConexionDB` y ejecutarlo una vez.
3. Ejecutar la app: `mvn clean javafx:run` (o la clase `Launcher` desde el IDE).

## Estructura

```
com.duoc.panaderia
├── PanaderiaApplication.java
├── Launcher.java
├── module-info.java
├── model/        Producto (abstracta), Pan, Pastel
├── database/     ConexionDB
├── dao/          ProductoDao, ProductoDaoImpl, ProductoDaoException
├── repository/   ProductoRepository, ProductoRepositoryImpl
├── controller/   ProductoController
└── resources/com/duoc/panaderia/producto-view.fxml
```
