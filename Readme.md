# Arquitectura de Microservicios con APIs Multilenguaje, SQLite y Docker

Este proyecto implementa una arquitectura basada en cuatro microservicios independientes desarrollados en diferentes lenguajes de programación. Cada microservicio gestiona su propia base de datos SQLite y se encuentra contenerizado de manera independiente, integrándose mediante Docker Compose con volúmenes persistentes para garantizar que los datos no se pierdan al reiniciar los contenedores.

## Tecnologías y Distribución de Servicios

| Servicio | Lenguaje / Framework | Base de datos | Puerto | Responsabilidad |
| :--- | :--- | :--- | :--- | :--- |
| **Users API** | Python (FastAPI) | `users.db` | `8000` | Gestión completa de usuarios (CRUD) |
| **Auth API** | Java (HTTPServer nativo) | `auth.db` | `8001` | Autenticación, login y estado del servicio |
| **Orders API** | Go (Golang + SQLite driver) | `orders.db` | `8002` | Gestión de pedidos y estados (CRUD) |
| **Products API** | JavaScript (Node.js + Express) | `products.db` | `8003` | Gestión de productos y stock (CRUD) |

---

## Estructura del Proyecto

```text
microservices-sqlite-project/
│
├── docker-compose.yml
│
├── users-api/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── auth-api/
│   ├── Dockerfile
│   └── AuthServer.java
│
├── orders-api/
│   ├── Dockerfile
│   ├── go.mod
│   └── main.go
│
└── products-api/
    ├── Dockerfile
    ├── package.json
    └── server.js