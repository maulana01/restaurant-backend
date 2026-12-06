# Restaurant Backend (Sans Co Cafe)

REST API for a cafe ordering system, built in 2023. Orders are placed per table, the cashier takes payment, and the kitchen sees the order queue in real time.

It serves two frontends:
- [Admin dashboard](https://github.com/maulana01/admin.sansco) (Remix + TypeScript) for the owner and cashier
- [Kitchen app](https://github.com/maulana01/restaurant-frontend-chef-skripsi) (React Native) for kitchen staff

## Features
- Order flow with statuses: new, paid, processed, finished, cancelled, closed per table
- Real-time updates to the dashboard and kitchen over Socket.IO
- Online payment through Tripay and Doku, with signature-verified payment notifications
- Menu and category management with image upload to Cloudinary
- User accounts with argon2 password hashing, JWT login, and password reset by email (Nodemailer)

## Stack
Node.js · Express · Sequelize · PostgreSQL · Socket.IO · Cloudinary · Nodemailer · Tripay · Doku

## Running it

```bash
npm install
cp .env.example .env   # then fill in your own values
npx sequelize-cli db:migrate
npm run start:dev
```

The API runs on `http://localhost:4000/api/v1` by default.

## License

[MIT](LICENSE)
