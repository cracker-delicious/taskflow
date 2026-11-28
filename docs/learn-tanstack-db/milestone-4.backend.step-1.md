# Milestone 4 — Backend Step 1: Tasks & Task Comments Sync Endpoints + Isomorphic FSM Rules

ใน **Milestone 4** เราจะย้ายหัวใจหลักของระบบจัดการงาน (**Tasks** และ **Task Comments**) เข้าสู่ **TanStack DB** พร้อมแก้โจทย์สถาปัตยกรรมสำคัญ 2 ข้อใน Backend Step นี้:
1. เตรียม **Normalized Sync Endpoints** (`syncTasksFn` และ `syncTaskCommentsFn`) ที่ส่งข้อมูลดิบ `TaskDto[]` และ `TaskCommentSyncItemDto[]` แทนการ Pre-join `assignee`, `reporter`, `commentCount` และ `allowedTransitions` แบบ Paginated
2. รวม **ตาราง Finite State Machine (`TASK_ALLOWED_TRANSITIONS`)** ไว้ที่ `src/shared/schemas/task.schema.ts` เพื่อให้ทั้ง **Domain Value Object (`task-status.vo.ts`)** และ **Frontend Client** ใช้กติกาเปลี่ยนสถานะชุดเดียวกันโดยไม่ซ้ำซ้อนและไม่ละเมิด `audit-architecture.ts`

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/shared/schemas/task.schema.ts` | เพิ่ม Isomorphic FSM (`TASK_ALLOWED_TRANSITIONS`, `getAllowedTaskTransitions`), `normalizeTaskDueDate` และ `taskCommentSyncItemDtoSchema` (`TaskCommentSyncItemDto`) |
| 2 | `src/server/domain/tasks/task-status.vo.ts` | ใช้ `TASK_ALLOWED_TRANSITIONS` และ `getAllowedTaskTransitions` จาก `#/shared/schemas/task.schema` ขณะคง Invariant Enforcement (`assertTaskStatusTransition`) ไว้ใน Domain |
| 3 | `src/server/application/tasks/task-queries.interface.ts` | เพิ่มเมธอด `listAccessibleTasksSync` และ `listAccessibleTaskCommentsSync` ใน `ITaskQueries` |
| 4 | `src/server/infrastructure/tasks/drizzle-task.queries.ts` | สกัด helper `buildAccessibleProjectIdsFilter` (DRY) และ Implement Query ซิงก์งานและความคิดเห็นทั้งหมดที่เข้าถึงได้ |
| 5 | `src/server/application/tasks/list-accessible-tasks-sync.use-case.ts` | Use Case (`1 ไฟล์ต่อ 1 Use Case` ตาม `server.md#8`) สำหรับซิงก์ `TaskDto[]` |
| 6 | `src/server/application/tasks/list-accessible-task-comments-sync.use-case.ts` | Use Case สำหรับซิงก์ `TaskCommentSyncItemDto[]` ของทุกโครงการที่เข้าถึงได้ |
| 7 | `src/server/composition/tasks.container.ts` | ประกอบ DI Instance ของ Use Cases ใหม่ทั้งสองตัว |
| 8 | `src/server-functions/tasks/sync-tasks.fn.ts` | RPC Endpoint `syncTasksFn` (`GET`, `domainErrorMiddleware` + `requireAuthMiddleware`) |
| 9 | `src/server-functions/tasks/sync-task-comments.fn.ts` | RPC Endpoint `syncTaskCommentsFn` (`GET`, `domainErrorMiddleware` + `requireAuthMiddleware`) |

### แผนภาพ Normalized Task & Comment Sync + Shared FSM

```mermaid
flowchart LR
    subgraph Shared["src/shared/schemas/task.schema.ts (Isomorphic Contract)"]
        FSM["TASK_ALLOWED_TRANSITIONS\ngetAllowedTaskTransitions()"]
        DTO_T["taskDtoSchema (Normalized)"]
        DTO_C["taskCommentSyncItemDtoSchema (Normalized + projectId)"]
    end

    subgraph Domain["src/server/domain/tasks/"]
        VO["task-status.vo.ts\nassertTaskStatusTransition()"]
    end

    subgraph Gateway["Server Functions (RPC)"]
        FN_T["syncTasksFn"]
        FN_C["syncTaskCommentsFn"]
    end

    subgraph Backend["Application & Drizzle Queries"]
        UC_T["ListAccessibleTasksSyncUseCase"]
        UC_C["ListAccessibleTaskCommentsSyncUseCase"]
        Q_T["DrizzleTaskQueries\nbuildAccessibleProjectIdsFilter()"]
    end

    Shared --> VO
    Shared --> Client["TanStack DB (Frontend Step 1–2)"]
    Client --> FN_T --> UC_T --> Q_T
    Client --> FN_C --> UC_C --> Q_T
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใดจึงวาง `TASK_ALLOWED_TRANSITIONS` ไว้ใน `shared/helpers/task.helper.ts`?

ในระบบ Clean Architecture ของ TaskFlow กฎใน `scripts/audit-architecture.ts` และ `.agents/rules/server.md#1` กำหนดไว้ชัดเจนว่า:
- `src/server/domain/` ห้าม Import โค้ดจาก Layer อื่น **ยกเว้น `#/shared/**/`**
- `src/client/` ห้าม Import โค้ดจาก `#/server/`

หากเก็บ `TASK_ALLOWED_TRANSITIONS` ไว้ใน `task-status.vo.ts` เพียงอย่างเดียว ฝั่ง Client จะไม่สามารถคำนวณ `allowedTransitions` ทันทีที่ทำ **Optimistic Status Transition** ได้และต้องคัดลอกตารางสถานะมาซ้ำอีกชุด การย้าย Pure Constant & Pure Helper (`TASK_ALLOWED_TRANSITIONS` และ `getAllowedTaskTransitions`) มาไว้ใน `src/shared/helpers/task.helper.ts` จึงทำให้:
1. ทั้ง Server Domain (`assertTaskStatusTransition`) และ Client UI (`useTaskDetail`) ใช้ Source of Truth เดียวกัน 100%
2. Client สามารถแสดงปุ่มสถานะถัดไปได้ภายใน **0ms** ทันทีหลังคลิกเปลี่ยนสถานะโดยไม่ต้องรอ Round-trip จาก Server แต่ฝั่ง **Server Domain Entity (`Task.transitionTo`)** ยังคงเป็นด่านสุดท้ายที่บังคับใช้กฎ FSM เสมอ

### 2.2 ทำไม `taskCommentSyncItemDtoSchema` จึงเพิ่มฟิลด์ `projectId` และซิงก์แบบ Global Accessible?

1. **ไม่ต้อง Join เพิ่มตอน Mutate**: ตาราง `task_comments` ในฐานข้อมูลมีเฉพาะ `taskId` แต่ Endpoint `addTaskCommentFn` และ `deleteTaskCommentFn` ต่างต้องการ `projectId` สำหรับการตรวจสิทธิ์ระดับโครงการ — การ Select `tasks.projectId` ติดมากับ `TaskCommentSyncItemDto` ช่วยให้ `taskCommentsCollection` เรียก RPC และ Invalidate `projectsKeys.activity(projectId)` ได้ทันทีโดยไม่คิวรีซ้ำ
2. **Eager Global Cache & Cross-Collection Count**: บนหน้าตาราง `/projects/$projectId/tasks` มีคอลัมน์ **`commentCount`** สำหรับทุกงาน การซิงก์ความคิดเห็นใน `taskCommentsCollection` ด้วย `syncTaskCommentsFn()` (กรองโครงการที่เข้าถึงได้ผ่าน `buildAccessibleProjectIdsFilter`) ทำให้สลับไปมาระหว่างรายการงานและหน้ารายละเอียดงานได้โดยไม่ยิง Request ใหม่ซ้ำซ้อน และเมื่อเพิ่มหรือลบความคิดเห็น ค่า `commentCount` บนตารางจะอัปเดต **0ms** ทันที

### 2.3 รักษาเส้นทางเดิมไว้ชั่วคราว (Incremental Coexistence)

ใน Step นี้เรายังคง `listTasksFn`, `getTaskDetailFn` และไฟล์เดิมทั้งหมดไว้เช่นเดิมจนกว่า Frontend Step 2 จะย้าย Hook และ Route Loaders ครบทุกจุดแล้วจึงลบ Query/Mutation เดิมออกพร้อมกัน

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้างไฟล์ `src/shared/helpers/task.helper.ts`

เพิ่ม Isomorphic FSM Map (`TASK_ALLOWED_TRANSITIONS`, `getAllowedTaskTransitions`), Helper `normalizeTaskDueDate` และ Schema `taskCommentSyncItemDtoSchema` ต่อท้ายไฟล์ `src/shared/schemas/task.schema.ts` (ใช้ `taskDtoSchema` เดิมที่มีอยู่แล้วสำหรับ `tasksCollection` ได้ทันทีเพราะเป็น Normalized Shape อยู่แล้ว):

**ไฟล์ใหม่: `src/shared/helpers/task.helper.ts`**
```typescript
export const TASK_ALLOWED_TRANSITIONS: Record<
	TaskStatus,
	readonly TaskStatus[]
> = {
	todo: ["in_progress", "cancelled"],
	in_progress: ["in_review", "done", "todo", "cancelled"],
	in_review: ["done", "in_progress", "cancelled"],
	done: ["in_progress"],
	cancelled: ["todo"],
};

export function getAllowedTaskTransitions(status: TaskStatus): TaskStatus[] {
	return [...TASK_ALLOWED_TRANSITIONS[status]];
}

const DATE_ONLY_PATTERN = /^(\d{4})-(\d{2})-(\d{2})$/;

export function normalizeTaskDueDate(rawDueDate: string | null): string | null {
	if (rawDueDate === null) {
		return null;
	}
	const trimmed = rawDueDate.trim();
	if (trimmed.length === 0) {
		return null;
	}
	if (DATE_ONLY_PATTERN.test(trimmed)) {
		return `${trimmed}T00:00:00.000Z`;
	}
	return trimmed;
}
```

**ไฟล์: `src/shared/schemas/task.schema.ts` (เพิ่มต่อท้ายไฟล์)**

```typescript
export const taskCommentSyncItemDtoSchema = z.object({
	id: z.uuid(),
	projectId: z.uuid(),
	taskId: z.uuid(),
	authorId: z.string(),
	body: z.string(),
	createdAt: z.string(),
	updatedAt: z.string(),
});
export type TaskCommentSyncItemDto = z.infer<
	typeof taskCommentSyncItemDtoSchema
>;
```

---

### 3.2 อัปเดต `src/server/domain/tasks/task-status.vo.ts`

เปลี่ยนให้ Value Object อ้างอิงตารางจาก `#/shared/helpers/task.helper` โดยยังคง Export `getAllowedTaskTransitions`, `canTransitionTaskStatus` และ `assertTaskStatusTransition` เพื่อไม่ให้กระทบโค้ด Domain เดิม:

**ไฟล์: `src/server/domain/tasks/task-status.vo.ts`**
```typescript
import type { TaskStatus } from "#/shared/schemas/task.schema";
import {
	getAllowedTaskTransitions,
	TASK_ALLOWED_TRANSITIONS,
} from "#/shared/helpers/task.helper";
import { InvalidTaskStatusTransitionError } from "./task.errors";

export function canTransitionTaskStatus(
	fromStatus: TaskStatus,
	toStatus: TaskStatus,
): boolean {
	return TASK_ALLOWED_TRANSITIONS[fromStatus].includes(toStatus);
}

export function assertTaskStatusTransition(
	fromStatus: TaskStatus,
	toStatus: TaskStatus,
): void {
	if (fromStatus === toStatus) {
		throw new InvalidTaskStatusTransitionError(
			fromStatus,
			toStatus,
			`Task อยู่ในสถานะ '${fromStatus}' อยู่แล้ว`,
		);
	}

	if (!canTransitionTaskStatus(fromStatus, toStatus)) {
		throw new InvalidTaskStatusTransitionError(fromStatus, toStatus);
	}
}
```

---

### 3.3 อัปเดต `src/server/application/tasks/task-queries.interface.ts`

เพิ่มเมธอด Query แบบ Non-Paginated ทั้งสองเมธอดลงใน Interface `ITaskQueries`:

**ไฟล์: `src/server/application/tasks/task-queries.interface.ts`**
```typescript
import type {
	ListTasksResultDto,
	TaskCommentSyncItemDto,
	TaskDetailDto,
	TaskDto,
	TasksSearch,
} from "#/shared/schemas/task.schema";

export interface ITaskQueries {
	listTasks(
		projectId: string,
		params: TasksSearch,
	): Promise<ListTasksResultDto>;
	listAccessibleTasksSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<TaskDto[]>;
	findTaskDetailById(
		projectId: string,
		taskId: string,
	): Promise<TaskDetailDto | null>;
	listAccessibleTaskCommentsSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<TaskCommentSyncItemDto[]>;
}
```

---

### 3.4 ต่อเติม `src/server/infrastructure/tasks/drizzle-task.queries.ts`

1. เพิ่ม `projectMembers` ใน Import จาก `#/server/infrastructure/drizzle/schema` และเพิ่ม Type `TaskCommentSyncItemDto`, `TaskDto` จาก `#/shared/schemas/task.schema`
2. สกัด Private Helper `buildAccessibleProjectIdsFilter` ใช้ร่วมกันทั้ง `listAccessibleTasksSync` และ `listAccessibleTaskCommentsSync` เพื่อไม่ให้เขียน Subquery ซ้ำซ้อน:

**ไฟล์: `src/server/infrastructure/tasks/drizzle-task.queries.ts` (ส่วน Imports ที่เพิ่ม + เมธอดใหม่ท้ายคลาส `DrizzleTaskQueries`)**
```typescript
// 1. เพิ่ม projectMembers ใน import จาก "#/server/infrastructure/drizzle/schema"
import {
	activityLogs,
	projectMembers,
	taskComments,
	tasks,
	user,
} from "#/server/infrastructure/drizzle/schema";

// 2. เพิ่ม TaskCommentSyncItemDto, TaskDto ใน import type จาก "#/shared/schemas/task.schema"
import type {
	ListTasksResultDto,
	TaskCommentSyncItemDto,
	TaskDetailDto,
	TaskDto,
	TaskSortField,
	TasksSearch,
} from "#/shared/schemas/task.schema";
import { getAllowedTaskTransitions } from "#/shared/helpers/task.helper";
```

```typescript
	// 3. เพิ่มภายใน class DrizzleTaskQueries
	private buildAccessibleProjectIdsFilter(
		actorUserId: string,
		includeAllProjects: boolean,
	) {
		if (includeAllProjects) {
			return undefined;
		}
		return inArray(
			tasks.projectId,
			this.executor
				.select({ projectId: projectMembers.projectId })
				.from(projectMembers)
				.where(eq(projectMembers.userId, actorUserId)),
		);
	}

	async listAccessibleTasksSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<TaskDto[]> {
		const whereClause = this.buildAccessibleProjectIdsFilter(
			actorUserId,
			includeAllProjects,
		);

		const rows = await this.executor
			.select({
				id: tasks.id,
				projectId: tasks.projectId,
				code: tasks.code,
				title: tasks.title,
				description: tasks.description,
				status: tasks.status,
				priority: tasks.priority,
				assigneeId: tasks.assigneeId,
				reporterId: tasks.reporterId,
				dueDate: tasks.dueDate,
				createdAt: tasks.createdAt,
				updatedAt: tasks.updatedAt,
			})
			.from(tasks)
			.where(whereClause)
			.orderBy(desc(tasks.updatedAt), asc(tasks.id));

		return rows.map((row) => ({
			id: row.id,
			projectId: row.projectId,
			code: row.code,
			title: row.title,
			description: row.description,
			status: row.status,
			priority: row.priority,
			assigneeId: row.assigneeId,
			reporterId: row.reporterId,
			dueDate: row.dueDate ? row.dueDate.toISOString() : null,
			createdAt: row.createdAt.toISOString(),
			updatedAt: row.updatedAt.toISOString(),
		}));
	}

	async listAccessibleTaskCommentsSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<TaskCommentSyncItemDto[]> {
		const whereClause = this.buildAccessibleProjectIdsFilter(
			actorUserId,
			includeAllProjects,
		);

		const rows = await this.executor
			.select({
				id: taskComments.id,
				projectId: tasks.projectId,
				taskId: taskComments.taskId,
				authorId: taskComments.authorId,
				body: taskComments.body,
				createdAt: taskComments.createdAt,
				updatedAt: taskComments.updatedAt,
			})
			.from(taskComments)
			.innerJoin(tasks, eq(taskComments.taskId, tasks.id))
			.where(whereClause)
			.orderBy(asc(taskComments.createdAt), asc(taskComments.id));

		return rows.map((row) => ({
			id: row.id,
			projectId: row.projectId,
			taskId: row.taskId,
			authorId: row.authorId,
			body: row.body,
			createdAt: row.createdAt.toISOString(),
			updatedAt: row.updatedAt.toISOString(),
		}));
	}
```

---

### 3.5 สร้าง Use Cases ใหม่ 2 ไฟล์ (`src/server/application/tasks/`)

**ไฟล์: `src/server/application/tasks/list-accessible-tasks-sync.use-case.ts`**
```typescript
import type { AuthorizationService } from "#/server/application/common/authorization.service";
import { SYSTEM_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import type { TaskDto } from "#/shared/schemas/task.schema";
import type { ITaskQueries } from "./task-queries.interface";

export interface ListAccessibleTasksSyncUseCaseInput {
	readonly actorUserId: string;
	readonly actorSystemPermissions: readonly string[];
}

export class ListAccessibleTasksSyncUseCase {
	constructor(
		private readonly taskQueries: ITaskQueries,
		private readonly authorizationService: AuthorizationService,
	) {}

	async execute(input: ListAccessibleTasksSyncUseCaseInput): Promise<TaskDto[]> {
		const includeAllProjects = this.authorizationService.hasSystemPermission(
			input.actorSystemPermissions,
			SYSTEM_PERMISSIONS.PROJECT_READ_ALL,
		);

		return this.taskQueries.listAccessibleTasksSync(
			input.actorUserId,
			includeAllProjects,
		);
	}
}
```

**ไฟล์: `src/server/application/tasks/list-accessible-task-comments-sync.use-case.ts`**
```typescript
import type { AuthorizationService } from "#/server/application/common/authorization.service";
import { SYSTEM_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import type { TaskCommentSyncItemDto } from "#/shared/schemas/task.schema";
import type { ITaskQueries } from "./task-queries.interface";

export interface ListAccessibleTaskCommentsSyncUseCaseInput {
	readonly actorUserId: string;
	readonly actorSystemPermissions: readonly string[];
}

export class ListAccessibleTaskCommentsSyncUseCase {
	constructor(
		private readonly taskQueries: ITaskQueries,
		private readonly authorizationService: AuthorizationService,
	) {}

	async execute(
		input: ListAccessibleTaskCommentsSyncUseCaseInput,
	): Promise<TaskCommentSyncItemDto[]> {
		const includeAllProjects = this.authorizationService.hasSystemPermission(
			input.actorSystemPermissions,
			SYSTEM_PERMISSIONS.PROJECT_READ_ALL,
		);

		return this.taskQueries.listAccessibleTaskCommentsSync(
			input.actorUserId,
			includeAllProjects,
		);
	}
}
```

---

### 3.6 ประกอบ DI Container และสร้าง Server Functions (`sync-tasks.fn.ts`, `sync-task-comments.fn.ts`)

อัปเดต `src/server/composition/tasks.container.ts` เพิ่ม Use Case Singletons ทั้งสองตัว:

**ไฟล์: `src/server/composition/tasks.container.ts`**
```typescript
import { AddTaskCommentUseCase } from "#/server/application/tasks/add-task-comment.use-case";
import { AssignTaskUseCase } from "#/server/application/tasks/assign-task.use-case";
import { CreateTaskUseCase } from "#/server/application/tasks/create-task.use-case";
import { DeleteTaskUseCase } from "#/server/application/tasks/delete-task.use-case";
import { DeleteTaskCommentUseCase } from "#/server/application/tasks/delete-task-comment.use-case";
import { GetTaskDetailUseCase } from "#/server/application/tasks/get-task-detail.use-case";
import { ListAccessibleTaskCommentsSyncUseCase } from "#/server/application/tasks/list-accessible-task-comments-sync.use-case";
import { ListAccessibleTasksSyncUseCase } from "#/server/application/tasks/list-accessible-tasks-sync.use-case";
import { ListTasksUseCase } from "#/server/application/tasks/list-tasks.use-case";
import { TransitionTaskStatusUseCase } from "#/server/application/tasks/transition-task-status.use-case";
import { UpdateTaskUseCase } from "#/server/application/tasks/update-task.use-case";
import { authorizationService } from "./rbac.container";
import {
	projectRepository,
	taskQueries,
	taskRepository,
	unitOfWork,
} from "./repositories";

export const listTasksUseCase = new ListTasksUseCase(
	projectRepository,
	taskQueries,
	authorizationService,
);

export const listAccessibleTasksSyncUseCase =
	new ListAccessibleTasksSyncUseCase(taskQueries, authorizationService);

export const getTaskDetailUseCase = new GetTaskDetailUseCase(
	projectRepository,
	taskQueries,
	authorizationService,
);

export const listAccessibleTaskCommentsSyncUseCase =
	new ListAccessibleTaskCommentsSyncUseCase(taskQueries, authorizationService);

export const createTaskUseCase = new CreateTaskUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);

export const updateTaskUseCase = new UpdateTaskUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);

export const transitionTaskStatusUseCase = new TransitionTaskStatusUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);

export const assignTaskUseCase = new AssignTaskUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);

export const deleteTaskUseCase = new DeleteTaskUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);

export const addTaskCommentUseCase = new AddTaskCommentUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);

export const deleteTaskCommentUseCase = new DeleteTaskCommentUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);
```

สร้าง Thin RPC Gateways ตามกฎ `server.md#18`:

**ไฟล์: `src/server-functions/tasks/sync-tasks.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { listAccessibleTasksSyncUseCase } from "#/server/composition/tasks.container";
import { requireAuthMiddleware } from "#/server-functions/middlewares/auth.middleware";
import { domainErrorMiddleware } from "#/server-functions/middlewares/domain-error.middleware";
import type { TaskDto } from "#/shared/schemas/task.schema";

export const syncTasksFn = createServerFn({ method: "GET" })
	.middleware([domainErrorMiddleware, requireAuthMiddleware])
	.handler(async ({ context }): Promise<TaskDto[]> => {
		return listAccessibleTasksSyncUseCase.execute({
			actorUserId: context.authSession.user.id,
			actorSystemPermissions: context.authSession.user.systemPermissions,
		});
	});
```

**ไฟล์: `src/server-functions/tasks/sync-task-comments.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { listAccessibleTaskCommentsSyncUseCase } from "#/server/composition/tasks.container";
import { requireAuthMiddleware } from "#/server-functions/middlewares/auth.middleware";
import { domainErrorMiddleware } from "#/server-functions/middlewares/domain-error.middleware";
import type { TaskCommentSyncItemDto } from "#/shared/schemas/task.schema";

export const syncTaskCommentsFn = createServerFn({ method: "GET" })
	.middleware([domainErrorMiddleware, requireAuthMiddleware])
	.handler(async ({ context }): Promise<TaskCommentSyncItemDto[]> => {
		return listAccessibleTaskCommentsSyncUseCase.execute({
			actorUserId: context.authSession.user.id,
			actorSystemPermissions: context.authSession.user.systemPermissions,
		});
	});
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
git add src/shared/schemas/task.schema.ts src/server/ src/server-functions/tasks/
git commit -m "tanstack-db.milestone-4.backend.step-1: Add normalized task and comment sync endpoints and shared FSM transitions"
```
