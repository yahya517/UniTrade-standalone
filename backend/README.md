# Backend

The API connects to MongoDB using `MONGODB_URI`. If it is not set, it uses the
local MongoDB database at `mongodb://127.0.0.1:27017/unitrade`.

1. Copy `.env.example` to `.env` if you need to set a different MongoDB URI.
2. Run `npm install` once.
3. Run `npm start` (or `npm run dev` while developing).

The API starts on `http://localhost:5000` after MongoDB connects successfully.
