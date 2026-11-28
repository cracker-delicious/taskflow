# Milestone 3 — Backend Step 1: Projects & Project Members Normalized Sync Endpoints

ใน **Milestone 3** เราจะยกระดับโมดูล **Projects** และ **Project Members** จากการดึงข้อมูลแบบแบ่งหน้าและรวมยอดสำเร็จรูปฝั่งเซิร์ฟเวอร์ (`PaginatedProjectsDto`, `ProjectDetailDto`, `ListProjectMembersResultDto`) มาเป็น **Normalized Sync Endpoints** เพื่อให้ **TanStack DB** นำข้อมูลดิบของ `projects`, `project_members`, `project_roles` และ `directory_users` ไป **Join, Count และคำนวณสิทธิ์ (`myRole` / `myPermissions`)** บนฝั่ง Client ได้แบบ Reactive เต็มรูปแบบ

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/shared/schemas/project.schema.ts` | เพิ่ม Normalized Contracts: `projectSyncItemDtoSchema` (`ProjectSyncItemDto`) และ `syncProjectMembersResultDtoSchema` (`SyncProjectMembersResultDto`) |
| 2 | `src/server/application/projects/project-queries.interface.ts` | เพิ่มเมธอด `listAccessibleProjectsSync` และ `listAccessibleProjectMembersSync` ใน CQRS Query Port `IProjectQueries` |
| 3 | `src/server/infrastructure/projects/drizzle-project.queries.ts` | สกัดเมธอด `fetchProjectRoleOptions` (DRY) และ Implement Query ดึงโครงการและสมาชิกที่ผู้ใช้มีสิทธิ์เข้าถึงทั้งหมดแบบ Non-Paginated |
| 4 | `src/server/application/projects/list-accessible-projects-sync.use-case.ts` | Use Case (1 ไฟล์ต่อ 1 Use Case ตาม `server.md#8`) สำหรับซิงก์รายการโครงการที่เข้าถึงได้ |
| 5 | `src/server/application/projects/list-accessible-project-members-sync.use-case.ts` | Use Case สำหรับซิงก์สมาชิก บทบาทระดับโครงการ และรายชื่อผู้ใช้ที่เชิญได้ |
| 6 | `src/server/composition/projects.container.ts` | ประกอบ DI Instance สำหรับ Use Cases ใหม่ทั้งสองตัว |
| 7 | `src/server-functions/projects/sync-projects.fn.ts` | RPC Endpoint `syncProjectsFn` (`GET`, `domainErrorMiddleware` + `requireAuthMiddleware`) |
| 8 | `src/server-functions/projects/sync-project-members.fn.ts` | RPC Endpoint `syncProjectMembersFn` (`GET`, `domainErrorMiddleware` + `requireAuthMiddleware`) |

### แผนภาพสถาปัตยกรรม Normalized Sync & Client-Side Derivation

```mermaid
flowchart LR
    subgraph ClientDB["TanStack DB Normalized Collections (Frontend Step 1–2)"]
        C_PROJ["projectsCollection\n(ProjectSyncItemDto)"]
        C_MEM["projectMembersCollection\n(select: data.members)"]
        C_ROLES["projectRolesCollection\n(select: data.availableRoles)"]
        C_DIR["projectDirectoryUsersCollection\n(select: data.directoryUsers)"]
        JOIN["useLiveQuery Join\nคำนวณ memberCount, myRole, myPermissions, invitableUsers สดบน Client"]
    end

    subgraph Gateway["Server Functions (RPC Gateway)"]
        FN_PROJ["syncProjectsFn"]
        FN_MEM["syncProjectMembersFn\n(1 HTTP call -> 3 collections)"]
    end

    subgraph Backend["Clean Architecture Backend"]
        UC_PROJ["ListAccessibleProjectsSyncUseCase"]
        UC_MEM["ListAccessibleProjectMembersSyncUseCase"]
        Q_PROJ["DrizzleProjectQueries\n(inArray / exists RBAC filter)"]
    end

    C_PROJ --> FN_PROJ --> UC_PROJ --> Q_PROJ
    C_MEM & C_ROLES & C_DIR --> FN_MEM --> UC_MEM --> Q_PROJ
    C_PROJ & C_MEM & C_ROLES --> JOIN
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใด `ProjectSyncItemDto` จึงตัด `memberCount`, `myRoleName`, `canUpdate` ออก?

ในสถาปัตยกรรมเดิม (`ProjectListItemDto` และ `ProjectDetailDto`) เซิร์ฟเวอร์ต้องทำ Query เพิ่มถึง 3 ชุด (`memberCounts`, `myRole`, `myPermissions`) ทุกครั้งที่เปิดหน้า `/projects` หรือ `/projects/$projectId`:
- แต่ในโลกของ **Normalized TanStack DB** ข้อมูลสมาชิกและบทบาทระดับโครงการถูกซิงก์ลงมาอยู่ใน `projectMembersCollection` และ `projectRolesCollection` แล้ว
- ดังนั้น `ProjectSyncItemDto` จึงเหลือเฉพาะข้อมูลหลักของ Entity โครงการ (ยกเว้น `taskCount` ที่ยังคงส่งมาชั่วคราวจนกว่า **Milestone 4** จะนำ `tasksCollection` เข้ามาแทนที่)
- ผลลัพธ์ที่ได้คือเมื่อมีการเพิ่มสมาชิก ลบสมาชิก หรือเปลี่ยนบทบาทสมาชิกบนหน้า `/members` ตัวเลข **`memberCount`** บน Header, Summary Card และตาราง `/projects` จะ **อัปเดตตรงกันทันทีโดยอัตโนมัติ** ผ่าน Cross-Collection Join

### 2.2 ทำไมต้องแยก `projectRolesCollection` และ `projectDirectoryUsersCollection` ออกจาก Admin Collections?

ใน Milestone 2 เราสร้าง `rolesCollection` (`listRolesFn` ต้องใช้สิทธิ์ **`role:read`**) และ `usersCollection` (`listUsersFn` ต้องใช้สิทธิ์ **`user:read`**) ซึ่งสงวนไว้สำหรับ **System Admin** เท่านั้น

แต่ในโมดูลโครงการ **Project Owner หรือ Project Manager ทั่วไป** (ที่ไม่มีสิทธิ์ Admin ระดับระบบ):
1. ต้องรู้สิทธิ์ของตัวเองในโครงการ (`projectRolesCollection`: บทบาทระดับ `scope = 'project'` พร้อม Permission Codes)
2. ต้องเห็นรายชื่อเพื่อนร่วมทีมที่สามารถเชิญเข้าโครงการได้ (`projectDirectoryUsersCollection`: `{ id, name, email }`)

การให้ `syncProjectMembersFn` คืน `{ members, availableRoles, directoryUsers }` ภายใต้ **`requireAuthMiddleware`** (พร้อมกรอง `members` เฉพาะโครงการที่ผู้ใช้คนนั้นเป็นสมาชิก ยกเว้นมีสิทธิ์ `project:read_all`) จึงรักษาหลักการ **Least Privilege** และยังคง `select` แตกเป็น 3 Collections จากการยิง RPC เพียง 1 ครั้ง

### 2.3 รักษาเส้นทางเดิมไว้ชั่วคราว (Incremental Coexistence)

ในระหว่าง Milestone 3 เรายัง **ไม่ลบ** `listProjectsFn`, `getProjectDetailFn`, `listProjectMembersFn` และ `project-members.query.ts` ออกทันที เพราะโมดูล **Tasks** (`use-create-task-form`, `use-task-assignee-form`, `use-tasks-toolbar`, และ Routes `/tasks/*`) ยังเรียกใช้ `projectMembersQueryOptions` อยู่ จนกว่าเราจะ Refactor โมดูล Tasks ใน **Milestone 4**

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 ต่อเติม `src/shared/schemas/project.schema.ts`

เพิ่ม `projectSyncItemDtoSchema` และ `syncProjectMembersResultDtoSchema` ต่อท้ายไฟล์ `src/shared/schemas/project.schema.ts`:

**ไฟล์: `src/shared/schemas/project.schema.ts` (ส่วนที่เพิ่มต่อท้ายไฟล์)**
```typescript
export const projectSyncItemDtoSchema = z.object({
	id: z.uuid(),
	key: z.string(),
	name: z.string(),
	description: z.string(),
	status: projectStatusSchema,
	taskSequence: z.number().int().nonnegative(),
	createdById: z.string(),
	createdByName: z.string(),
	taskCount: z.number().int().nonnegative(),
	createdAt: z.string(),
	updatedAt: z.string(),
});
export type ProjectSyncItemDto = z.infer<typeof projectSyncItemDtoSchema>;

export const syncProjectMembersResultDtoSchema = z.object({
	members: z.array(projectMemberDtoSchema),
	availableRoles: z.array(projectRoleOptionDtoSchema),
	directoryUsers: z.array(invitableUserDtoSchema),
});
export type SyncProjectMembersResultDto = z.infer<
	typeof syncProjectMembersResultDtoSchema
>;
```

---

### 3.2 อัปเดต `src/server/application/projects/project-queries.interface.ts`

เพิ่มเมธอด Sync 2 ตัวเข้าใน Interface `IProjectQueries`:

**ไฟล์: `src/server/application/projects/project-queries.interface.ts`**
```typescript
import type {
	ActivityLogDto,
	ListProjectMembersResultDto,
	ListProjectsResultDto,
	ProjectDetailDto,
	ProjectsSearch,
	ProjectSyncItemDto,
	SyncProjectMembersResultDto,
} from "#/shared/schemas/project.schema";

export interface ListProjectsQueryInput {
	readonly actorUserId: string;
	readonly includeAllProjects: boolean;
	readonly params: ProjectsSearch;
}

export interface IProjectQueries {
	listProjects(input: ListProjectsQueryInput): Promise<ListProjectsResultDto>;
	listAccessibleProjectsSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<ProjectSyncItemDto[]>;
	findProjectDetailById(
		projectId: string,
		actorUserId: string,
	): Promise<ProjectDetailDto | null>;
	listProjectMembers(projectId: string): Promise<ListProjectMembersResultDto>;
	listAccessibleProjectMembersSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<SyncProjectMembersResultDto>;
	listProjectActivity(
		projectId: string,
		limit: number,
	): Promise<ActivityLogDto[]>;
}
```

---

### 3.3 ต่อเติม `src/server/infrastructure/projects/drizzle-project.queries.ts`

เพิ่ม Helper ภายใน (`buildAccessibleProjectCondition`, `fetchProjectRoleOptions`, `hydrateProjectRoleOptions`) เพื่อแชร์ Logic การกรองสิทธิ์โครงการและการประกอบ `ProjectRoleOptionDto[]` แบบไม่ซ้ำซ้อน แล้วเพิ่มเมธอด `listAccessibleProjectsSync` และ `listAccessibleProjectMembersSync`:

**ไฟล์: `src/server/infrastructure/projects/drizzle-project.queries.ts` (Import และเมธอดที่เพิ่ม/ปรับปรุงภายใน `DrizzleProjectQueries`)**
```typescript
// 1. เพิ่ม Type Imports ในกลุ่ม import type จาก "#/shared/schemas/project.schema":
// ProjectSyncItemDto,
// SyncProjectMembersResultDto,

// 2. เพิ่มเมธอด Helpers ภายในคลาส DrizzleProjectQueries:
	private buildAccessibleProjectCondition(
		actorUserId: string,
		includeAllProjects: boolean,
	): SQL | undefined {
		if (includeAllProjects) {
			return undefined;
		}
		return exists(
			this.executor
				.select({ matched: sql`1` })
				.from(projectMembers)
				.where(
					and(
						eq(projectMembers.projectId, projects.id),
						eq(projectMembers.userId, actorUserId),
					),
				),
		);
	}

	private async fetchProjectRoleOptions(): Promise<ProjectRoleOptionDto[]> {
		const rolePermissionRows = await this.executor
			.select({
				roleId: roles.id,
				roleName: roles.name,
				roleSlug: roles.slug,
				roleDescription: roles.description,
				isSystem: roles.isSystem,
				permissionCode: permissions.code,
			})
			.from(roles)
			.leftJoin(rolePermissions, eq(roles.id, rolePermissions.roleId))
			.leftJoin(permissions, eq(rolePermissions.permissionId, permissions.id))
			.where(eq(roles.scope, "project"))
			.orderBy(asc(roles.name), asc(permissions.code));

		const roleOptionMap = new Map<string, ProjectRoleOptionDto>();
		for (const row of rolePermissionRows) {
			let entry = roleOptionMap.get(row.roleId);
			if (!entry) {
				entry = {
					id: row.roleId,
					name: row.roleName,
					slug: row.roleSlug,
					description: row.roleDescription,
					isSystem: row.isSystem,
					permissions: [],
				};
				roleOptionMap.set(row.roleId, entry);
			}
			if (row.permissionCode) {
				const parsed = projectPermissionCodeSchema.safeParse(
					row.permissionCode,
				);
				if (parsed.success) {
					entry.permissions.push(parsed.data);
				}
			}
		}

		return [...roleOptionMap.values()];
	}

	async listAccessibleProjectsSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<ProjectSyncItemDto[]> {
		const whereClause = this.buildAccessibleProjectCondition(
			actorUserId,
			includeAllProjects,
		);

		const projectRows = await this.executor
			.select({
				id: projects.id,
				key: projects.key,
				name: projects.name,
				description: projects.description,
				status: projects.status,
				taskSequence: projects.taskSequence,
				createdById: projects.createdById,
				createdByName: user.name,
				createdAt: projects.createdAt,
				updatedAt: projects.updatedAt,
			})
			.from(projects)
			.innerJoin(user, eq(projects.createdById, user.id))
			.where(whereClause)
			.orderBy(desc(projects.updatedAt), asc(projects.id));

		if (projectRows.length === 0) {
			return [];
		}

		const projectIds = projectRows.map((row) => row.id);
		const taskCounts = await this.executor
			.select({
				projectId: tasks.projectId,
				total: count(),
			})
			.from(tasks)
			.where(inArray(tasks.projectId, projectIds))
			.groupBy(tasks.projectId);

		const taskCountMap = new Map(
			taskCounts.map((row) => [row.projectId, Number(row.total)]),
		);

		return projectRows.map((row) => ({
			id: row.id,
			key: row.key,
			name: row.name,
			description: row.description,
			status: row.status,
			taskSequence: row.taskSequence,
			createdById: row.createdById,
			createdByName: row.createdByName,
			taskCount: taskCountMap.get(row.id) ?? 0,
			createdAt: row.createdAt.toISOString(),
			updatedAt: row.updatedAt.toISOString(),
		}));
	}

	async listAccessibleProjectMembersSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<SyncProjectMembersResultDto> {
		const memberFilter = includeAllProjects
			? undefined
			: inArray(
					projectMembers.projectId,
					this.executor
						.select({ projectId: projectMembers.projectId })
						.from(projectMembers)
						.where(eq(projectMembers.userId, actorUserId)),
				);

		const [memberRows, availableRoles, directoryUsers] = await Promise.all([
			this.executor
				.select({
					id: projectMembers.id,
					projectId: projectMembers.projectId,
					userId: user.id,
					userName: user.name,
					userEmail: user.email,
					roleId: roles.id,
					roleName: roles.name,
					roleSlug: roles.slug,
					joinedAt: projectMembers.joinedAt,
				})
				.from(projectMembers)
				.innerJoin(user, eq(projectMembers.userId, user.id))
				.innerJoin(roles, eq(projectMembers.roleId, roles.id))
				.where(memberFilter)
				.orderBy(asc(roles.name), asc(user.name)),
			this.fetchProjectRoleOptions(),
			this.executor
				.select({
					id: user.id,
					name: user.name,
					email: user.email,
				})
				.from(user)
				.orderBy(asc(user.name)),
		]);

		return {
			members: memberRows.map((row) => ({
				id: row.id,
				projectId: row.projectId,
				userId: row.userId,
				userName: row.userName,
				userEmail: row.userEmail,
				roleId: row.roleId,
				roleName: row.roleName,
				roleSlug: row.roleSlug,
				isOwnerRole: row.roleSlug === "project_owner",
				joinedAt: row.joinedAt.toISOString(),
			})),
			availableRoles,
			directoryUsers,
		};
	}
```

> [!TIP]
> **Refactor ความซ้ำซ้อนภายใน `DrizzleProjectQueries`**:
> คุณสามารถเรียก `this.fetchProjectRoleOptions()` ภายใน `listProjectMembers(projectId)` เดิมแทนบล็อก Query `rolePermissionRows` และ Loop `roleOptionMap` เดิมได้ด้วย เพื่อลดโค้ดซ้ำซ้อนภายในคลาสเดียวกันครับ

```typescript
	async listProjectMembers(
		projectId: string,
	): Promise<ListProjectMembersResultDto> {
		const [memberRows, availableRoles, invitableUserRows] = await Promise.all([
			this.executor
				.select({
					id: projectMembers.id,
					projectId: projectMembers.projectId,
					userId: user.id,
					userName: user.name,
					userEmail: user.email,
					roleId: roles.id,
					roleName: roles.name,
					roleSlug: roles.slug,
					joinedAt: projectMembers.joinedAt,
				})
				.from(projectMembers)
				.innerJoin(user, eq(projectMembers.userId, user.id))
				.innerJoin(roles, eq(projectMembers.roleId, roles.id))
				.where(eq(projectMembers.projectId, projectId))
				.orderBy(asc(roles.name), asc(user.name)),
			this.fetchProjectRoleOptions(),
			this.executor
				.select({
					id: user.id,
					name: user.name,
					email: user.email,
				})
				.from(user)
				.where(
					notExists(
						this.executor
							.select({ matched: sql`1` })
							.from(projectMembers)
							.where(
								and(
									eq(projectMembers.projectId, projectId),
									eq(projectMembers.userId, user.id),
								),
							),
					),
				)
				.orderBy(asc(user.name)),
		]);

		return {
			members: memberRows.map((row) => ({
				id: row.id,
				projectId: row.projectId,
				userId: row.userId,
				userName: row.userName,
				userEmail: row.userEmail,
				roleId: row.roleId,
				roleName: row.roleName,
				roleSlug: row.roleSlug,
				isOwnerRole: row.roleSlug === "project_owner",
				joinedAt: row.joinedAt.toISOString(),
			})),
			availableRoles,
			invitableUsers: invitableUserRows,
		};
	}
```

---

### 3.4 สร้าง Use Cases ใหม่ 2 ไฟล์ (`src/server/application/projects/`)

**ไฟล์: `src/server/application/projects/list-accessible-projects-sync.use-case.ts`**
```typescript
import type { AuthorizationService } from "#/server/application/common/authorization.service";
import { SYSTEM_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import type { ProjectSyncItemDto } from "#/shared/schemas/project.schema";
import type { IProjectQueries } from "./project-queries.interface";

export interface ListAccessibleProjectsSyncUseCaseInput {
	readonly actorUserId: string;
	readonly actorSystemPermissions: readonly string[];
}

export class ListAccessibleProjectsSyncUseCase {
	constructor(
		private readonly projectQueries: IProjectQueries,
		private readonly authorizationService: AuthorizationService,
	) {}

	async execute(
		input: ListAccessibleProjectsSyncUseCaseInput,
	): Promise<ProjectSyncItemDto[]> {
		const includeAllProjects = this.authorizationService.hasSystemPermission(
			input.actorSystemPermissions,
			SYSTEM_PERMISSIONS.PROJECT_READ_ALL,
		);

		return this.projectQueries.listAccessibleProjectsSync(
			input.actorUserId,
			includeAllProjects,
		);
	}
}
```

**ไฟล์: `src/server/application/projects/list-accessible-project-members-sync.use-case.ts`**
```typescript
import type { AuthorizationService } from "#/server/application/common/authorization.service";
import { SYSTEM_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import type { SyncProjectMembersResultDto } from "#/shared/schemas/project.schema";
import type { IProjectQueries } from "./project-queries.interface";

export interface ListAccessibleProjectMembersSyncUseCaseInput {
	readonly actorUserId: string;
	readonly actorSystemPermissions: readonly string[];
}

export class ListAccessibleProjectMembersSyncUseCase {
	constructor(
		private readonly projectQueries: IProjectQueries,
		private readonly authorizationService: AuthorizationService,
	) {}

	async execute(
		input: ListAccessibleProjectMembersSyncUseCaseInput,
	): Promise<SyncProjectMembersResultDto> {
		const includeAllProjects = this.authorizationService.hasSystemPermission(
			input.actorSystemPermissions,
			SYSTEM_PERMISSIONS.PROJECT_READ_ALL,
		);

		return this.projectQueries.listAccessibleProjectMembersSync(
			input.actorUserId,
			includeAllProjects,
		);
	}
}
```

---

### 3.5 ลงทะเบียนใน `src/server/composition/projects.container.ts`

นำเข้า Use Cases ทั้งสองด้วย Path Alias `#/server/application/projects/...` และ Export Instance ออกมาจาก Composition Container:

**ไฟล์: `src/server/composition/projects.container.ts` (ส่วนที่เพิ่ม)**
```typescript
import { ListAccessibleProjectMembersSyncUseCase } from "#/server/application/projects/list-accessible-project-members-sync.use-case";
import { ListAccessibleProjectsSyncUseCase } from "#/server/application/projects/list-accessible-projects-sync.use-case";

export const listAccessibleProjectsSyncUseCase =
	new ListAccessibleProjectsSyncUseCase(projectQueries, authorizationService);

export const listAccessibleProjectMembersSyncUseCase =
	new ListAccessibleProjectMembersSyncUseCase(
		projectQueries,
		authorizationService,
	);
```

---

### 3.6 สร้าง Server Functions (`sync-projects.fn.ts` และ `sync-project-members.fn.ts`)

**ไฟล์: `src/server-functions/projects/sync-projects.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { listAccessibleProjectsSyncUseCase } from "#/server/composition/projects.container";
import { requireAuthMiddleware } from "#/server-functions/middlewares/auth.middleware";
import { domainErrorMiddleware } from "#/server-functions/middlewares/domain-error.middleware";
import type { ProjectSyncItemDto } from "#/shared/schemas/project.schema";

export const syncProjectsFn = createServerFn({ method: "GET" })
	.middleware([domainErrorMiddleware, requireAuthMiddleware])
	.handler(async ({ context }): Promise<ProjectSyncItemDto[]> => {
		return listAccessibleProjectsSyncUseCase.execute({
			actorUserId: context.authSession.user.id,
			actorSystemPermissions: context.authSession.user.systemPermissions,
		});
	});
```

**ไฟล์: `src/server-functions/projects/sync-project-members.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { listAccessibleProjectMembersSyncUseCase } from "#/server/composition/projects.container";
import { requireAuthMiddleware } from "#/server-functions/middlewares/auth.middleware";
import { domainErrorMiddleware } from "#/server-functions/middlewares/domain-error.middleware";
import type { SyncProjectMembersResultDto } from "#/shared/schemas/project.schema";

export const syncProjectMembersFn = createServerFn({ method: "GET" })
	.middleware([domainErrorMiddleware, requireAuthMiddleware])
	.handler(async ({ context }): Promise<SyncProjectMembersResultDto> => {
		return listAccessibleProjectMembersSyncUseCase.execute({
			actorUserId: context.authSession.user.id,
			actorSystemPermissions: context.authSession.user.systemPermissions,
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
git add src/shared/schemas/project.schema.ts src/server/application/projects/ src/server/infrastructure/projects/ src/server/composition/projects.container.ts src/server-functions/projects/
git commit -m "tanstack-db.milestone-3.backend.step-1: Add normalized sync endpoints for projects and members"
```
