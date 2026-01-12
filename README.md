# Movie Search (Bootstrap UI)

React + Vite + Bootstrap 5 movie search app using the OMDb API.

## Run
```bash
npm install
npm run dev
```

## Notes
- The OMDb API key is hardcoded in `src/App.jsx` for teaching simplicity.
- You can later move it to an env variable if you want:
  - `.env`:
    ```
    VITE_OMDB_API_KEY=your_key
    ```
  - then:
    `const API_KEY = import.meta.env.VITE_OMDB_API_KEY;`
