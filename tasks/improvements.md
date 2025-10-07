# L-Storage Library Improvements

A comprehensive list of potential improvements for the `@marcelrsoub/l-storage` library, organized by priority.

---

## 🔴 Critical Priority

### 1. Fix Type Safety Issues

**Location:** `src/storage.ts:63, 85, 104`

**Issue:** Using `null as any` which defeats the purpose of type safety.

**Impact:** High - undermines the core value proposition of the library

**Solution:**
- Update return types to properly reflect nullable values
- Consider using `z.ZodDefault` type guards instead of internal property access
- Update TypedStorage interface to return `T | null` or `T` based on schema

```typescript
// Instead of:
return null as any;

// Use proper typing:
get<K extends keyof T>(key: K): z.infer<T[K]> | null {
  // ... implementation
}
```

### 2. Remove @ts-ignore Comments

**Location:** `src/storage.ts:38, 45`

**Issue:** Accessing Zod internal properties with `@ts-ignore` is fragile and may break with Zod updates.

**Impact:** High - potential breaking changes with Zod version updates

**Solution:**
- Use Zod's public API: check if schema is `ZodDefault` using `instanceof`
- Create helper type guards:

```typescript
import { ZodDefault } from 'zod';

private hasDefaultValue(schema: z.ZodType): schema is ZodDefault<any> {
  return schema instanceof ZodDefault;
}

private getDefaultValue<K extends keyof T>(schema: T[K]): z.infer<T[K]> | null {
  if (this.hasDefaultValue(schema)) {
    return schema._def.defaultValue();
  }
  return null;
}
```

### 3. Fix Build System

**Location:** `package.json:21`

**Issue:** Build script creates incorrect output structure for dual ESM/CJS exports

**Impact:** Medium-High - may cause import issues for consumers

**Solution:**
- Replace current build with `tsup` or proper dual build
- Update package.json exports to match actual build output

```json
{
  "scripts": {
    "build": "tsup src/index.ts --format cjs,esm --dts --clean"
  },
  "devDependencies": {
    "tsup": "^8.0.0"
  }
}
```

---

## 🟡 High Priority

### 4. Add Comprehensive Linting & Formatting

**Missing:** ESLint, Prettier, EditorConfig

**Impact:** Medium - affects code quality and consistency

**Solution:**
- Add ESLint with TypeScript support
- Add Prettier with sensible defaults
- Add EditorConfig for consistent formatting

```bash
# Install dependencies
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install -D prettier eslint-config-prettier
```

### 5. Improve Error Handling

**Location:** `src/storage.ts:89-105`

**Issue:** Silent failures in non-strict mode can hide bugs

**Impact:** Medium - harder to debug issues in production

**Solution:**
- Add optional error callback for non-strict mode
- Log warnings in development
- Add error event emitter

```typescript
interface StorageOptions {
  prefix?: string;
  strict?: boolean;
  onError?: (error: TypedStorageError) => void;
}
```

### 6. Add Missing Utility Methods

**Missing:** Useful methods for common operations

**Impact:** Medium - improves DX

**Methods to add:**
- `getAll(): Record<keyof T, unknown>` - Get all stored values
- `entries(): [keyof T, any][]` - Get key-value pairs
- `size(): number` - Count stored items
- `isEmpty(): boolean` - Check if storage is empty

### 7. Add Test Coverage Reporting

**Missing:** Coverage configuration and reporting

**Impact:** Medium - quality assurance

**Solution:**
```json
{
  "scripts": {
    "test:coverage": "vitest run --coverage"
  },
  "devDependencies": {
    "@vitest/coverage-v8": "^3.0.8"
  }
}
```

### 8. Add CI/CD Pipeline

**Missing:** GitHub Actions for testing and publishing

**Impact:** Medium - automation and reliability

**Solution:**
Create `.github/workflows/ci.yml`:

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
      - run: npm run build
```

---

## 🟢 Medium Priority

### 9. Expand Test Coverage

**Current:** Basic happy path tests only

**Missing:**
- Non-strict mode edge cases
- Storage quota exceeded scenarios
- Concurrent access patterns
- Invalid JSON in localStorage
- Schema validation edge cases
- Default value edge cases with complex types

**Solution:**
Add test suites for:
```typescript
describe('Non-strict mode', () => {
  it('should handle invalid JSON gracefully', () => {
    localStorage.setItem('test:key', '{invalid json}');
    const storage = createTypedStorage({ key: z.string() }, { strict: false });
    expect(storage.get('key')).toBe(null); // or default
  });
});

describe('Storage quota', () => {
  it('should throw appropriate error when quota exceeded', () => {
    // Test with large data
  });
});
```

### 10. Add SessionStorage Support

**Feature:** Support multiple storage backends

**Impact:** Medium - increases library utility

**Solution:**
```typescript
interface StorageOptions {
  backend?: Storage; // defaults to localStorage
}

const sessionStorage = createTypedStorage(schemas, {
  backend: window.sessionStorage
});
```

### 11. Add Storage Event Listeners

**Feature:** React to storage changes from other tabs/windows

**Impact:** Medium - enables cross-tab synchronization

**Solution:**
```typescript
interface TypedStorage<T> {
  onChange(key: keyof T, callback: (value: any) => void): () => void;
}
```

### 12. Improve TypeScript Configuration

**Location:** `tsconfig.json`

**Improvements:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "sourceMap": true,
    "declarationMap": true
  }
}
```

### 13. Add Examples Directory

**Missing:** Runnable examples for common use cases

**Structure:**
```
examples/
  ├── basic-usage.ts
  ├── with-react.tsx
  ├── with-defaults.ts
  ├── multi-schema.ts
  └── error-handling.ts
```

### 14. Add CHANGELOG.md

**Missing:** Version history and migration guides

**Tool:** Use `changesets` or `release-please`

```bash
npm install -D @changesets/cli
npx changeset init
```

---

## 🔵 Low Priority / Nice-to-Have

### 15. Add Schema Migration Support

**Feature:** Handle breaking schema changes gracefully

**Example:**
```typescript
const storage = createTypedStorage({
  user: z.object({ name: z.string() })
}, {
  version: 2,
  migrations: {
    1: (data) => ({ ...data, version: 2 }),
  }
});
```

### 16. Add Batch Operations

**Feature:** Set/get multiple keys atomically

```typescript
storage.setMany({
  theme: 'dark',
  user: { name: 'John', age: 30 }
});

const { theme, user } = storage.getMany(['theme', 'user']);
```

### 17. Add TTL/Expiration Support

**Feature:** Auto-expire stored values

```typescript
storage.set('token', 'abc123', { ttl: 3600 }); // 1 hour
```

### 18. Add Custom Serializers

**Feature:** Support non-JSON serialization

```typescript
const storage = createTypedStorage(schemas, {
  serializer: {
    serialize: superjson.stringify,
    deserialize: superjson.parse
  }
});
```

### 19. Add Compression Support

**Feature:** Compress large values automatically

```typescript
const storage = createTypedStorage(schemas, {
  compress: true,
  compressionThreshold: 1024 // bytes
});
```

### 20. Add Encryption Support

**Feature:** Encrypt sensitive data

```typescript
const storage = createTypedStorage(schemas, {
  encryption: {
    key: 'secret-key',
    algorithm: 'AES-GCM'
  }
});
```

### 21. Add React Hooks Package

**New Package:** `@marcelrsoub/l-storage-react`

```typescript
function useStorage<K extends keyof T>(key: K) {
  const [value, setValue] = useState(() => storage.get(key));

  useEffect(() => {
    // Subscribe to changes
  }, [key]);

  return [value, (v) => storage.set(key, v)] as const;
}
```

### 22. Add Pre-commit Hooks

**Tool:** Husky + lint-staged

```json
{
  "devDependencies": {
    "husky": "^9.0.0",
    "lint-staged": "^15.0.0"
  },
  "lint-staged": {
    "*.ts": ["eslint --fix", "prettier --write"]
  }
}
```

### 23. Add Commit Linting

**Tool:** Commitlint with conventional commits

```bash
npm install -D @commitlint/cli @commitlint/config-conventional
```

### 24. Add Bundle Size Analysis

**Tool:** size-limit

```json
{
  "devDependencies": {
    "size-limit": "^11.0.0",
    "@size-limit/preset-small-lib": "^11.0.0"
  },
  "size-limit": [
    {
      "path": "dist/index.js",
      "limit": "5 KB"
    }
  ]
}
```

### 25. Add API Documentation

**Tool:** TypeDoc

```bash
npm install -D typedoc
npx typedoc --out docs src/index.ts
```

### 26. Add Security Policy

**File:** `SECURITY.md`

Document security practices and vulnerability reporting.

### 27. Add Plugin/Middleware System

**Feature:** Extensibility for custom behaviors

```typescript
const storage = createTypedStorage(schemas, {
  plugins: [
    loggingPlugin(),
    validationPlugin(),
    metricsPlugin()
  ]
});
```

### 28. Add Size Limits & Validation

**Feature:** Prevent storing excessively large values

```typescript
const storage = createTypedStorage(schemas, {
  maxItemSize: 1024 * 100, // 100KB
  maxTotalSize: 1024 * 1024 * 5 // 5MB
});
```

### 29. Performance Optimizations

**Ideas:**
- Memoize parsed schemas
- Cache validation results
- Lazy parse JSON only when needed
- Add debouncing for rapid writes

### 30. Add Observable/Reactive Pattern

**Integration:** RxJS or custom observers

```typescript
storage.observe('theme').subscribe(theme => {
  console.log('Theme changed:', theme);
});
```

---

## Implementation Roadmap

### Phase 1: Critical Fixes (Week 1)
- Items #1-3

### Phase 2: Quality & Tooling (Week 2-3)
- Items #4-8

### Phase 3: Features & DX (Week 4-6)
- Items #9-14

### Phase 4: Advanced Features (Future)
- Items #15-30 (as needed)

---

## Metrics

- **Current Package Size:** Unknown (need to build)
- **Current Test Coverage:** Unknown (need coverage reporting)
- **Current TypeScript Strictness:** 7/10
- **Current Documentation:** 6/10
- **Current DX:** 7/10

## Target Metrics

- **Package Size:** < 5KB minified + gzipped
- **Test Coverage:** > 90%
- **TypeScript Strictness:** 10/10
- **Documentation:** 9/10
- **DX:** 9/10
