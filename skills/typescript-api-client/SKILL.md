---
name: typescript-api-client
description: Use when writing, changing, or reviewing the layer a TypeScript frontend uses to call an HTTP API — a typed API client or api/ module, a fetch or axios wrapper, base URL and auth headers, runtime validation of responses with zod, normalising errors and 422 field errors, 401 handling, or request cancellation. Triggers on "API client", "fetch wrapper", "axios instance", "typed API", "validate the response", "zod schema for the API", "handle 401", "API error handling", or a component calling fetch directly.
metadata:
  version: 1.0.0
---

# TypeScript API Client

A playbook for the one module every API call goes through: **typed by a schema that is checked at runtime, with one error type, one place for auth, and cancellation that passes straight through.** `react-data-hook` reads through it and `react-form` writes through it. Once it exists, neither of them calls `fetch` directly. Work through the steps in order; skip one only when it genuinely does not apply, and say why.

## Principles

- **One seam.** Base URL, auth, JSON encoding and error normalisation live in one `request` function. Changing how the app authenticates is then a one-file edit, not a hunt through thirty components.
- **Validate at the boundary.** `await res.json() as Article` is a cast, not a check. Parse every response with a schema, so a backend change fails loudly at the seam, not three screens later as `Cannot read properties of undefined`.
- **One error type.** A network failure, an HTTP error, and a response that breaks the contract all become an `ApiError` with a `kind`, a `status`, and field errors in the stack's shared `{ errors: [{ field, detail }] }` shape.
- **Components see the domain, not the wire.** Unwrap envelopes and rename keys inside the schema, so `data.attributes.created_at` becomes `article.createdAt` once, in one place.

## 0. Read the app first

```bash
ls src/api src/services src/lib 2>/dev/null                            # an existing client to extend
grep -rlE "axios\.create|ky\.create|openapi-fetch|createClient" src | head
grep -E '"(zod|valibot|axios|@tanstack/react-query|swr)"' package.json
ls openapi.* swagger.* 2>/dev/null                                      # a spec to generate types from
```

- **An existing client or axios instance:** extend it and bring it up to these principles. A second client beside it splits the seam in two.
- **An OpenAPI spec:** generate the types (`openapi-typescript`) instead of writing them by hand, and keep the error handling below.
- **No validation library:** zod is the default. If the project is strict about dependencies, ask before adding it.

**Done when:** you know whether you're extending a client or creating one, and which validation library the app uses.

## 1. Write the one request function

```ts
// src/api/client.ts
import { z } from "zod";

// Same-origin in the browser. Node's fetch needs an absolute URL, so tests set one.
export const apiConfig = { baseUrl: "/api/v1" };

export type FieldError = { field?: string | undefined; detail: string };
export type ApiErrorKind = "network" | "http" | "contract";

export class ApiError extends Error {
  readonly kind: ApiErrorKind;
  readonly status: number; // 0 when no response arrived
  readonly errors: FieldError[];

  constructor(kind: ApiErrorKind, status: number, errors: FieldError[]) {
    super(errors[0]?.detail ?? `Request failed (${status})`);
    this.name = "ApiError";
    this.kind = kind;
    this.status = status;
    this.errors = errors;
  }

  /** `{ title: "Title can't be blank", form: "…" }`: ready for a form's error state. */
  fieldErrors(): Record<string, string> {
    const out: Record<string, string> = {};
    for (const e of this.errors) out[e.field ?? "form"] ??= e.detail;
    return out;
  }
}

const ErrorBody = z.object({
  errors: z.array(z.object({ field: z.string().optional(), detail: z.string() })),
});

type RequestOptions = {
  method?: "GET" | "POST" | "PUT" | "PATCH" | "DELETE";
  body?: unknown;
  signal?: AbortSignal | undefined;
};

export async function request<S extends z.ZodType>(
  path: string,
  schema: S,
  { method = "GET", body, signal }: RequestOptions = {},
): Promise<z.output<S>> {
  let res: Response;
  try {
    res = await fetch(`${apiConfig.baseUrl}${path}`, {
      method,
      signal: signal ?? null,
      credentials: "include", // or an Authorization header: match how the app authenticates
      headers: {
        Accept: "application/json",
        ...(body === undefined ? {} : { "Content-Type": "application/json" }),
      },
      body: body === undefined ? null : JSON.stringify(body),
    });
  } catch (err) {
    if (err instanceof DOMException && err.name === "AbortError") throw err; // a cancel is not a failure
    throw new ApiError("network", 0, [{ detail: "Network error. Check your connection and try again." }]);
  }

  const json = parseJson(await res.text());

  if (!res.ok) {
    if (res.status === 401) onUnauthorized();
    const parsed = ErrorBody.safeParse(json);
    throw new ApiError("http", res.status,
      parsed.success ? parsed.data.errors : [{ detail: `Request failed (${res.status})` }]);
  }

  const parsed = schema.safeParse(json);
  if (!parsed.success) {
    console.error(`[api] ${method} ${path} broke its contract`, parsed.error.issues); // → your error tracker
    throw new ApiError("contract", res.status, [{ detail: "Unexpected response from the server." }]);
  }
  return parsed.data;
}

function parseJson(text: string): unknown {
  if (!text) return null; // 204 No Content: validate it with z.null()
  try {
    return JSON.parse(text);
  } catch {
    return undefined; // a proxy's HTML error page is not JSON
  }
}

function onUnauthorized(): void {
  // The one place for "session expired": clear the session and send the user to sign in.
}
```

**Done when:** every way a call can fail (offline, `4xx`/`5xx`, an HTML error page, a wrong shape) ends as an `ApiError` with the right `kind`, and an abort still arrives as an `AbortError`.

## 2. Give each endpoint a typed function and a schema

```ts
// src/api/articles.ts
import { z } from "zod";
import { request } from "./client";

// The JSON:API body rails-api-endpoint returns, unwrapped and renamed here, once.
const ArticleResource = z
  .object({
    data: z.object({
      id: z.string(),
      attributes: z.object({
        title: z.string(),
        body: z.string(),
        published: z.boolean(),
        created_at: z.string(),
      }),
    }),
  })
  .transform(({ data }) => ({
    id: data.id,
    title: data.attributes.title,
    body: data.attributes.body,
    published: data.attributes.published,
    createdAt: data.attributes.created_at,
  }));

export type Article = z.output<typeof ArticleResource>;
export type ArticleInput = { title: string; body: string };

export function getArticle(id: string, signal?: AbortSignal): Promise<Article> {
  return request(`/articles/${encodeURIComponent(id)}`, ArticleResource, { signal });
}

export function createArticle(input: ArticleInput, signal?: AbortSignal): Promise<Article> {
  return request("/articles", ArticleResource, { method: "POST", body: { article: input }, signal });
}

export function deleteArticle(id: string): Promise<null> {
  return request(`/articles/${encodeURIComponent(id)}`, z.null(), { method: "DELETE" });
}
```

- Derive types from schemas (`z.output<typeof …>`), so the type and the runtime check can't drift apart.
- Encode every path parameter. An id containing `/` or `?` would otherwise reach a different endpoint.

**Done when:** each endpoint has one function with a schema, and `grep -rnE "fetch\(|axios\." src --include=*.tsx` finds no component or hook calling HTTP directly.

## 3. Read and write through it

```tsx
// Reading, with TanStack Query (see react-data-hook)
const article = useQuery({
  queryKey: ["article", id],
  queryFn: ({ signal }) => getArticle(id, signal),
});

// Writing, inside react-form's submit handler
try {
  const article = await createArticle(values);
  onCreated(article.id);
} catch (err) {
  if (err instanceof ApiError && err.status === 422) setErrors(err.fieldErrors());
  else setErrors({ form: err instanceof Error ? err.message : "Something went wrong" });
}
```

Branch on `instanceof ApiError` and its `kind` or `status`, never on message text. Messages are for people; `kind` and `status` are for code.

**Done when:** hooks and forms import endpoint functions only, and a `422` lands on the form's fields through `fieldErrors()`.

## 4. Test the seam

```ts
// src/api/articles.test.ts (msw v2)
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";
import { ApiError, apiConfig } from "./client";
import { createArticle, getArticle } from "./articles";

const server = setupServer();
beforeAll(() => {
  apiConfig.baseUrl = "http://localhost/api/v1";
  server.listen({ onUnhandledRequest: "error" });
});
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it("returns the unwrapped domain object", async () => {
  server.use(http.get("*/articles/1", () => HttpResponse.json({
    data: { id: "1", attributes: { title: "Hi", body: "…", published: false, created_at: "2026-01-01T00:00:00Z" } },
  })));
  await expect(getArticle("1")).resolves.toMatchObject({ id: "1", title: "Hi", createdAt: "2026-01-01T00:00:00Z" });
});

it("maps a 422 onto field errors", async () => {
  server.use(http.post("*/articles", () =>
    HttpResponse.json({ errors: [{ field: "title", detail: "Title can't be blank" }] }, { status: 422 })));
  const err = await createArticle({ title: "", body: "x" }).catch((e: unknown) => e);
  expect(err).toBeInstanceOf(ApiError);
  expect((err as ApiError).fieldErrors()).toEqual({ title: "Title can't be blank" });
});

it("rejects a response that breaks the contract", async () => {
  server.use(http.get("*/articles/1", () => HttpResponse.json({ data: { id: 1 } })));
  await expect(getArticle("1")).rejects.toMatchObject({ kind: "contract" });
});

it("turns a proxy's HTML error page into an HTTP error", async () => {
  server.use(http.get("*/articles/1", () => new HttpResponse("<html>Bad Gateway</html>", { status: 502 })));
  await expect(getArticle("1")).rejects.toMatchObject({ kind: "http", status: 502 });
});
```

**Done when:** tests cover the happy path, a `422`, a broken contract and a non-JSON error, all through the network layer with nothing mocked inside the client.

## Stop and ask

Check with a human before you:

- paper over endpoints that answer errors in *different* shapes. Map them in `request` if you must, but flag it: fixing the backend is an API contract change;
- change where the auth token lives (cookie or storage) or how refresh works. That is a security decision;
- add a dependency (zod, a code generator) to a project that doesn't use one.

## Common mistakes this skill prevents

- `res.json() as T` — compiles, then lies at runtime.
- Assuming `fetch` rejects on `4xx`/`5xx` — it resolves; check `res.ok`.
- `res.json()` on a proxy's HTML page — "Unexpected token '<'" instead of a useful error.
- A cancelled request shown as "Request failed" — an `AbortError` is not something to show the user.
- The base URL and auth header copied into every component.
- `` `/articles/${id}` `` with an unencoded id.
- `catch (e) { setError(e.message) }` on an `unknown` — narrow with `instanceof ApiError` first.

## Checklist before you call it done

- [ ] An existing client was extended, or a single new one created.
- [ ] One `request` function owns base URL, auth, JSON and errors.
- [ ] Every response is parsed by a schema; types are derived from schemas.
- [ ] All failures become an `ApiError` with `kind`, `status` and `{ field, detail }` errors; an abort stays an `AbortError`.
- [ ] `401` is handled in one place.
- [ ] Path parameters are encoded; no component calls `fetch` or axios directly.
- [ ] Tests cover success, `422`, a contract break and a non-JSON error.

## Report back

Tell the human the endpoint functions added or changed, the schemas behind them, which components now go through the client, and the test results.
