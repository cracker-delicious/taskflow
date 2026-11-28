# Milestone 4 — Frontend Step 1: Tasks & Comments Collections + Optimistic FSM Actions

ใน Step นี้เราจะสร้าง **Normalized Collections** (`tasksCollection` และ `taskCommentsCollection`) พร้อม **Semantic Optimistic Actions** (`useCreateTaskAction`, `useTransitionTaskStatusAction`, `useAssignTaskAction`) ใน `src/client/caches/tasks/` และเปิดใช้ `BasicIndex` บน `projectDirectoryUsersCollection` เพื่อให้การ Join ผู้รับผิดชอบ ผู้สร้างงาน และผู้เขียนความคิดเห็นใน Step ถัดไปทำงานได้ระดับ $O(1)$

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/caches/tasks/keys.ts` | แก้ไข | เพิ่ม Keys `syncList()` และ `syncComments()` โดยคง Keys เดิมไว้ระหว่างช่วงรอยต่อ |
| 2 | `src/client/caches/projects/collections/project-directory-users.collection.ts` | แก้ไข | เปิด `autoIndex: "eager"` + `BasicIndex` เพื่อรองรับ Join `assigneeId`, `reporterId`, `authorId` |
| 3 | `src/client/caches/tasks/collections/tasks.collection.ts` | สร้างใหม่ | `tasksCollection` (`BasicIndex`), `onUpdate` (แก้ไขรายละเอียดงาน), `onDelete` (ลบงานถาวร) และ `invalidateTaskDependents` |
| 4 | `src/client/caches/tasks/collections/task-comments.collection.ts` | สร้างใหม่ | `taskCommentsCollection` (`BasicIndex`), `onInsert` (เพิ่มความคิดเห็นแบบ Reconcile temp ID), `onDelete` (ลบความคิดเห็น) |
| 5 | `src/client/caches/tasks/actions/create-task.action.ts` | สร้างใหม่ | `useCreateTaskAction` — Optimistic Insert งานใหม่พร้อมคาดการณ์รหัส `KEY-N` และเพิ่ม `taskSequence`/`taskCount` ของโครงการก่อน Reconcile กับ Server |
| 6 | `src/client/caches/tasks/actions/transition-task-status.action.ts` | สร้างใหม่ | `useTransitionTaskStatusAction` — Optimistic FSM Transition + Automatic Rollback เมื่อผิดกฎ Domain หรือโครงการถูก Archive |
| 7 | `src/client/caches/tasks/actions/assign-task.action.ts` | สร้างใหม่ | `useAssignTaskAction` — Optimistic Assignee Change (แยกสิทธิ์ `task:assign` ออกจาก `updateTaskFn`) |

### แผนภาพเส้นทาง Mutation (CRUD Handlers vs Semantic Actions)

```mermaid
flowchart TD
    subgraph FeatureHooks["Feature Hooks (Step 2)"]
        H_EDIT["useTaskEditForm\n(tasks.update)"]
        H_DEL["useTaskDeleteDialog\n(tasks.delete optimistic:false)"]
        H_CMT["useTaskComments\n(comments.insert / delete)"]
        H_CR["useCreateTaskForm"]
        H_FSM["useTaskStatusActions"]
        H_ASG["useTaskAssigneeForm"]
    end

    subgraph Caches["src/client/caches/tasks/"]
        ACT_CR["useCreateTaskAction\npredict KEY-N + bump taskCount"]
        ACT_FSM["useTransitionTaskStatusAction\ntransitionTaskStatusFn"]
        ACT_ASG["useAssignTaskAction\nassignTaskFn"]
        C_TASK["tasksCollection\nonUpdate / onDelete"]
        C_CMT["taskCommentsCollection\nonInsert / onDelete"]
        C_PROJ["projectsCollection (M3)"]
    end

    H_EDIT & H_DEL --> C_TASK
    H_CMT --> C_CMT
    H_CR --> ACT_CR --> C_TASK & C_PROJ
    H_FSM --> ACT_FSM --> C_TASK
    H_ASG --> ACT_ASG --> C_TASK
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใด `transitionTaskStatus` และ `assignTask` จึงต้องเป็น `createDbOptimisticAction` แยกจาก `onUpdate`?

ในโดเมนของ TaskFlow การอัปเดตแถว `tasks` 1 แถวมี **3 Use Cases ที่มี Permission, กฎ Domain และ Audit Log ต่างกัน**:
1. `updateTaskFn` — แก้ไขหัวข้อ/รายละเอียด/ความสำคัญ/วันครบกำหนด (ตรวจสิทธิ์ **`task:update`**, บันทึก `"task.updated"`)
2. `transitionTaskStatusFn` — เปลี่ยนสถานะตาม **Finite State Machine** (ตรวจ `task.transitionTo()`, บันทึก `"task.status_changed"`)
3. `assignTaskFn` — เปลี่ยนผู้รับผิดชอบ (ตรวจสิทธิ์ **`task:assign`** และการเป็นสมาชิกในโครงการ, บันทึก `"task.assigned"`)

หากรวมทุกอย่างไว้ใน `tasksCollection.onUpdate` ตัวเดียว Collection Handler จะไม่สามารถแยกความตั้งใจได้ง่ายว่าผู้ใช้อนุญาตสิทธิ์ `task:assign` แต่ไม่มี `task:update` หรือไม่ และการยิง RPC ผิด Endpoint จะบันทึก Activity Log ผิดประเภท ดังนั้น:
- **`onUpdate` ของ `tasksCollection`** จึงรับผิดชอบเฉพาะการแก้รายละเอียด (`updateTaskFn`)
- **`useTransitionTaskStatusAction`** และ **`useAssignTaskAction`** ใช้ `createDbOptimisticAction` เขียนลง `tasksCollection` แบบ Optimistic เพื่ออัปเดต UI ทันที 0ms แล้ว Dispatch ไปยัง `transitionTaskStatusFn` และ `assignTaskFn` อย่างเจาะจง พร้อม Automatic Rollback หาก Server Domain ปฏิเสธ

### 2.2 การจัดการ Server-Generated Sequence (`KEY-N`) ใน `useCreateTaskAction`

รหัสงานเช่น `TF-14` ไม่สามารถสุ่มฝั่ง Client ได้อย่างถาวรเพราะอาจเกิด Race Condition ระหว่างผู้ใช้งาน 2 คน:
1. ใน `onMutate`: เราอ่าน `project = projects.get(input.projectId)` มาคำนวณเลขถัดไปที่คาดการณ์ไว้ (`${project.key}-${project.taskSequence + 1}`) และสร้าง Temporary UUID ใส่ลง `tasksCollection` พร้อมอัปเดต `draft.taskSequence` และ `draft.taskCount` ใน `projectsCollection` ภายใน Transaction เดียวกัน
2. ใน `mutationFn`: หลัง `createTaskFn` ตอบกลับ `TaskDto` ตัวจริงที่มี Sequence ที่แท้จริงจาก Postgres แล้ว เราเรียก `tasks.utils.refetch()` และ `projects.utils.refetch()` เพื่อให้ TanStack DB แทนที่แถวชั่วคราวด้วยข้อมูล Canonical จาก Server โดยไม่เกิดแถวซ้ำ

### 2.3 Temp-ID Reconciliation ใน `taskCommentsCollection.onInsert`

เมื่อผู้ใช้ส่งความคิดเห็นใหม่ `useTaskComments` จะใส่ Temp UUID (`crypto.randomUUID()`) เข้า `taskCommentsCollection` ทันที ทำให้ทั้งรายการคอมเมนต์ใน `TaskCommentsCard` และตัวเลข `commentCount` บน `TasksTable` เพิ่มขึ้นภายใน **0ms** จากนั้นเมื่อ `onInsert` ยิง `addTaskCommentFn` และตามด้วย `collection.utils.refetch()` เสร็จสิ้น TanStack DB จะตัด Transaction ชั่วคราวทิ้งและคงเฉพาะแถวที่มี UUID จริงจาก Server ไว้อย่างสะอาด

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 อัปเดต `src/client/caches/tasks/keys.ts`

**ไฟล์: `src/client/caches/tasks/keys.ts`**
```typescript
import type { TasksSearch } from "#/shared/schemas/task.schema";

export const tasksKeys = {
	all: ["tasks"] as const,
	syncList: () => [...tasksKeys.all, "sync-list"] as const,
	syncComments: () => [...tasksKeys.all, "sync-comments"] as const,
	project: (projectId: string) => [...tasksKeys.all, projectId] as const,
	list: (projectId: string, params: TasksSearch) =>
		[...tasksKeys.project(projectId), "list", params] as const,
	detail: (projectId: string, taskId: string) =>
		[...tasksKeys.project(projectId), "detail", taskId] as const,
};
```

---

### 3.2 เปิด `BasicIndex` บน `project-directory-users.collection.ts`

เพิ่ม `autoIndex: "eager"` และ `defaultIndexType: BasicIndex` ให้ Collection ผู้ใช้กลางของโครงการ เพื่อเร่งความเร็ว Join `assigneeId`, `reporterId` และ `authorId`:

**ไฟล์: `src/client/caches/projects/collections/project-directory-users.collection.ts`**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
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
			autoIndex: "eager",
			defaultIndexType: BasicIndex,
		}),
);
```

---

### 3.3 สร้าง Collections สำหรับ Tasks และ Task Comments

**ไฟล์: `src/client/caches/tasks/collections/tasks.collection.ts`**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { projectsKeys } from "#/client/caches/projects/keys";
import { workspaceKeys } from "#/client/caches/workspace/keys";
import { deleteTaskFn } from "#/server-functions/tasks/delete-task.fn";
import { syncTasksFn } from "#/server-functions/tasks/sync-tasks.fn";
import { updateTaskFn } from "#/server-functions/tasks/update-task.fn";
import { taskDtoSchema } from "#/shared/schemas/task.schema";
import { tasksKeys } from "../keys";

export async function invalidateTaskDependents(
	queryClient: QueryClient,
	projectId: string,
	options?: {
		readonly syncProjects?: boolean;
		readonly syncComments?: boolean;
	},
): Promise<void> {
	const invalidations: Array<Promise<void>> = [
		queryClient.invalidateQueries({
			queryKey: projectsKeys.activity(projectId),
		}),
		queryClient.invalidateQueries({ queryKey: workspaceKeys.all }),
	];
	if (options?.syncProjects) {
		invalidations.push(
			queryClient.invalidateQueries({ queryKey: projectsKeys.syncList() }),
		);
	}
	if (options?.syncComments) {
		invalidations.push(
			queryClient.invalidateQueries({ queryKey: tasksKeys.syncComments() }),
		);
	}
	await Promise.all(invalidations);
}

export const tasksCollection = collectionOptions("tasks", (client) => {
	const queryClient = client.requireDependency<QueryClient>("queryClient");

	return queryCollectionOptions({
		id: "tasks",
		queryKey: tasksKeys.syncList(),
		queryFn: () => syncTasksFn(),
		queryClient,
		staleTime: 30_000,
		schema: taskDtoSchema,
		getKey: (item) => item.id,
		autoIndex: "eager",
		defaultIndexType: BasicIndex,
		onUpdate: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { modified } = transaction.mutations[0];
					await updateTaskFn({
						data: {
							projectId: modified.projectId,
							taskId: modified.id,
							title: modified.title,
							description: modified.description,
							priority: modified.priority,
							dueDate: modified.dueDate,
						},
					});
					await Promise.all([
						collection.utils.refetch(),
						invalidateTaskDependents(queryClient, modified.projectId),
					]);
				},
				{ successToast: "บันทึกการแก้ไขงานสำเร็จ" },
			),
		onDelete: async ({ transaction, collection }) =>
			runWithDbFeedback(
				async () => {
					const { original } = transaction.mutations[0];
					await deleteTaskFn({
						data: {
							projectId: original.projectId,
							taskId: original.id,
						},
					});
					await Promise.all([
						collection.utils.refetch(),
						invalidateTaskDependents(queryClient, original.projectId, {
							syncProjects: true,
							syncComments: true,
						}),
					]);
				},
				{ successToast: "ลบงานเรียบร้อยแล้ว" },
			),
	});
});
```

**ไฟล์: `src/client/caches/tasks/collections/task-comments.collection.ts`**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { addTaskCommentFn } from "#/server-functions/tasks/add-task-comment.fn";
import { deleteTaskCommentFn } from "#/server-functions/tasks/delete-task-comment.fn";
import { syncTaskCommentsFn } from "#/server-functions/tasks/sync-task-comments.fn";
import { taskCommentSyncItemDtoSchema } from "#/shared/schemas/task.schema";
import { tasksKeys } from "../keys";
import { invalidateTaskDependents } from "./tasks.collection";

export const taskCommentsCollection = collectionOptions(
	"task-comments",
	(client) => {
		const queryClient = client.requireDependency<QueryClient>("queryClient");

		return queryCollectionOptions({
			id: "task-comments",
			queryKey: tasksKeys.syncComments(),
			queryFn: () => syncTaskCommentsFn(),
			queryClient,
			staleTime: 30_000,
			schema: taskCommentSyncItemDtoSchema,
			getKey: (item) => item.id,
			autoIndex: "eager",
			defaultIndexType: BasicIndex,
			onInsert: async ({ transaction, collection }) =>
				runWithDbFeedback(
					async () => {
						const { modified } = transaction.mutations[0];
						await addTaskCommentFn({
							data: {
								projectId: modified.projectId,
								taskId: modified.taskId,
								body: modified.body,
							},
						});
						await Promise.all([
							collection.utils.refetch(),
							invalidateTaskDependents(queryClient, modified.projectId),
						]);
					},
					{ successToast: "เพิ่มความคิดเห็นสำเร็จ" },
				),
			onDelete: async ({ transaction, collection }) =>
				runWithDbFeedback(
					async () => {
						const { original } = transaction.mutations[0];
						await deleteTaskCommentFn({
							data: {
								projectId: original.projectId,
								taskId: original.taskId,
								commentId: original.id,
							},
						});
						await Promise.all([
							collection.utils.refetch(),
							invalidateTaskDependents(queryClient, original.projectId),
						]);
					},
					{ successToast: "ลบความคิดเห็นแล้ว" },
				),
		});
	},
);
```

---

### 3.4 สร้าง Optimistic Actions (`create-task`, `transition-task-status`, `assign-task`)

**ไฟล์: `src/client/caches/tasks/actions/create-task.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { sessionQueryOptions } from "#/client/caches/auth/queries/session.query";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { createTaskFn } from "#/server-functions/tasks/create-task.fn";
import type { CreateTaskInput, TaskDto } from "#/shared/schemas/task.schema";
import { normalizeTaskDueDate } from "#/shared/schemas/task.schema";
import {
	invalidateTaskDependents,
	tasksCollection,
} from "../collections/tasks.collection";

export function useCreateTaskAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<CreateTaskInput, TaskDto>({
				dbClient,
				meta: {
					successToast: "สร้างงานใหม่สำเร็จ",
				},
				onMutate: (input) => {
					const tasks = dbClient.collection(tasksCollection);
					const projects = dbClient.collection(projectsCollection);
					const session = queryClient.getQueryData(
						sessionQueryOptions().queryKey,
					);

					const project = projects.get(input.projectId);
					const nextSequence = (project?.taskSequence ?? 0) + 1;
					const predictedCode = project
						? `${project.key}-${nextSequence}`
						: `NEW-${nextSequence}`;
					const now = new Date().toISOString();

					tasks.insert({
						id: crypto.randomUUID(),
						projectId: input.projectId,
						code: predictedCode,
						title: input.title.trim(),
						description: input.description.trim(),
						status: "todo",
						priority: input.priority,
						assigneeId: input.assigneeId,
						reporterId: session?.user.id ?? "",
						dueDate: normalizeTaskDueDate(input.dueDate),
						createdAt: now,
						updatedAt: now,
					});

					if (project) {
						projects.update(input.projectId, (draft) => {
							draft.taskSequence = nextSequence;
							draft.taskCount += 1;
							draft.updatedAt = now;
						});
					}
				},
				mutationFn: async (input) => {
					const tasks = dbClient.collection(tasksCollection);
					const projects = dbClient.collection(projectsCollection);
					const createdTask = await createTaskFn({ data: input });

					await Promise.all([
						tasks.utils.refetch(),
						projects.utils.refetch(),
						invalidateTaskDependents(queryClient, input.projectId),
					]);

					return createdTask;
				},
			}),
		[dbClient, queryClient],
	);
}
```

**ไฟล์: `src/client/caches/tasks/actions/transition-task-status.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { transitionTaskStatusFn } from "#/server-functions/tasks/transition-task-status.fn";
import type {
	TaskDto,
	TransitionTaskStatusInput,
} from "#/shared/schemas/task.schema";
import {
	invalidateTaskDependents,
	tasksCollection,
} from "../collections/tasks.collection";

export function useTransitionTaskStatusAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<TransitionTaskStatusInput, TaskDto>({
				dbClient,
				meta: {
					successToast: "อัปเดตสถานะงานสำเร็จ",
				},
				onMutate: (input) => {
					const tasks = dbClient.collection(tasksCollection);
					if (!tasks.has(input.taskId)) {
						return;
					}
					tasks.update(input.taskId, (draft) => {
						draft.status = input.status;
						draft.updatedAt = new Date().toISOString();
					});
				},
				mutationFn: async (input) => {
					const tasks = dbClient.collection(tasksCollection);
					const updatedTask = await transitionTaskStatusFn({ data: input });

					await Promise.all([
						tasks.utils.refetch(),
						invalidateTaskDependents(queryClient, input.projectId),
					]);

					return updatedTask;
				},
			}),
		[dbClient, queryClient],
	);
}
```

**ไฟล์: `src/client/caches/tasks/actions/assign-task.action.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useMemo } from "react";
import { createDbOptimisticAction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { assignTaskFn } from "#/server-functions/tasks/assign-task.fn";
import type { AssignTaskInput, TaskDto } from "#/shared/schemas/task.schema";
import {
	invalidateTaskDependents,
	tasksCollection,
} from "../collections/tasks.collection";

export function useAssignTaskAction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();

	return useMemo(
		() =>
			createDbOptimisticAction<AssignTaskInput, TaskDto>({
				dbClient,
				meta: {
					successToast: "อัปเดตผู้รับผิดชอบงานสำเร็จ",
				},
				onMutate: (input) => {
					const tasks = dbClient.collection(tasksCollection);
					if (!tasks.has(input.taskId)) {
						return;
					}
					tasks.update(input.taskId, (draft) => {
						draft.assigneeId = input.assigneeId;
						draft.updatedAt = new Date().toISOString();
					});
				},
				mutationFn: async (input) => {
					const tasks = dbClient.collection(tasksCollection);
					const updatedTask = await assignTaskFn({ data: input });

					await Promise.all([
						tasks.utils.refetch(),
						invalidateTaskDependents(queryClient, input.projectId),
					]);

					return updatedTask;
				},
			}),
		[dbClient, queryClient],
	);
}
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบ Type Safety, Formatting, Lint และ Boundary Audit:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านครบถ้วน ให้บันทึก Commit ประจำ Step นี้:

```bash
git add src/client/caches/tasks/ src/client/caches/projects/collections/project-directory-users.collection.ts
git commit -m "tanstack-db.milestone-4.frontend.step-1: Add tasks and comments collections with optimistic FSM actions"
```
