# Milestone 6 — Frontend Step 1: On-Demand Activity Collection & Workspace Derived Live Queries

ใน Step นี้เราจะสร้าง **Cache Layer ชุดสุดท้าย** ใน `src/client/caches/` ที่รวมเอา 2 รูปแบบขั้นสูงที่สุดของ TanStack DB เข้าด้วยกัน:
1. **`activityLogsCollection` (`syncMode: "on-demand"` + `parseLoadSubsetOptions`)**: แปลง Predicate (`where`) จาก `useLiveQuery` ให้กลายเป็นพารามิเตอร์ `{ projectId, taskId, limit }` ส่งไปหา `syncActivityFn` แบบอัตโนมัติ พร้อมระบบ **Targeted Predicate Invalidation** ที่รีเฟรชเฉพาะ Subset ที่ได้รับผลกระทบ
2. **Workspace Cross-Module Derived Live Queries (`workspace-live.queries.ts`)**: คำนวณ KPI Cards, Top 5 Active Projects (ด้วย Aggregated Subqueries เพื่อป้องกัน Cartesian Fan-Out Bug!) และตาราง My Assigned Tasks จาก Eager Collections ข้ามโมดูล (`projects`, `projectMembers`, `projectRoles`, `tasks`, `taskComments`) แบบ Reactive 0ms

> [!NOTE]
> ใน Step นี้เราสร้างเฉพาะไฟล์ใหม่ใน `src/client/caches/activity/` และ `src/client/caches/workspace/` โดยยังไม่ลบไฟล์ Query เดิม (`project-activity.query.ts`, `workspace-overview.query.ts`, `my-assigned-tasks.query.ts`) เพื่อให้โค้ดคอมไพล์และทำงานได้สมบูรณ์ 100% หลังจบ Step 1 ก่อนจะสลับ Hooks/Routes และล้างของเก่าพร้อมกันใน Frontend Step 2

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/caches/activity/keys.ts` | สร้างใหม่ | Query Key Factory `activityKeys` (`all`, `subsets`, `subset`) และ Helper `invalidateActivitySubsets(queryClient, projectId?)` แบบ Targeted Predicate |
| 2 | `src/client/caches/activity/collections/activity-logs.collection.ts` | สร้างใหม่ | `activityLogsCollection` (`syncMode: "on-demand"`) พร้อม `extractActivitySubsetParams` (`parseLoadSubsetOptions`) และ Prefix-Safe Dynamic `queryKey` |
| 3 | `src/client/caches/activity/queries/activity-live.queries.ts` | สร้างใหม่ | Shared Live Query Builders สำหรับ Workspace Recent Activity, Project Activity และ Task Activity (ใช้ร่วมกันทั้งใน Feature Hooks และ SSR `preloadLiveQuery`) |
| 4 | `src/client/caches/workspace/queries/workspace-live.queries.ts` | สร้างใหม่ | Shared Cross-Module Live Query Builders สำหรับ Workspace KPIs, Top 5 Active Projects (Multi-Subquery Joins), My Assigned Tasks (7 Sort Fields + Search) และ `useIsMyTasksSyncing` |

### แผนภาพ On-Demand Predicate Pushdown & Workspace Cross-Module Joins

```mermaid
flowchart TB
    subgraph OnDemand["On-Demand Activity Layer (src/client/caches/activity/)"]
        Q_ACT["activity-live.queries.ts\nWorkspace / Project / Task Builders"]
        COL_ACT["activityLogsCollection\n(syncMode: 'on-demand' + parseLoadSubsetOptions)"]
        SF_ACT["syncActivityFn\n{ projectId?, taskId?, limit }"]
        Q_ACT -->|where predicates| COL_ACT -->|pushed-down params| SF_ACT
    end

    subgraph WorkspaceDerived["Workspace Derived Queries (src/client/caches/workspace/)"]
        SUB_M["Subquery: memberCounts\n(groupBy projectId -> count)"]
        SUB_T["Subquery: openTaskCounts\n(inArray open -> groupBy projectId -> count)"]
        SUB_R["Subquery: myMemberRoles\n(members innerJoin roles)"]
        SUB_C["Subquery: commentCounts\n(groupBy taskId -> count)"]
        Q_KPI["KPI Counts\n(projects + tasks innerJoin projects)"]
        Q_AP["Active Projects Top 5\n(projects leftJoin 3 Subqueries)"]
        Q_MT["My Assigned Tasks\n(tasks innerJoin projects leftJoin commentCounts)"]

        SUB_M & SUB_T & SUB_R --> Q_AP
        SUB_C --> Q_MT
    end
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เจาะลึก 3 กฎเหล็กของ `syncMode: "on-demand"` ใน `@tanstack/query-db-collection` v1

การใช้งาน `syncMode: "on-demand"` บน Production มีรายละเอียดภายในของ Engine ที่ต้องออกแบบให้ถูกต้องตั้งแต่แรกเพื่อหลีกเลี่ยง Warning และ Network Request ซ้ำซ้อน:

1. **กฎ `queryKey` Base Prefix (`validateQueryKeyPrefix`)**:
   - เมื่อ `queryCollectionOptions` ถูกสร้าง มันจะเรียก `baseKey = queryKey({})` เพื่อใช้เป็น Prefix กลางสำหรับการติดตาม Query ทั้งหมดใน `QueryCache`
   - หากเขียน `queryKey: (opts) => ["activity", "subset", extractParams(opts)]` แบบตรงๆ `baseKey` จะกลายเป็น `["activity", "subset", { limit: 10 }]` ซึ่งเมื่อมี Subset อื่นเช่น `["activity", "subset", { projectId: "p1", limit: 50 }]` index ที่ 2 จะไม่ตรงกับ `baseKey` ทำให้ `@tanstack/query-db-collection` แจ้ง Warning และ Cache Tracking หลุดทันที!
   - **ทางแก้ที่ถูกต้อง**: เมื่อ `projectId === undefined && taskId === undefined && opts.limit === undefined` ให้คืน Prefix สั้น `activityKeys.subsets()` (`["activity", "subset"]`) เสมอ เพื่อให้ทุก Subset Key เช่น `["activity", "subset", { projectId, taskId, limit }]` ต่อท้ายจาก `baseKey` อย่างสมบูรณ์ 100%

2. **หลีกเลี่ยง Double Fetch / Boundary Tie-Check ของ `OrderedSourceLoader`**:
   - ใน `@tanstack/db` v1 เมื่อ Live Query บน `on-demand` Collection ใส่ทั้ง **`.orderBy(createdAt)` + `.limit(N)`** พร้อมกัน Engine จะเปิดใช้งาน `OrderedSourceLoader`:
     - ถ้าใช้ Default `stringSort: "locale"` (ไม่รองรับ Cursor Order) Engine จะยิง Request รอบที่ 2 (`loadFullSource` แบบไม่มี `limit`) ทันทีหลังรอบแรกจบ!
     - ถ้าเปลี่ยนเป็น `stringSort: "lexical"` Engine จะยิง Request รอบที่ 2 เพื่อเช็ก Tie-Break ที่ Timestamp ขอบล่าง และยิงรอบที่ 3 ถ้าจำนวนแถวที่ได้น้อยกว่า `limit` (Underfilled Window)!
   - **ทางแก้ระดับ Production (1 Request พอดีต่อหน้าจอ, 0 Warnings)**:
     - ใน Live Query Builders ของ `activityLogsCollection` เราส่งเฉพาะ `.where(...)` และ `.orderBy(createdAt, "desc").orderBy(id, "asc")` **โดยไม่ใส่ `.limit()` บน Query Builder**
     - ให้ `extractActivitySubsetParams` กำหนด `defaultLimit` ที่แม่นยำตาม Scope (`10` สำหรับ Workspace เมื่อไม่ระบุ `projectId`/`taskId` และ `50` เมื่อระบุ `projectId` หรือ `taskId`) แล้วส่งลงไปให้ PostgreSQL `LIMIT` อย่างประหยัด Bandwidth
     - จากนั้นให้ Hook ทำ `.slice(0, WORKSPACE_RECENT_ACTIVITY_LIMIT)` / `.slice(0, PROJECT_ACTIVITY_LIMIT)` บนผลลัพธ์ที่จัดเรียงแล้ว เพื่อรับประกันจำนวนแถวที่แสดงผลแม้ผู้ใช้จะสลับไปมาระหว่างหลายโครงการที่มีแถวสะสมอยู่ใน `activityLogsCollection` ร่วมกัน

3. **Predicate-Based Targeted Invalidation (`invalidateActivitySubsets`)**:
   - เมื่อผู้ใช้สร้าง/แก้ไขงานหรือเปลี่ยนสมาชิกใน **โครงการ A** ควรล้าง Cache ของ:
     - **Workspace Recent Activity** (`queryKey = ["activity", "subset"]` — ไม่มี `projectId` ใน Key)
     - **Project A Activity** (`queryKey = ["activity", "subset", { projectId: "A", limit: 50 }]`)
     - **Task Activity ในโครงการ A** (`queryKey = ["activity", "subset", { projectId: "A", taskId: "...", limit: 50 }]`)
   - แต่ **ไม่จำเป็นต้องรีเฟรชโครงการ B** (`projectId: "B"`) ที่ค้างอยู่ใน Cache! ฟังก์ชัน `invalidateActivitySubsets(queryClient, projectId)` ใช้ `predicate` ของ TanStack Query คัดกรองอย่างแม่นยำ

### 2.2 ป้องกัน SQL Cartesian Fan-Out Bug ด้วย Aggregated Subqueries

ในหน้า Workspace การ์ด **โครงการที่กำลังดำเนินการ (Top 5 Active Projects)** ต้องแสดงทั้ง **`memberCount`** (นับจาก `projectMembersCollection`) และ **`openTaskCount`** (นับจาก `tasksCollection` เฉพาะสถานะ `todo`, `in_progress`, `in_review`) พร้อมกันในแถวเดียว

> [!WARNING]
> **ข้อผิดพลาดคลาสสิกที่ห้ามทำ (Cartesian Fan-Out Trap)**:
> หากเขียน `q.from({ project }).leftJoin({ member }).leftJoin({ task }).groupBy(project.id).select({ memberCount: count(member?.id), openTaskCount: count(task?.id) })` โครงการที่มี 3 สมาชิกและ 4 งานค้างจะถูกคูณไขว้เป็น `3 × 4 = 12` แถวก่อนทำ `count()` ทำให้ทั้ง `memberCount` และ `openTaskCount` กลายเป็น **12** ผิดเพี้ยนทั้งคู่!

**ทางแก้ที่ถูกต้องใน TanStack DB**:
สร้าง **Aggregated Subqueries แยกอิสระ 3 ชุด** (`memberCounts`, `openTaskCounts`, `myMemberRoles`) ที่มี Granularity ระดับ **1 แถวต่อ 1 `projectId`** ก่อน แล้วค่อยนำมา `.leftJoin()` เข้ากับ `projectsCollection`:
- `memberCounts`: `groupBy(member.projectId)` -> `count(member.id)`
- `openTaskCounts`: `where(inArray(task.status, OPEN_TASK_STATUSES))` -> `groupBy(task.projectId)` -> `count(task.id)`
- `myMemberRoles`: `projectMembersCollection.innerJoin(projectRolesCollection)` -> `where(eq(m.userId, currentUserId))`

ผลลัพธ์คือการ Join แบบ 1-to-1 ที่แม่นยำ 100%, ไม่มี Cartesian Product และ Differential Dataflow ยังคงอัปเดตเฉพาะโครงการที่เปลี่ยนแบบ Incremental O(1)!

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้าง `src/client/caches/activity/keys.ts`

สร้าง Query Key Factory และฟังก์ชัน `invalidateActivitySubsets` สำหรับล้างเฉพาะ Subset ที่เกี่ยวข้อง:

**ไฟล์: `src/client/caches/activity/keys.ts`**
```typescript
import type { QueryClient } from "@tanstack/react-query";
import type { SyncActivitySubsetInput } from "#/shared/schemas/project.schema";

export const activityKeys = {
	all: ["activity"] as const,
	subsets: () => [...activityKeys.all, "subset"] as const,
	subset: (params: SyncActivitySubsetInput) =>
		[...activityKeys.subsets(), params] as const,
};

export async function invalidateActivitySubsets(
	queryClient: QueryClient,
	projectId?: string,
): Promise<void> {
	if (!projectId) {
		await queryClient.invalidateQueries({
			queryKey: activityKeys.subsets(),
		});
		return;
	}

	await queryClient.invalidateQueries({
		queryKey: activityKeys.subsets(),
		predicate: (query) => {
			const params = query.queryKey[2];
			if (!params || typeof params !== "object") {
				return true;
			}
			if (!("projectId" in params) || params.projectId === undefined) {
				return true;
			}
			return params.projectId === projectId;
		},
	});
}
```

---

### 3.2 สร้าง `src/client/caches/activity/collections/activity-logs.collection.ts`

สร้าง On-Demand Collection ด้วย `collectionOptions("activity-logs", ...)` + `queryCollectionOptions({ syncMode: "on-demand", ... })` โดยใช้ Type Guard `isLoadSubsetOptions` แทน `as` Cast เพื่อให้ผ่าน `globals.md#8` อย่างสมบูรณ์:

**ไฟล์: `src/client/caches/activity/collections/activity-logs.collection.ts`**
```typescript
import type { LoadSubsetOptions } from "@tanstack/db";
import {
	BasicIndex,
	collectionOptions,
	parseLoadSubsetOptions,
} from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { syncActivityFn } from "#/server-functions/projects/sync-activity.fn";
import type { SyncActivitySubsetInput } from "#/shared/schemas/project.schema";
import { activityLogDtoSchema } from "#/shared/schemas/project.schema";
import { activityKeys } from "../keys";

const DEFAULT_WORKSPACE_ACTIVITY_LIMIT = 10;
const DEFAULT_SCOPED_ACTIVITY_LIMIT = 50;

function isLoadSubsetOptions(value: unknown): value is LoadSubsetOptions {
	return typeof value === "object" && value !== null;
}

export function extractActivitySubsetParams(
	options?: LoadSubsetOptions,
): SyncActivitySubsetInput {
	const parsed = parseLoadSubsetOptions(options);
	let projectId: string | undefined;
	let taskId: string | undefined;

	for (const filter of parsed.filters) {
		if (filter.operator !== "eq" || typeof filter.value !== "string") {
			continue;
		}
		const fieldPath = filter.field.join(".");
		if (fieldPath === "projectId") {
			projectId = filter.value;
		} else if (fieldPath === "taskId") {
			taskId = filter.value;
		}
	}

	const defaultLimit =
		projectId === undefined && taskId === undefined
			? DEFAULT_WORKSPACE_ACTIVITY_LIMIT
			: DEFAULT_SCOPED_ACTIVITY_LIMIT;
	const rawLimit = parsed.limit ?? defaultLimit;
	const limit = Math.min(100, Math.max(1, Math.trunc(rawLimit)));

	return {
		...(projectId !== undefined ? { projectId } : {}),
		...(taskId !== undefined ? { taskId } : {}),
		limit,
	};
}

export const activityLogsCollection = collectionOptions(
	"activity-logs",
	(client) => {
		const queryClient = client.requireDependency<QueryClient>("queryClient");

		return queryCollectionOptions({
			id: "activity-logs",
			syncMode: "on-demand",
			queryKey: (opts) => {
				const params = extractActivitySubsetParams(opts);
				if (
					params.projectId === undefined &&
					params.taskId === undefined &&
					opts.limit === undefined
				) {
					return activityKeys.subsets();
				}
				return activityKeys.subset(params);
			},
			queryFn: async (ctx) => {
				const loadSubsetOptions = isLoadSubsetOptions(
					ctx.meta?.loadSubsetOptions,
				)
					? ctx.meta.loadSubsetOptions
					: undefined;
				const params = extractActivitySubsetParams(loadSubsetOptions);
				return syncActivityFn({ data: params });
			},
			queryClient,
			staleTime: 15_000,
			schema: activityLogDtoSchema,
			getKey: (item) => item.id,
			autoIndex: "eager",
			defaultIndexType: BasicIndex,
		});
	},
);
```

---

### 3.3 สร้าง `src/client/caches/activity/queries/activity-live.queries.ts`

รวมศูนย์ Live Query Builders ทั้ง 3 ระดับ (Workspace, Project, Task) ไว้ในไฟล์เดียวเพื่อให้ Route Loader (`preloadLiveQuery`) และ Feature Hooks (`useLiveQuery`) ใช้ Query Identity เดียวกัน 100%:

**ไฟล์: `src/client/caches/activity/queries/activity-live.queries.ts`**
```typescript
import type { InitialQueryBuilder } from "@tanstack/db";
import { and, eq } from "@tanstack/db";
import { activityLogsCollection } from "../collections/activity-logs.collection";

export const WORKSPACE_RECENT_ACTIVITY_LIMIT = 10;
export const PROJECT_ACTIVITY_LIMIT = 50;

export function buildWorkspaceRecentActivityQuery(q: InitialQueryBuilder) {
	return q
		.from({ log: activityLogsCollection })
		.orderBy(({ log }) => log.createdAt, "desc")
		.orderBy(({ log }) => log.id, "asc");
}

export function buildProjectActivityQuery(
	q: InitialQueryBuilder,
	projectId: string,
) {
	return q
		.from({ log: activityLogsCollection })
		.where(({ log }) => eq(log.projectId, projectId))
		.orderBy(({ log }) => log.createdAt, "desc")
		.orderBy(({ log }) => log.id, "asc");
}

export function buildTaskActivityQuery(
	q: InitialQueryBuilder,
	projectId: string,
	taskId: string,
) {
	return q
		.from({ log: activityLogsCollection })
		.where(({ log }) =>
			and(eq(log.projectId, projectId), eq(log.taskId, taskId)),
		)
		.orderBy(({ log }) => log.createdAt, "desc")
		.orderBy(({ log }) => log.id, "asc");
}
```

---

### 3.4 สร้าง `src/client/caches/workspace/queries/workspace-live.queries.ts`

รวมศูนย์ Cross-Module Live Query Builders ทั้งหมดของหน้า Workspace Dashboard:
- `buildWorkspaceProjectStatusCountsQuery` + `buildWorkspaceAssignedTaskStatusCountsQuery` + `computeWorkspaceSummary` สำหรับ 4 KPI Cards
- `buildWorkspaceActiveProjectsQuery` + `mapWorkspaceActiveProjectRow` สำหรับ Top 5 Active Projects (Join 3 Subqueries ปลอด Cartesian Fan-Out)
- `buildMyAssignedTasksQuery` + `mapMyAssignedTaskRow` สำหรับตารางงานที่ได้รับมอบหมายของฉัน (Join `tasks` + `projects` + `commentCounts` Subquery รองรับ Search 4 คอลัมน์และ Sort 7 คอลัมน์รวม `projectKey` และ `dueDate` แบบ `nulls: "last"`)
- `useIsMyTasksSyncing` สำหรับ Spinner ของ Toolbar

**ไฟล์: `src/client/caches/workspace/queries/workspace-live.queries.ts`**
```typescript
import type { InitialQueryBuilder } from "@tanstack/db";
import { count, eq, ilike, inArray, or } from "@tanstack/db";
import { useIsFetching } from "@tanstack/react-query";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { projectRolesCollection } from "#/client/caches/projects/collections/project-roles.collection";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { projectsKeys } from "#/client/caches/projects/keys";
import { taskCommentsCollection } from "#/client/caches/tasks/collections/task-comments.collection";
import { tasksCollection } from "#/client/caches/tasks/collections/tasks.collection";
import { tasksKeys } from "#/client/caches/tasks/keys";
import type { ProjectStatus } from "#/shared/schemas/project.schema";
import type {
	TaskPriority,
	TaskPriorityFilter,
	TaskStatus,
	TaskStatusFilter,
} from "#/shared/schemas/task.schema";
import type {
	MyAssignedTaskItemDto,
	MyTasksSortField,
	WorkspaceActiveProjectDto,
	WorkspaceSummaryDto,
} from "#/shared/schemas/workspace.schema";

const OPEN_TASK_STATUSES: TaskStatus[] = ["todo", "in_progress", "in_review"];

export interface ProjectStatusCountRow {
	readonly status: ProjectStatus;
	readonly total: number;
}

export interface TaskStatusCountRow {
	readonly status: TaskStatus;
	readonly total: number;
}

export interface WorkspaceActiveProjectQueryRow {
	readonly id: string;
	readonly key: string;
	readonly name: string;
	readonly status: ProjectStatus;
	readonly myRoleName: string | undefined;
	readonly memberCount: number | undefined;
	readonly openTaskCount: number | undefined;
	readonly updatedAt: string;
}

export interface MyAssignedTaskQueryRow {
	readonly id: string;
	readonly projectId: string;
	readonly projectKey: string;
	readonly projectName: string;
	readonly code: string;
	readonly title: string;
	readonly status: TaskStatus;
	readonly priority: TaskPriority;
	readonly dueDate: string | null;
	readonly commentCount: number | undefined;
	readonly updatedAt: string;
}

export interface MyAssignedTasksQueryOptions {
	readonly currentUserId: string;
	readonly status?: TaskStatusFilter;
	readonly priority?: TaskPriorityFilter;
	readonly search?: string;
	readonly sortBy?: MyTasksSortField;
	readonly sortOrder?: "asc" | "desc";
}

export function buildWorkspaceProjectStatusCountsQuery(q: InitialQueryBuilder) {
	return q
		.from({ project: projectsCollection })
		.groupBy(({ project }) => project.status)
		.select(({ project }) => ({
			status: project.status,
			total: count(project.id),
		}));
}

export function buildWorkspaceAssignedTaskStatusCountsQuery(
	q: InitialQueryBuilder,
	currentUserId: string,
) {
	return q
		.from({ task: tasksCollection })
		.innerJoin({ project: projectsCollection }, ({ task, project }) =>
			eq(task.projectId, project.id),
		)
		.where(({ task }) => eq(task.assigneeId, currentUserId))
		.groupBy(({ task }) => task.status)
		.select(({ task }) => ({
			status: task.status,
			total: count(task.id),
		}));
}

export function computeWorkspaceSummary(
	projectStatusCounts: readonly ProjectStatusCountRow[],
	assignedTaskStatusCounts: readonly TaskStatusCountRow[],
): WorkspaceSummaryDto {
	let activeProjectCount = 0;
	let archivedProjectCount = 0;
	for (const row of projectStatusCounts) {
		if (row.status === "active") {
			activeProjectCount += row.total;
		} else if (row.status === "archived") {
			archivedProjectCount += row.total;
		}
	}

	let assignedOpenTaskCount = 0;
	let assignedDoneTaskCount = 0;
	for (const row of assignedTaskStatusCounts) {
		if (OPEN_TASK_STATUSES.includes(row.status)) {
			assignedOpenTaskCount += row.total;
		} else if (row.status === "done") {
			assignedDoneTaskCount += row.total;
		}
	}

	return {
		activeProjectCount,
		archivedProjectCount,
		assignedOpenTaskCount,
		assignedDoneTaskCount,
	};
}

export function buildWorkspaceActiveProjectsQuery(
	q: InitialQueryBuilder,
	currentUserId: string,
) {
	const memberCounts = q
		.from({ member: projectMembersCollection })
		.groupBy(({ member }) => member.projectId)
		.select(({ member }) => ({
			projectId: member.projectId,
			memberCount: count(member.id),
		}));

	const openTaskCounts = q
		.from({ task: tasksCollection })
		.where(({ task }) => inArray(task.status, OPEN_TASK_STATUSES))
		.groupBy(({ task }) => task.projectId)
		.select(({ task }) => ({
			projectId: task.projectId,
			openTaskCount: count(task.id),
		}));

	const myMemberRoles = q
		.from({ m: projectMembersCollection })
		.innerJoin({ r: projectRolesCollection }, ({ m, r }) => eq(m.roleId, r.id))
		.where(({ m }) => eq(m.userId, currentUserId))
		.select(({ m, r }) => ({
			projectId: m.projectId,
			roleName: r.name,
		}));

	return q
		.from({ project: projectsCollection })
		.leftJoin({ my: myMemberRoles }, ({ project, my }) =>
			eq(project.id, my.projectId),
		)
		.leftJoin({ members: memberCounts }, ({ project, members }) =>
			eq(project.id, members.projectId),
		)
		.leftJoin({ openTasks: openTaskCounts }, ({ project, openTasks }) =>
			eq(project.id, openTasks.projectId),
		)
		.where(({ project }) => eq(project.status, "active"))
		.select(({ project, my, members, openTasks }) => ({
			id: project.id,
			key: project.key,
			name: project.name,
			status: project.status,
			myRoleName: my?.roleName,
			memberCount: members?.memberCount,
			openTaskCount: openTasks?.openTaskCount,
			updatedAt: project.updatedAt,
		}))
		.orderBy(({ project }) => project.updatedAt, "desc")
		.orderBy(({ project }) => project.key, "asc")
		.limit(5);
}

export function mapWorkspaceActiveProjectRow(
	row: WorkspaceActiveProjectQueryRow,
): WorkspaceActiveProjectDto {
	return {
		id: row.id,
		key: row.key,
		name: row.name,
		status: row.status,
		myRoleName: row.myRoleName ?? null,
		openTaskCount: row.openTaskCount ?? 0,
		memberCount: row.memberCount ?? 0,
		updatedAt: row.updatedAt,
	};
}

export function buildMyAssignedTasksQuery(
	q: InitialQueryBuilder,
	options: MyAssignedTasksQueryOptions,
) {
	const commentCounts = q
		.from({ comment: taskCommentsCollection })
		.groupBy(({ comment }) => comment.taskId)
		.select(({ comment }) => ({
			taskId: comment.taskId,
			commentCount: count(comment.id),
		}));

	let query = q
		.from({ task: tasksCollection })
		.innerJoin({ project: projectsCollection }, ({ task, project }) =>
			eq(task.projectId, project.id),
		)
		.leftJoin({ comments: commentCounts }, ({ task, comments }) =>
			eq(task.id, comments.taskId),
		)
		.where(({ task }) => eq(task.assigneeId, options.currentUserId));

	if (options.status && options.status !== "all") {
		const targetStatus = options.status;
		query = query.where(({ task }) => eq(task.status, targetStatus));
	}

	if (options.priority && options.priority !== "all") {
		const targetPriority = options.priority;
		query = query.where(({ task }) => eq(task.priority, targetPriority));
	}

	const trimmedSearch = options.search?.trim() ?? "";
	if (trimmedSearch) {
		const pattern = `%${trimmedSearch}%`;
		query = query.where(({ task, project }) =>
			or(
				ilike(task.code, pattern),
				ilike(task.title, pattern),
				ilike(project.key, pattern),
				ilike(project.name, pattern),
			),
		);
	}

	const sortBy = options.sortBy ?? "updatedAt";
	const sortOrder = options.sortOrder ?? "desc";

	const projected = query.select(({ task, project, comments }) => ({
		id: task.id,
		projectId: task.projectId,
		projectKey: project.key,
		projectName: project.name,
		code: task.code,
		title: task.title,
		status: task.status,
		priority: task.priority,
		dueDate: task.dueDate,
		commentCount: comments?.commentCount,
		updatedAt: task.updatedAt,
	}));

	if (sortBy === "projectKey") {
		return projected
			.orderBy(({ project }) => project.key, sortOrder)
			.orderBy(({ task }) => task.id, "asc");
	}

	if (sortBy === "dueDate") {
		return projected
			.orderBy(({ task }) => task.dueDate, {
				direction: sortOrder,
				nulls: "last",
			})
			.orderBy(({ task }) => task.id, "asc");
	}

	return projected
		.orderBy(({ task }) => task[sortBy], sortOrder)
		.orderBy(({ task }) => task.id, "asc");
}

export function mapMyAssignedTaskRow(
	row: MyAssignedTaskQueryRow,
): MyAssignedTaskItemDto {
	return {
		id: row.id,
		projectId: row.projectId,
		projectKey: row.projectKey,
		projectName: row.projectName,
		code: row.code,
		title: row.title,
		status: row.status,
		priority: row.priority,
		dueDate: row.dueDate,
		commentCount: row.commentCount ?? 0,
		updatedAt: row.updatedAt,
	};
}

export function useIsMyTasksSyncing(): boolean {
	const isTasksFetching = useIsFetching({ queryKey: tasksKeys.syncList() }) > 0;
	const isProjectsFetching =
		useIsFetching({ queryKey: projectsKeys.syncList() }) > 0;
	return isTasksFetching || isProjectsFetching;
}
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบว่าไฟล์ Cache ใหม่ทั้ง 4 ไฟล์ผ่านการตรวจมาตรฐานครบทุกด่านโดยไม่กระทบหน้าจอเดิม:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านเรียบร้อย ให้บันทึก Commit ประจำ Step นี้:

```bash
git add src/client/caches/activity/keys.ts \
  src/client/caches/activity/collections/activity-logs.collection.ts \
  src/client/caches/activity/queries/activity-live.queries.ts \
  src/client/caches/workspace/queries/workspace-live.queries.ts
git commit -m "tanstack-db.milestone-6.frontend.step-1: Add on-demand activity collection and workspace live queries"
```

---

**ขั้นตอนถัดไป:** [Milestone 6 — Frontend Step 2: Refactor Workspace & Activity Hooks, SSR Preload, Legacy Cleanup & Final Verification](./milestone-6.frontend.step-2.md)
