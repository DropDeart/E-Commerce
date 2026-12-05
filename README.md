# E-Commerce API (Ljuss)

Backend of an e-commerce platform I built for my own products — a REST API with a clean, layered architecture. The front end lives in [E-CommerceUI](https://github.com/DropDeart/E-CommerceUI) (Next.js 15).

## Architecture

Onion Architecture with the Repository pattern:

| Project | Layer |
|---|---|
| `Ljuss.Core` / `LjussAPI.Core` | Domain entities, interfaces, DTOs |
| `LJussAPI.Persistance` | EF Core (code-first), PostgreSQL, repositories |
| `LjussAPI.Infrastructure` | Cross-cutting services (auth, caching, logging) |
| `LjussAPI` | ASP.NET Core Web API |

## Features

- .NET 8 Web API, code-first EF Core with **PostgreSQL** (Docker container)
- DTO-based REST endpoints
- **JWT authentication** with role-based authorization (admin / user)
- Global error handling middleware
- Structured logging with **Serilog**
- **Redis** caching layer, ready for larger catalogs

## Front end (E-CommerceUI)

Next.js 15 · NextAuth (email-based auth & sessions) · separate admin and user layouts · shadcn/ui admin panel · Formik + Yup forms

## Author

**Furkan Çınar** — [GitHub](https://github.com/DropDeart) · [LinkedIn](https://www.linkedin.com/in/furkanrecepcinar/)
