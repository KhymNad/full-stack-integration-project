# InventoryHub — Copilot Reflection (Activity 4)

## How Copilot Helped
- **Integration scaffolding:** Suggested `HttpClient` usage and the initial `OnInitializedAsync` pattern for fetching `/api/productlist`.
- **Debugging (Activity 2):** Proposed CORS middleware, route updates (from `/api/products` to `/api/productlist`), and try/catch patterns for malformed JSON.
- **JSON structuring (Activity 3):** Helped shape the nested `Category` object and validated the JSON structure against typical DTO patterns.
- **Optimization (Activity 4):** Prompted ideas for a typed API client service with client-side caching, and server-side `IMemoryCache` to reduce load.

## Challenges & Resolutions
- **CORS errors:** Resolved by enabling `UseCors` with permissive policy during development.
- **Route mismatch:** Front-end was calling `/api/products`; updated to `/api/productlist` in a single service to avoid future drift.
- **Malformed JSON:** Added robust deserialization with `JsonSerializerOptions` and error handling fallbacks.
- **Redundant calls:** Introduced client-side caching (TTL 60s) and server-side `IMemoryCache` (TTL 2 min).

## What I Learned
- Centralizing API access in a **typed client** improves maintainability and testing.
- Copilot is most effective when used iteratively: generate → review → refine → test.
- Pairing client caching with server caching delivers smoother UX and lighter server load without adding complexity.
