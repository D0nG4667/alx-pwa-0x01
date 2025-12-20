# 🎬 CineSeek API Explorer (alx-project-0x14)

This project explores the **MoviesDatabase API (TMDB)** to understand its documentation, endpoints, and integration requirements.  
The goal is to master RESTful connections by reviewing API structure, authentication, and best practices for building a movie discovery application.

---

## API Overview

The **TMDB API** provides access to a vast movie and TV database contributed by a global community.  
Key features include:

- **Movie and TV data**: Titles, genres, release dates, ratings, and cast/crew information.
- **Search and discovery**: Filter by year, genre, or keywords.
- **Images and posters**: Access to high-quality images and backdrops.
- **International support**: Data available in multiple languages.
- **Pagination**: Efficient browsing through large datasets.

---

## Version

The current version of the TMDB API is **v3.0**.

---

## Available Endpoints

- **/titles** – Fetch movie and TV show data, supports filtering by year and genre.  
- **/search/movie** – Search for movies by title keywords.  
- **/search/tv** – Search for TV shows.  
- **/movie/{id}** – Retrieve detailed information about a specific movie.  
- **/tv/{id}** – Retrieve detailed information about a specific TV show.  
- **/person/{id}** – Get details about actors, directors, or crew members.  
- **/images/{id}** – Access posters, backdrops, and other media assets.  

---

## Request and Response Format

### Request Example

```http
GET https://api.themoviedb.org/3/movie/550?api_key=YOUR_API_KEY
```

### Response Example

```json
{
  "id": 550,
  "title": "Fight Club",
  "release_date": "1999-10-15",
  "genres": [
    { "id": 18, "name": "Drama" }
  ],
  "overview": "A ticking-time-bomb insomniac and a soap salesman..."
}
```

- **Requests** are typically made via `GET` or `POST` with query parameters or JSON bodies.  
- **Responses** are JSON objects containing movie metadata, arrays for genres, and nested objects for cast/crew.

---

## Authentication

- Authentication is required via **API key**.  
- Two methods are supported:
  - **Query parameter**: `?api_key=YOUR_API_KEY`
  - **Authorization header**: `Authorization: Bearer YOUR_API_KEY`
- API keys must be stored securely in environment variables.

---

## 🔐 Environment Setup

Create a `.env.local` file in the root of your project and add:

```env
MOVIE_API_KEY=your_tmdb_api_key_here
```

Then access it in your code using:

```ts
process.env.MOVIE_API_KEY
```

Never commit `.env.local` to version control.

---

## Error Handling

Common error responses:

- **401 Unauthorized** – Invalid or missing API key.  
- **404 Not Found** – Requested resource does not exist.  
- **429 Too Many Requests** – Rate limit exceeded.  
- **500 Internal Server Error** – Unexpected server issue.  

Best practices:

- Use `try/catch` blocks around fetch calls.  
- Check `resp.ok` before parsing JSON.  
- Display user-friendly error messages.

---

## Usage Limits and Best Practices

- **Rate limits**: TMDB enforces request limits per second/minute.  
- **Pagination**: Use `page` query parameter to navigate results.  
- **Caching**: Cache responses to reduce API calls.  
- **Localization**: Use `language` parameter for international audiences.  
- **Environment variables**: Never expose API keys in client-side code.  

---

## ✅ PWA Integration

To make CineSeek installable and offline-capable, the app was enhanced with Progressive Web App (PWA) features using `next-pwa`.

### 1. Manifest Configuration

- Created `public/manifest.json` with app metadata, icons, and display settings.
- Linked it in `_document.tsx`:

```tsx
<link rel="manifest" href="/manifest.json" />
```

### 2. Apple Touch Icon

- Added `public/apple-touch-icon.png` (180×180).
- Linked it in `_document.tsx`:

```tsx
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
```

### 3. Service Worker Setup

- Installed and configured `next-pwa` in `next.config.js`.
- Generated `sw.js` and `workbox-*.js` files into `public/` during `next build`.

### 4. Turbopack Compatibility

- Disabled Turbopack to ensure compatibility with `next-pwa`:

```js
const nextConfig = {
  turbopack: false
};
```

### 5. Scripts

```json
"scripts": {
  "dev": "next dev --webpack",
  "build": "next build",
  "start": "next start"
}
```

### 6. Testing and Deployment

- Verified service worker registration and manifest loading via Chrome DevTools → Application tab.
- Deployed to Vercel using:

```bash
npm install -g vercel
vercel --prod
```

- Confirmed installability and offline support on mobile.

---

## 📁 `.env.example`

Create a file named `.env.example` in your project root to help collaborators set up their environment:

```env
# TMDB API Key (required)
MOVIE_API_KEY=your_tmdb_api_key_here
```

> ✅ Tip: Never commit your actual `.env.local` file. Use `.env.example` to document required variables.

---

## ⚙️ `next.config.js` with `next-pwa` and Webpack Compatibility

Here’s a clean, production-ready `next.config.js` that:

- Integrates `next-pwa`
- Disables Turbopack (forces Webpack)
- Prepares for service worker generation

```js
// next.config.js
const withPWA = require("next-pwa")({
  dest: "public",
  register: true,
  skipWaiting: true,
  disable: process.env.NODE_ENV === "development",
});

/** @type {import('next').NextConfig} */
const nextConfig = {
  turbopack: {}, // Force Webpack for next-pwa compatibility
  reactStrictMode: true,
};

module.exports = withPWA(nextConfig);
```

> 🔒 `disable: process.env.NODE_ENV === "development"` ensures the service worker is only active in production.

---

## 🧪 Final Checklist Before Deployment

- [x] `.env.local` or `environment` variables contains `MOVIE_API_KEY`
- [x] `manifest.json` is linked in `_document.tsx`
- [x] `apple-touch-icon.png` is in `public/`
- [x] `next.config.js` disables Turbopack and wraps with `next-pwa`
- [x] `sw.js` and `workbox-*.js` are generated in `public/` after `next build`
- [x] App is deployed to Vercel and installable on mobile

---

## Next Steps

This README sets the foundation for integrating TMDB into the CineSeek app.  
Future tasks will involve building components, setting up API routes, and managing state for filtering and pagination.