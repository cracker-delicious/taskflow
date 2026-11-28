# Milestone 3 — Frontend Step 1: Projects & Members Collections + Optimistic Actions

ใน Step นี้เราจะสร้าง **Normalized Collections** ทั้ง 4 ชุดสำหรับโมดูลโครงการใน `src/client/caches/projects/collections/` พร้อม **Optimistic Actions** ใน `src/client/caches/projects/actions/` เพื่อจัดการการสร้างโครงการ (พร้อมเพิ่ม Owner Member อัตโนมัติแบบ Multi-Collection), การแก้ไข/ลบโครงการ, การ Archive/Restore และการเพิ่ม/ปรับบทบาท/ลบสมาชิก

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/client/caches/projects/keys.ts` | เพิ่ม Query Keys `syncList()` และ `syncMembers()` โดยคง Keys เดิมไว้ระหว่างช่วงรอยต่อ |
| 2 | `src/client/caches/projects/collections/projects.collection.ts` | `projectsCollection` (`autoIndex: "eager"`, `BasicIndex`), `onUpdate` (แก้ไขโครงการ), `onDelete` (ลบโครงการถาวร) และ `invalidateProjectDependents` |
| 3 | `src/client/caches/projects/collections/project-members.collection.ts` | `projectMembersCollection` (`select: data.members`, `BasicIndex`), `onUpdate` (เปลี่ยนบทบาทสมาชิก) และ `onDelete` (ลบสมาชิก พร้อม Auto-Rollback เมื่อละเมิดกฎ Last Owner) |
| 4 | `src/client/caches/projects/collections/project-roles.collection.ts` | `projectRolesCollection` (`select: data.availableRoles`) แชร์ Query Cache `syncMembers()` เดียวกัน |
| 5 | `src/client/caches/projects/collections/project-directory-users.collection.ts` | `projectDirectoryUsersCollection` (`select: data.directoryUsers`) สำหรับตัวเลือกเชิญสมาชิกเข้าโครงการ |
| 6 | `src/client/caches/projects/actions/create-project.action.ts` | `useCreateProjectAction` — Multi-Collection Optimistic Insert (`projects` + `projectMembers` พร้อมกันใน Transaction เดียว) |
| 7 | `src/client/caches/projects/actions/archive-project.action.ts` | `useToggleProjectArchiveAction` — เปลี่ยนสถานะ `active` ↔ `archived` แบบ Optimistic |
| 8 | `src/client/caches/projects/actions/add-project-member.action.ts` | `useAddProjectMemberAction` — เพิ่มสมาชิกใหม่แบบ 0ms พร้อมส่งกลับให้ Server ออก ID จริง |

### แผนภาพการทำงานของ Collections & Multi-Collection Optimistic Actions

```mermaid
flowchart TD
    subgraph Actions["src/client/caches/projects/actions/"]
        ACT_CR["useCreateProjectAction\n(inserts project + owner member)"]
        ACT_AR["useToggleProjectArchiveAction\n(updates status active <-> archived)"]
        ACT_AM["useAddProjectMemberAction\n(inserts member optimistically)"]
    end

    subgraph Collections["src/client/caches/projects/collections/"]
        C_PROJ["projectsCollection\n(BasicIndex eager)"]
        C_MEM["projectMembersCollection\n(BasicIndex eager, select: members)"]
        C_ROLE["projectRolesCollection\n(BasicIndex eager, select: availableRoles)"]
        C_DIR["projectDirectoryUsersCollection\n(select: directoryUsers)"]
    end

    subgraph RPC["Server Functions"]
        FN_SP["syncProjectsFn"]
        FN_SM["syncProjectMembersFn\n(1 HTTP Request -> 3 Collections)"]
        FN_MUT["create/update/archive/restore/delete/member RPCs"]
    end

    C_PROJ --> FN_SP
    C_MEM & C_ROLE & C_DIR --> FN_SM
    ACT_CR --> C_PROJ & C_MEM
    ACT_AR --> C_PROJ
    ACT_AM --> C_MEM
    ACT_CR & ACT_AR & ACT_AM & C_PROJ & C_MEM -->|runWithDbFeedback| FN_MUT
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 การเปิดใช้ Auto-Indexing (`autoIndex: "eager"` + `BasicIndex`) สำหรับ Cross-Collection Joins

เมื่อเราเริ่ม Join ข้าม Collection (เช่น Join `projectsCollection` กับ `projectMembersCollection` ด้วย `projectId` และ Join `projectMembersCollection` กับ `projectRolesCollection` ด้วย `roleId`) หากไม่มี Index ตัวเอนจิน TanStack DB จะแจ้งเตือนและใช้วิธี Scan แถวทั้งหมดทุกครั้งที่ Join:
- การตั้งค่า **`autoIndex: "eager"`** คู่กับ **`defaultIndexType: BasicIndex`** (นำเข้าจาก `@tanstack/db`) ใน `queryCollectionOptions` จะสั่งให้ TanStack DB สร้าง Hash Index ให้อัตโนมัติบน Field ที่ถูกนำมาทำ `eq(...)` หรือ Join Key
- ทำให้การ Join และ Reactive Re-computation เมื่อมีการเพิ่ม/ลบสมาชิก ทำงานที่ระดับ **$O(1)$ Lookup** โดยไม่มี Warning ใน Console

### 2.2 Multi-Collection Optimistic Transaction ใน `useCreateProjectAction`

ใน Backend (`CreateProjectUseCase`) เมื่อสร้างโครงการใหม่ 1 โครงการ ระบบจะเพิ่มผู้สร้างเป็น **`project_owner`** ในตาราง `project_members` ภายใน ACID Transaction เดียวกัน:
- หากเราทำ Optimistic Insert เฉพาะใน `projectsCollection` โดยไม่ใส่แถวใน `projectMembersCollection` ระหว่างที่รอ Server ตอบกลับ ตาราง `ProjectsTable` (ที่ Join กับ `projectMembersCollection`) จะเห็นโครงการใหม่มี `memberCount = 0` และ `myRoleName = null` ชั่วคราวก่อนจะกระพริบเป็น `1` และ `Project Owner`
- ด้วย **`createDbOptimisticAction`** ที่รันบน `dbClient.createTransaction(...)` เราสามารถสั่ง `projects.insert(...)` และ `members.insert(...)` พร้อมกันใน `onMutate` เดียวได้ ทำให้ UI แสดงผล `memberCount = 1` และ `myRoleName` ถูกต้องตั้งแต่เฟรมแรก (0ms) และ Rollback ทั้งสอง Collection พร้อมกันหากสร้างโครงการไม่สำเร็จ (เช่น Key ซ้ำ)

### 2.3 การอ่าน Session ภายใน `src/client/caches/` โดยไม่ละเมิด Dependency Direction

ตาม `architecture.md` เลเยอร์ `src/client/caches/` **ห้าม Import Hook จาก `src/client/features/`** (เช่น `useSession` จาก `features/auth/hooks/use-session`) เพื่อป้องกัน Circular Dependency ดังนั้นใน `useCreateProjectAction` เราจึงอ่านข้อมูล Session ของผู้ใช้งานปัจจุบันผ่าน `queryClient.getQueryData(sessionQueryOptions().queryKey)` โดยตรง ซึ่ง Type-safe เต็มรูปแบบผ่าน `DataTag` ของ `queryOptions`

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 อัปเดต `src/client/caches/projects/keys.ts`

เพิ่ม Keys `syncList` และ `syncMembers` โดยยังคง `all`, `list`, `detail`, `members`, `activity` เดิมไว้สำหรับหน้า `tasks` และ `activity` ที่ยังไม่ย้ายใน Milestone นี้:

**ไฟล์: `src/client/caches/projects/keys.ts`**
```typescript
import type { ProjectsSearch } from "#/shared/schemas/project.schema";

export const projectsKeys = {
	all: ["projects"] as const,
	syncList: () => [...projectsKeys.all, "sync-list"] as const,
	syncMembers: () => [...projectsKeys.all, "sync-members"] as const,
	list: (params: ProjectsSearch) =>
		[...projectsKeys.all, "list", params] as const,
	detail: (projectId: string) =>
		[...projectsKeys.all, "detail", projectId] as const,
	members: (projectId: string) =>
		[...projectsKeys.all, "members", projectId] as const,
	activity: (projectId: string) =>
		[...projectsKeys.all, "activity", projectId] as const,
};
```

---

### 3.2 สร้าง `src/client/caches/projects/collections/projects.collection.ts`

สร้าง Collection หลักของโครงการพร้อม `BasicIndex` และ Handler สำหรับ `onUpdate` (แก้ไขรายละเอียดโครงการ) และ `onDelete` (ลบโครงการถาวร):

**ไฟล์: `src/client/caches/projects/collections/projects.collection.ts`**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { workspaceKeys } from "#/client/caches/workspace/keys";
import { deleteProjectFn } from "#/server-functions/projects/delete-project.fn";
import { syncProjectsFn } from "#/server-functions/projects/sync-projects.fn";
import { updateProjectFn } from "#/server-functions/projects/update-project.fn";
import { projectSyncItemDtoSchema } from "#/shared/schemas/project.schema";
import { projectsKeys } from "../keys";

export async function invalidateProjectDependents(
	queryClient: QueryClient,
	projectId?: string,
): Promise<void> {
	const invalidations: Array<Promise<void>> = [
		queryClient.invalidateQueries({ queryKey: workspaceKeys.all }),
	];
	if (projectId) {
		invalidations.push(
			queryClient.invalidateQueries({
				queryKey: projectsKeys.activity(projectId),
			}),
		);
	}
	await Promise.all(invalidations);
}

export const projectsCollection = collectionOptions("projects", (client) => {
	const queryClient = client.requireDependency<QueryClient>("queryClient");

	return queryCollectionOptions({
		id: "projects",
		queryKey: projectsKeys.syncList(),
		queryFn: () => syncProjectsFn(),
		queryClient,
		staleTime: 30_000,
		schema: projectSyncItemDtoSchema,
		getKey: (item) => item.id,
		autoIndex: "eager",
		defaultIndexType: BasicIndex,
		onUpdate: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { modified } = transaction.mutations[0];
					await updateProjectFn({
						data: {
							projectId: modified.id,
							name: modified.name,
							description: modified.description,
						},
					});
					await Promise.all([
						collection.utils.refetch(),
						invalidateProjectDependents(queryClient, modified.id),
					]);
				},
				{ successToast: "บันทึกการแก้ไขโครงการสำเร็จ" },
			),
		onDelete: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { original } = transaction.mutations[0];
					await deleteProjectFn({
						data: { projectId: original.id },
					});
					await Promise.all([
						collection.utils.refetch(),
						queryClient.invalidateQueries({
							queryKey: projectsKeys.syncMembers(),
						}),
						invalidateProjectDependents(queryClient),
					]);
				},
				{ successToast: "ลบโครงการถาวรสำเร็จ" },
			),
	});
});
```

---

### 3.3 สร้าง Collections สำหรับสมาชิก บทบาทระดับโครงการ และ Directory Users

ทั้ง 3 Collections นี้แชร์ `queryKey: projectsKeys.syncMembers()` และ `queryFn: () => syncProjectMembersFn()` ร่วมกันผ่าน `select` ทำให้ยิง Network เพียงครั้งเดียว:

**ไฟล์: `src/client/caches/projects/collections/project-members.collection.ts`**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { changeProjectMemberRoleFn } from "#/server-functions/projects/change-project-member-role.fn";
import { removeProjectMemberFn } from "#/server-functions/projects/remove-project-member.fn";
import { syncProjectMembersFn } from "#/server-functions/projects/sync-project-members.fn";
import { projectMemberDtoSchema } from "#/shared/schemas/project.schema";
import { projectsKeys } from "../keys";

export async function invalidateMemberDependents(
	queryClient: QueryClient,
	projectId: string,
): Promise<void> {
	await Promise.all([
		queryClient.invalidateQueries({
			queryKey: projectsKeys.members(projectId),
		}),
		queryClient.invalidateQueries({
			queryKey: projectsKeys.activity(projectId),
		}),
	]);
}

export const projectMembersCollection = collectionOptions(
	"project-members",
	(client) => {
		const queryClient = client.requireDependency<QueryClient>("queryClient");

		return queryCollectionOptions({
			id: "project-members",
			queryKey: projectsKeys.syncMembers(),
			queryFn: () => syncProjectMembersFn(),
			select: (data) => data.members,
			queryClient,
			staleTime: 30_000,
			schema: projectMemberDtoSchema,
			getKey: (item) => item.id,
			autoIndex: "eager",
			defaultIndexType: BasicIndex,
			onUpdate: async ({ transaction, collection }) =>
				runWithDbFeedback(
					async () => {
						const { modified } = transaction.mutations[0];
						await changeProjectMemberRoleFn({
							data: {
								projectId: modified.projectId,
								memberId: modified.id,
								roleId: modified.roleId,
							},
						});
						await Promise.all([
							collection.utils.refetch(),
							invalidateMemberDependents(queryClient, modified.projectId),
						]);
					},
					{ successToast: "เปลี่ยนบทบาทสมาชิกสำเร็จ" },
				),
			onDelete: async ({ transaction, collection }) =>
				runWithDbFeedback(
					async () => {
						const { original } = transaction.mutations[0];
						await removeProjectMemberFn({
							data: {
								projectId: original.projectId,
								memberId: original.id,
							},
						});
						await Promise.all([
							collection.utils.refetch(),
							invalidateMemberDependents(queryClient, original.projectId),
						]);
					},
					{ successToast: "ลบสมาชิกออกจากโครงการแล้ว" },
				),
		});
	},
);
```

**ไฟล์: `src/client/caches/projects/collections/project-roles.collection.ts`**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { syncProjectMembersFn } from "#/server-functions/projects/sync-project-members.fn";
import { projectRoleOptionDtoSchema } from "#/shared/schemas/project.schema";
import { projectsKeys } from "../keys";

export const projectRolesCollection = collectionOptions(
	"project-roles",
	(client) =>
		queryCollectionOptions({
			id: "project-roles",
			queryKey: projectsKeys.syncMembers(),
			queryFn: () => syncProjectMembersFn(),
			select: (data) => data.availableRoles,
			queryClient: client.requireDependency<QueryClient>("queryClient"),
			staleTime: 30_000,
			schema: projectRoleOptionDtoSchema,
			getKey: (item) => item.id,
			autoIndex: "eager",
			defaultIndexType: BasicIndex,
		}),
);
```

**ไฟล์: `src/client/caches/projects/collections/project-directory-users.collection.ts`**
```typescript
import { collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { syncProjectMembersFn } from "#/server-functions/projects/sync-project-members.fn";
import { invitableUserDtoSchema } from "#/shared/schemas/project.schema";
import { projectsKeys } from "../keys";

export const projectDirectoryUsersCollection = collectionOptions(
	"project-directory-users",
	(client) =>
		queryCollectionOptions({
			id: "project-directory-users",
			queryKey: projectsKeys.syncMembers(),
			queryFn: () => syncProjectMembersFn(),
			select: (data) => data.directoryUsers,
			queryClient: client.requireDependency<QueryClient>("queryClient"),
			staleTime: 30_000,
			schema: invitableUserDtoSchema,
			getKey: (item) => item.id,
		}),
);
```

---

### 3.4 สร้าง Optimistic Actions (`create-project`, `archive-project`, `add-project-member`)

**ไฟล์: `src/client/caches/projects/actions/create-project.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { sessionQueryOptions } from "#/client/caches/auth/queries/session.query";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { createProjectFn } from "#/server-functions/projects/create-project.fn";
import type {
	CreateProjectInput,
	ProjectDto,
} from "#/shared/schemas/project.schema";
import { projectMembersCollection } from "../collections/project-members.collection";
import { projectRolesCollection } from "../collections/project-roles.collection";
import {
	invalidateProjectDependents,
	projectsCollection,
} from "../collections/projects.collection";

export function useCreateProjectAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<CreateProjectInput, ProjectDto>({
				dbClient,
				meta: {
					successToast: "สร้างโครงการใหม่สำเร็จ",
				},
				onMutate: (input) => {
					const projects = dbClient.collection(projectsCollection);
					const members = dbClient.collection(projectMembersCollection);
					const roles = dbClient.collection(projectRolesCollection);
					const session = queryClient.getQueryData(
						sessionQueryOptions().queryKey,
					);

					const now = new Date().toISOString();
					const optimisticProjectId = crypto.randomUUID();
					const normalizedKey = input.key.trim().toUpperCase();

					projects.insert({
						id: optimisticProjectId,
						key: normalizedKey,
						name: input.name.trim(),
						description: input.description.trim(),
						status: "active",
						taskSequence: 0,
						createdById: session?.user.id ?? "",
						createdByName: session?.user.name ?? "",
						taskCount: 0,
						createdAt: now,
						updatedAt: now,
					});

					const ownerRole = [...roles.values()].find(
						(role) => role.slug === "project_owner",
					);
					if (session?.user && ownerRole) {
						members.insert({
							id: crypto.randomUUID(),
							projectId: optimisticProjectId,
							userId: session.user.id,
							userName: session.user.name,
							userEmail: session.user.email,
							roleId: ownerRole.id,
							roleName: ownerRole.name,
							roleSlug: ownerRole.slug,
							isOwnerRole: true,
							joinedAt: now,
						});
					}
				},
				mutationFn: async (input) => {
					const projects = dbClient.collection(projectsCollection);
					const members = dbClient.collection(projectMembersCollection);
					const createdProject = await createProjectFn({ data: input });

					await Promise.all([
						projects.utils.refetch(),
						members.utils.refetch(),
						invalidateProjectDependents(queryClient),
					]);

					return createdProject;
				},
			}),
		[dbClient, queryClient],
	);
}
```

**ไฟล์: `src/client/caches/projects/actions/archive-project.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { archiveProjectFn } from "#/server-functions/projects/archive-project.fn";
import { restoreProjectFn } from "#/server-functions/projects/restore-project.fn";
import type { ProjectDto } from "#/shared/schemas/project.schema";
import {
	invalidateProjectDependents,
	projectsCollection,
} from "../collections/projects.collection";

export interface ToggleProjectArchiveActionInput {
	readonly projectId: string;
	readonly mode: "archive" | "restore";
}

export function useToggleProjectArchiveAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<ToggleProjectArchiveActionInput, ProjectDto>({
				dbClient,
				meta: {
					successToast: (updated) =>
						updated.status === "archived"
							? "เก็บถาวรโครงการเรียบร้อยแล้ว"
							: "คืนค่าโครงการเรียบร้อยแล้ว",
				},
				onMutate: (input) => {
					const projects = dbClient.collection(projectsCollection);
					if (!projects.has(input.projectId)) {
						return;
					}
					projects.update(input.projectId, (draft) => {
						draft.status = input.mode === "archive" ? "archived" : "active";
						draft.updatedAt = new Date().toISOString();
					});
				},
				mutationFn: async (input) => {
					const projects = dbClient.collection(projectsCollection);
					const updatedProject =
						input.mode === "archive"
							? await archiveProjectFn({ data: { projectId: input.projectId } })
							: await restoreProjectFn({
									data: { projectId: input.projectId },
								});

					await Promise.all([
						projects.utils.refetch(),
						invalidateProjectDependents(queryClient, input.projectId),
					]);

					return updatedProject;
				},
			}),
		[dbClient, queryClient],
	);
}
```

**ไฟล์: `src/client/caches/projects/actions/add-project-member.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { addProjectMemberFn } from "#/server-functions/projects/add-project-member.fn";
import type { AddProjectMemberInput } from "#/shared/schemas/project.schema";
import { projectDirectoryUsersCollection } from "../collections/project-directory-users.collection";
import {
	invalidateMemberDependents,
	projectMembersCollection,
} from "../collections/project-members.collection";
import { projectRolesCollection } from "../collections/project-roles.collection";

export function useAddProjectMemberAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<AddProjectMemberInput>({
				dbClient,
				meta: {
					successToast: "เพิ่มสมาชิกเข้าโครงการสำเร็จ",
				},
				onMutate: (input) => {
					const members = dbClient.collection(projectMembersCollection);
					const roles = dbClient.collection(projectRolesCollection);
					const directoryUsers = dbClient.collection(
						projectDirectoryUsersCollection,
					);

					const targetUser = directoryUsers.get(input.userId);
					const targetRole = roles.get(input.roleId);
					if (!targetUser || !targetRole) {
						return;
					}

					members.insert({
						id: crypto.randomUUID(),
						projectId: input.projectId,
						userId: targetUser.id,
						userName: targetUser.name,
						userEmail: targetUser.email,
						roleId: targetRole.id,
						roleName: targetRole.name,
						roleSlug: targetRole.slug,
						isOwnerRole: targetRole.slug === "project_owner",
						joinedAt: new Date().toISOString(),
					});
				},
				mutationFn: async (input) => {
					const members = dbClient.collection(projectMembersCollection);
					await addProjectMemberFn({ data: input });
					await Promise.all([
						members.utils.refetch(),
						invalidateMemberDependents(queryClient, input.projectId),
					]);
				},
			}),
		[dbClient, queryClient],
	);
}
```

**คำอธิบายโค้ด:**
- ใน `useCreateProjectAction`: เช็ก `if (session?.user && ownerRole)` เพื่อเพิ่ม Owner Member แบบ Optimistic ร่วมกับโครงการใหม่ใน Transaction เดียวกัน ทำให้ Row ใหม่บนตารางแสดง `memberCount = 1` และ `myRoleName` ทันที
- ใน `useToggleProjectArchiveAction`: ใช้ `if (!projects.has(input.projectId)) return;` เพื่อป้องกัน Error หากเรียกจากจุดที่ยังไม่ได้โหลดแถวนี้ และใช้ Callback `successToast: (updated) => ...` คำนวณข้อความภาษาไทยตามผลลัพธ์จาก Server
- ใน `useAddProjectMemberAction`: ดึงข้อมูลผู้ใช้และบทบาทจาก `projectDirectoryUsersCollection` และ `projectRolesCollection` มาประกอบ `ProjectMemberDto` ชั่วคราวเพื่อให้ตารางสมาชิก ตัวนับบน Header และ Dropdown รายชื่อที่เหลืออัปเดตทันที 0ms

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
git add src/client/caches/projects/
git commit -m "tanstack-db.milestone-3.frontend.step-1: Add projects and members TanStack DB collections and actions"
```
