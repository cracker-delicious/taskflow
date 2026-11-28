# Milestone 1 — Frontend Step 2: Request-Scoped DbClient & SSR Router Integration (src/router.tsx & src/client/caches/)

ใน Step สุดท้ายของ Milestone 1 เราจะเชื่อม **TanStack DB (`DbClient`)** เข้ากับสถาปัตยกรรม SSR ของ **TanStack Start** และ **TanStack Router** อย่างปลอดภัย 100% ด้วยการสร้าง `DbClient` ชุดใหม่ต่อหนึ่ง Request (`getRouter()`) ผูกเข้ากับ Router Context และเปิดใช้งานการ Dehydrate/Hydrate รวมถึง Live Query Streaming ข้าม Server-to-Client ผ่าน `routerWithDbClient`

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/client/caches/use-app-db.ts` | Cache Hook กลาง (`useAppDb`) สำหรับดึง `DbClient` ประจำ Request จาก `DbProvider` เพื่อใช้ Materialize Collections และสั่ง Transactions |
| 2 | `src/routes/__root.tsx` | อัปเดต Root Route Context (`AppRouterContext`) ให้รองรับทั้ง `queryClient` และ `dbClient` แบบ Type-safe ทั่วทั้งแอปพลิเคชัน |
| 3 | `src/router.tsx` | สร้าง `new DbClient({ queryClient })` ภายใน `getRouter()` แล้วประกอบเข้ากับ `setupRouterSsrQueryIntegration` และ `routerWithDbClient` |

### แผนภาพสถาปัตยกรรม SSR Request Isolation & Provider Wrapping

```mermaid
flowchart TD
    REQ["Incoming HTTP Request (SSR / Client)"] --> GET_ROUTER["getRouter() (src/router.tsx)"]
    GET_ROUTER --> QC["createQueryClient()\n(Request-Scoped QueryClient)"]
    QC --> DBC["new DbClient({ queryClient })\n(Request-Scoped DbClient)"]

    DBC --> ROUTER["createTanStackRouter({ context: { queryClient, dbClient } })"]
    ROUTER --> SSR_Q["setupRouterSsrQueryIntegration\n(Wraps QueryClientProvider + Query SSR Stream)"]
    SSR_Q --> SSR_DB["routerWithDbClient\n(Wraps DbProvider + DB Dehydrate/Hydrate Stream)"]

    SSR_DB --> LOADERS["Route Loaders (src/routes/**)\ncontext.dbClient.collection(...).preload()"]
    SSR_DB --> HOOKS["Feature Hooks (src/client/features/**/hooks/)\nuseAppDb() & useLiveQuery()"]
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 ทำไมจึงห้ามสร้าง `DbClient` แบบ Module-Level Singleton?

ในฝั่ง Browser แอปพลิเคชันทำงานบนเครื่องของผู้ใช้เพียงคนเดียว แต่ใน **TanStack Start SSR** โปรเซส Node/Bun ของเซิร์ฟเวอร์ต้องรองรับ Request จากผู้ใช้หลายสิบคนพร้อมกันใน Memory เดียวกัน:
- หากเราสร้าง `export const dbClient = new DbClient(...)` หรือ `export const tasksCollection = createCollection(...)` ที่ระดับ Top-Level Module ข้อมูลโครงการและงานของ User A อาจค้างอยู่ใน Memory และถูกส่งไปแสดงผลบนหน้าจอของ User B
- **วิธีแก้ที่ถูกต้องตามมาตรฐาน TanStack DB SSR**:
  1. ในไฟล์ Collection (`src/client/caches/<module>/collections/*.collection.ts`) เราจะไม่สร้าง Collection จริงทันที แต่จะประกาศเป็น **Collection Descriptor** ด้วย `collectionOptions("id", (client) => queryCollectionOptions({ queryClient: client.requireDependency<QueryClient>("queryClient"), ... }))`
  2. ใน `getRouter()` (`src/router.tsx`) เราจะสร้าง `queryClient` ใหม่ต่อ Request แล้วส่งเข้าไปใน `new DbClient({ queryClient })` เพื่อให้ `client.requireDependency("queryClient")` ดึง `QueryClient` ของ Request นั้นๆ มาใช้โดยอัตโนมัติ

### 2.2 การทำงานร่วมกันระหว่าง `setupRouterSsrQueryIntegration` และ `routerWithDbClient`

เมื่อใช้ `@tanstack/react-router-ssr-query` คู่กับ `@tanstack/react-router-with-db` **ลำดับการประกอบ** ใน `src/router.tsx` มีความสำคัญมาก:
- `setupRouterSsrQueryIntegration({ router, queryClient })` จะหุ้ม `router.options.Wrap` ด้วย `<QueryClientProvider>` และผูกฟังก์ชัน `dehydrate`/`hydrate` ของ TanStack Query เข้ากับ Router
- `routerWithDbClient(router, dbClient)` จะอ่าน `router.options.Wrap`, `dehydrate` และ `hydrate` เดิมมา **Chain ต่อ** แล้วหุ้มชั้นนอกเพิ่มด้วย `<DbProvider client={dbClient}>` พร้อมจัดการ Stream ของ TanStack DB และเรียก `dbClient.cleanup()` อัตโนมัติหลัง Render ฝั่ง Server เสร็จสิ้น

ดังนั้นการเรียก `setupRouterSsrQueryIntegration` ก่อน แล้วค่อย `return routerWithDbClient(router, dbClient)` ทำให้ได้ Provider Tree ทั้งสองชั้นโดยไม่ทับกัน และไม่ต้องแก้ไข `src/client/core/screens/entry-point.tsx` แต่อย่างใด

### 2.3 การตรวจสอบ `DbClient` ใน `src/routes/__root.tsx`

เมื่อเพิ่ม `dbClient: DbClient` เข้าไปใน `createRootRouteWithContext<AppRouterContext>()` ทุกไฟล์ภายใต้ `src/routes/` จะสามารถเรียกใช้ `context.dbClient` ใน `beforeLoad` และ `loader` ได้แบบ Type-safe เต็มรูปแบบ (และ Type `ValidateRouter` ของ `routerWithDbClient` ก็บังคับให้ Router Context ต้องมี `dbClient` ด้วยเช่นกัน)

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้างไฟล์ `src/client/caches/use-app-db.ts`

สร้าง Hook กลางใน `src/client/caches/` เพื่อเป็น Gateway ให้ Feature Hooks เข้าถึง Request-Scoped `DbClient` ได้โดยไม่ต้องผูกกับรายละเอียดภายใน Provider โดยตรง:

**ไฟล์: `src/client/caches/use-app-db.ts`**
```typescript
import type { DbClient } from "@tanstack/react-db";
import { useDbClient } from "@tanstack/react-db";

export function useAppDb(): DbClient {
	return useDbClient();
}
```

**คำอธิบายโค้ด:**
- ใช้ `import type { DbClient }` แยกออกจาก Runtime Import `useDbClient` ตามกฎ `globals.md#3` และ Biome `useImportType`
- คืนค่า `DbClient` ที่มี Method `.collection(descriptor)` (ซึ่งคง Type Inference ของ Overloads ทั้งหมดจาก `@tanstack/db` ไว้อย่างครบถ้วน) และ `.createTransaction(...)` สำหรับส่งต่อให้ `createDbOptimisticAction` หรือ `runDbTransaction`

---

### 3.2 อัปเดต Root Route Context ใน `src/routes/__root.tsx`

เปิดไฟล์ `src/routes/__root.tsx` และอัปเดต Type ของ `createRootRouteWithContext` ให้เพิ่ม `dbClient: DbClient` เข้าไปคู่กับ `queryClient: QueryClient`:

**ไฟล์: `src/routes/__root.tsx`**
```tsx
import type { DbClient } from "@tanstack/react-db";
import type { QueryClient } from "@tanstack/react-query";
import { createRootRouteWithContext } from "@tanstack/react-router";

import { AppRootDocument } from "#/client/core/app-root";
import { EntryPoint } from "#/client/core/screens/entry-point";
import { NotFoundScreen } from "#/client/core/screens/not-found.screen";

import appCss from "#/client/styles/global.css?url";

export interface AppRouterContext {
	readonly queryClient: QueryClient;
	readonly dbClient: DbClient;
}

export const Route = createRootRouteWithContext<AppRouterContext>()({
	head: () => ({
		meta: [
			{
				charSet: "utf-8",
			},
			{
				name: "viewport",
				content: "width=device-width, initial-scale=1",
			},
			{
				title: "TaskFlow — ระบบจัดการโครงการและงาน",
			},
			{
				name: "description",
				content:
					"ระบบจัดการโครงการและงานที่สร้างด้วย TanStack Start, Drizzle ORM และ Better Auth",
			},
		],
		links: [
			{
				rel: "stylesheet",
				href: appCss,
			},
			{
				rel: "icon",
				type: "image/svg+xml",
				href: "/favicon-light.svg",
				media: "(prefers-color-scheme: light)",
			},
			{
				rel: "icon",
				type: "image/svg+xml",
				href: "/favicon-dark.svg",
				media: "(prefers-color-scheme: dark)",
			},
		],
	}),
	notFoundComponent: NotFoundScreen,
	shellComponent: AppRootDocument,
	component: EntryPoint,
});
```

**คำอธิบายโค้ด:**
- ประกาศ `AppRouterContext` ที่มีทั้ง `queryClient` และ `dbClient` แบบ `readonly`
- คงส่วน `head`, `notFoundComponent`, `shellComponent` (`AppRootDocument`) และ `component` (`EntryPoint`) ไว้เหมือนเดิมทั้งหมด

---

### 3.3 อัปเดต `src/router.tsx` เพื่อประกอบ `DbClient` และ `routerWithDbClient`

เปิดไฟล์ `src/router.tsx` แล้วเพิ่มการสร้าง `dbClient = new DbClient({ queryClient })` ต่อ Request พร้อมประกอบเข้ากับ `routerWithDbClient`:

**ไฟล์: `src/router.tsx`**
```typescript
import { DbClient } from "@tanstack/react-db";
import { createRouter as createTanStackRouter } from "@tanstack/react-router";
import { routerWithDbClient } from "@tanstack/react-router-with-db";
import { setupRouterSsrQueryIntegration } from "@tanstack/react-router-ssr-query";

import { createQueryClient } from "#/client/caches/global";
import { routeTree } from "./routeTree.gen";

export function getRouter() {
	const queryClient = createQueryClient();
	const dbClient = new DbClient({ queryClient });

	const router = createTanStackRouter({
		routeTree,
		context: {
			queryClient,
			dbClient,
		},
		scrollRestoration: true,
		defaultPreload: "intent",
		defaultPreloadStaleTime: 0,
	});

	setupRouterSsrQueryIntegration({ router, queryClient });

	return routerWithDbClient(router, dbClient);
}

declare module "@tanstack/react-router" {
	interface Register {
		router: ReturnType<typeof getRouter>;
	}
}
```

**คำอธิบายโค้ด:**
- `const dbClient = new DbClient({ queryClient });`: สร้าง `DbClient` ใหม่ทุกครั้งที่ `getRouter()` ถูกเรียก และฉีด `queryClient` เข้าไปเป็น Dependency เพื่อให้ Collection ต่างๆ เรียก `client.requireDependency<QueryClient>("queryClient")` ได้อย่างปลอดภัยใน Milestone 2–6
- `context: { queryClient, dbClient }`: ส่งทั้ง `queryClient` (สำหรับโมดูล Auth เดิมและ Loader ที่ยังไม่ย้าย) และ `dbClient` เข้าไปใน Router Context
- `setupRouterSsrQueryIntegration({ router, queryClient })`: ติดตั้ง SSR Integration ของ TanStack Query ก่อน
- `return routerWithDbClient(router, dbClient)`: หุ้มชั้นนอกด้วย `<DbProvider client={dbClient}>`, ผสาน SSR Dehydration/Hydration Stream ของ TanStack DB และคืน Router ที่พร้อมใช้งาน

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

เมื่อแก้ไขไฟล์ทั้ง 3 จุดเรียบร้อยแล้ว ให้รันชุดคำสั่งตรวจสอบทั้งหมด (และสามารถลองเปิด `bun run dev` ทดสอบโหลดหน้า `/` เพื่อยืนยันว่า SSR และหน้า Auth เดิมยังทำงานได้เป็นปกติ):

```bash
bun run generate-routes
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านโดยไม่มีข้อผิดพลาด ให้บันทึก Commit ปิดท้าย **Milestone 1**:

```bash
git add src/client/caches/use-app-db.ts src/routes/__root.tsx src/router.tsx
git commit -m "tanstack-db.milestone-1.frontend.step-2: Integrate request-scoped DbClient with SSR router"
```

---

### สรุปความพร้อมหลังจบ Milestone 1
ตอนนี้โปรเจกต์ TaskFlow มีรากฐานของ TanStack DB พร้อมสมบูรณ์แล้วทั้งฝั่ง Tooling/Audit, Centralized Toast/Transaction Helpers (`db-helpers.ts`) และ SSR Request Isolation (`DbClient` + `routerWithDbClient`) ใน **Milestone 2** เราจะเริ่มสร้าง **Reference Collections (`roles`, `permissions`, `users`)** และเขียน **`useLiveQuery` ตัวแรก** บนหน้าผู้ดูแลระบบกันครับ!
