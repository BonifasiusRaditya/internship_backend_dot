# Challenge Backend Typescript (Penjelasan Pattern dan Postman Test Case)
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

## Test Case

### [POST] /auth/register (email belum terdaftar)
![picture 0](https://i.imgur.com/G4yFMwH.png)  

### [POST] /auth/register (email sudah terdaftar)
![picture 1](https://i.imgur.com/ysH9AYt.png)  

### [POST] /auth/login (berhasil)
![picture 2](https://i.imgur.com/Js1aN2d.png)  

### [POST] /auth/login (gagal)
![picture 3](https://i.imgur.com/FCsScee.png)  
![picture 4](https://i.imgur.com/tFs3NR1.png)  

## [GET] /users (token session valid)
![picture 5](https://i.imgur.com/zfHFZ4C.png)  

### [GET] /users (token session invalid)
![picture 6](https://i.imgur.com/KTrZq5W.png)  

## [GET] /posts (cek post)
![picture 7](https://i.imgur.com/Mydrxzt.png)  

## [GET] /posts/:id (cek post sesuai id post nya)
![picture 8](https://i.imgur.com/Q1f0PoQ.png)  

## [GET] /posts/my-posts (cek post sesuai token session)
![picture 10](https://i.imgur.com/gUNFJ3D.png)  

## [POST] /posts (buat post baru)
![picture 9](https://i.imgur.com/KRKw1kX.png)  

## [PATCH] /posts/:id (update post)
![picture 11](https://i.imgur.com/g9lU8Gj.png)  

## [DELETE] /posts/:id (hapus post)
![picture 12](https://i.imgur.com/LBXMCFr.png)  
