# Milestone 1 — Backend Step 1: Package Installation & Architecture Audit Readiness

ในก้าวแรกของบทเรียนเสริม **TanStack DB** (Milestone 1 — Backend/Tooling Step 1) เราจะเตรียมสภาพแวดล้อมของโปรเจกต์ **TaskFlow** (ที่พัฒนาเสร็จสิ้นถึง Milestone 8 แล้ว) ด้วยการติดตั้งชุดแพ็กเกจของ **TanStack DB** ผ่าน `bun` พร้อมยกระดับสคริปต์ตรวจสอบสถาปัตยกรรมอัตโนมัติ (`scripts/audit-architecture.ts`) เพื่อป้องกันการละเมิดขอบเขต (Boundary Violations) และป้องกันปัญหาข้อมูลรั่วไหลข้าม Request บน SSR ตั้งแต่ต้น

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

ก่อนเขียน Collection หรือ Live Query ตัวแรก เราต้องมั่นใจว่าเครื่องมือและแนวกันชนทางสถาปัตยกรรม (Architectural Guardrails) พร้อมทำงานร่วมกับโค้ดเดิมของ TaskFlow

### ตารางสรุปไฟล์และคำสั่งใน Step นี้

| ลำดับ | เส้นทางไฟล์ / คำสั่ง | บทบาทหน้าที่ |
| :--- | :--- | :--- |
| 1 | Git Branch (`feat/tanstack-db`) | แยก Branch การเรียนเสริมออกจากโค้ดหลัก Milestone 8 เพื่อให้เปรียบเทียบ Diff ได้ชัดเจน |
| 2 | `package.json` & `bun.lock` | ติดตั้ง `@tanstack/db`, `@tanstack/react-db`, `@tanstack/query-db-collection` และ `@tanstack/react-router-with-db` |
| 3 | `scripts/audit-architecture.ts` | เพิ่มกฎตรวจสอบอัตโนมัติ: ห้ามสร้าง Collection ใน `client/features/` และห้ามสร้าง `new DbClient()` นอก `src/router.tsx` |

### แผนผังสถาปัตยกรรมและการพึ่งพา (Architecture & Guardrail Diagram)

```mermaid
flowchart TD
    subgraph Tooling["Package & Tooling Layer"]
        PKGS["@tanstack/db\n@tanstack/react-db\n@tanstack/query-db-collection\n@tanstack/react-router-with-db"]
        AUDIT["scripts/audit-architecture.ts\n(Automated Guardrails)"]
    end

    subgraph AllowedOwnership["Allowed Ownership Boundaries"]
        ROUTER["src/router.tsx\n(เพียงจุดเดียวที่สร้าง new DbClient)"]
        CACHES["src/client/caches/**\n(เพียงจุดเดียวที่นิยาม Collections & Toast)"]
    end

    subgraph Forbidden["Forbidden Paths (Blocked by Audit)"]
        FEAT["src/client/features/**\n(ห้ามนิยาม Collection / ห้าม import query-db-collection)"]
        GLOBAL_DB["Global Singleton DbClient\n(ห้ามสร้างนอก router.tsx)"]
    end

    PKGS --> ROUTER
    PKGS --> CACHES
    AUDIT -->|verifies| ROUTER
    AUDIT -->|verifies| CACHES
    AUDIT -.->|blocks| FEAT
    AUDIT -.->|blocks| GLOBAL_DB
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Step นี้

### 2.1 ทำไมต้องติดตั้งทั้ง 4 แพ็กเกจของ TanStack DB?

| แพ็กเกจ | หน้าที่รับผิดชอบใน TaskFlow |
| :--- | :--- |
| **`@tanstack/db`** | แกนกลางของ Normalized Client Store, Differential Dataflow Query Engine (`eq`, `ilike`, `count`), `DbClient`, `collectionOptions` และ `localOnlyCollectionOptions` |
| **`@tanstack/react-db`** | React Adapter ที่เชื่อม `DbProvider`, `useDbClient`, `useLiveQuery` เข้ากับวงจรชีวิตของ React 19 |
| **`@tanstack/query-db-collection`** | Bridge Adapter (`queryCollectionOptions`, `parseLoadSubsetOptions`) ที่เชื่อม Normalized Collection เข้ากับ TanStack Query v5 (`QueryClient`) เดิมของเรา |
| **`@tanstack/react-router-with-db`** | SSR Integration (`routerWithDbClient`) สำหรับเชื่อม `DbClient` เข้ากับ TanStack Router / TanStack Start เพื่อทำ Dehydration, Hydration และ Streaming แบบ Per-Request |

### 2.2 ทำไม Auth Session ยังคงอยู่บน TanStack Query?

แม้เราจะวางแผนย้ายข้อมูล Entity หลัก (`roles`, `users`, `projects`, `project_members`, `tasks`, `task_comments`, `activity_logs`) มาเป็น TanStack DB Collections ทั้งหมด แต่โมดูล **`src/client/caches/auth/`** (`sessionQueryOptions`, `useSignInMutation`, `useSignUpMutation`, `useSignOutMutation`) จะ **ยังคงอยู่บน TanStack Query ตามเดิม** ด้วยเหตุผลทางสถาปัตยกรรม 3 ข้อ:
1. **Session Lifecycle vs. Normalized Rows**: Session ไม่ใช่ตารางที่มีการ Query/Filter/Join หลายแถว แต่เป็นสถานะ Auth Cookie ของ Browser ที่ใช้ใน Route Guard (`_auth/route.tsx` `beforeLoad`)
2. **Side-effect ระดับ HTTP Cookie**: การ `signIn` / `signOut` เปลี่ยน Better Auth Session Cookie และสั่ง `queryClient.clear()` ทั้งระบบเพื่อความปลอดภัย
3. **ลดความซับซ้อนที่ไม่จำเป็น (YAGNI)**: การใช้เครื่องมือให้ตรงกับลักษณะของปัญหาช่วยให้ระบบเรียบง่ายและดูแลรักษาง่ายที่สุด

### 2.3 กฎ Guardrail ใหม่สำหรับ TanStack DB

ภายใต้กฎของ TaskFlow (`globals.md#11`, `server.md#3`, `client.md#8`):
1. **Collection Ownership (`src/client/caches/**`)**: เหมือนที่ `client/features/` ห้ามเรียก `#/server-functions/` โดยตรง ในยุค TanStack DB ไฟล์ใน `client/features/` ก็ห้ามนำเข้า `@tanstack/query-db-collection` หรือเรียก `collectionOptions(` / `createCollection(` เองเช่นกัน ทุก Collection ต้องถูกประกาศไว้ที่ `src/client/caches/<module>/collections/*.collection.ts` เท่านั้น
2. **SSR Request Isolation (`src/router.tsx`)**: ใน TanStack Start SSR เซิร์ฟเวอร์จะรัน `getRouter()` ใหม่ทุกคำขอ (Per-Request) การสร้าง `new DbClient()` ไว้ที่ระดับ Module Global จะทำให้ Cache ข้าม User รั่วไหลถึงกัน ดังนั้นเราจะล็อกใน `audit-architecture.ts` ให้สร้าง `new DbClient()` ได้เฉพาะใน `src/router.tsx` (และไฟล์ทดสอบ `.test.ts`) เท่านั้น

---

## 3. ลงมือปฏิบัติและเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้าง Git Branch และติดตั้งแพ็กเกจด้วย Bun

ก่อนเริ่มแก้ไขโปรเจกต์ ให้สร้าง Branch แยกจาก Milestone 8 แล้วติดตั้งแพ็กเกจทั้งหมดด้วย `bun add` (ห้ามใช้ `npm` หรือ `pnpm` ตามกฎ `globals.md#11`):

```bash
git checkout -b feat/tanstack-db
bun add @tanstack/db @tanstack/react-db @tanstack/query-db-collection @tanstack/react-router-with-db
```

> [!NOTE]
> หากหลังติดตั้งพบว่าการตรวจสอบเวอร์ชันของ Peer Dependencies (`@tanstack/react-query` ที่ TaskFlow ใช้อยู่คือ `^5.108.0` และ `@tanstack/react-router` คือ `^1.170.46`) ทำงานร่วมกันได้โดยไม่มี Conflict แสดงว่าพร้อมสำหรับการวางโครงสร้างขั้นถัดไปแล้วครับ

---

### 3.2 อัปเดต `scripts/audit-architecture.ts`

เปิดไฟล์ `scripts/audit-architecture.ts` แล้วเพิ่มการตรวจสอบ 2 ข้อใหม่ต่อจากบล็อกตรวจสอบ `client/features/` เดิม (หลังช่วงบรรทัดที่ 128) เพื่อคุ้มครองขอบเขตของ TanStack DB:

**ไฟล์: `scripts/audit-architecture.ts` (ส่วนที่เพิ่มต่อท้ายบล็อกตรวจสอบ `client/features/`)**
```typescript
	if (
		relPath.startsWith("client/features/") &&
		content.includes("#/server-functions/")
	) {
		violations.push({
			rule: "server.md#3 (Cache Gateway Ownership)",
			file: relPath,
			detail:
				"Feature ห้ามเรียก #/server-functions/ โดยตรง ให้เรียกผ่าน client/caches/",
		});
	}

	if (
		relPath.startsWith("client/features/") &&
		(content.includes("@tanstack/query-db-collection") ||
			content.includes("collectionOptions(") ||
			content.includes("createCollection("))
	) {
		violations.push({
			rule: "architecture.md (Collection Ownership)",
			file: relPath,
			detail:
				"Feature ห้ามนิยาม Collection หรือ import @tanstack/query-db-collection ให้รวมศูนย์ไว้ใน client/caches/",
		});
	}

	if (
		relPath !== "router.tsx" &&
		!relPath.endsWith(".test.ts") &&
		!relPath.endsWith(".test.tsx") &&
		content.includes("new DbClient(")
	) {
		violations.push({
			rule: "tanstack-db (Per-Request DbClient Isolation)",
			file: relPath,
			detail:
				"ห้ามสร้าง new DbClient() นอก src/router.tsx เพื่อป้องกัน Cross-Request SSR State Leakage",
		});
	}
```

**คำอธิบายโค้ด:**
- บล็อกแรกต่อยอดจากกฎ Cache Gateway Ownership (`server.md#3`) เพื่อไม่ให้ Feature Hook แอบผูก Collection Logic เองนอก `src/client/caches/`
- บล็อกที่สองบังคับใช้ Request Isolation เพื่อไม่ให้เกิด Bug ร้ายแรงด้านความปลอดภัยบน SSR ที่ข้อมูล User A รั่วไปหา User B จากการเผลอสร้าง `new DbClient()` แบบ Module Singleton

---

### 3.3 เตรียมผังไดเรกทอรีเป้าหมายใน `src/client/caches/`

หลังจบ Milestone 1–6 โครงสร้างภายใน `src/client/caches/` จะมีรูปร่างดังนี้ (ยังไม่ต้องสร้างโฟลเดอร์ว่างล่วงหน้า เราจะสร้างไฟล์จริงทีละ Step):

```text
src/client/caches/
├── global.ts                               # QueryClient + Auth MutationCache (คงเดิม)
├── db-helpers.ts                           # [Milestone 1 Frontend Step 1]
├── use-app-db.ts                           # [Milestone 1 Frontend Step 2]
├── auth/                                   # คงไว้บน TanStack Query ตามเดิม
├── rbac/collections/                       # [Milestone 2]
├── users/collections/                      # [Milestone 2]
├── projects/collections/                   # [Milestone 3]
├── tasks/
│   ├── collections/                        # [Milestone 4 & 5]
│   └── transactions/                       # [Milestone 5]
├── activity/collections/                   # [Milestone 6]
└── workspace/queries/                      # [Milestone 6]
```

> [!IMPORTANT]
> **คำเตือนเรื่อง Barrel Files (`globals.md#5`)**:
> ภายใต้ทุกโฟลเดอร์ใน `src/client/caches/` **ห้ามสร้างไฟล์ `index.ts`** เพื่อ re-export รวมกันเด็ดขาด ให้ `import` จากไฟล์เป้าหมายโดยตรงเสมอ มิฉะนั้น `bun run audit` และ Biome (`noBarrelFile`) จะแจ้งข้อผิดพลาดทันที

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบว่าโปรเจกต์เดิมยังผ่านการตรวจทุกด่านหลังจากเพิ่มแพ็กเกจและกฎ Audit ใหม่:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งแสดงผลผ่านครบถ้วน ให้บันทึก Commit ประจำ Step นี้:

```bash
git add package.json bun.lock scripts/audit-architecture.ts
git commit -m "tanstack-db.milestone-1.backend.step-1: Install TanStack DB packages and update architecture audit"
```
