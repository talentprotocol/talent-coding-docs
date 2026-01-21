# Talent Coding Guidelines

## Architecture Rules (Enforced)

### Use axios, not fetch

```typescript
// ❌ Linter error
const res = await fetch('/api/profile');

// ✅ Required
const res = await axios.get('/api/profile');
```

### Components use hooks, not API routes

```typescript
// ❌ Linter error - direct API call in component
const data = await axios.get('/api/profile');

// ✅ Required - use hooks
const { data } = useProfile({ profileId });
```

### Hooks must use isServer pattern

```typescript
// ✅ Required pattern in hooks
queryFn: async () => {
  if (isServer) {
    return fetchProfile({ talentId }); // Direct service call
  }
  return axios.get('/api/profile').then(r => r.data); // API route
}
```

### Services must use unstable_cache

```typescript
// ✅ Required for services (except mutations)
export const fetchProfile = unstable_cache(
  async (options) => {
    return axios.get(`${API_URL}/profile`);
  },
  ["profile"],
  { revalidate: 300 }
);
```

Exceptions: internal helpers (`_prefixed`), mutations (POST/PUT/PATCH/DELETE).

---

## Tailwind Rules (Enforced)

### Semantic colors only

```typescript
// ❌ Linter error
className="bg-gray-100 text-blue-500 border-red-300"

// ✅ Required - semantic tokens
className="bg-muted text-foreground border-border"
```

Allowed: `background`, `foreground`, `card`, `muted`, `accent`, `primary`, `secondary`, `destructive`, `warning`, `success`, `border`, `input`, `ring`, plus `-foreground` variants.

### Design system values only

```typescript
// ⚠️ Warning - arbitrary values
className="p-[13px] text-[17px] rounded-[7px]"

// ✅ Use scale values
className="p-4 text-base rounded-lg"
```

---

## TypeScript Rules (Enforced)

### Strict mode enabled

- `noUncheckedIndexedAccess` — array/object access may be `undefined`
- `isolatedModules` — each file compiled independently

### Underscore prefix for intentional unused

```typescript
// ❌ Linter error
const unused = getValue();

// ✅ Allowed - underscore prefix
const _intentionallyUnused = getValue();
```

---

## Conventions (Not Enforced)

These aren't linted but are team standards.

### CACHE_TAGS for query keys

Use constants from `@talent/data/constants` instead of string literals. This ensures cache invalidation works consistently across the app and prevents typos.

```typescript
// ❌ Avoid
queryKey: ["profile", profileId]

// ✅ Preferred
queryKey: [CACHE_TAGS.TALENT_PROFILE_QUERY, profileId]
```

### useSuspenseQuery + Skeletons

Prefer `useSuspenseQuery` over `useQuery` for data that's always needed. Wrap with Suspense boundaries and skeleton fallbacks that match the final layout.

```tsx
<Suspense fallback={<ProfileSkeleton />}>
  <ProfileHeader profileId={id} />
</Suspense>
```

Skeletons live in `@talent/ui/components/common/skeletons/`.

### Named imports, no barrel files

Always use named imports and import directly from the file, not from `index.ts` barrels. This speeds up builds and makes dependencies explicit.

```typescript
// ❌ Avoid
import Button from "@talent/ui";
import { Button } from "@talent/ui";

// ✅ Preferred
import { Button } from "@talent/ui/components/ui/button";
```

### Shared packages first

Default to shared packages before creating app-specific code. This reduces duplication and keeps the codebase consistent.

| Package | Purpose |
|---------|---------|
| `@talent/data` | Services, hooks, types, constants |
| `@talent/ui` | Shared UI components (shadcn/ui base) |
| `@talent/query` | TanStack Query configuration |

Only create app-specific code when the functionality is truly unique to one app.

---

## Quick Reference

```
❌ fetch()           → ✅ axios
❌ API call in component → ✅ use hook
❌ bg-gray-100       → ✅ bg-muted
❌ text-[17px]       → ✅ text-base
❌ const unused      → ✅ const _unused
```
