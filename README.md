# Challenge Backend Typescript
> Made by Bonifasius Raditya Pandu Hendrianto

## Pattern: Modular Architecture with Domain Driven Design (DDD) principles  
Saya menggunakan pattern ini karena setiap module (user, auth, post) ini terpisah antar controller, service, entity, dan DTO nya. Selain itu, lebih mudah untuk menambahkan fitur baru tanpa mengganggu code yang sudah ada. Kode lebih teroganisir dan mudah untuk dimaintain. Tiap module yang dibuat (user, auth, post) dapat di tes secara terpisah sesuai environment yang diinginkan.

## API Endpoints
| Method | Endpoint | Keterangan | Auth? |
|--------|----------|------------|-------|
| POST | `/auth/register` | Register user baru | x |
| POST | `/auth/login` | Login user | x |
| GET | `/users` | List semua user | v |
| GET | `/users/:id` | Detail user | v |
| POST | `/posts` | Buat post baru | v |
| GET | `/posts` | List semua post | v |
| GET | `/posts/my-posts` | Post saya | v |
| PATCH | `/posts/:id` | Update post | v |
| DELETE | `/posts/:id` | Hapus post | v |

## Setup
```
# Start development server
npm run start:dev

# Build project
npm run build

# Run tests
npm run test

# Run E2E tests
npm run test:e2e

# Format code
npm run format

# Lint code
npm run lint
```