# StockAndes · Inventario API

Backend REST del almacén central de StockAndes (Examen Parcial · Unidad 1 · Versión B, *Lenguaje de Programación II*, UPeU).
Registra los despachos del almacén y garantiza sus reglas de negocio en la capa de servicio.

- **Stack:** Spring Boot 4 · Java 21 · Maven · Spring Data JPA / Hibernate · Oracle · springdoc-openapi
- **Fuera de alcance (prohibido en esta unidad):** Spring Security/JWT, paginación (`Pageable`), Spring Data REST.

## Cómo ejecutarlo

1. Tener Oracle en ejecución y un usuario/esquema para la aplicación (por defecto `stockandes`).
2. Definir las variables de entorno (la contraseña **nunca** va en el código):

   | Variable | Obligatoria | Por defecto (perfil `dev`) |
   |---|---|---|
   | `DB_PASSWORD` | Sí | — |
   | `DB_USERNAME` | No | `stockandes` |
   | `DB_URL` | No | `jdbc:oracle:thin:@//localhost:1521/XEPDB1` |

3. Primer arranque (Hibernate crea las tablas):

   ```bash
   mvn spring-boot:run
   ```

4. Cargar los datos semilla ejecutando `datos_semilla.sql` en SQL Developer.
5. Abrir Swagger UI: <http://localhost:8080/swagger-ui.html> («Inventario API», v1).
6. Pruebas automatizadas: `mvn test`.
7. Casos del Anexo B: importar `postman/StockAndes-AnexoB.postman_collection.json` en Postman y ejecutar la colección **en orden**
   sobre una base recién cargada (cada petición trae su prueba del código HTTP).

## Perfiles

| Perfil | Base de datos | `ddl-auto` | Swagger |
|---|---|---|---|
| `dev` (por defecto) | Oracle local, credenciales por variables | `update` | habilitado |
| `prod` (`SPRING_PROFILES_ACTIVE=prod`) | `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` obligatorias | `validate` | deshabilitado |

## Estructura de paquetes

```
pe.edu.upeu.InventarioBackend
├── config/       CorsConfig, OpenApiConfig
├── controller/   Health, Categoria, Producto, Area, Despacho, Reporte  (solo HTTP ↔ DTO)
├── dto/          DTO de entrada (con Bean Validation) y de salida; ProductoDespachadoDTO (proyección)
├── entity/       Auditable, Categoria, Producto, Area, Despacho, DetalleDespacho
├── enums/        EstadoDespacho
├── exception/    RecursoNoEncontrada, ReglaNegocio, SolicitudInvalida, GlobalExceptionHandler, dto/ErrorResponseDTO
├── repository/   Repositorios JPA + ProductoSpecifications (filtros de búsqueda)
└── service/      generic/CrudService · service/ (interfaces) · impl/ (*ServiceImpl con las reglas)
```

## Decisiones de arquitectura

- **Capas:** `Controller → Service (interfaz + Impl) → Repository`. Inyección por constructor; los controladores nunca reciben ni devuelven entidades.
- **Reglas en el servicio:** RN-01 a RN-04 viven en `DespachoServiceImpl`; no hay reglas en controladores, triggers ni procedimientos.
  Una regla incumplida lanza `ReglaNegocioException` → `GlobalExceptionHandler` → **409** con `ErrorResponseDTO`.
- **Despacho atómico:** `DespachoServiceImpl` es `@Transactional`; al ser `ReglaNegocioException` una `RuntimeException`, el *rollback* deshace
  cabecera, detalles y descuentos de stock (CP-08 y CP-12 lo demuestran).
- **Sin `save()` tras descontar stock:** los productos están gestionados por JPA; el *dirty checking* envía el `UPDATE` al confirmar la transacción.
- **Costo copiado al detalle:** `DetalleDespacho.costoUnitario` guarda el costo vigente al despachar, para que el gasto histórico de cada área
  no cambie si luego se actualiza el producto.
- **Dinero:** `BigDecimal` con escala 2 y `RoundingMode.HALF_UP`.
- **Concurrencia (última unidades):** `ProductoRepository.buscarConBloqueo` usa bloqueo pesimista (`SELECT … FOR UPDATE`) y los productos se bloquean
  en orden de id para evitar interbloqueos; el segundo despacho espera y ve el stock ya descontado.
- **RN-03:** la suma del mes se obtiene con una consulta JPQL agregada (`sumarMontoPorAreaYPeriodo`), no recorriendo despachos en Java.
- **Reporte:** JPQL con `GROUP BY` y proyección (`ProductoDespachadoDTO`), ordenado por unidades desc y código asc.
- **Búsqueda:** `Specification` con filtros opcionales y combinables; el campo y el sentido de orden se validan contra una lista cerrada (400 si no es válido).
- **Objetos relacionados:** `@ManyToOne(fetch = LAZY)`; DTO planos (`categoriaId` + `categoriaNombre`); `open-in-view` desactivado y mapeo a DTO dentro de la transacción.
- **CORS:** global para `/api/**`, solo `http://localhost:4200`. Otro origen (p. ej. `:3000`) recibe 403 en el preflight.
- **Logs (SLF4J):** INFO en operaciones que modifican datos y en reportes, WARN en reglas de negocio, ERROR en el 500. Sin `System.out`.
- **Áreas:** RF-04 no incluye eliminación; se desactivan con `estado=false` para conservar el historial.

## Endpoints

| Recurso | Endpoints |
|---|---|
| Salud | `GET /api/v1/health` (503 si Oracle no responde) |
| Categorías | `GET/POST /api/v1/categorias` · `GET/PUT/DELETE /api/v1/categorias/{id}` · `GET /api/v1/categorias/{id}/productos` |
| Productos | `GET/POST /api/v1/productos` · `GET/PUT/DELETE /api/v1/productos/{id}` · `GET /api/v1/productos/buscar` |
| Áreas | `GET/POST /api/v1/areas` · `GET/PUT /api/v1/areas/{id}` |
| Despachos | `POST/GET /api/v1/despachos` · `GET /api/v1/despachos/{id}` · `PATCH /api/v1/despachos/{id}/anular` |
| Reportes | `GET /api/v1/reportes/productos-despachados?periodo=AAAA-MM&categoriaId=` |

Códigos: `201` al crear, `200` al consultar/actualizar, `204` al eliminar, `400` con `validationErrors`, `404` recurso o referencia inexistente,
`409` regla violada, `500` genérico sin traza.

## Trabajo con Git (sección 5 del examen)

Ramas: `main` (solo fusiones), `develop` (integración), `feature/<funcionalidad>-corzo`, `fix/<descripcion>-corzo`
y, durante el examen, `sc-<letra>-corzo` creada desde `develop` con al menos tres commits.
Mensajes en español, en presente, con prefijo `feat | fix | refactor | test | docs`.
Cierre de la unidad: `develop` → `main` con `--no-ff` y etiqueta `v1.0-unidad1`.

## Solicitud de cambio (Parte II)

El docente asigna la solicitud (SC-A a SC-D) durante el examen. Se desarrolla en la rama `sc-<letra>-corzo`,
tocando pocas capas: repositorio y servicio para la lógica, DTO y controlador solo para el contrato.
