# 📦 APIRest – Gestión de Artículos

API RESTful desarrollada con **FastAPI**, **Pydantic** y **Uvicorn** para la **gestión de artículos**. Implementa el CRUD básico: crear, consultar, actualizar y eliminar artículos mediante endpoints HTTP.

## 📌 Descripción

Proyecto introductorio de desarrollo de APIs con Python. Los datos se validan con esquemas Pydantic y se almacenan **en memoria**, por lo que se pierden al reiniciar el servidor.

## 🧩 Modelo de datos

Cada artículo contiene:

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `int` | Identificador generado automáticamente. |
| `nombre` | `str` | Nombre del artículo. |
| `description` | `str` (opcional) | Descripción del artículo. |
| `precio` | `float` | Precio del artículo. |
| `impuesto` | `float` (opcional) | Impuesto aplicable. |

**Esquemas Pydantic:** `ArticuloBase`, `ArticuloCrear` (entrada), `ArticuloActualizar` (actualización parcial) y `ArticuloRespuesta` (salida).

## 🔗 Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/` | Mensaje de bienvenida del sistema. |
| `GET` | `/articulos/` | Lista todos los artículos. |
| `GET` | `/articulos/{articulo_id}` | Consulta un artículo por su ID. |
| `POST` | `/articulos/` | Crea un nuevo artículo. |
| `PUT` | `/articulos/{articulo_id}/` | Actualiza un artículo (campos parciales). |
| `DELETE` | `/articulos/{articulo_id}` | Elimina un artículo. |

Las respuestas usan códigos HTTP `200`, `201` y `404` (cuando no existen artículos o el ID no se encuentra).

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `main.py` | Aplicación FastAPI: esquemas y endpoints. |
| `requirements.txt` | Dependencias del proyecto. |

## 🛠️ Tecnologías

- Python 3.10 o superior
- FastAPI
- Pydantic
- Uvicorn

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/APIRest_Gestion_Articulos.git
   cd APIRest_Gestion_Articulos
```
2. Instala las dependencias:
```bash
   pip install -r requirements.txt
```
3. Inicia el servidor:
```bash
   uvicorn main:app --reload
```
4. Abre la documentación interactiva en `http://127.0.0.1:8000/docs`.

## 🔮 Posibles mejoras

- Unificar el nombre del campo `description` (en `ArticuloBase`) con `descripcion` (en `ArticuloActualizar`).
- Generar IDs únicos (hoy se calculan con `len(articulos) + 1`, por lo que pueden repetirse tras eliminar artículos).
- Persistencia con base de datos (SQLite/PostgreSQL) en lugar de memoria.
- Usar `HTTPException` y códigos de error estándar en lugar de respuestas `JSONResponse` manuales.
- Pruebas automatizadas y separación en capas (modelos, rutas, servicios).
- Excluir `__pycache__/` con un `.gitignore`.

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
