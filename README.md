# api-tester

A browser HTTP client with request collections, a request editor, environment variables, and a response pane.

Seeded with an **httpbin** collection (`{{baseUrl}}` → `https://httpbin.org`). Headers and the URL interpolate `{{env}}` tokens. History keeps the last 40 exchanges in `localStorage`.

## Run

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173). You should see **httpbin** on the left, a GET editor in the middle, and an empty response until you hit **Send**.

```bash
npm run build
npm run preview
```

## Notes

- `GET 404` is in the seed so you can watch a failed status in the response pane.
- **Clear requests** empties the collection; **Load sample collection** restores the seed.
- Unresolved `{{tokens}}` are blocked — they never fire a half-built request.

![api-tester](docs/bench.png)

## Browser networking

Requests are sent by the browser, so the target API must allow the page origin through CORS. An API that works in a terminal may still reject browser requests.
