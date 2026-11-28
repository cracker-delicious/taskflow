# Milestone 2 — Backend Step 1: RBAC & Users Sync Contracts Readiness

ในก้าวแรกของ **Milestone 2** เราจะตรวจสอบและปรับแต่งสัญญาฝั่ง **Backend (`src/server/` และ `src/server-functions/`)** ของโมดูล **RBAC** และ **Users** ให้พร้อมทำงานเป็น Normalized Reference Collections บน TanStack DB

ความสวยงามของโมดูล RBAC ใน TaskFlow คือ `listRolesFn`, `listAssignableRolesFn`, `createRoleFn`, `updateRolePermissionsFn` และ `deleteRoleFn` ถูกออกแบบมาให้คืนค่า Normalized DTOs ไว้อยู่แล้ว แต่ฝั่งโมดูล **Users** มีจุดสำคัญที่เราต้องยกระดับ 1 จุด คือ `AssignUserSystemRolesUseCase` และ `assignUserRolesFn` ที่เดิมคืนค่าแค่ `{ success: true }` ให้หันมาคืนค่า **`AdminUserDto` ล่าสุดที่ยืนยันจาก Database** เหมือนโมดูลอื่น

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/server/application/users/user-queries.interface.ts` | เพิ่มเมธอด `findAdminUserById(userId)` ใน CQRS Read Query Port `IUserQueries` |
| 2 | `src/server/infrastructure/users/drizzle-user.queries.ts` | สกัดเมธอดภายใน `fetchAdminUsers(whereClause)` เพื่อแชร์ Logic การ Query + Hydration ระหว่าง `listAdminUsers` และ `findAdminUserById` แบบไม่ซ้ำซ้อน |
| 3 | `src/server/application/users/assign-user-system-roles.use-case.ts` | ปรับ `execute(...)` ให้คืนค่า `Promise<AdminUserDto>` ภายใน `IUnitOfWork.withTransaction` เดียวกัน |
| 4 | `src/server-functions/users/assign-user-roles.fn.ts` | ปรับ RPC Gateway Return Type จาก `{ success: true }` เป็น `Promise<AdminUserDto>` |

### แผนผังสถาปัตยกรรมและการไหลของข้อมูล (Architecture & Data Flow)

```mermaid
flowchart LR
    subgraph ClientDB["TanStack DB Collections (Frontend Step 1)"]
        C_ROLES["rolesCollection\n(select: data.roles)"]
        C_PERMS["permissionsCollection\n(select: data.permissions)"]
        C_ASSIGN["assignableRolesCollection"]
        C_USERS["usersCollection"]
    end

    subgraph Gateway["Server Functions (RPC Gateway)"]
        FN_ROLES["listRolesFn\n-> { roles, permissions }"]
        FN_ASSIGNABLE["listAssignableRolesFn\n-> RoleDto[]"]
        FN_USERS["listUsersFn({ data: {} })\n-> AdminUserDto[]"]
        FN_ASSIGN_USER["assignUserRolesFn\n-> AdminUserDto (Updated)"]
    end

    subgraph ServerCore["Clean Architecture Backend"]
        UC_ASSIGN["AssignUserSystemRolesUseCase\n(within IUnitOfWork)"]
        Q_USERS["DrizzleUserQueries\n(fetchAdminUsers shared query)"]
    end

    C_ROLES & C_PERMS -->|1 shared HTTP call| FN_ROLES
    C_ASSIGN --> FN_ASSIGNABLE
    C_USERS -->|Eager Sync| FN_USERS
    C_USERS -->|onUpdate| FN_ASSIGN_USER

    FN_ASSIGN_USER --> UC_ASSIGN
    UC_ASSIGN -->|replaceUserSystemRoles + findAdminUserById| Q_USERS
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 ทำไม `listRolesFn` ไม่ต้องแยก Endpoint สำหรับ `roles` และ `permissions`?

ใน `src/server-functions/rbac/list-roles.fn.ts` ฟังก์ชัน `listRolesFn` คืนค่าเป็นอ็อบเจกต์ `{ roles: RoleDto[], permissions: PermissionDto[] }` (ไม่ใช่ Array โดยตรง) ซึ่งในอดีตอาจทำให้หลายคนคิดว่าต้องเขียน RPC แยก 2 เส้น แต่ใน `@tanstack/query-db-collection` เรามี Option **`select`** ที่ถูกออกแบบมาเพื่อสิ่งนี้โดยเฉพาะ:
- Query Cache ของ TanStack Query จะเก็บ `{ roles, permissions }` ไว้ใน Key `rbacKeys.roles()` เพียงชุดเดียว (ยิง Network แค่ 1 ครั้ง)
- `rolesCollection` ใช้ `select: (data) => data.roles` เพื่อแตกแถวของ Roles เข้า Collection
- `permissionsCollection` ใช้ `select: (data) => data.permissions` เพื่อแตกแถวของ Permissions เข้า Collection ที่สอง

### 2.2 ทำไมต้องแยก `assignableRolesCollection` ออกจาก `rolesCollection`?

หากดู Middleware ของ RPC ทั้งสองตัวใน `src/server-functions/rbac/`:
- `listRolesFn` ตรวจสิทธิ์ **`requireSystemPermission("role:read")`**
- `listAssignableRolesFn` ตรวจสิทธิ์ **`requireSystemPermission("user:assign_role")`**

ผู้ดูแลระบบที่มีสิทธิ์ `user:assign_role` เพื่อเข้าไปกำหนดบทบาทในหน้า `/admin/users` อาจ **ไม่ได้รับสิทธิ์ `role:read`** ด้วยเสมอไป ดังนั้นการคง `listAssignableRolesFn` ไว้สำหรับ `assignableRolesCollection` จึงช่วยรักษาหลักการ **Least Privilege** และป้องกัน Error `403 Forbidden` บนหน้า `/admin/users`

### 2.3 การคง Transaction Consistency เมื่อคืนค่า `AdminUserDto` จาก `assignUserRolesFn`

ใน `AssignUserSystemRolesUseCase` การเขียนข้อมูลลงตาราง `user_roles` และการอ่าน `AdminUserDto` ล่าสุดกลับมาต้องเกิดภายใน **`this.unitOfWork.withTransaction(...)` เดียวกัน** เพราะ `DrizzleUserQueries` สืบทอดจาก `DrizzleBaseRepository` ซึ่งใช้ `AsyncLocalStorage` (`tx-context.ts`) สลับไปใช้ Transaction Connection (`tx`) อัตโนมัติ ทำให้ `findAdminUserById` มองเห็นบทบาทชุดใหม่ที่เพิ่งบันทึกทันทีโดยไม่หลุด Consistency Boundary (`server.md#12, #16`)

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 อัปเดต `src/server/application/users/user-queries.interface.ts`

เพิ่ม Contract เมธอด `findAdminUserById` เพื่อใช้ดึงข้อมูลผู้ใช้รายเดียวพร้อม `systemRoles`:

**ไฟล์: `src/server/application/users/user-queries.interface.ts`**
```typescript
import type { AdminUserDto } from "#/shared/schemas/user.schema";

export interface IUserQueries {
	listAdminUsers(search?: string): Promise<AdminUserDto[]>;
	findAdminUserById(userId: string): Promise<AdminUserDto | null>;
	existsById(userId: string): Promise<boolean>;
}
```

---

### 3.2 ปรับปรุง `src/server/infrastructure/users/drizzle-user.queries.ts`

สกัด Query Pipeline ออกเป็น `private async fetchAdminUsers(whereClause?: SQL)` เพื่อไม่ให้เกิดโค้ดซ้ำซ้อน (DRY) ระหว่าง `listAdminUsers` และ `findAdminUserById`:

**ไฟล์: `src/server/infrastructure/users/drizzle-user.queries.ts`**
```typescript
import type { SQL } from "drizzle-orm";
import { and, asc, eq, ilike, or } from "drizzle-orm";
import type { IUserQueries } from "#/server/application/users/user-queries.interface";
import { DrizzleBaseRepository } from "#/server/infrastructure/drizzle/base.repository";
import type { AppDb, AppTx } from "#/server/infrastructure/drizzle/db";
import { roles, user, userRoles } from "#/server/infrastructure/drizzle/schema";
import type { AdminUserDto } from "#/shared/schemas/user.schema";

export class DrizzleUserQueries
	extends DrizzleBaseRepository<AppDb, AppTx>
	implements IUserQueries
{
	private async fetchAdminUsers(whereClause?: SQL): Promise<AdminUserDto[]> {
		const rows = await this.executor
			.select({
				userId: user.id,
				userName: user.name,
				userEmail: user.email,
				emailVerified: user.emailVerified,
				createdAt: user.createdAt,
				roleId: roles.id,
				roleName: roles.name,
				roleSlug: roles.slug,
			})
			.from(user)
			.leftJoin(userRoles, eq(user.id, userRoles.userId))
			.leftJoin(
				roles,
				and(eq(userRoles.roleId, roles.id), eq(roles.scope, "system")),
			)
			.where(whereClause)
			.orderBy(asc(user.createdAt), asc(roles.name));

		const userMap = new Map<string, AdminUserDto>();

		for (const row of rows) {
			let entry = userMap.get(row.userId);
			if (!entry) {
				entry = {
					id: row.userId,
					name: row.userName,
					email: row.userEmail,
					emailVerified: row.emailVerified,
					createdAt: row.createdAt.toISOString(),
					systemRoles: [],
				};
				userMap.set(row.userId, entry);
			}

			if (row.roleId && row.roleName && row.roleSlug) {
				entry.systemRoles.push({
					id: row.roleId,
					name: row.roleName,
					slug: row.roleSlug,
				});
			}
		}

		return [...userMap.values()];
	}

	async listAdminUsers(search?: string): Promise<AdminUserDto[]> {
		const trimmedSearch = search?.trim() ?? "";
		const searchPattern = `%${trimmedSearch}%`;
		const searchFilter = trimmedSearch
			? or(ilike(user.name, searchPattern), ilike(user.email, searchPattern))
			: undefined;

		return this.fetchAdminUsers(searchFilter);
	}

	async findAdminUserById(userId: string): Promise<AdminUserDto | null> {
		const [foundUser] = await this.fetchAdminUsers(eq(user.id, userId));
		return foundUser ?? null;
	}

	async existsById(userId: string): Promise<boolean> {
		const [found] = await this.executor
			.select({ id: user.id })
			.from(user)
			.where(eq(user.id, userId))
			.limit(1);

		return Boolean(found);
	}
}
```

**คำอธิบายโค้ด:**
- แยก `import type { SQL } from "drizzle-orm"` ออกจาก Runtime Import ตามกฎ Biome (`separatedType`) และ `globals.md#3`
- `fetchAdminUsers(whereClause)` รวมการ Join 3 ตาราง (`user` → `user_roles` → `roles`) และการ Group แถวให้อยู่ในจุดเดียว ลดความเสี่ยงที่จะแก้ไข Projection ฝั่งหนึ่งแล้วลืมอีกฝั่ง

---

### 3.3 อัปเดต `src/server/application/users/assign-user-system-roles.use-case.ts`

ปรับ Return Type ของ `execute` จาก `Promise<void>` เป็น `Promise<AdminUserDto>` เพื่อคืนข้อมูลผู้ใช้ชุดล่าสุดหลังบันทึกเสร็จภายใน Transaction เดียวกัน:

**ไฟล์: `src/server/application/users/assign-user-system-roles.use-case.ts`**
```typescript
import { ValidationDomainError } from "#/server/domain/common/errors";
import type { IUnitOfWork } from "#/server/domain/common/unit-of-work.interface";
import { SYSTEM_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import { RoleNotFoundError } from "#/server/domain/rbac/rbac.errors";
import type { IRbacRepository } from "#/server/domain/rbac/rbac.repository";
import {
	SelfRoleLockoutError,
	UserNotFoundError,
} from "#/server/domain/users/user.errors";
import type {
	AdminUserDto,
	AssignUserSystemRolesInput,
} from "#/shared/schemas/user.schema";
import type { IUserQueries } from "./user-queries.interface";

export interface AssignUserSystemRolesUseCaseInput {
	actorUserId: string;
	payload: AssignUserSystemRolesInput;
}

export class AssignUserSystemRolesUseCase {
	constructor(
		private readonly rbacRepository: IRbacRepository,
		private readonly userQueries: IUserQueries,
		private readonly unitOfWork: IUnitOfWork,
	) {}

	async execute(input: AssignUserSystemRolesUseCaseInput): Promise<AdminUserDto> {
		return this.unitOfWork.withTransaction(async () => {
			const userExists = await this.userQueries.existsById(
				input.payload.userId,
			);
			if (!userExists) {
				throw new UserNotFoundError(input.payload.userId);
			}

			const uniqueRoleIds = [...new Set(input.payload.roleIds)];
			const roles = await this.rbacRepository.findRolesByIds(uniqueRoleIds);

			if (roles.length !== uniqueRoleIds.length) {
				throw new RoleNotFoundError("roleIds");
			}

			const hasNonSystemRole = roles.some((role) => role.scope !== "system");
			if (hasNonSystemRole) {
				throw new ValidationDomainError(
					"สามารถกำหนดได้เฉพาะบทบาทระดับ 'system' ให้ผู้ใช้งานเท่านั้น",
				);
			}

			if (input.actorUserId === input.payload.userId) {
				const retainsAssignRole = roles.some((role) =>
					role.hasPermission(SYSTEM_PERMISSIONS.USER_ASSIGN_ROLE),
				);
				if (!retainsAssignRole) {
					throw new SelfRoleLockoutError();
				}
			}

			await this.rbacRepository.replaceUserSystemRoles(
				input.payload.userId,
				uniqueRoleIds,
			);

			const updatedUser = await this.userQueries.findAdminUserById(
				input.payload.userId,
			);
			if (!updatedUser) {
				throw new UserNotFoundError(input.payload.userId);
			}

			return updatedUser;
		});
	}
}
```

---

### 3.4 อัปเดต `src/server-functions/users/assign-user-roles.fn.ts`

อัปเดต RPC Gateway ให้ส่งคืน `AdminUserDto` จาก Use Case โดยตรง:

**ไฟล์: `src/server-functions/users/assign-user-roles.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { assignUserSystemRolesUseCase } from "#/server/composition/users.container";
import { requireSystemPermission } from "#/server-functions/middlewares/permission.middleware";
import type { AdminUserDto } from "#/shared/schemas/user.schema";
import { assignUserSystemRolesInputSchema } from "#/shared/schemas/user.schema";

export const assignUserRolesFn = createServerFn({ method: "POST" })
	.middleware([requireSystemPermission("user:assign_role")])
	.validator(assignUserSystemRolesInputSchema)
	.handler(async ({ context, data }): Promise<AdminUserDto> => {
		return assignUserSystemRolesUseCase.execute({
			actorUserId: context.authSession.user.id,
			payload: data,
		});
	});
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบ Type Safety, การจัดรูปแบบ, Lint และ Architectural Audit:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านครบถ้วน ให้บันทึก Commit ประจำ Step นี้:

```bash
git add src/server/application/users/ src/server/infrastructure/users/ src/server-functions/users/assign-user-roles.fn.ts
git commit -m "tanstack-db.milestone-2.backend.step-1: Return updated AdminUserDto from assignUserRolesFn"
```
