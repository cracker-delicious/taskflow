# Milestone 6 — Backend Step 1: On-Demand Activity Subset Endpoint (CQRS Projection + Row-Level Security)

ใน **Milestone 6** ซึ่งเป็น Milestone สุดท้ายของบทเรียนเสริมชุดนี้ เราจะจัดการกับข้อมูลประเภทสุดท้ายใน TaskFlow คือ **`activity_logs`** (ข้อมูลประวัติแบบ Append-Only ที่เติบโตไม่จำกัดตามเวลา) พร้อมปิดท้ายด้วยการย้ายหน้า **Workspace Dashboard** ทั้งหมดมาคำนวณผ่าน Cross-Module Live Queries บน Client

ใน Backend Step 1 นี้ เราจะสร้าง **On-Demand Activity Subset Endpoint (`syncActivityFn`)** ที่รองรับ **Predicate Pushdown** (`projectId`, `taskId` และ `limit`) เพื่อให้ TanStack DB (`syncMode: "on-demand"`) ส่งเฉพาะเงื่อนไขที่หน้าจอกำลังเปิดใช้งานจริงลงมายัง PostgreSQL โดยยังคง **Row-Level Security (RLS)** ครบถ้วนใน **1 Database Round-trip**

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/shared/schemas/project.schema.ts` | ต่อเติม | เพิ่ม `syncActivitySubsetInputSchema` (`SyncActivitySubsetInput`) รองรับ Optional `projectId`, `taskId` และ `limit` (`1..100`, default `50`) โดยใช้ `activityLogDtoSchema` เดิมเป็น Response DTO |
| 2 | `src/server/application/projects/project-queries.interface.ts` | แก้ไข | เพิ่ม `ListActivitySubsetQueryInput` และเมธอด `listActivitySubset(input)` ใน Interface `IProjectQueries` |
| 3 | `src/server/infrastructure/projects/drizzle-project.queries.ts` | แก้ไข | แยก Helper `mapActivityLogRows` (DRY) และ Implement `listActivitySubset` พร้อม SQL Row-Level Security (`exists` บน `project_members`) และ Deterministic Ordering |
| 4 | `src/server/application/projects/list-activity-subset.use-case.ts` | สร้างใหม่ | `ListActivitySubsetUseCase` (1 ไฟล์ = 1 Use Case) ตรวจสิทธิ์ `PROJECT_READ_ALL` และประสานงาน CQRS Read Projection |
| 5 | `src/server/composition/projects.container.ts` | แก้ไข | ประกอบ DI Instance `listActivitySubsetUseCase` |
| 6 | `src/server-functions/projects/sync-activity.fn.ts` | สร้างใหม่ | Thin Driving Adapter `syncActivityFn` (`GET`, `domainErrorMiddleware` + `requireAuthMiddleware`, `.validator(syncActivitySubsetInputSchema)`) |

### แผนภาพ On-Demand Predicate Pushdown & Row-Level Security

```mermaid
flowchart LR
    subgraph ClientSubsets["On-Demand Live Queries (Client)"]
        WS["Workspace Dashboard\n{ limit: 10 }"]
        PA["Project Activity Page\n{ projectId, limit: 50 }"]
        TA["Task Detail Activity\n{ projectId, taskId, limit: 50 }"]
    end

    subgraph Gateway["Server Function & Application"]
        RPC["syncActivityFn\n(.validator(syncActivitySubsetInputSchema))"]
        UC["ListActivitySubsetUseCase\nตรวจ SYSTEM_PERMISSIONS.PROJECT_READ_ALL"]
    end

    subgraph Infra["Infrastructure & PostgreSQL"]
        DQ["DrizzleProjectQueries.listActivitySubset()\nSingle Round-Trip CQRS Projection"]
        SQL["WHERE (includeAllProjects OR EXISTS project_members)\n  AND (projectId?) AND (taskId?)\nORDER BY created_at DESC, id ASC\nLIMIT :limit"]
        IDX[("activity_logs_project_created_idx\nactivity_logs_task_id_idx")]
    end

    WS & PA & TA --> RPC --> UC --> DQ --> SQL --> IDX
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใด `activity_logs` จึงไม่ควรใช้ `syncMode: "eager"`?

ตลอด Milestones 2–4 เราใช้ `syncMode: "eager"` กับ `roles`, `users`, `projects`, `project_members`, `tasks` และ `task_comments` เพราะเป็นชุดข้อมูลแกนหลักที่มีขนาดจำกัดและจำเป็นต้องนำไป Join ข้ามหน้าจออย่างต่อเนื่อง

แต่ **`activity_logs`** มีธรรมชาติแตกต่างออกไปอย่างสิ้นเชิง:
1. **Unbounded Append-Only Growth**: ทุก Action (สร้าง/แก้/เปลี่ยนสถานะ/เพิ่มสมาชิก/คอมเมนต์) จะเพิ่มแถวใหม่ตลอดเวลา เมื่อระบบใช้งานไปนานๆ ตารางนี้อาจมีหลายหมื่นถึงหลายแสนแถว การดึงทั้งหมดเข้า Browser Memory ตอนเปิดหน้าแรกจะทำให้ Payload บวมและ Memory พุ่งโดยไม่จำเป็น
2. **Scoped Access Pattern**: หน้าจอแต่ละจุดต้องการเฉพาะ Subset เล็กๆ เท่านั้น:
   - หน้า **Workspace (`/`)**: ต้องการแค่ 10 รายการล่าสุดจากทุกโครงการที่เข้าถึงได้ (`{ limit: 10 }`)
   - หน้า **Project Activity (`/projects/$projectId/activity`)**: ต้องการ 50 รายการล่าสุดของโครงการนั้น (`{ projectId, limit: 50 }`)
   - หน้า **Task Detail (`/projects/$projectId/tasks/$taskId`)**: ต้องการ 50 รายการล่าสุดของงานนั้นโดยตรง (`{ projectId, taskId, limit: 50 }`)
3. **แก้ปัญหาเก่าของหน้า Task Detail**: ก่อนหน้านี้ `useTaskActivity` ดึง Activity ของทั้งโครงการมาแค่ 50 แถวแล้วค่อย `.filter(a => a.taskId === taskId)` ใน JavaScript — หากงานนั้นมีกิจกรรมย้อนหลังเกิน 50 เหตุการณ์ล่าสุดของโครงการ ประวัติของงานจะหายไปทันที! เมื่อเรา Push `taskId` ลงไปที่ PostgreSQL ผ่าน `activity_logs_task_id_idx` งานทุกชิ้นจะได้ประวัติครบถ้วนและแม่นยำ 100%

### 2.2 SQL Row-Level Security ใน Single Round-Trip (`server.md#14` & `#15`)

เพื่อไม่ให้เกิดช่องโหว่ IDOR (เช่น ผู้ใช้ส่ง `projectId` หรือ `taskId` ของโครงการที่ตนไม่ได้เป็นสมาชิกเข้ามาตรงๆ ผ่าน RPC) และยังคงประสิทธิภาพระดับ **Single Round-Trip** ตาม `server.md#14` และ CQRS Direct Projection ตาม `server.md#15`:
- หากผู้ใช้งานมีสิทธิ์ระบบ `SYSTEM_PERMISSIONS.PROJECT_READ_ALL` (`includeAllProjects = true`): สามารถอ่าน Log ของทุกโครงการได้ตามสิทธิ์
- หากไม่มีสิทธิ์ระบบดังกล่าว (`includeAllProjects = false`): เราบังคับเงื่อนไข `exists(select 1 from project_members where project_members.project_id = activity_logs.project_id and project_members.user_id = actorUserId)` ลงใน `WHERE` ของคำสั่ง SQL เดียวกันเสมอ
- เงื่อนไข `exists(...)` นี้ครอบคลุมครบทั้ง 3 รูปแบบการเรียก (Workspace, Project, และ Task-only) ทำให้ข้อมูลที่ไม่มีสิทธิ์เข้าถึงไม่สามารถหลุดออกมาได้แม้แต่แถวเดียว โดยไม่ต้องทำ Double Query ไปเช็กตาราง `projects` ก่อน

### 2.3 Reuse Shared Contract (`globals.md#1-3`) & Deterministic Tie-Breaker

- **Zero Duplicate DTO**: เรายังคงคืนค่าเป็น `ActivityLogDto[]` (`activityLogDtoSchema`) ที่มีอยู่แล้วใน `src/shared/schemas/project.schema.ts` ไม่สร้าง DTO ซ้ำซ้อน
- **Deterministic Ordering**: การเรียงด้วย `.orderBy(desc(activityLogs.createdAt), asc(activityLogs.id))` (และใช้ลำดับเดียวกันเป๊ะบน Client Live Query) ช่วยให้เหตุการณ์ที่เกิดขึ้นในมิลลิวินาทีเดียวกัน (เช่น `BatchUpdateTasksUseCase` จาก Milestone 5 ที่ Insert หลาย Activity Logs พร้อมกันใน Transaction เดียว) แสดงผลในลำดับที่คงที่ระหว่าง SSR และ Client Hydration

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 ต่อเติม `src/shared/schemas/project.schema.ts`

เพิ่ม `syncActivitySubsetInputSchema` และ `SyncActivitySubsetInput` ต่อท้ายไฟล์ `src/shared/schemas/project.schema.ts`:

**ไฟล์: `src/shared/schemas/project.schema.ts` (ส่วนที่เพิ่มต่อท้ายไฟล์)**
```typescript
export const syncActivitySubsetInputSchema = z.object({
	projectId: z.uuid("รหัสโครงการไม่ถูกต้อง").optional(),
	taskId: z.uuid("รหัสงานไม่ถูกต้อง").optional(),
	limit: z.number().int().min(1).max(100).default(50).catch(50),
});
export type SyncActivitySubsetInput = z.infer<
	typeof syncActivitySubsetInputSchema
>;
```

---

### 3.2 เพิ่มสัญญา Query ใน `src/server/application/projects/project-queries.interface.ts`

เพิ่ม Interface `ListActivitySubsetQueryInput` และเมธอด `listActivitySubset` ใน `IProjectQueries`:

**ไฟล์: `src/server/application/projects/project-queries.interface.ts`**
```typescript
import type {
	ActivityLogDto,
	ListProjectMembersResultDto,
	ListProjectsResultDto,
	ProjectDetailDto,
	ProjectSyncItemDto,
	ProjectsSearch,
	SyncProjectMembersResultDto,
} from "#/shared/schemas/project.schema";

export interface ListProjectsQueryInput {
	readonly actorUserId: string;
	readonly includeAllProjects: boolean;
	readonly params: ProjectsSearch;
}

export interface ListActivitySubsetQueryInput {
	readonly actorUserId: string;
	readonly includeAllProjects: boolean;
	readonly projectId?: string;
	readonly taskId?: string;
	readonly limit: number;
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
	listAccessibleProjectMemberSync(
		actorUserId: string,
		includeAllProjects: boolean,
	): Promise<SyncProjectMembersResultDto>;
	listProjectActivity(
		projectId: string,
		limit: number,
	): Promise<ActivityLogDto[]>;
	listActivitySubset(
		input: ListActivitySubsetQueryInput,
	): Promise<ActivityLogDto[]>;
}
```

---

### 3.3 Implement `listActivitySubset` ใน `src/server/infrastructure/projects/drizzle-project.queries.ts`

อัปเดต Import ด้านบนของ `src/server/infrastructure/projects/drizzle-project.queries.ts` เพื่อนำเข้า `ListActivitySubsetQueryInput` และปรับส่วนท้ายของคลาส `DrizzleProjectQueries` ให้ใช้ `mapActivityLogRows` ร่วมกันระหว่าง `listProjectActivity` และ `listActivitySubset`:

**ไฟล์: `src/server/infrastructure/projects/drizzle-project.queries.ts` (ส่วนที่แก้ไข)**
```typescript
// 1. อัปเดต type import จาก project-queries.interface
import type {
	IProjectQueries,
	ListActivitySubsetQueryInput,
	ListProjectsQueryInput,
} from "#/server/application/projects/project-queries.interface";
```

```typescript
	// 2. แทนที่เมธอด listProjectActivity เดิมด้านล่างสุดของคลาส DrizzleProjectQueries ด้วยโค้ดชุดนี้
	private mapActivityLogRows(
		rows: ReadonlyArray<{
			id: string;
			projectId: string;
			taskId: string | null;
			actorId: string;
			actorName: string;
			actorEmail: string;
			action: string;
			metadata: Record<string, unknown>;
			createdAt: Date;
		}>,
	): ActivityLogDto[] {
		return rows.map((row) => {
			const parsedMetadata = activityLogMetadataSchema.safeParse(row.metadata);
			return {
				id: row.id,
				projectId: row.projectId,
				taskId: row.taskId,
				actorId: row.actorId,
				actorName: row.actorName,
				actorEmail: row.actorEmail,
				action: row.action,
				metadata: parsedMetadata.success ? parsedMetadata.data : {},
				createdAt: row.createdAt.toISOString(),
			};
		});
	}

	async listProjectActivity(
		projectId: string,
		limit: number,
	): Promise<ActivityLogDto[]> {
		const rows = await this.executor
			.select({
				id: activityLogs.id,
				projectId: activityLogs.projectId,
				taskId: activityLogs.taskId,
				actorId: activityLogs.actorId,
				actorName: user.name,
				actorEmail: user.email,
				action: activityLogs.action,
				metadata: activityLogs.metadata,
				createdAt: activityLogs.createdAt,
			})
			.from(activityLogs)
			.innerJoin(user, eq(activityLogs.actorId, user.id))
			.where(eq(activityLogs.projectId, projectId))
			.orderBy(desc(activityLogs.createdAt), asc(activityLogs.id))
			.limit(limit);

		return this.mapActivityLogRows(rows);
	}

	async listActivitySubset(
		input: ListActivitySubsetQueryInput,
	): Promise<ActivityLogDto[]> {
		const conditions: SQL[] = [];

		if (!input.includeAllProjects) {
			conditions.push(
				exists(
					this.executor
						.select({ matched: sql`1` })
						.from(projectMembers)
						.where(
							and(
								eq(projectMembers.projectId, activityLogs.projectId),
								eq(projectMembers.userId, input.actorUserId),
							),
						),
				),
			);
		}

		if (input.projectId) {
			conditions.push(eq(activityLogs.projectId, input.projectId));
		}

		if (input.taskId) {
			conditions.push(eq(activityLogs.taskId, input.taskId));
		}

		const whereClause = conditions.length > 0 ? and(...conditions) : undefined;

		const rows = await this.executor
			.select({
				id: activityLogs.id,
				projectId: activityLogs.projectId,
				taskId: activityLogs.taskId,
				actorId: activityLogs.actorId,
				actorName: user.name,
				actorEmail: user.email,
				action: activityLogs.action,
				metadata: activityLogs.metadata,
				createdAt: activityLogs.createdAt,
			})
			.from(activityLogs)
			.innerJoin(user, eq(activityLogs.actorId, user.id))
			.where(whereClause)
			.orderBy(desc(activityLogs.createdAt), asc(activityLogs.id))
			.limit(input.limit);

		return this.mapActivityLogRows(rows);
	}
```

---

### 3.4 สร้าง Use Case `src/server/application/projects/list-activity-subset.use-case.ts`

สร้างไฟล์ใหม่ตามกฎ `server.md#8` (1 ไฟล์ = 1 Use Case) และ `server.md#10` (Orchestrator บริสุทธิ์ไม่ผูกกับ Drizzle):

**ไฟล์: `src/server/application/projects/list-activity-subset.use-case.ts`**
```typescript
import { SYSTEM_PERMISSIONS } from "#/server/domain/rbac/permission-codes";
import type {
	ActivityLogDto,
	SyncActivitySubsetInput,
} from "#/shared/schemas/project.schema";
import type { AuthorizationService } from "../common/authorization.service";
import type { IProjectQueries } from "./project-queries.interface";

export interface ListActivitySubsetUseCaseInput {
	readonly actorUserId: string;
	readonly actorSystemPermissions: readonly string[];
	readonly payload: SyncActivitySubsetInput;
}

export class ListActivitySubsetUseCase {
	constructor(
		private readonly projectQueries: IProjectQueries,
		private readonly authorizationService: AuthorizationService,
	) {}

	async execute(
		input: ListActivitySubsetUseCaseInput,
	): Promise<ActivityLogDto[]> {
		const includeAllProjects = this.authorizationService.hasSystemPermission(
			input.actorSystemPermissions,
			SYSTEM_PERMISSIONS.PROJECT_READ_ALL,
		);

		return this.projectQueries.listActivitySubset({
			actorUserId: input.actorUserId,
			includeAllProjects,
			projectId: input.payload.projectId,
			taskId: input.payload.taskId,
			limit: input.payload.limit,
		});
	}
}
```

---

### 3.5 ผูก DI Container ใน `src/server/composition/projects.container.ts`

เพิ่ม Import และประกอบ `listActivitySubsetUseCase` ใน `src/server/composition/projects.container.ts`:

**ไฟล์: `src/server/composition/projects.container.ts` (ส่วนที่เพิ่ม)**
```typescript
// 1. เพิ่ม Import ในกลุ่ม application/projects
import { ListActivitySubsetUseCase } from "../application/projects/list-activity-subset.use-case";
```

```typescript
// 2. เพิ่มต่อท้ายไฟล์
export const listActivitySubsetUseCase = new ListActivitySubsetUseCase(
	projectQueries,
	authorizationService,
);
```

---

### 3.6 สร้าง Thin RPC Gateway `src/server-functions/projects/sync-activity.fn.ts`

สร้าง Server Function ใหม่ด้วย Standard 4-Stage Pipeline (`Middleware -> Validator -> Use Case -> Response DTO`):

**ไฟล์: `src/server-functions/projects/sync-activity.fn.ts`**
```typescript
import { createServerFn } from "@tanstack/react-start";
import { listActivitySubsetUseCase } from "#/server/composition/projects.container";
import type { ActivityLogDto } from "#/shared/schemas/project.schema";
import { syncActivitySubsetInputSchema } from "#/shared/schemas/project.schema";
import { requireAuthMiddleware } from "../middlewares/auth.middleware";
import { domainErrorMiddleware } from "../middlewares/domain-error.middleware";

export const syncActivityFn = createServerFn({ method: "GET" })
	.middleware([domainErrorMiddleware, requireAuthMiddleware])
	.validator(syncActivitySubsetInputSchema)
	.handler(async ({ context, data }): Promise<ActivityLogDto[]> => {
		return listActivitySubsetUseCase.execute({
			actorUserId: context.authSession.user.id,
			actorSystemPermissions: context.authSession.user.systemPermissions,
			payload: data,
		});
	});
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

รันคำสั่งตรวจสอบมาตรฐานของโปรเจกต์เพื่อยืนยันว่า Backend Step 1 ผ่าน TypeScript Strict, Biome และ Architecture Audit ครบทุกข้อ:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านเรียบร้อย ให้บันทึก Commit ประจำ Step นี้:

```bash
git add src/shared/schemas/project.schema.ts \
  src/server/application/projects/project-queries.interface.ts \
  src/server/application/projects/list-activity-subset.use-case.ts \
  src/server/infrastructure/projects/drizzle-project.queries.ts \
  src/server/composition/projects.container.ts \
  src/server-functions/projects/sync-activity.fn.ts
git commit -m "tanstack-db.milestone-6.backend.step-1: Add on-demand activity subset endpoint"
```

---

**ขั้นตอนถัดไป:** [Milestone 6 — Frontend Step 1: On-Demand Activity Collection & Workspace Derived Live Queries](./milestone-6.frontend.step-1.md)
