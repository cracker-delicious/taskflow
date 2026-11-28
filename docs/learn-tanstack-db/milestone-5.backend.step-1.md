# Milestone 5 — Backend Step 1: Atomic Batch Update Tasks API (`IUnitOfWork` + Batch Queries)

ใน **Milestone 5** เราจะพัฒนาฟีเจอร์ **Bulk Task Actions** (เลือกงานหลายรายการจากตารางเพื่อเปลี่ยนสถานะตาม FSM และ/หรือเปลี่ยนผู้รับผิดชอบในคำสั่งเดียว) โดยใน Backend Step นี้เราจะออกแบบ API ระดับ Production ที่:
1. ทำงานแบบ **All-or-Nothing Atomic Transaction** ผ่าน `IUnitOfWork.withTransaction(...)` — หากงานแม้แต่ 1 ชิ้นไม่ผ่านกฎ FSM (`InvalidTaskStatusTransitionError`), โครงการถูก Archive หรือไม่พบ Task จะ Rollback ทั้ง PostgreSQL Transaction ทันที
2. ป้องกัน **N+1 Queries** ตามกฎ `server.md#14` ด้วย Batch Read (`findByIds`), Batch Upsert (`saveMany` ด้วย `sql\`excluded.*\``) และ Batch Insert (`recordActivities`) ทำให้ไม่ว่าจะแก้ไขพร้อมกัน 1 หรือ 50 งาน ก็ใช้ Round-trip เพียง 4 คำสั่งต่อ Transaction

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/shared/schemas/task.schema.ts` | ต่อเติม | เพิ่ม `batchUpdateTasksInputSchema` (`BatchUpdateTasksInput`) และ `batchUpdateTasksResultDtoSchema` (`BatchUpdateTasksResultDto`) |
| 2 | `src/server/domain/tasks/task.repository.ts` | แก้ไข | เพิ่มเมธอด `findByIds` และ `saveMany` ใน Interface `ITaskRepository` |
| 3 | `src/server/infrastructure/tasks/drizzle-task.repository.ts` | แก้ไข | Implement Batch Read (`inArray`) + Batch Upsert (`saveMany`) และให้ `save` เรียก `saveMany([task])` เพื่อลดความซ้ำซ้อน |
| 4 | `src/server/domain/projects/project.repository.ts` | แก้ไข | เพิ่มเมธอด `recordActivities` ใน `IProjectRepository` |
| 5 | `src/server/infrastructure/projects/drizzle-project.repository.ts` | แก้ไข | Implement Batch Activity Log Insert และให้ `recordActivity` เรียก `recordActivities([params])` |
| 6 | `src/server/application/tasks/batch-update-tasks.use-case.ts` | สร้างใหม่ | `BatchUpdateTasksUseCase` (1 Use Case ต่อ 1 ไฟล์) ตรวจสิทธิ์ `task:update` / `task:assign` แบบ Granular และบังคับ Domain FSM ทุกแถว |
| 7 | `src/server/composition/tasks.container.ts` | แก้ไข | ประกอบ DI Instance `batchUpdateTasksUseCase` |
| 8 | `src/server-functions/tasks/batch-update-tasks.fn.ts` | สร้างใหม่ | Thin Gateway RPC `batchUpdateTasksFn` (`POST`, `domainErrorMiddleware` + `requireAuthMiddleware`) |

### แผนภาพ Atomic Batch Transaction Flow (PostgreSQL + Clean Architecture)

```mermaid
flowchart TD
    RPC["batchUpdateTasksFn\n(.validator(batchUpdateTasksInputSchema))"] --> UC["BatchUpdateTasksUseCase\nunitOfWork.withTransaction(...)"]
    UC -->|"Promise.all (Read)"| READ["1. projectRepository.findById\n2. getUserProjectPermissions\n3. taskRepository.findByIds (inArray)"]
    READ --> GUARD["ตรวจ ProjectNotFound / TASK_UPDATE / TASK_ASSIGN\nproject.ensureActiveForTaskMutation()\nInvalidTaskAssigneeError"]
    GUARD --> LOOP["Loop ตรวจ Domain Methods ใน Memory\ntask.transitionTo(status)\ntask.assignTo(assigneeId)"]
    LOOP -->|"Error ในงานใดงานหนึ่ง"| ROLLBACK["โยน DomainError -> UoW Rollback ทั้งชุด"]
    LOOP -->|"ผ่านทุกงาน"| WRITE["1. taskRepository.saveMany() (Batch Upsert)\n2. projectRepository.recordActivities() (Batch Insert)"]
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 Zero N+1 Queries ด้วย Batch Upsert (`onConflictDoUpdate` + `excluded`)

หากเขียน Loop เรียก `await this.taskRepository.save(task)` และ `await this.projectRepository.recordActivity(...)` ทีละแถว การอัปเดต 50 งานจะสร้าง Query สูงถึง **100+ Round-trips** ใน Transaction เดียว ซึ่งละเมิด `.agents/rules/server.md#14`:
- **ฝั่ง `DrizzleTaskRepository`**: `findByIds` ใช้ `inArray(tasks.id, ...)` ดึง Entity ทั้งชุดในคำสั่งเดียว และ `saveMany` ใช้ Multi-Row `.values([...]).onConflictDoUpdate({ target: tasks.id, set: { status: sql\`excluded.status\`, ... } })` จบในคำสั่งเดียว พร้อมปรับให้ `save(task)` เดิมเรียก `saveMany([task])` เพื่อรักษากฎ DRY
- **ฝั่ง `DrizzleProjectRepository`**: เพิ่ม `recordActivities` เพื่อทำ Bulk `INSERT INTO activity_logs` ใน 1 คำสั่ง และให้ `recordActivity(params)` เดิมเรียก `recordActivities([params])`

### 2.2 Granular Permissions & Idempotent No-Op vs Domain Rejection

- **Granular RBAC Check**: ตรวจ `TASK_UPDATE` เฉพาะเมื่อ `input.payload.status !== undefined` และตรวจ `TASK_ASSIGN` เฉพาะเมื่อ `input.payload.assigneeId !== undefined` ดังนั้นผู้ใช้ที่มีสิทธิ์แค่ `task:assign` จึงยังคงเปลี่ยนผู้รับผิดชอบแบบกลุ่มได้โดยไม่ติด Permission Error ของการแก้สถานะ
- **ความต่างระหว่าง No-Op กับ FSM ผิดกฎ**: ในคลาส Domain `Task.transitionTo(nextStatus)` จะโยน `InvalidTaskStatusTransitionError` หากส่งสถานะเดิมซ้ำ แต่ใน Batch Selection ผู้ใช้อาจเลือกงาน 3 ชิ้นที่ปะปนกันระหว่าง `"todo"` กับ `"in_progress"` เพื่อขยับให้เป็น `"in_progress"` พร้อมกัน เราจึงเช็ก `task.status !== status` ก่อนเรียก `task.transitionTo(status)` เพื่อข้ามตัวที่เป็นเป้าหมายอยู่แล้วโดยไม่ลง Activity Log ซ้ำ แต่ถ้ามีงานใดผิดกติกา FSM จริง (เช่น `"done"` -> `"in_review"`) `task.transitionTo` จะโยน Error และ **Rollback ทั้ง Transaction ทันที (All-or-Nothing)**

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 ต่อเติม `src/shared/schemas/task.schema.ts`

เพิ่ม `batchUpdateTasksInputSchema` และ `batchUpdateTasksResultDtoSchema` ต่อท้ายไฟล์ `src/shared/schemas/task.schema.ts`:

**ไฟล์: `src/shared/schemas/task.schema.ts` (ส่วนที่เพิ่มต่อท้ายไฟล์)**
```typescript
export const batchUpdateTasksInputSchema = z
	.object({
		projectId: z.uuid("รหัสโครงการไม่ถูกต้อง"),
		taskIds: z
			.array(z.uuid("รหัสงานไม่ถูกต้อง"))
			.min(1, "กรุณาเลือกงานอย่างน้อย 1 รายการ")
			.max(50, "แก้ไขพร้อมกันได้ไม่เกิน 50 รายการต่อครั้ง"),
		status: taskStatusSchema.optional(),
		assigneeId: z.string().min(1).nullable().optional(),
	})
	.refine(
		(data) => data.status !== undefined || data.assigneeId !== undefined,
		"กรุณาระบุสถานะใหม่หรือผู้รับผิดชอบที่ต้องการเปลี่ยน",
	);
export type BatchUpdateTasksInput = z.infer<
	typeof batchUpdateTasksInputSchema
>;

export const batchUpdateTasksResultDtoSchema = z.object({
	updatedCount: z.number().int().nonnegative(),
	tasks: z.array(taskDtoSchema),
});
export type BatchUpdateTasksResultDto = z.infer<
	typeof batchUpdateTasksResultDtoSchema
>;
```

---

### 3.2 เพิ่ม Batch Methods ใน Domain Interfaces และ Drizzle Repositories

**ไฟล์: `src/server/domain/tasks/task.repository.ts`**
```typescript
import type { Task } from "./task.entity";
import type { TaskComment } from "./task-comment.entity";

export interface ITaskRepository {
	findById(projectId: string, taskId: string): Promise<Task | null>;
	findByIds(projectId: string, taskIds: readonly string[]): Promise<Task[]>;
	save(task: Task): Promise<void>;
	saveMany(items: readonly Task[]): Promise<void>;
	delete(projectId: string, taskId: string): Promise<boolean>;
	findCommentById(
		projectId: string,
		taskId: string,
		commentId: string,
	): Promise<TaskComment | null>;
	saveComment(comment: TaskComment): Promise<void>;
	deleteComment(taskId: string, commentId: string): Promise<boolean>;
}
```

**ไฟล์: `src/server/infrastructure/tasks/drizzle-task.repository.ts` (อัปเดต Imports + `findByIds`, `save`, `saveMany`)**
```typescript
// 1. เพิ่ม inArray และ sql ใน import จาก "drizzle-orm"
import { and, eq, inArray, sql } from "drizzle-orm";
```

```typescript
	// 2. เพิ่ม findByIds, saveMany และให้ save เรียก saveMany([task])
	async findByIds(
		projectId: string,
		taskIds: readonly string[],
	): Promise<Task[]> {
		if (taskIds.length === 0) {
			return [];
		}

		const rows = await this.executor
			.select()
			.from(tasks)
			.where(
				and(eq(tasks.projectId, projectId), inArray(tasks.id, [...taskIds])),
			);

		return rows.map((row) => this.toTaskEntity(row));
	}

	async save(task: Task): Promise<void> {
		await this.saveMany([task]);
	}

	async saveMany(items: readonly Task[]): Promise<void> {
		if (items.length === 0) {
			return;
		}

		await this.executor
			.insert(tasks)
			.values(
				items.map((task) => ({
					id: task.id,
					projectId: task.projectId,
					code: task.code,
					title: task.title,
					description: task.description,
					status: task.status,
					priority: task.priority,
					assigneeId: task.assigneeId,
					reporterId: task.reporterId,
					dueDate: task.dueDate,
					createdAt: task.createdAt,
					updatedAt: task.updatedAt,
				})),
			)
			.onConflictDoUpdate({
				target: tasks.id,
				set: {
					title: sql`excluded.title`,
					description: sql`excluded.description`,
					status: sql`excluded.status`,
					priority: sql`excluded.priority`,
					assigneeId: sql`excluded.assignee_id`,
					dueDate: sql`excluded.due_date`,
					updatedAt: sql`excluded.updated_at`,
				},
			});
	}
```

**ไฟล์: `src/server/domain/projects/project.repository.ts` (เพิ่ม `recordActivities` ใน `IProjectRepository`)**
```typescript
	recordActivity(params: RecordProjectActivityParams): Promise<void>;
	recordActivities(items: readonly RecordProjectActivityParams[]): Promise<void>;
```

**ไฟล์: `src/server/infrastructure/projects/drizzle-project.repository.ts` (อัปเดต `recordActivity` และเพิ่ม `recordActivities`)**
```typescript
	async recordActivity(params: RecordProjectActivityParams): Promise<void> {
		await this.recordActivities([params]);
	}

	async recordActivities(
		items: readonly RecordProjectActivityParams[],
	): Promise<void> {
		if (items.length === 0) {
			return;
		}
		await this.executor.insert(activityLogs).values(
			items.map((params) => ({
				projectId: params.projectId,
				taskId: params.taskId ?? null,
				actorId: params.actorId,
				action: params.action,
				metadata: params.metadata ?? {},
			})),
		);
	}
```

---

### 3.3 สร้าง Use Case, DI Wiring และ Server Function (`batch-update-tasks`)

**ไฟล์: `src/server/application/tasks/batch-update-tasks.use-case.ts`**
```typescript
import type { AuthorizationService } from "#/server/application/common/authorization.service";
import { TaskMapper } from "#/server/application/mappers/task.mapper";
import type { IUnitOfWork } from "#/server/domain/common/unit-of-work.interface";
import { ProjectNotFoundError } from "#/server/domain/projects/project.errors";
import type {
	IProjectRepository,
	RecordProjectActivityParams,
} from "#/server/domain/projects/project.repository";
import { PROJECT_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import type { Task } from "#/server/domain/tasks/task.entity";
import {
	InvalidTaskAssigneeError,
	TaskNotFoundError,
} from "#/server/domain/tasks/task.errors";
import type { ITaskRepository } from "#/server/domain/tasks/task.repository";
import type {
	BatchUpdateTasksInput,
	BatchUpdateTasksResultDto,
} from "#/shared/schemas/task.schema";

export interface BatchUpdateTasksUseCaseInput {
	readonly actorUserId: string;
	readonly payload: BatchUpdateTasksInput;
}

export class BatchUpdateTasksUseCase {
	constructor(
		private readonly projectRepository: IProjectRepository,
		private readonly taskRepository: ITaskRepository,
		private readonly authorizationService: AuthorizationService,
		private readonly unitOfWork: IUnitOfWork,
	) {}

	async execute(
		input: BatchUpdateTasksUseCaseInput,
	): Promise<BatchUpdateTasksResultDto> {
		const { projectId, status, assigneeId } = input.payload;
		const uniqueTaskIds = [...new Set(input.payload.taskIds)];

		return this.unitOfWork.withTransaction(async () => {
			const [project, projectPermissions, foundTasks] = await Promise.all([
				this.projectRepository.findById(projectId),
				this.projectRepository.getUserProjectPermissions(
					projectId,
					input.actorUserId,
				),
				this.taskRepository.findByIds(projectId, uniqueTaskIds),
			]);

			if (!project) {
				throw new ProjectNotFoundError(projectId);
			}

			if (status !== undefined) {
				this.authorizationService.assertProjectPermission(
					projectPermissions,
					PROJECT_PERMISSIONS.TASK_UPDATE,
				);
			}

			if (assigneeId !== undefined) {
				this.authorizationService.assertProjectPermission(
					projectPermissions,
					PROJECT_PERMISSIONS.TASK_ASSIGN,
				);
			}

			project.ensureActiveForTaskMutation();

			if (assigneeId !== undefined && assigneeId !== null) {
				const assigneeMember = await this.projectRepository.findMemberByUserId(
					project.id,
					assigneeId,
				);
				if (!assigneeMember) {
					throw new InvalidTaskAssigneeError(assigneeId);
				}
			}

			const taskMap = new Map(foundTasks.map((task) => [task.id, task]));
			const orderedTasks: Task[] = [];
			for (const taskId of uniqueTaskIds) {
				const matched = taskMap.get(taskId);
				if (!matched) {
					throw new TaskNotFoundError(taskId);
				}
				orderedTasks.push(matched);
			}

			const changedTasks: Task[] = [];
			const activities: RecordProjectActivityParams[] = [];

			for (const task of orderedTasks) {
				let hasChanged = false;

				if (status !== undefined && task.status !== status) {
					const previousStatus = task.status;
					task.transitionTo(status);
					hasChanged = true;
					activities.push({
						projectId: project.id,
						taskId: task.id,
						actorId: input.actorUserId,
						action: "task.status_changed",
						metadata: {
							code: task.code,
							previousStatus,
							nextStatus: task.status,
						},
					});
				}

				if (assigneeId !== undefined && task.assigneeId !== assigneeId) {
					const previousAssigneeId = task.assigneeId;
					task.assignTo(assigneeId);
					hasChanged = true;
					activities.push({
						projectId: project.id,
						taskId: task.id,
						actorId: input.actorUserId,
						action: "task.assigned",
						metadata: {
							code: task.code,
							previousAssigneeId,
							nextAssigneeId: task.assigneeId,
						},
					});
				}

				if (hasChanged) {
					changedTasks.push(task);
				}
			}

			if (changedTasks.length > 0) {
				await this.taskRepository.saveMany(changedTasks);
			}

			if (activities.length > 0) {
				await this.projectRepository.recordActivities(activities);
			}

			return {
				updatedCount: changedTasks.length,
				tasks: orderedTasks.map(TaskMapper.toDto),
			};
		});
	}
}
```

**ไฟล์: `src/server/composition/tasks.container.ts` (เพิ่ม Import และ Export `batchUpdateTasksUseCase`)**
```typescript
import { BatchUpdateTasksUseCase } from "#/server/application/tasks/batch-update-tasks.use-case";

export const batchUpdateTasksUseCase = new BatchUpdateTasksUseCase(
	projectRepository,
	taskRepository,
	authorizationService,
	unitOfWork,
);
```

**ไฟล์: `src/server-functions/tasks/batch-update-tasks.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { batchUpdateTasksUseCase } from "#/server/composition/tasks.container";
import { requireAuthMiddleware } from "#/server-functions/middlewares/auth.middleware";
import { domainErrorMiddleware } from "#/server-functions/middlewares/domain-error.middleware";
import type { BatchUpdateTasksResultDto } from "#/shared/schemas/task.schema";
import { batchUpdateTasksInputSchema } from "#/shared/schemas/task.schema";

export const batchUpdateTasksFn = createServerFn({ method: "POST" })
	.middleware([domainErrorMiddleware, requireAuthMiddleware])
	.validator(batchUpdateTasksInputSchema)
	.handler(async ({ context, data }): Promise<BatchUpdateTasksResultDto> => {
		return batchUpdateTasksUseCase.execute({
			actorUserId: context.authSession.user.id,
			payload: data,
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
git commit -m "tanstack-db.milestone-5.backend.step-1: Add atomic batch update tasks use case and batch repositories"
```
