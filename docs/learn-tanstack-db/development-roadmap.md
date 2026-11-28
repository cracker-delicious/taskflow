# แผนแม่บทบทเรียนเสริม: การประยุกต์ใช้ TanStack DB กับ TaskFlow (Full-Stack Normalized Collections, Live Queries & Optimistic Transactions)

เอกสารชุดนี้คือบทเรียนเสริมแบบ Step-by-Step ที่แยกออกมาจาก [แผนแม่บทหลัก TaskFlow](../learns/development-roadmap.md) สำหรับผู้ที่พัฒนาโปรเจกต์ **TaskFlow** จนจบ **Milestone 8** แล้ว และต้องการยกระดับสถาปัตยกรรม Server-State จากเดิมที่พึ่งพา **TanStack Query (Page-by-Page Cache & Manual Invalidation)** มาเป็น **TanStack DB** (Normalized Client Store, Differential Dataflow Live Queries, Cross-Collection Joins และ Atomic Optimistic Mutations)

ตลอดทั้ง **6 Milestones** เราจะรีแฟกเตอร์ทั้งฝั่ง **Backend (`shared/schemas`, `server/`, `server-functions/`)** และ **Frontend (`client/caches/`, `client/features/`, `routes/`)** โดยยังคงรักษากฎเหล็กของ Repo อย่างสมบูรณ์ ได้แก่ **Clean Architecture + Tactical DDD**, **Zero Props Architecture**, **Centralized Mutation Toast (`client.md#8`)**, **No Cross-Request SSR Leakage** และผ่านการตรวจจาก `bun run audit` ทุกประการ

---

## 1. ภาพรวมการเปลี่ยนผ่านสถาปัตยกรรม (Before vs. After TanStack DB)

| มิติของสถาปัตยกรรม | สถาปัตยกรรมเดิม (หลังจบ Milestone 8) | สถาปัตยกรรมใหม่ (TanStack DB Refactor) |
| :--- | :--- | :--- |
| **Client State Layer (`src/client/caches/`)** | แยก Cache ตาม Query Key ของแต่ละหน้า (`queries/*.query.ts`, `mutates/*.mutate.ts`) | รวมศูนย์เป็น **Normalized Collections** ด้วย `collectionOptions` + `queryCollectionOptions` และ **Derived Live Queries** |
| **SSR & Request Isolation (`src/router.tsx`)** | สร้าง `QueryClient` ต่อ Request + `setupRouterSsrQueryIntegration` | สร้าง `DbClient({ queryClient })` ต่อ Request + `routerWithDbClient` ผูก `DbProvider` และ Stream/Hydrate ปลอดภัยต่อ SSR 100% |
| **กลยุทธ์การซิงก์ข้อมูล (Sync Mode)** | Server-Side Pagination แยกหน้า (`{ items, total, page, pageSize }`) | **Mixed Sync**: `eager` สำหรับข้อมูลแกนหลัก (`roles`, `users`, `projects`, `members`, `tasks`, `comments`) และ `on-demand` (`parseLoadSubsetOptions`) สำหรับ `activity_logs` |
| **Filter / Sort / Pagination / Join** | ส่ง Search Params ไป Query ใหม่ที่ PostgreSQL ทุกครั้ง | คำนวณแบบ Reactive ใน Browser ด้วย `useLiveQuery` (Join ข้าม Collection + Aggregation) ส่งต่อให้ `TanStack Table` Client-Side |
| **Mutations & Feedback (`client.md#8`)** | `useMutation` + `MutationCache` ยิง `invalidateQueries` หลัง Server ตอบกลับ | Optimistic `insert`/`update`/`delete`, `createOptimisticAction` (สำหรับ FSM/Actions) และ `createTransaction` (สำหรับ Bulk Update) ห่อด้วย Cache Wrapper เพื่อยิง `toast.add` จากที่เดียว |
| **Local UI Ephemeral State** | เก็บใน React `useState` ระดับ Hook | เพิ่ม `localOnlyCollectionOptions` สำหรับจัดเก็บ Selection State เพื่อทำ **Bulk Task Actions** ทำงานร่วมกับ `createTransaction` |
| **Authentication (Session Lifecycle)** | `sessionQueryOptions` + `useSignInMutation` / `useSignOutMutation` | **คงไว้บน TanStack Query** ตามเดิม เพราะเป็น Session Cookie & Route Guard Lifecycle ไม่ใช่ Normalized Entity Collection |

---

## 2. แผนภาพ Architectural Boundaries ร่วมกับ TanStack DB

```mermaid
flowchart TB
    subgraph ClientUI ["Client UI (Zero Props — ห้ามเปลี่ยนหลักการ)"]
        ROUTES["src/routes/\n(loader: preload / validateSearch)"]
        SCREENS["src/client/features/**/screens/\n(Composition Root)"]
        COMPS["src/client/features/**/components/\n(Pure Zero-Props UI)"]
        HOOKS["src/client/features/**/hooks/\n(useLiveQuery + Table + Form + Actions)"]
    end

    subgraph DbCacheLayer ["TanStack DB & Cache Boundary (src/client/caches/)"]
        DBCLIENT["DbClient + routerWithDbClient\n(Per-Request SSR Isolation)"]
        COLL_EAGER["Eager Collections\n(roles, users, projects, members, tasks, comments)"]
        COLL_DEMAND["On-Demand Collection\n(activity_logs + parseLoadSubsetOptions)"]
        COLL_LOCAL["Local-Only Collection\n(taskSelection สำหรับ Bulk Select)"]
        DB_HELPERS["Cache Feedback & Tx Helpers\n(onInsert/Update/Delete + Toast Wrapper + Optimistic Actions)"]
    end

    subgraph ServerBoundary ["RPC Gateway & Clean Architecture Backend"]
        SF_SYNC["src/server-functions/\n(Sync Endpoints + Batch Mutation RPCs + Existing RPCs)"]
        APP["src/server/application/\n(Sync Queries + BatchUseCase + Domain Use Cases)"]
        INFRA["src/server/infrastructure/\n(Drizzle ORM + AsyncLocalStorage UoW)"]
        PG[("PostgreSQL")]
    end

    ROUTES -->|preload / context.dbClient| DBCLIENT
    ROUTES -->|renders| SCREENS
    SCREENS -->|composes| COMPS
    COMPS -->|reads & acts via| HOOKS
    HOOKS -->|useLiveQuery + joins| COLL_EAGER
    HOOKS -->|useLiveQuery + subset| COLL_DEMAND
    HOOKS -->|selection state| COLL_LOCAL
    HOOKS -->|calls actions/mutations| DB_HELPERS
    DB_HELPERS -->|coordinates| COLL_EAGER
    DB_HELPERS -->|coordinates| COLL_LOCAL
    COLL_EAGER -->|queryCollectionOptions| SF_SYNC
    COLL_DEMAND -->|loadSubsetOptions| SF_SYNC
    DB_HELPERS -->|mutationFn / batch| SF_SYNC
    SF_SYNC --> APP --> INFRA --> PG
```

---

## 3. สารบัญบทเรียนราย Step (Milestones 1–6)

> [!IMPORTANT]
> **มาตรฐานการเรียนและการทำ Git Commit**:
> บทเรียนชุดนี้ต่อยอดจากโค้ดหลังจบ **Milestone 8** ของ `docs/learns/` แนะนำให้สร้าง Branch แยก เช่น `git checkout -b feat/tanstack-db` ก่อนเริ่มทำ และเมื่อทำจบแต่ละ Step พร้อมรัน `bun run typecheck`, `bun run check` และ `bun run audit` ผ่านแล้ว ให้บันทึก Commit ด้วยรูปแบบ:
> `git commit -m "tanstack-db.milestone-{n}.{backend|frontend}.step-{m}: <หัวข้อของ Step>"`

---

### Milestone 1: รากฐาน TanStack DB, SSR Request Isolation และตัวช่วย Mutation/Toast (TanStack DB Foundation)

วางโครงสร้างพื้นฐานของ TanStack DB ให้เข้ากับกฎ `architecture.md`, `client.md` และระบบ SSR ของ TanStack Start ตั้งแต่การติดตั้งแพ็กเกจ, การแยก `DbClient` ต่อ Request ด้วย `routerWithDbClient` เพื่อป้องกันข้อมูลรั่วไหลข้ามผู้ใช้งาน, และการสร้าง Helper รวมศูนย์ Notification Toast ใน `src/client/caches/`

#### Backend & Tooling
- [Milestone 1 — Backend Step 1: Package Installation & Architecture Audit Readiness](./milestone-1.backend.step-1.md)
  - ติดตั้ง `@tanstack/db`, `@tanstack/react-db`, `@tanstack/query-db-collection` และ `@tanstack/react-router-with-db` ด้วย `bun add`, ทบทวนกฎ `scripts/audit-architecture.ts` และวางผังไดเรกทอรี `collections/` ภายใน `src/client/caches/`

#### Frontend
- [Milestone 1 — Frontend Step 1: Cache Feedback & Optimistic Mutation Helpers (`src/client/caches/`)](./milestone-1.frontend.step-1.md)
  - สร้าง `src/client/caches/db-helpers.ts` สำหรับห่อ `onInsert` / `onUpdate` / `onDelete`, `createOptimisticAction` และ `createTransaction` ให้แสดง `toast.add` อัตโนมัติ (รักษา `client.md#8` และผ่าน `audit-architecture.ts`)
- [Milestone 1 — Frontend Step 2: Request-Scoped `DbClient` & SSR Router Integration (`src/router.tsx` & `src/client/caches/`)](./milestone-1.frontend.step-2.md)
  - อัปเกรด `src/router.tsx` ให้สร้าง `new DbClient({ queryClient })` ต่อ Request ทำงานร่วมกับ `setupRouterSsrQueryIntegration` และ `routerWithDbClient`, สร้าง `src/client/caches/use-app-db.ts` และตั้งค่า Root Route Context

---

### Milestone 2: ซิงก์ข้อมูลอ้างอิงพื้นฐาน RBAC และ Users ด้วย Eager Sync (Reference Collections)

นำโมดูลขนาดเล็กถึงกลางที่มีลักษณะเป็น Reference Data และ Admin Matrix (`roles` และ `users`) มาแปลงเป็น Eager Collections เพื่อทำความเข้าใจ `collectionOptions`, `queryCollectionOptions`, `useLiveQuery` (Filter / Sort / Search บน Client), Client-Side `TanStack Table` และ Optimistic Update ที่ยังคง Domain Rules บน Server

#### Backend
- [Milestone 2 — Backend Step 1: RBAC & Users Sync Contracts Readiness (`src/shared/schemas/` & `src/server-functions/`)](./milestone-2.backend.step-1.md)
  - ปรับแต่ง Contract ใน `src/shared/schemas/rbac.schema.ts` และ `src/server-functions/rbac/` ให้รองรับการซิงก์ Catalog Permissions, Roles และ Users แบบ Deterministic Array พร้อมตอบค่า Updated Entity กลับหลัง Mutation

#### Frontend
- [Milestone 2 — Frontend Step 1: RBAC & Users Collections (`src/client/caches/rbac/` & `users/`)](./milestone-2.frontend.step-1.md)
  - สร้าง `src/client/caches/rbac/collections/roles.collection.ts`, `permissions.collection.ts` และ `src/client/caches/users/collections/users.collection.ts` ด้วย `collectionOptions` + `queryCollectionOptions` (`syncMode: "eager"`) พร้อม `onInsert`/`onUpdate`/`onDelete`
- [Milestone 2 — Frontend Step 2: Refactor RBAC & Users Hooks, Client-Side Table & Route Loaders](./milestone-2.frontend.step-2.md)
  - Refactor Feature Hooks ใน `src/client/features/rbac/hooks/` และ `src/client/features/users/hooks/` ให้ใช้ `useLiveQuery` แทน `useQuery`, เปลี่ยนตารางผู้ใช้งานเป็น Client-Side Filtering/Sorting และอัปเดต `src/routes/_auth/admin/{roles,users}/index.tsx`

---

### Milestone 3: โมดูลโครงการและสมาชิกแบบ Normalized + Cross-Collection Joins (Projects & Members Collections)

ปลดล็อกจุดแข็งสำคัญของ TanStack DB คือ **Cross-Collection Joins**: แทนที่ Backend จะต้อง Join ตารางและคำนวณ `memberCount` / `myRoleName` เป็น Paginated DTO เฉพาะหน้า เราจะซิงก์ `projects` และ `project_members` แยกเป็น Normalized Collections แล้วให้ Client Join และ Aggregate แบบ Reactive ทันทีที่มีการเพิ่ม/เปลี่ยนบทบาท/ลบสมาชิก

#### Backend
- [Milestone 3 — Backend Step 1: Projects & Project Members Normalized Sync Endpoints (`src/shared/schemas/`, `src/server/`, `src/server-functions/`)](./milestone-3.backend.step-1.md)
  - เพิ่ม `syncProjectsResultDtoSchema` และ `syncProjectMembersResultDtoSchema` ใน `src/shared/schemas/project.schema.ts`, สร้าง CQRS Sync Queries (`ListAccessibleProjectsSyncUseCase`, `ListAccessibleProjectMembersSyncUseCase`) และ Server Functions (`sync-projects.fn.ts`, `sync-project-members.fn.ts`)

#### Frontend
- [Milestone 3 — Frontend Step 1: Projects & Members Collections + Optimistic Actions (`src/client/caches/projects/`)](./milestone-3.frontend.step-1.md)
  - สร้าง `projects.collection.ts` และ `project-members.collection.ts` พร้อม Optimistic Mutations (`create`, `update`, `delete`, `addMember`, `changeMemberRole`, `removeMember`) และ `createOptimisticAction` สำหรับ `archiveProject` / `restoreProject`
- [Milestone 3 — Frontend Step 2: Refactor Projects Hooks, Cross-Collection Joins & Nested Routes](./milestone-3.frontend.step-2.md)
  - Refactor Hooks ใน `src/client/features/projects/hooks/` ให้ Join `projectsCollection` + `projectMembersCollection` + `rolesCollection` + `usersCollection` ผ่าน `useLiveQuery`, แปลงตารางโครงการเป็น Client-Side Pagination/Sort/Filter และอัปเดต Route Loaders ใน `src/routes/_auth/projects/`

---

### Milestone 4: โมดูลงาน Finite State Machine และความคิดเห็น (Tasks Collection & Optimistic FSM)

ย้ายหัวใจหลักของระบบคือ **Tasks** และ **Task Comments** เข้าสู่ TanStack DB พร้อมแก้โจทย์ระดับ Production:
1. การทำ **Optimistic Status Transition** ภายใต้กฎ Finite State Machine (อัปเดต UI ทันทีและ Rollback อัตโนมัติหาก Server ปฏิเสธสถานะ)
2. การจัดการ **Server-Generated Sequence Code (`KEY-N`)** เมื่อสร้างงานใหม่ด้วย `createOptimisticAction` + `utils.refetch()`

#### Backend
- [Milestone 4 — Backend Step 1: Tasks & Task Comments Sync Endpoints (`src/shared/schemas/`, `src/server/`, `src/server-functions/`)](./milestone-4.backend.step-1.md)
  - เพิ่ม Sync DTOs ใน `src/shared/schemas/task.schema.ts`, สร้าง `ListAccessibleTasksSyncUseCase` และ `ListProjectTaskCommentsSyncUseCase` (คืน `TaskDto[]` และ `TaskCommentDto[]` แบบ Normalized) พร้อม RPC `sync-tasks.fn.ts` และ `sync-task-comments.fn.ts`

#### Frontend
- [Milestone 4 — Frontend Step 1: Tasks & Comments Collections + Optimistic FSM Actions (`src/client/caches/tasks/`)](./milestone-4.frontend.step-1.md)
  - สร้าง `tasks.collection.ts` และ `task-comments.collection.ts`, สร้าง Optimistic Actions สำหรับ `createTask` (Temporary ID -> Server `KEY-N` Reconciliation), `transitionTaskStatus` (FSM) และ `assignTask`
- [Milestone 4 — Frontend Step 2: Refactor Tasks Table, Task Detail Hooks & Routes](./milestone-4.frontend.step-2.md)
  - Refactor Hooks ใน `src/client/features/tasks/hooks/` ให้ใช้ `useLiveQuery` Join ระหว่าง `tasks` + `users` + `taskComments` (นับจำนวนคอมเมนต์และแสดง Assignee/Reporter จาก Collection กลาง), ปรับ `use-tasks-table.ts` และอัปเดต Route Loaders ใน `src/routes/_auth/projects/$projectId/tasks/`

---

### Milestone 5: การเลือกหลายรายการด้วย Local Collection และ Batch Transaction API (Bulk Actions & `createTransaction`)

เรียนรู้การประสานงานระหว่าง **Local-Only Collection** (`localOnlyCollectionOptions`) กับ **Query Collection** ผ่าน `dbClient.createTransaction(...)` เพื่อสร้างฟีเจอร์ **Bulk Task Actions** (เลือกงานหลายชิ้นพร้อมกันในตารางเพื่อเปลี่ยนสถานะหรือมอบหมายผู้รับผิดชอบใน Transaction เดียว ทั้งบน Client Optimistic State และ PostgreSQL `IUnitOfWork`)

#### Backend
- [Milestone 5 — Backend Step 1: Atomic Batch Update Tasks API (`src/shared/schemas/`, `src/server/`, `src/server-functions/`)](./milestone-5.backend.step-1.md)
  - เพิ่ม `batchUpdateTasksInputSchema` ใน `task.schema.ts`, สร้าง `BatchUpdateTasksUseCase` ที่ตรวจสอบสิทธิ์ระดับโครงการและรัน Domain Method ของทุก Task ภายใน `IUnitOfWork.withTransaction(...)` (All-or-Nothing) พร้อมบันทึก `ActivityLog` และสร้าง `batch-update-tasks.fn.ts`

#### Frontend
- [Milestone 5 — Frontend Step 1: Local Selection Collection & `createTransaction` Batch Action (`src/client/caches/tasks/`)](./milestone-5.frontend.step-1.md)
  - สร้าง `task-selection.collection.ts` ด้วย `localOnlyCollectionOptions` และสร้าง `batch-tasks.transaction.ts` ด้วย `dbClient.createTransaction(...)` เพื่ออัปเดตหลายแถวใน `tasksCollection` แบบ Optimistic พร้อมยิง `batchUpdateTasksFn` และ Rollback ทั้งชุดหากผิดพลาด
- [Milestone 5 — Frontend Step 2: Zero-Props Bulk Action Bar & Table Selection UI (`src/client/features/tasks/`)](./milestone-5.frontend.step-2.md)
  - สร้าง Hook `use-tasks-bulk-actions.ts`, เพิ่มคอลัมน์ Checkbox ใน `tasks-table.tsx`, สร้าง Zero-Props Component `tasks-bulk-action-bar.tsx` และประกอบเข้าสู่ `project-tasks.screen.tsx` ตามกฎ `client.md`

---

### Milestone 6: On-Demand Activity Feed และ Workspace Live Dashboard (Predicate Pushdown & Cross-Module Joins)

ปิดท้ายบทเรียนด้วย Pattern ขั้นสูง 2 รูปแบบสำหรับข้อมูลขนาดใหญ่และการรวมข้อมูลข้ามโมดูล:
1. **`syncMode: "on-demand"` + `parseLoadSubsetOptions`**: ดึง `activity_logs` เฉพาะช่วง/โครงการ/งานที่หน้าจอกำลังเปิดใช้งานจริง แทนการโหลดประวัติทั้งหมดเข้า Browser
2. **Workspace Live Dashboard**: ใช้ Cross-Collection Joins และ Aggregation (`count`, `eq`) จาก `projects`, `project_members`, `tasks` และ `activity_logs` บน Client โดยแทบไม่ต้องพึ่งพากระบวนการคำนวณ KPI แยกบน Server

#### Backend
- [Milestone 6 — Backend Step 1: On-Demand Activity Subset Endpoint (`src/shared/schemas/`, `src/server/`, `src/server-functions/`)](./milestone-6.backend.step-1.md)
  - เพิ่ม `syncActivitySubsetInputSchema` (รองรับ Filter `projectId`, `taskId` และ `limit`) ใน `project.schema.ts`, สร้าง `ListActivitySubsetUseCase` (CQRS Projection) และ `sync-activity.fn.ts`

#### Frontend
- [Milestone 6 — Frontend Step 1: On-Demand Activity Collection & Workspace Derived Live Queries (`src/client/caches/`)](./milestone-6.frontend.step-1.md)
  - สร้าง `activity-logs.collection.ts` ด้วย `syncMode: "on-demand"` + `parseLoadSubsetOptions` เพื่อแปลง `where`/`limit` จาก `useLiveQuery` เป็นพารามิเตอร์ส่งให้ `syncActivityFn` และสร้าง `src/client/caches/workspace/queries/workspace-live.queries.ts` สำหรับ KPI & Active Projects Join
- [Milestone 6 — Frontend Step 2: Refactor Workspace & Activity Hooks, Route Cleanup & Full Verification](./milestone-6.frontend.step-2.md)
  - Refactor `src/client/features/workspace/hooks/`, `use-project-activity.ts`, `use-task-activity.ts` และ Route `/_auth/index.tsx`, ล้างไฟล์ Query/Mutate เดิมที่ถูกแทนที่ทั้งหมด และรัน `bun run audit`, `bun run typecheck`, `bun run check`, `bun run build` ปิดท้ายบทเรียนเสริม

---

## 4. เงื่อนไขการตรวจสอบคุณภาพตลอดทั้งบทเรียน (Verification Standards)

ในทุก Step ของบทเรียนเสริมนี้ โค้ดทุกบรรทัดที่เขียนลงใน `src/` ต้องผ่านการตรวจสอบมาตรฐานเดิมของ TaskFlow โดยไม่มีข้อยกเว้น:

```bash
bun run typecheck   # ตรวจสอบ Strict TypeScript (ห้าม any, ห้าม @ts-ignore)
bun run format      # จัดรูปแบบโค้ดและเรียง Imports/Tailwind Classes ด้วย Biome
bun run check       # ตรวจสอบ Biome Lint Rules (noBarrelFile, noNamespaceImport, separatedType)
bun run audit       # ตรวจสอบ Architectural Boundaries & Zero Props ด้วย scripts/audit-architecture.ts
```
