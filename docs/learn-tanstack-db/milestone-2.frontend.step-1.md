# Milestone 2 — Frontend Step 1: RBAC & Users Reference Collections (src/client/caches/rbac/ & users/)

ใน Step นี้เราจะสร้าง **Normalized Collections** ชุดแรกของโปรเจกต์ TaskFlow สำหรับโมดูล **RBAC** (`roles`, `permissions`, `assignableRoles`) และ **Users** (`users`) ด้วย **`collectionOptions` + `queryCollectionOptions` (`syncMode: "eager"`)** รวมถึงสร้าง **`useCreateRoleAction`** ที่ใช้ `createDbOptimisticAction` เพื่อรองรับกรณีที่ Server สร้าง UUID จริงกลับมาแทนรหัสชั่วคราว (Optimistic ID Reconciliation)

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/client/caches/db-helpers.ts` | เพิ่ม `runWithDbFeedback` เพื่อให้ `onUpdate`/`onDelete` ใน `queryCollectionOptions` คงการอนุมาน Type ของ TypeScript 7 (`tsgo`) ได้สมบูรณ์ |
| 2 | `src/client/caches/rbac/collections/roles.collection.ts` | `rolesCollection` (แชร์ `rbacKeys.roles()` ผ่าน `select: (data) => data.roles`), `onUpdate`/`onDelete` และ `invalidateRbacDependents` |
| 3 | `src/client/caches/rbac/collections/permissions.collection.ts` | `permissionsCollection` (แชร์ `rbacKeys.roles()` ผ่าน `select: (data) => data.permissions` โดยไม่ยิง Request ซ้ำ) |
| 4 | `src/client/caches/rbac/collections/assignable-roles.collection.ts` | `assignableRolesCollection` สำหรับรายการบทบาทระบบที่ใช้ในหน้ากำหนดสิทธิ์ผู้ใช้งาน (`user:assign_role`) |
| 5 | `src/client/caches/rbac/actions/create-role.action.ts` | `useCreateRoleAction` ด้วย `createDbOptimisticAction` เพื่อรับ `RoleDto` ที่มี `id` จริงจาก Server มาให้ UI เลือกใช้งานต่อได้ทันที |
| 6 | `src/client/caches/users/collections/users.collection.ts` | `usersCollection` โหลดข้อมูลผู้ใช้ทั้งหมดแบบ Eager Sync และอัปเดตบทบาทระบบผ่าน `onUpdate` + Automatic Rollback |

### แผนภาพการทำงานของ Reference Collections & Shared Query Cache

```mermaid
flowchart TD
    subgraph RBAC_UI["Admin Roles / Users Hooks"]
        H_CREATE["useCreateRoleAction()"]
        H_ROLE_UPD["roles.update(roleId, ...)"]
        H_ROLE_DEL["roles.delete(roleId)"]
        H_USER_UPD["users.update(userId, ...)"]
    end

    subgraph CacheLayer["src/client/caches/ (Query Collections + Helpers)"]
        C_ROLES["rolesCollection\n(select: data.roles)"]
        C_PERMS["permissionsCollection\n(select: data.permissions)"]
        C_ASSIGN["assignableRolesCollection"]
        C_USERS["usersCollection"]
        QC["Request-Scoped QueryClient\n(rbacKeys.roles() shared cache)"]
        FEEDBACK["runWithDbFeedback / createDbOptimisticAction"]
    end

    subgraph RPC["Server Functions"]
        FN_ROLES["listRolesFn"]
        FN_CR["createRoleFn"]
        FN_UP["updateRolePermissionsFn"]
        FN_DL["deleteRoleFn"]
        FN_LU["listUsersFn({ data: {} })"]
        FN_AU["assignUserRolesFn"]
    end

    C_ROLES & C_PERMS -->|shared queryKey| QC -->|1 HTTP Request| FN_ROLES
    C_ASSIGN --> FN_ASSIGN["listAssignableRolesFn"]
    C_USERS --> FN_LU

    H_CREATE --> FEEDBACK --> FN_CR
    H_ROLE_UPD --> C_ROLES --> FEEDBACK --> FN_UP
    H_ROLE_DEL --> C_ROLES --> FEEDBACK --> FN_DL
    H_USER_UPD --> C_USERS --> FEEDBACK --> FN_AU
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใดจึงต้องใช้ `runWithDbFeedback` แทน `withDbMutationFeedback` ใน `queryCollectionOptions`?

ใน TypeScript 7 (`tsgo`) การส่ง Callback ที่ถูกห่อด้วย Generic Wrapper (`withDbMutationFeedback(async ({ transaction, collection }) => ...)`) ซ้อนเข้าไปใน Property ของ Generic Function อีกชั้นหนึ่ง (`collectionOptions(..., () => queryCollectionOptions({ ... }))`) ทำให้ Compiler ข้ามการไหลของ Contextual Parameter Type ไปก่อน จนเห็นพารามิเตอร์ `transaction` และ `collection` เป็น `unknown`

วิธีแก้ที่สะอาดและปลอดภัย 100% โดยไม่ต้องใช้ Type Cast (`as`) คือให้ `onUpdate` / `onDelete` รับ Arrow Function ตรงจาก `queryCollectionOptions` เพื่อให้ TS อนุมาน `transaction` และ `collection` ได้แม่นยำ แล้วค่อยเรียก **`runWithDbFeedback(async () => { ... }, meta)`** ภายในตัวฟังก์ชัน (และปรับ `withDbMutationFeedback` ให้เรียกใช้ `runWithDbFeedback` เพื่อไม่ให้ Logic ซ้ำซ้อน)

### 2.2 ทำไมต้องเรียก `await collection.utils.refetch()` ใน `onUpdate` / `onDelete` และห้ามเรียก `writeUpdate`?

ใน `@tanstack/query-db-collection` v1.5+:
- `collection.utils.writeUpdate(...)` เป็น Direct Sync Write ที่ต้องรอให้ Optimistic Transaction ที่กำลังทำงานอยู่เสร็จสิ้นก่อน (**หากนำไป `await` ภายใน `onUpdate` จะเกิด Deadlock ได้**)
- ในทางกลับกัน **`await collection.utils.refetch()`** ถูกออกแบบมาให้ใช้ภายใน Mutation Handler โดยตรง (`isMutationPublicationBlocked()`): มันจะรอเฉพาะการยิง Request ไปดึงข้อมูลจริงจาก Server (`QueryObserver.refetch`) ให้เสร็จสิ้นก่อน จากนั้นเมื่อ `onUpdate` จบลง TanStack DB จึงค่อยปล่อย Optimistic State ออกและสลับเอาข้อมูลจริงจาก Server เข้าแทนที่อย่างไร้รอยต่อ

### 2.3 Cross-Collection & Session Invalidation

เมื่อผู้ดูแลระบบแก้สิทธิ์ของบทบาท (`rolesCollection`), สร้าง/ลบบทบาท, หรือเปลี่ยน System Role ของผู้ใช้ (`usersCollection`):
- หากผู้ดูแลระบบแก้ไขบทบาทที่ตนเองถืออยู่ สิทธิ์ใน Session (`authKeys.session()` และ `rbacKeys.myPermissions()`) จะเปลี่ยนตามด้วย
- หากมีการเพิ่มหรือลบบทบาทระดับ `system` ข้อมูลใน `assignableRolesCollection` (`rbacKeys.assignableRoles()`) และ `usersCollection` (`usersKeys.all`) ก็อาจเปลี่ยนแปลงตามด้วย

ดังนั้นภายใน Factory `(client) => { const queryClient = client.requireDependency<QueryClient>("queryClient"); ... }` เราจึงสั่ง `queryClient.invalidateQueries(...)` ข้ามโมดูลผ่าน Request-Scoped `queryClient` ได้อย่างปลอดภัย

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 เพิ่ม `runWithDbFeedback` ใน `src/client/caches/db-helpers.ts`

เปิดไฟล์ `src/client/caches/db-helpers.ts` เพิ่ม `runWithDbFeedback` และปรับให้ `withDbMutationFeedback` เรียกใช้ฟังก์ชันเดียวกัน (Zero Duplication):

**ไฟล์: `src/client/caches/db-helpers.ts` (แก้ไขส่วน `withDbMutationFeedback`)**
```typescript
export async function runWithDbFeedback<TResult = void>(
	task: () => Promise<TResult>,
	meta?: DbMutationToastMeta<TResult>,
): Promise<TResult> {
	try {
		const result = await task();
		notifyDbSuccess(meta, result);
		return result;
	} catch (error) {
		throw notifyDbError(meta, error);
	}
}

export function withDbMutationFeedback<TParams>(
	handler: (params: TParams) => Promise<void>,
	meta?: DbMutationToastMeta<void>,
): (params: TParams) => Promise<void> {
	return (params) => runWithDbFeedback(() => handler(params), meta);
}
```

---

### 3.2 สร้าง `src/client/caches/rbac/collections/roles.collection.ts`

สร้างไฟล์ Collection สำหรับ `RoleDto` พร้อม `onUpdate` (บันทึกสิทธิ์) และ `onDelete` (ลบบทบาท) รวมถึง Export Helper `invalidateRbacDependents`:

**ไฟล์: `src/client/caches/rbac/collections/roles.collection.ts`**
```typescript
import { collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { authKeys } from "#/client/caches/auth/keys";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { usersKeys } from "#/client/caches/users/keys";
import { deleteRoleFn } from "#/server-functions/rbac/delete-role.fn";
import { listRolesFn } from "#/server-functions/rbac/list-roles.fn";
import { updateRolePermissionsFn } from "#/server-functions/rbac/update-role-permissions.fn";
import { roleDtoSchema } from "#/shared/schemas/rbac.schema";
import { rbacKeys } from "../keys";

export async function invalidateRbacDependents(
	queryClient: QueryClient,
): Promise<void> {
	await Promise.all([
		queryClient.invalidateQueries({ queryKey: rbacKeys.assignableRoles() }),
		queryClient.invalidateQueries({ queryKey: rbacKeys.myPermissions() }),
		queryClient.invalidateQueries({ queryKey: authKeys.session() }),
		queryClient.invalidateQueries({ queryKey: usersKeys.all }),
	]);
}

export const rolesCollection = collectionOptions("rbac-roles", (client) => {
	const queryClient = client.requireDependency<QueryClient>("queryClient");

	return queryCollectionOptions({
		id: "rbac-roles",
		queryKey: rbacKeys.roles(),
		queryFn: () => listRolesFn(),
		select: (data) => data.roles,
		queryClient,
		staleTime: 30_000,
		schema: roleDtoSchema,
		getKey: (item) => item.id,
		onUpdate: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { modified } = transaction.mutations[0];
					await updateRolePermissionsFn({
						data: {
							roleId: modified.id,
							permissionIds: modified.permissionIds,
						},
					});
					await Promise.all([
						collection.utils.refetch(),
						invalidateRbacDependents(queryClient),
					]);
				},
				{ successToast: "บันทึกสิทธิ์ของบทบาทสำเร็จ" },
			),
		onDelete: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { original } = transaction.mutations[0];
					await deleteRoleFn({ data: { roleId: original.id } });
					await Promise.all([
						collection.utils.refetch(),
						invalidateRbacDependents(queryClient),
					]);
				},
				{ successToast: "ลบบทบาทสำเร็จ" },
			),
	});
});
```

**คำอธิบายโค้ด:**
- `collectionOptions("rbac-roles", ...)` และ `queryCollectionOptions({ id: "rbac-roles", ... })` มี `id` ตรงกันเพื่อความปลอดภัยของ Descriptor ฝั่ง SSR
- `select: (data) => data.roles` แตก Array `roles` ออกมาจากผลลัพธ์ของ `listRolesFn()` โดย Query Cache ของ `rbacKeys.roles()` ยังเก็บ Object เต็ม `{ roles, permissions }` ไว้ให้ `permissionsCollection` ใช้ต่อได้ทันที
- `schema: roleDtoSchema` ทำหน้าที่เป็น Standard Schema V1 ให้ TypeScript อนุมาน Row Type (`RoleDto`) และตรวจสอบข้อมูลเมื่อ Insert/Update

---

### 3.3 สร้าง `src/client/caches/rbac/collections/permissions.collection.ts`

สร้าง Collection สำหรับ Catalog สิทธิ์การใช้งานทั้งหมด โดยแชร์ `queryKey: rbacKeys.roles()` เดียวกับ `rolesCollection`:

**ไฟล์: `src/client/caches/rbac/collections/permissions.collection.ts`**
```typescript
import { collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { listRolesFn } from "#/server-functions/rbac/list-roles.fn";
import { permissionDtoSchema } from "#/shared/schemas/rbac.schema";
import { rbacKeys } from "../keys";

export const permissionsCollection = collectionOptions(
	"rbac-permissions",
	(client) =>
		queryCollectionOptions({
			id: "rbac-permissions",
			queryKey: rbacKeys.roles(),
			queryFn: () => listRolesFn(),
			select: (data) => data.permissions,
			queryClient: client.requireDependency<QueryClient>("queryClient"),
			staleTime: 30_000,
			schema: permissionDtoSchema,
			getKey: (item) => item.id,
		}),
);
```

---

### 3.4 สร้าง `src/client/caches/rbac/collections/assignable-roles.collection.ts`

สร้าง Collection สำหรับบทบาทระดับระบบที่กำหนดให้ผู้ใช้งานได้ในหน้า `/admin/users`:

**ไฟล์: `src/client/caches/rbac/collections/assignable-roles.collection.ts`**
```typescript
import { collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { listAssignableRolesFn } from "#/server-functions/rbac/list-assignable-roles.fn";
import { roleDtoSchema } from "#/shared/schemas/rbac.schema";
import { rbacKeys } from "../keys";

export const assignableRolesCollection = collectionOptions(
	"rbac-assignable-roles",
	(client) =>
		queryCollectionOptions({
			id: "rbac-assignable-roles",
			queryKey: rbacKeys.assignableRoles(),
			queryFn: () => listAssignableRolesFn(),
			queryClient: client.requireDependency<QueryClient>("queryClient"),
			staleTime: 30_000,
			schema: roleDtoSchema,
			getKey: (item) => item.id,
		}),
);
```

---

### 3.5 สร้าง `src/client/caches/rbac/actions/create-role.action.ts`

เหตุใดการสร้างบทบาทใหม่จึงใช้ `createDbOptimisticAction` แทนการเรียก `roles.insert(...)` ตรงๆ ใน Hook?
1. `Role.create(...)` บน Server เป็นผู้สร้าง `id` จริง (`crypto.randomUUID()`)
2. หลังสร้างเสร็จ `useCreateRoleForm` จำเป็นต้องได้รับ **`createdRole.id` จริงจาก Server** เพื่อสั่ง `selectRole(createdRole.id)` เปิดตารางสิทธิ์ของบทบาทใหม่ทันที

**ไฟล์: `src/client/caches/rbac/actions/create-role.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { createRoleFn } from "#/server-functions/rbac/create-role.fn";
import type { CreateRoleInput, RoleDto } from "#/shared/schemas/rbac.schema";
import { permissionsCollection } from "../collections/permissions.collection";
import {
	invalidateRbacDependents,
	rolesCollection,
} from "../collections/roles.collection";

export function useCreateRoleAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<CreateRoleInput, RoleDto>({
				dbClient,
				meta: {
					successToast: "สร้างบทบาทใหม่สำเร็จ",
				},
				onMutate: (input) => {
					const roles = dbClient.collection(rolesCollection);
					const permissions = dbClient.collection(permissionsCollection);
					const now = new Date().toISOString();
					const permissionCodes = input.permissionIds
						.map((permissionId) => permissions.get(permissionId)?.code)
						.filter((code): code is RoleDto["permissionCodes"][number] =>
							Boolean(code),
						);

					roles.insert({
						id: crypto.randomUUID(),
						name: input.name.trim(),
						slug: input.slug.trim().toLowerCase(),
						scope: input.scope,
						description: input.description.trim(),
						isSystem: false,
						permissionIds: input.permissionIds,
						permissionCodes,
						createdAt: now,
						updatedAt: now,
					});
				},
				mutationFn: async (input) => {
					const roles = dbClient.collection(rolesCollection);
					const createdRole = await createRoleFn({ data: input });
					await Promise.all([
						roles.utils.refetch(),
						invalidateRbacDependents(queryClient),
					]);
					return createdRole;
				},
			}),
		[dbClient, queryClient],
	);
}
```

**คำอธิบายโค้ด:**
- ใน `onMutate`: ใส่แถวชั่วคราวลงใน `roles` ทันทีเพื่อให้รายการบทบาทด้านซ้ายแสดงผลแบบ 0ms
- ใน `mutationFn`: ส่งข้อมูลไปยัง `createRoleFn`, รอ `roles.utils.refetch()` เพื่อให้แถวที่มี `id` จริงจาก PostgreSQL พร้อมใช้งาน แล้วคืนค่า `createdRole` กลับไปยังผู้เรียก (ถ้า Server ปฏิเสธ เช่น Slug ซ้ำ แถวชั่วคราวจะถูก Rollback อัตโนมัติ)

---

### 3.6 สร้าง `src/client/caches/users/collections/users.collection.ts`

สร้าง Collection สำหรับผู้ใช้งานทั้งระบบแบบ Eager Sync (`listUsersFn({ data: {} })`) พร้อม `onUpdate` สำหรับกำหนด System Roles:

**ไฟล์: `src/client/caches/users/collections/users.collection.ts`**
```typescript
import { collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { authKeys } from "#/client/caches/auth/keys";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { rbacKeys } from "#/client/caches/rbac/keys";
import { assignUserRolesFn } from "#/server-functions/users/assign-user-roles.fn";
import { listUsersFn } from "#/server-functions/users/list-users.fn";
import { adminUserDtoSchema } from "#/shared/schemas/user.schema";
import { usersKeys } from "../keys";

export const usersCollection = collectionOptions("admin-users", (client) => {
	const queryClient = client.requireDependency<QueryClient>("queryClient");

	return queryCollectionOptions({
		id: "admin-users",
		queryKey: usersKeys.list(""),
		queryFn: () => listUsersFn({ data: {} }),
		queryClient,
		staleTime: 30_000,
		schema: adminUserDtoSchema,
		getKey: (item) => item.id,
		onUpdate: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { modified } = transaction.mutations[0];
					await assignUserRolesFn({
						data: {
							userId: modified.id,
							roleIds: modified.systemRoles.map((role) => role.id),
						},
					});
					await Promise.all([
						collection.utils.refetch(),
						queryClient.invalidateQueries({
							queryKey: rbacKeys.myPermissions(),
						}),
						queryClient.invalidateQueries({ queryKey: authKeys.session() }),
					]);
				},
				{ successToast: "กำหนดบทบาทระบบให้ผู้ใช้งานสำเร็จ" },
			),
	});
});
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบ Type Safety, การจัดรูปแบบ, Lint และ Boundary Audit:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านครบถ้วน ให้บันทึก Commit ประจำ Step นี้:

```bash
git add src/client/caches/db-helpers.ts src/client/caches/rbac/ src/client/caches/users/
git commit -m "tanstack-db.milestone-2.frontend.step-1: Add RBAC and Users TanStack DB collections"
```
