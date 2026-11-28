# Milestone 4 — Frontend Step 2: Cross-Collection Task Live Queries, Hooks Refactor & Route Loaders

ใน Step สุดท้ายของ Milestone 4 เราจะเชื่อม **`tasksCollection`** และ **`taskCommentsCollection`** เข้ากับ Shared Query Builders (`task-live.queries.ts`), Context, Feature Hooks ทั้งหมดใน `src/client/features/tasks/` และ Route Loaders `/projects/$projectId/tasks` พร้อมทั้งถอดไฟล์ Query/Mutate เดิมรวมถึง `project-members.query.ts` จาก Milestone 3 ออกได้ทั้งหมดโดย **ไม่ต้องแก้ไข Zero-Props Components (`.tsx`) แม้แต่ไฟล์เดียว**

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ที่สร้าง แก้ไข และลบใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/caches/tasks/queries/task-live.queries.ts` | สร้างใหม่ | `buildTaskSummaryQuery` (Join `tasks` + `projectDirectoryUsers` x2 + `taskComments` + `count`), `mapTaskSummaryToListItem`, `buildTaskCommentsQuery`, `useIsTasksSyncing` |
| 2 | `src/client/features/tasks/contexts/tasks-list.context.tsx` | แก้ไข | รวม `searchInput` เข้ากับ URL Search Param (200ms Debounce sync) เพื่อกรองตารางงานแบบ 0ms |
| 3 | `src/client/features/tasks/hooks/use-tasks-table.ts` | แก้ไข | Query จาก `buildTaskSummaryQuery` พร้อม Filter (`status`, `priority`, `isNull(assigneeId)`, `or(ilike(...))`), `nulls: "last"` บน `dueDate` และ Slice Pagination |
| 4 | `src/client/features/tasks/hooks/use-tasks-toolbar.ts` | แก้ไข | ใช้ `useLiveQuery` กับ `buildProjectMembersByProjectQuery` และติดตาม Sync ด้วย `useIsTasksSyncing()` |
| 5 | `src/client/features/tasks/hooks/use-create-task-form.ts` | แก้ไข | เปลี่ยนมาใช้ `useCreateTaskAction()` และรายชื่อผู้รับผิดชอบจาก `projectMembersCollection` |
| 6 | `src/client/features/tasks/hooks/use-task-detail.ts` | แก้ไข | ใช้ `buildTaskSummaryQuery` + `getAllowedTaskTransitions(status)` คำนวณปุ่ม FSM แบบ 0ms |
| 7 | `src/client/features/tasks/hooks/use-task-status-actions.ts` | แก้ไข | เปลี่ยนมาใช้ `useTransitionTaskStatusAction()` และ Track `pendingStatus` |
| 8 | `src/client/features/tasks/hooks/use-task-edit-form.ts` | แก้ไข | ใช้ `tasksCollection.update(...)` + `normalizeTaskDueDate` + `tx.when("settled")` |
| 9 | `src/client/features/tasks/hooks/use-task-assignee-form.ts` | แก้ไข | ใช้ `useAssignTaskAction()` และรายชื่อสมาชิกจาก `buildProjectMembersByProjectQuery` |
| 10 | `src/client/features/tasks/hooks/use-task-delete-dialog.ts` | แก้ไข | ใช้ `tasksCollection.delete(id, { optimistic: false })` ป้องกัน Header กะพริบก่อน Redirect |
| 11 | `src/client/features/tasks/hooks/use-task-comments.ts` | แก้ไข | Query ความคิดเห็นจาก `buildTaskCommentsQuery`, `insert`/`delete` บน `taskCommentsCollection` |
| 12 | `src/client/features/tasks/hooks/use-task-activity.ts` | แก้ไข | ดึงประวัติกิจกรรมชั่วคราวจาก `projectActivityQueryOptions` กรองด้วย `taskId` *(ก่อนย้ายไป On-Demand ใน Milestone 6)* |
| 13 | `src/routes/_auth/projects/$projectId/tasks/index.tsx` | แก้ไข | Preload `tasks`, `taskComments`, `projectMembers`, `projectDirectoryUsers` |
| 14 | `src/routes/_auth/projects/$projectId/tasks/$taskId.tsx` | แก้ไข | Preload Collections + `projectActivityQueryOptions` และตรวจ `!task || task.projectId !== params.projectId` |
| 15 | ไฟล์ Query/Mutate เดิมใน `caches/tasks/` & `project-members.query.ts` (10 ไฟล์) | ลบทิ้ง | ถอดไฟล์ TanStack Query เดิมที่ไม่มีผู้ใช้งานเหลือแล้ว *(คง `project-activity.query.ts` ไว้ถึง Milestone 6)* |

### แผนภาพ Cross-Collection Task Joins & Reactive Views

```mermaid
flowchart TD
    subgraph Routes["Task Routes (SSR Preload + Guard)"]
        R_LIST["/projects/$projectId/tasks\npreload(tasks, comments, members, users)"]
        R_DET["/projects/$projectId/tasks/$taskId\npreload + cross-project guard"]
    end

    subgraph SharedQueries["task-live.queries.ts & project-live.queries.ts"]
        Q_TASK["buildTaskSummaryQuery\nleftJoin assignee & reporter & comments + count()"]
        Q_CMT["buildTaskCommentsQuery\nleftJoin author"]
        Q_MEM["buildProjectMembersByProjectQuery (M3)"]
    end

    subgraph Hooks["Feature Hooks (0ms UI Updates)"]
        H_TBL["useTasksTable\n0ms filter / isNull / dueDate nulls:last"]
        H_DET["useTaskDetail + Status / Edit / Assign / Delete"]
        H_CMT["useTaskComments\nOptimistic insert/delete -> auto commentCount"]
    end

    subgraph ZeroPropsUI["Zero-Props UI Components (Unchanged)"]
        UI_TBL["TasksToolbar / TasksTable / CreateTaskDialog"]
        UI_DET["TaskSummaryHeader / StatusActions / Edit / Assignee / Comments"]
    end

    R_LIST --> H_TBL --> UI_TBL
    R_DET --> H_DET & H_CMT --> UI_DET
    Q_TASK --> H_TBL & H_DET
    Q_CMT --> H_CMT
    Q_MEM --> H_TBL & H_DET
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 Dual `leftJoin` บน Reference Collection เดียวกันและ Safety Fallback

ใน `buildTaskSummaryQuery` เรา Join **`projectDirectoryUsersCollection`** สองครั้งภายใต้ Alias ต่างกัน (`assignee` และ `reporter`) พร้อม Join **`taskCommentsCollection`** เพื่อคำนวณ `count(comment?.id)`:
- เหตุที่ใช้ `leftJoin` กับ **`reporter`** (แทน Inner `join`) เพื่อรับประกันว่าแถวงานจะไม่หายไปจากหน้าจอหาก Collection ผู้ใช้กำลัง Refetch หรือผู้รายงานเคยถูกลบข้อมูลในกรณี Edge Case โดย `mapTaskSummaryToListItem` จะ Map Fallback กลับเป็น `{ id: row.reporterId, name: "Unknown User", email: "" }` อย่างปลอดภัย
- การสร้าง `buildTaskSummaryQuery` และ `mapTaskSummaryToListItem` ร่วมกันระหว่าง `useTasksTable` และ `useTaskDetail` ช่วยลดการคัดลอก Logic Join/Aggregate ซ้ำซ้อน (DRY)

### 2.2 การกรอง `isNull(task.assigneeId)` และ Sort `dueDate` แบบ `{ nulls: "last" }`

1. **`isNull(task.assigneeId)`**: เมื่อผู้ใช้เลือก Filter `"ยังไม่มอบหมาย (Unassigned)"` ใน Toolbar (`search.assigneeFilter === "unassigned"`) ใช้ Operator `isNull` ของ TanStack DB แทนการเทียบ `eq(..., null)` ซึ่งทำงานสอดคล้องกับ Null Semantics
2. **`{ direction: sortOrder, nulls: "last" }`**: การเรียงลำดับตาม `dueDate` (เช่น เรียงใกล้ครบกำหนดขึ้นก่อน `asc`) หากไม่ระบุ `nulls: "last"` แถวที่ไม่ได้กำหนดวันส่ง (`null`) อาจสลับขึ้นบนสุดหรือล่างสุดต่างจาก PostgreSQL `NULLS LAST` การระบุ `orderBy(..., { direction: sortOrder, nulls: "last" })` พร้อม Tie-breaker `.orderBy(({ task }) => task.id, "asc")` ช่วยให้ลำดับแถว Deterministic เสมอทั้งการเรียงขึ้นและลง

### 2.3 สะพานเชื่อม `useTaskActivity` สู่ Milestone 6 และ Route Cross-Project Guard

- เนื่องจาก `taskDetailQueryOptions` ถูกถอดออกใน Milestone 4 แต่ `activity_logs` จะย้ายไปใช้ **`syncMode: "on-demand"`** ใน **Milestone 6** เราจึงคง `project-activity.query.ts` ไว้และให้ `useTaskActivity` กรอง Log เฉพาะ `activity.taskId === taskId` (พร้อม Preload ใน `$taskId.tsx` เพื่อให้ SSR แสดงผลครบใน Request แรก)
- ใน `src/routes/_auth/projects/$projectId/tasks/$taskId.tsx` หลัง `tasks.preload()` เสร็จแล้ว เราตรวจสอบ `const task = tasks.get(params.taskId); if (!task || task.projectId !== params.projectId) throw new Error(...)` เพื่อป้องกันการเปิด Task UUID ของโครงการอื่นผ่าน URL ผิดโครงการและยังคงแสดง `TaskRouteErrorScreen` ได้ถูกต้อง

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้าง `src/client/caches/tasks/queries/task-live.queries.ts`

**ไฟล์: `src/client/caches/tasks/queries/task-live.queries.ts`**
```typescript
import type { InitialQueryBuilder } from "@tanstack/db";
import { count, eq, ilike, isNull, or } from "@tanstack/db";
import { useIsFetching } from "@tanstack/react-query";
import { projectDirectoryUsersCollection } from "#/client/caches/projects/collections/project-directory-users.collection";
import type {
	TaskListItemDto,
	TaskPriority,
	TaskPriorityFilter,
	TaskSortField,
	TaskStatus,
	TaskStatusFilter,
} from "#/shared/schemas/task.schema";
import { taskCommentsCollection } from "../collections/task-comments.collection";
import { tasksCollection } from "../collections/tasks.collection";
import { tasksKeys } from "../keys";

export interface TaskSummaryQueryRow {
	readonly id: string;
	readonly projectId: string;
	readonly code: string;
	readonly title: string;
	readonly description: string;
	readonly status: TaskStatus;
	readonly priority: TaskPriority;
	readonly dueDate: string | null;
	readonly createdAt: string;
	readonly updatedAt: string;
	readonly assigneeId: string | undefined;
	readonly assigneeName: string | undefined;
	readonly assigneeEmail: string | undefined;
	readonly reporterId: string;
	readonly joinedReporterId: string | undefined;
	readonly joinedReporterName: string | undefined;
	readonly joinedReporterEmail: string | undefined;
	readonly commentCount: number;
}

export function mapTaskSummaryToListItem(
	row: TaskSummaryQueryRow,
): TaskListItemDto {
	return {
		id: row.id,
		projectId: row.projectId,
		code: row.code,
		title: row.title,
		description: row.description,
		status: row.status,
		priority: row.priority,
		assignee:
			row.assigneeId && row.assigneeName && row.assigneeEmail
				? {
						id: row.assigneeId,
						name: row.assigneeName,
						email: row.assigneeEmail,
					}
				: null,
		reporter: {
			id: row.joinedReporterId ?? row.reporterId,
			name: row.joinedReporterName ?? "Unknown User",
			email: row.joinedReporterEmail ?? "",
		},
		dueDate: row.dueDate,
		commentCount: row.commentCount,
		createdAt: row.createdAt,
		updatedAt: row.updatedAt,
	};
}

export interface TaskSummaryQueryOptions {
	readonly projectId: string;
	readonly taskId?: string;
	readonly status?: TaskStatusFilter;
	readonly priority?: TaskPriorityFilter;
	readonly assigneeFilter?: string;
	readonly search?: string;
	readonly sortBy?: TaskSortField;
	readonly sortOrder?: "asc" | "desc";
}

export function buildTaskSummaryQuery(
	q: InitialQueryBuilder,
	options: TaskSummaryQueryOptions,
) {
	let query = q
		.from({ task: tasksCollection })
		.leftJoin(
			{ assignee: projectDirectoryUsersCollection },
			({ task, assignee }) => eq(task.assigneeId, assignee.id),
		)
		.leftJoin(
			{ reporter: projectDirectoryUsersCollection },
			({ task, reporter }) => eq(task.reporterId, reporter.id),
		)
		.leftJoin({ comment: taskCommentsCollection }, ({ task, comment }) =>
			eq(task.id, comment.taskId),
		)
		.where(({ task }) => eq(task.projectId, options.projectId));

	if (options.taskId) {
		const targetTaskId = options.taskId;
		query = query.where(({ task }) => eq(task.id, targetTaskId));
	}

	if (options.status && options.status !== "all") {
		const targetStatus = options.status;
		query = query.where(({ task }) => eq(task.status, targetStatus));
	}

	if (options.priority && options.priority !== "all") {
		const targetPriority = options.priority;
		query = query.where(({ task }) => eq(task.priority, targetPriority));
	}

	if (options.assigneeFilter === "unassigned") {
		query = query.where(({ task }) => isNull(task.assigneeId));
	} else if (options.assigneeFilter && options.assigneeFilter !== "all") {
		const targetAssigneeId = options.assigneeFilter;
		query = query.where(({ task }) => eq(task.assigneeId, targetAssigneeId));
	}

	const trimmedSearch = options.search?.trim() ?? "";
	if (trimmedSearch) {
		const pattern = `%${trimmedSearch}%`;
		query = query.where(({ task }) =>
			or(
				ilike(task.code, pattern),
				ilike(task.title, pattern),
				ilike(task.description, pattern),
			),
		);
	}

	const sortBy = options.sortBy ?? "updatedAt";
	const sortOrder = options.sortOrder ?? "desc";

	return query
		.groupBy(({ task, assignee, reporter }) => [
			task.id,
			task.projectId,
			task.code,
			task.title,
			task.description,
			task.status,
			task.priority,
			task.assigneeId,
			task.reporterId,
			task.dueDate,
			task.createdAt,
			task.updatedAt,
			assignee?.id,
			assignee?.name,
			assignee?.email,
			reporter?.id,
			reporter?.name,
			reporter?.email,
		])
		.select(({ task, assignee, reporter, comment }) => ({
			id: task.id,
			projectId: task.projectId,
			code: task.code,
			title: task.title,
			description: task.description,
			status: task.status,
			priority: task.priority,
			dueDate: task.dueDate,
			createdAt: task.createdAt,
			updatedAt: task.updatedAt,
			assigneeId: assignee?.id,
			assigneeName: assignee?.name,
			assigneeEmail: assignee?.email,
			reporterId: task.reporterId,
			joinedReporterId: reporter?.id,
			joinedReporterName: reporter?.name,
			joinedReporterEmail: reporter?.email,
			commentCount: count(comment?.id),
		}))
		.orderBy(
			({ task }) => task[sortBy],
			sortBy === "dueDate"
				? { direction: sortOrder, nulls: "last" }
				: sortOrder,
		)
		.orderBy(({ task }) => task.id, "asc");
}

export function buildTaskCommentsQuery(q: InitialQueryBuilder, taskId: string) {
	return q
		.from({ comment: taskCommentsCollection })
		.leftJoin(
			{ author: projectDirectoryUsersCollection },
			({ comment, author }) => eq(comment.authorId, author.id),
		)
		.where(({ comment }) => eq(comment.taskId, taskId))
		.select(({ comment, author }) => ({
			id: comment.id,
			projectId: comment.projectId,
			taskId: comment.taskId,
			authorId: comment.authorId,
			authorName: author?.name,
			authorEmail: author?.email,
			body: comment.body,
			createdAt: comment.createdAt,
			updatedAt: comment.updatedAt,
		}))
		.orderBy(({ comment }) => comment.createdAt, "asc")
		.orderBy(({ comment }) => comment.id, "asc");
}

export function useIsTasksSyncing(): boolean {
	return useIsFetching({ queryKey: tasksKeys.syncList() }) > 0;
}
```

---

### 3.2 อัปเดต `src/client/features/tasks/contexts/tasks-list.context.tsx`

เพิ่มสถานะ `searchInput` ร่วมกับ `useTasksSearch()` (200ms Debounce Sync URL):

**ไฟล์: `src/client/features/tasks/contexts/tasks-list.context.tsx`**
```tsx
import type { ReactNode } from "react";
import { createContext, useContext, useEffect, useState } from "react";
import { useTasksSearch } from "../hooks/use-tasks-search";

interface TasksListContextValue {
	searchInput: string;
	isCreateDialogOpen: boolean;
	setSearchInput: (value: string) => void;
	clearSearch: () => void;
	openCreateDialog: () => void;
	closeCreateDialog: () => void;
}

const TasksListContext = createContext<TasksListContextValue | null>(null);

export function TasksListProvider({ children }: { children: ReactNode }) {
	const { search, updateSearch } = useTasksSearch();
	const [searchInput, setSearchInput] = useState(search.search);
	const [isCreateDialogOpen, setIsCreateDialogOpen] = useState(false);

	useEffect(() => {
		setSearchInput(search.search);
	}, [search.search]);

	useEffect(() => {
		const trimmed = searchInput.trim();
		if (trimmed === search.search) {
			return;
		}

		const timer = setTimeout(() => {
			updateSearch({ search: trimmed, page: 1 });
		}, 200);

		return () => clearTimeout(timer);
	}, [searchInput, search.search, updateSearch]);

	const clearSearch = () => {
		setSearchInput("");
		if (search.search !== "") {
			updateSearch({ search: "", page: 1 });
		}
	};

	const value: TasksListContextValue = {
		searchInput,
		isCreateDialogOpen,
		setSearchInput,
		clearSearch,
		openCreateDialog: () => setIsCreateDialogOpen(true),
		closeCreateDialog: () => setIsCreateDialogOpen(false),
	};

	return (
		<TasksListContext.Provider value={value}>
			{children}
		</TasksListContext.Provider>
	);
}

export function useTasksListContext(): TasksListContextValue {
	const ctx = useContext(TasksListContext);
	if (!ctx) {
		throw new Error(
			"useTasksListContext must be used inside <TasksListProvider>",
		);
	}
	return ctx;
}
```

---

### 3.3 อัปเดต Hooks หน้ารายการงานของโครงการ (`/projects/$projectId/tasks`)

**ไฟล์: `src/client/features/tasks/hooks/use-tasks-table.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import type {
	OnChangeFn,
	PaginationState,
	SortingState,
} from "@tanstack/react-table";
import { functionalUpdate, useTable } from "@tanstack/react-table";
import { useMemo } from "react";
import {
	buildTaskSummaryQuery,
	mapTaskSummaryToListItem,
} from "#/client/caches/tasks/queries/task-live.queries";
import {
	createServerColumnHelper,
	serverTableFeatures,
} from "#/client/shared/components/app-data-table";
import type { TaskListItemDto } from "#/shared/schemas/task.schema";
import { taskSortFieldSchema } from "#/shared/schemas/task.schema";
import { useTasksListContext } from "../contexts/tasks-list.context";
import { useTasksSearch } from "./use-tasks-search";

const taskColumnHelper = createServerColumnHelper<TaskListItemDto>();

const taskTableColumns = taskColumnHelper.columns([
	taskColumnHelper.accessor("code", {
		header: "รหัส",
		enableSorting: true,
	}),
	taskColumnHelper.accessor("title", {
		header: "หัวข้องาน",
		enableSorting: true,
	}),
	taskColumnHelper.accessor("status", {
		header: "สถานะ",
		enableSorting: true,
	}),
	taskColumnHelper.accessor("priority", {
		header: "ความสำคัญ",
		enableSorting: true,
	}),
	taskColumnHelper.accessor("assignee", {
		header: "ผู้รับผิดชอบ",
		enableSorting: false,
	}),
	taskColumnHelper.accessor("dueDate", {
		header: "วันครบกำหนด",
		enableSorting: true,
	}),
	taskColumnHelper.accessor("commentCount", {
		header: "ความคิดเห็น",
		enableSorting: false,
	}),
	taskColumnHelper.accessor("updatedAt", {
		header: "อัปเดตล่าสุด",
		enableSorting: true,
	}),
]);

export function useTasksTable() {
	const { projectId, search, updateSearch } = useTasksSearch();
	const { searchInput } = useTasksListContext();

	const { data: matchedRows = [], isLoading } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildTaskSummaryQuery(q, {
				projectId,
				status: search.status,
				priority: search.priority,
				assigneeFilter: search.assigneeFilter,
				search: searchInput,
				sortBy: search.sortBy,
				sortOrder: search.sortOrder,
			});
		},
	});

	const items: TaskListItemDto[] = useMemo(
		() => matchedRows.map(mapTaskSummaryToListItem),
		[matchedRows],
	);

	const effectivePage = searchInput.trim() !== search.search ? 1 : search.page;

	const pagedItems = useMemo(() => {
		const start = (effectivePage - 1) * search.pageSize;
		return items.slice(start, start + search.pageSize);
	}, [items, effectivePage, search.pageSize]);

	const pagination: PaginationState = useMemo(
		() => ({
			pageIndex: Math.max(0, effectivePage - 1),
			pageSize: search.pageSize,
		}),
		[effectivePage, search.pageSize],
	);

	const sorting: SortingState = useMemo(
		() => [
			{
				id: search.sortBy,
				desc: search.sortOrder === "desc",
			},
		],
		[search.sortBy, search.sortOrder],
	);

	const onPaginationChange: OnChangeFn<PaginationState> = (updater) => {
		const next = functionalUpdate(updater, pagination);
		const isPageSizeChanged = next.pageSize !== pagination.pageSize;

		updateSearch({
			page: isPageSizeChanged ? 1 : next.pageIndex + 1,
			pageSize: next.pageSize,
		});
	};

	const onSortingChange: OnChangeFn<SortingState> = (updater) => {
		const next = functionalUpdate(updater, sorting);
		const firstSort = next[0];

		if (!firstSort) {
			updateSearch({
				sortBy: "updatedAt",
				sortOrder: "desc",
				page: 1,
			});
			return;
		}

		const parsedField = taskSortFieldSchema.safeParse(firstSort.id);
		if (!parsedField.success) {
			return;
		}

		updateSearch({
			sortBy: parsedField.data,
			sortOrder: firstSort.desc ? "desc" : "asc",
			page: 1,
		});
	};

	const table = useTable({
		features: serverTableFeatures,
		columns: taskTableColumns,
		data: pagedItems,
		rowCount: items.length,
		manualPagination: true,
		manualSorting: true,
		state: {
			pagination,
			sorting,
		},
		onPaginationChange,
		onSortingChange,
		getRowId: (row) => row.id,
	});

	return {
		table,
		columnCount: taskTableColumns.length,
		isPending: isLoading,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-tasks-toolbar.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo } from "react";
import { buildProjectMembersByProjectQuery } from "#/client/caches/projects/queries/project-live.queries";
import { useIsTasksSyncing } from "#/client/caches/tasks/queries/task-live.queries";
import { useProjectDetail } from "#/client/features/projects/hooks/use-project-detail";
import {
	TASK_PRIORITY_FILTER_OPTIONS,
	TASK_STATUS_FILTER_OPTIONS,
} from "#/client/shared/helpers/task-display";
import {
	taskPriorityFilterSchema,
	taskStatusFilterSchema,
} from "#/shared/schemas/task.schema";
import { useTasksListContext } from "../contexts/tasks-list.context";
import { useTasksSearch } from "./use-tasks-search";

export function useTasksToolbar() {
	const { projectId, search, updateSearch } = useTasksSearch();
	const { isArchived, can } = useProjectDetail();
	const { searchInput, setSearchInput, clearSearch, openCreateDialog } =
		useTasksListContext();
	const isFetching = useIsTasksSyncing();

	const { data: members = [] } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildProjectMembersByProjectQuery(q, projectId);
		},
	});

	const assigneeFilterOptions = useMemo(() => {
		const memberOptions = members.map((member) => ({
			label: member.userName,
			value: member.userId,
		}));

		return [
			{ label: "ผู้รับผิดชอบทั้งหมด", value: "all" },
			{ label: "ยังไม่มอบหมาย (Unassigned)", value: "unassigned" },
			...memberOptions,
		];
	}, [members]);

	const canCreateTask = can("task:create") && !isArchived;

	const hasActiveFilters =
		searchInput.trim() !== "" ||
		search.status !== "all" ||
		search.priority !== "all" ||
		search.assigneeFilter !== "all";

	const handleStatusChange = (nextValue: string | null) => {
		const parsed = taskStatusFilterSchema.safeParse(nextValue);
		if (!parsed.success || parsed.data === search.status) {
			return;
		}
		updateSearch({ status: parsed.data, page: 1 });
	};

	const handlePriorityChange = (nextValue: string | null) => {
		const parsed = taskPriorityFilterSchema.safeParse(nextValue);
		if (!parsed.success || parsed.data === search.priority) {
			return;
		}
		updateSearch({ priority: parsed.data, page: 1 });
	};

	const handleAssigneeFilterChange = (nextValue: string | null) => {
		if (!nextValue || nextValue === search.assigneeFilter) {
			return;
		}
		updateSearch({ assigneeFilter: nextValue, page: 1 });
	};

	const handleResetFilters = () => {
		setSearchInput("");
		updateSearch({
			search: "",
			status: "all",
			priority: "all",
			assigneeFilter: "all",
			page: 1,
		});
	};

	return {
		searchInput,
		status: search.status,
		priority: search.priority,
		assigneeFilter: search.assigneeFilter,
		statusOptions: TASK_STATUS_FILTER_OPTIONS,
		priorityOptions: TASK_PRIORITY_FILTER_OPTIONS,
		assigneeFilterOptions,
		hasActiveFilters,
		isFetching,
		isArchived,
		canCreateTask,
		setSearchInput,
		handleClearSearch: clearSearch,
		handleStatusChange,
		handlePriorityChange,
		handleAssigneeFilterChange,
		handleResetFilters,
		openCreateDialog,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-create-task-form.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo } from "react";
import { z } from "zod";
import { buildProjectMembersByProjectQuery } from "#/client/caches/projects/queries/project-live.queries";
import { useCreateTaskAction } from "#/client/caches/tasks/actions/create-task.action";
import { useProjectDetail } from "#/client/features/projects/hooks/use-project-detail";
import { useAppForm } from "#/client/shared/components/app-form";
import type { TaskPriority } from "#/shared/schemas/task.schema";
import {
	taskDescriptionSchema,
	taskDueDateInputSchema,
	taskPrioritySchema,
	taskTitleSchema,
} from "#/shared/schemas/task.schema";
import { useTasksListContext } from "../contexts/tasks-list.context";
import {
	TASK_PRIORITY_OPTIONS,
	UNASSIGNED_ASSIGNEE_VALUE,
} from "../models/task-ui";

const createTaskFormSchema = z.object({
	title: taskTitleSchema,
	description: taskDescriptionSchema,
	priority: taskPrioritySchema,
	assigneeId: z.string(),
	dueDate: taskDueDateInputSchema,
});

export function useCreateTaskForm() {
	const { projectId, can } = useProjectDetail();
	const { isCreateDialogOpen, closeCreateDialog } = useTasksListContext();
	const createTask = useCreateTaskAction();

	const canAssignTask = can("task:assign");

	const { data: members = [] } = useLiveQuery({
		query: (q) => {
			if (!projectId || !canAssignTask) {
				return undefined;
			}
			return buildProjectMembersByProjectQuery(q, projectId);
		},
	});

	const assigneeOptions = useMemo(() => {
		const memberOptions = members.map((member) => ({
			label: `${member.userName} (${member.roleName})`,
			value: member.userId,
		}));

		return [
			{
				label: "ยังไม่ระบุผู้รับผิดชอบ (Unassigned)",
				value: UNASSIGNED_ASSIGNEE_VALUE,
			},
			...memberOptions,
		];
	}, [members]);

	const form = useAppForm({
		defaultValues: {
			title: "",
			description: "",
			priority: "medium" as TaskPriority,
			assigneeId: UNASSIGNED_ASSIGNEE_VALUE,
			dueDate: "",
		},
		validators: {
			onBlur: createTaskFormSchema,
			onSubmit: createTaskFormSchema,
		},
		onSubmit: async ({ value }) => {
			if (!projectId) {
				return;
			}
			const assigneeId =
				!canAssignTask ||
				value.assigneeId === UNASSIGNED_ASSIGNEE_VALUE ||
				value.assigneeId.trim() === ""
					? null
					: value.assigneeId;
			const dueDate = value.dueDate.trim() === "" ? null : value.dueDate.trim();

			try {
				await createTask({
					projectId,
					title: value.title,
					description: value.description,
					priority: value.priority,
					assigneeId,
					dueDate,
				});
				form.reset();
				closeCreateDialog();
			} catch {
				// Error toast is centrally handled in client/caches/
				return;
			}
		},
	});

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			form.reset();
			closeCreateDialog();
		}
	};

	return {
		isOpen: isCreateDialogOpen,
		canAssignTask,
		priorityOptions: TASK_PRIORITY_OPTIONS,
		assigneeOptions,
		handleOpenChange,
		form,
	};
}
```

---

### 3.4 อัปเดต Hooks หน้ารายละเอียดงาน FSM ความคิดเห็น และกิจกรรม (`/projects/$projectId/tasks/$taskId`)

**ไฟล์: `src/client/features/tasks/hooks/use-task-detail.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo } from "react";
import {
	buildTaskSummaryQuery,
	mapTaskSummaryToListItem,
} from "#/client/caches/tasks/queries/task-live.queries";
import { useSession } from "#/client/features/auth/hooks/use-session";
import { useProjectDetail } from "#/client/features/projects/hooks/use-project-detail";
import type { TaskListItemDto, TaskStatus } from "#/shared/schemas/task.schema";
import { getAllowedTaskTransitions } from "#/shared/schemas/task.schema";
import { useTaskId } from "./use-task-id";

export interface TaskDetailView extends TaskListItemDto {
	readonly allowedTransitions: TaskStatus[];
}

export function useTaskDetail() {
	const { session } = useSession();
	const { projectId, isArchived, can } = useProjectDetail();
	const taskId = useTaskId();

	const { data: taskRows = [], isLoading } = useLiveQuery({
		query: (q) => {
			if (!projectId || !taskId) {
				return undefined;
			}
			return buildTaskSummaryQuery(q, {
				projectId,
				taskId,
			});
		},
	});

	const taskRow = taskRows[0] ?? null;

	const task: TaskDetailView | null = useMemo(() => {
		if (!taskRow) {
			return null;
		}
		const baseItem = mapTaskSummaryToListItem(taskRow);
		return {
			...baseItem,
			allowedTransitions: getAllowedTaskTransitions(baseItem.status),
		};
	}, [taskRow]);

	return {
		projectId,
		taskId,
		task,
		isPending: isLoading,
		isArchived,
		currentUserId: session?.user.id ?? "",
		canUpdateTask: can("task:update"),
		canAssignTask: can("task:assign"),
		canDeleteTask: can("task:delete"),
		canCreateComment: can("comment:create"),
		canDeleteAnyComment: can("comment:delete_any"),
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-status-actions.ts`**
```typescript
import { useState } from "react";
import { useTransitionTaskStatusAction } from "#/client/caches/tasks/actions/transition-task-status.action";
import type { TaskStatus } from "#/shared/schemas/task.schema";
import { useTaskDetail } from "./use-task-detail";

export function useTaskStatusActions() {
	const { projectId, task, isArchived, canUpdateTask } = useTaskDetail();
	const transitionTaskStatus = useTransitionTaskStatusAction();
	const [pendingStatus, setPendingStatus] = useState<TaskStatus | null>(null);

	const handleTransition = async (nextStatus: TaskStatus) => {
		if (!task || !projectId) {
			return;
		}
		setPendingStatus(nextStatus);
		try {
			await transitionTaskStatus({
				projectId,
				taskId: task.id,
				status: nextStatus,
			});
		} catch {
			// Error toast and FSM rollback are handled in client/caches/
			return;
		} finally {
			setPendingStatus(null);
		}
	};

	return {
		currentStatus: task?.status ?? null,
		allowedTransitions: task?.allowedTransitions ?? [],
		canUpdateTask,
		isArchived,
		isTransitioning: pendingStatus !== null,
		pendingStatus,
		handleTransition,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-edit-form.ts`**
```typescript
import { useEffect } from "react";
import { z } from "zod";
import { tasksCollection } from "#/client/caches/tasks/collections/tasks.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useAppForm } from "#/client/shared/components/app-form";
import type { TaskPriority } from "#/shared/schemas/task.schema";
import {
	normalizeTaskDueDate,
	taskDescriptionSchema,
	taskDueDateInputSchema,
	taskPrioritySchema,
	taskTitleSchema,
} from "#/shared/schemas/task.schema";
import { TASK_PRIORITY_OPTIONS, toDateInputValue } from "../models/task-ui";
import { useTaskDetail } from "./use-task-detail";

const editTaskFormSchema = z.object({
	title: taskTitleSchema,
	description: taskDescriptionSchema,
	priority: taskPrioritySchema,
	dueDate: taskDueDateInputSchema,
});

export function useTaskEditForm() {
	const dbClient = useAppDb();
	const { projectId, task, isArchived, canUpdateTask } = useTaskDetail();

	const form = useAppForm({
		defaultValues: {
			title: task?.title ?? "",
			description: task?.description ?? "",
			priority: (task?.priority ?? "medium") as TaskPriority,
			dueDate: toDateInputValue(task?.dueDate ?? null),
		},
		validators: {
			onBlur: editTaskFormSchema,
			onSubmit: editTaskFormSchema,
		},
		onSubmit: async ({ value }) => {
			if (!projectId || !task) {
				return;
			}
			const nextDueDate = normalizeTaskDueDate(value.dueDate);
			try {
				const tasks = dbClient.collection(tasksCollection);
				const tx = tasks.update(task.id, (draft) => {
					draft.title = value.title.trim();
					draft.description = value.description.trim();
					draft.priority = value.priority;
					draft.dueDate = nextDueDate;
					draft.updatedAt = new Date().toISOString();
				});
				await tx.when("settled");
			} catch {
				// Error toast and rollback are handled in client/caches/
				return;
			}
		},
	});

	useEffect(() => {
		if (!task) {
			return;
		}
		form.reset({
			title: task.title,
			description: task.description,
			priority: task.priority,
			dueDate: toDateInputValue(task.dueDate),
		});
	}, [task, form]);

	return {
		task,
		canUpdateTask,
		isArchived,
		priorityOptions: TASK_PRIORITY_OPTIONS,
		form,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-assignee-form.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useEffect, useMemo } from "react";
import { z } from "zod";
import { buildProjectMembersByProjectQuery } from "#/client/caches/projects/queries/project-live.queries";
import { useAssignTaskAction } from "#/client/caches/tasks/actions/assign-task.action";
import { useAppForm } from "#/client/shared/components/app-form";
import { UNASSIGNED_ASSIGNEE_VALUE } from "../models/task-ui";
import { useTaskDetail } from "./use-task-detail";

const assignTaskFormSchema = z.object({
	assigneeId: z.string().min(1),
});

export function useTaskAssigneeForm() {
	const { projectId, task, isArchived, canAssignTask } = useTaskDetail();
	const assignTask = useAssignTaskAction();

	const { data: members = [] } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildProjectMembersByProjectQuery(q, projectId);
		},
	});

	const assigneeOptions = useMemo(() => {
		const memberOptions = members.map((member) => ({
			label: `${member.userName} (${member.roleName})`,
			value: member.userId,
		}));

		return [
			{
				label: "ยังไม่ระบุผู้รับผิดชอบ (Unassigned)",
				value: UNASSIGNED_ASSIGNEE_VALUE,
			},
			...memberOptions,
		];
	}, [members]);

	const form = useAppForm({
		defaultValues: {
			assigneeId: task?.assignee?.id ?? UNASSIGNED_ASSIGNEE_VALUE,
		},
		validators: {
			onSubmit: assignTaskFormSchema,
		},
		onSubmit: async ({ value }) => {
			if (!projectId || !task) {
				return;
			}
			const nextAssigneeId =
				value.assigneeId === UNASSIGNED_ASSIGNEE_VALUE
					? null
					: value.assigneeId;

			try {
				await assignTask({
					projectId,
					taskId: task.id,
					assigneeId: nextAssigneeId,
				});
			} catch {
				// Error toast and rollback are handled in client/caches/
				return;
			}
		},
	});

	useEffect(() => {
		if (!task) {
			return;
		}
		form.reset({
			assigneeId: task.assignee?.id ?? UNASSIGNED_ASSIGNEE_VALUE,
		});
	}, [task, form]);

	return {
		task,
		canAssignTask,
		isArchived,
		assigneeOptions,
		form,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-delete-dialog.ts`**
```typescript
import { useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { tasksCollection } from "#/client/caches/tasks/collections/tasks.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useTaskDetailContext } from "../contexts/task-detail.context";
import { useTaskDetail } from "./use-task-detail";

export function useTaskDeleteDialog() {
	const dbClient = useAppDb();
	const navigate = useNavigate();
	const { projectId, task } = useTaskDetail();
	const { isDeleteDialogOpen, closeDeleteDialog } = useTaskDetailContext();
	const [isDeleting, setIsDeleting] = useState(false);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeDeleteDialog();
		}
	};

	const handleConfirmDelete = async () => {
		if (!projectId || !task) {
			return;
		}
		setIsDeleting(true);
		try {
			const tasks = dbClient.collection(tasksCollection);
			const tx = tasks.delete(task.id, { optimistic: false });
			await tx.when("settled");
			closeDeleteDialog();
			await navigate({
				to: "/projects/$projectId/tasks",
				params: { projectId },
			});
		} catch {
			// Error toast is centrally handled in client/caches/
			return;
		} finally {
			setIsDeleting(false);
		}
	};

	return {
		task,
		isOpen: isDeleteDialogOpen,
		isDeleting,
		handleOpenChange,
		handleConfirmDelete,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-comments.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo, useState } from "react";
import { z } from "zod";
import { taskCommentsCollection } from "#/client/caches/tasks/collections/task-comments.collection";
import { buildTaskCommentsQuery } from "#/client/caches/tasks/queries/task-live.queries";
import { useAppDb } from "#/client/caches/use-app-db";
import { useAppForm } from "#/client/shared/components/app-form";
import { taskCommentBodySchema } from "#/shared/schemas/task.schema";
import { useTaskDetail } from "./use-task-detail";

const addCommentFormSchema = z.object({
	body: taskCommentBodySchema,
});

export function useTaskComments() {
	const dbClient = useAppDb();
	const {
		projectId,
		task,
		isArchived,
		currentUserId,
		canCreateComment,
		canDeleteAnyComment,
	} = useTaskDetail();
	const [deletingCommentId, setDeletingCommentId] = useState<string | null>(
		null,
	);

	const { data: commentRows = [] } = useLiveQuery({
		query: (q) => {
			if (!task?.id) {
				return undefined;
			}
			return buildTaskCommentsQuery(q, task.id);
		},
	});

	const form = useAppForm({
		defaultValues: {
			body: "",
		},
		validators: {
			onSubmit: addCommentFormSchema,
		},
		onSubmit: async ({ value }) => {
			if (!projectId || !task || !currentUserId) {
				return;
			}
			const now = new Date().toISOString();
			try {
				const comments = dbClient.collection(taskCommentsCollection);
				const tx = comments.insert({
					id: crypto.randomUUID(),
					projectId,
					taskId: task.id,
					authorId: currentUserId,
					body: value.body.trim(),
					createdAt: now,
					updatedAt: now,
				});
				await tx.when("settled");
				form.reset();
			} catch {
				// Error toast and rollback are handled in client/caches/
				return;
			}
		},
	});

	const comments = useMemo(
		() =>
			commentRows.map((comment) => ({
				id: comment.id,
				authorName: comment.authorName ?? "Unknown User",
				authorEmail: comment.authorEmail ?? "",
				body: comment.body,
				createdAtLabel: new Date(comment.createdAt).toLocaleString(),
				canDelete:
					!isArchived &&
					(comment.authorId === currentUserId || canDeleteAnyComment),
			})),
		[commentRows, currentUserId, canDeleteAnyComment, isArchived],
	);

	const handleDeleteComment = async (commentId: string) => {
		if (!projectId || !task) {
			return;
		}
		setDeletingCommentId(commentId);
		try {
			const commentsCol = dbClient.collection(taskCommentsCollection);
			const tx = commentsCol.delete(commentId);
			await tx.when("settled");
		} catch {
			// Error toast and rollback are handled in client/caches/
			return;
		} finally {
			setDeletingCommentId(null);
		}
	};

	return {
		comments,
		canCreateComment,
		isArchived,
		deletingCommentId,
		handleDeleteComment,
		form,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-activity.ts`**
```typescript
import { useQuery } from "@tanstack/react-query";
import { useMemo } from "react";
import { projectActivityQueryOptions } from "#/client/caches/projects/queries/project-activity.query";
import { formatActivityLogItem } from "#/client/shared/helpers/activity-formatter";
import { useTaskDetail } from "./use-task-detail";

export function useTaskActivity() {
	const { projectId, taskId } = useTaskDetail();
	const { data: projectActivities = [], isPending } = useQuery({
		...projectActivityQueryOptions(projectId),
		enabled: Boolean(projectId),
	});

	const items = useMemo(
		() =>
			projectActivities
				.filter((activity) => activity.taskId === taskId)
				.map(formatActivityLogItem),
		[projectActivities, taskId],
	);

	return {
		items,
		isPending,
	};
}
```

*(หมายเหตุ: `use-task-summary.ts`, `use-task-id.ts` และ `use-tasks-search.ts` ทำงานได้ทันทีโดยไม่ต้องแก้ไข)*

---

### 3.5 อัปเดต Route Loaders (`/projects/$projectId/tasks` และ `$taskId`)

**ไฟล์: `src/routes/_auth/projects/$projectId/tasks/index.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { projectDirectoryUsersCollection } from "#/client/caches/projects/collections/project-directory-users.collection";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { taskCommentsCollection } from "#/client/caches/tasks/collections/task-comments.collection";
import { tasksCollection } from "#/client/caches/tasks/collections/tasks.collection";
import { ProjectTasksScreen } from "#/client/features/tasks/screens/project-tasks.screen";
import { tasksSearchSchema } from "#/shared/schemas/task.schema";

export const Route = createFileRoute("/_auth/projects/$projectId/tasks/")({
	validateSearch: tasksSearchSchema,
	loader: async ({ context }) => {
		await Promise.all([
			context.dbClient.collection(tasksCollection).preload(),
			context.dbClient.collection(taskCommentsCollection).preload(),
			context.dbClient.collection(projectMembersCollection).preload(),
			context.dbClient.collection(projectDirectoryUsersCollection).preload(),
		]);
	},
	component: ProjectTasksScreen,
});
```

**ไฟล์: `src/routes/_auth/projects/$projectId/tasks/$taskId.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { projectDirectoryUsersCollection } from "#/client/caches/projects/collections/project-directory-users.collection";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { projectActivityQueryOptions } from "#/client/caches/projects/queries/project-activity.query";
import { taskCommentsCollection } from "#/client/caches/tasks/collections/task-comments.collection";
import { tasksCollection } from "#/client/caches/tasks/collections/tasks.collection";
import { TaskDetailScreen } from "#/client/features/tasks/screens/task-detail.screen";
import { TaskRouteErrorScreen } from "#/client/features/tasks/screens/task-route-error.screen";

export const Route = createFileRoute(
	"/_auth/projects/$projectId/tasks/$taskId",
)({
	loader: async ({ context, params }) => {
		const tasks = context.dbClient.collection(tasksCollection);
		await Promise.all([
			tasks.preload(),
			context.dbClient.collection(taskCommentsCollection).preload(),
			context.dbClient.collection(projectMembersCollection).preload(),
			context.dbClient.collection(projectDirectoryUsersCollection).preload(),
			context.queryClient.query(projectActivityQueryOptions(params.projectId)),
		]);
		const task = tasks.get(params.taskId);
		if (!task || task.projectId !== params.projectId) {
			throw new Error("Task not found or access denied");
		}
	},
	errorComponent: TaskRouteErrorScreen,
	component: TaskDetailScreen,
});
```

---

### 3.6 ลบไฟล์ Query & Mutation เดิมที่ถูกแทนที่แล้ว

เมื่อไม่มีหน้าจอใดเรียกใช้ `tasks` queries/mutations และ `project-members.query.ts` อีกต่อไปแล้ว ให้ลบ 10 ไฟล์ต่อไปนี้ออก *(ยังคง `project-activity.query.ts` ไว้จนกว่าจะถึง Milestone 6)*:

```bash
git rm src/client/caches/projects/queries/project-members.query.ts
git rm src/client/caches/tasks/queries/tasks.query.ts
git rm src/client/caches/tasks/queries/task-detail.query.ts
git rm src/client/caches/tasks/mutates/create-task.mutate.ts
git rm src/client/caches/tasks/mutates/update-task.mutate.ts
git rm src/client/caches/tasks/mutates/transition-task-status.mutate.ts
git rm src/client/caches/tasks/mutates/assign-task.mutate.ts
git rm src/client/caches/tasks/mutates/delete-task.mutate.ts
git rm src/client/caches/tasks/mutates/add-task-comment.mutate.ts
git rm src/client/caches/tasks/mutates/delete-task-comment.mutate.ts
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

รัน Static Checks ทั้งหมดเพื่อยืนยันว่าทั้งระบบผ่าน TypeScript, Biome และ Architecture Audit:

```bash
bun run generate-routes
bun run typecheck
bun run format
bun run check
bun run audit
```

**Checklist ทดสอบบน Browser (`bun run dev`):**
1. เข้า `/projects/$projectId/tasks` — พิมพ์ค้นหา, เลือก Filter `"ยังไม่มอบหมาย"`, หรือเปลี่ยน Sort `วันครบกำหนด` (สังเกตงานที่ไม่มีวันครบกำหนดอยู่ที่ด้านล่างเสมอ และตารางตอบสนอง 0ms โดยไม่ยิง Network)
2. กด **"สร้างงาน"** — งานใหม่ปรากฏบนตารางทันทีพร้อมรหัส `KEY-N` และ `taskCount` ใน `/projects` เพิ่มขึ้น 1 จากนั้น Reconcile กับรหัสจริงของ Server โดยไม่มีแถวซ้ำ
3. เข้า `/projects/$projectId/tasks/$taskId` — กดเปลี่ยนสถานะงาน (เช่น `ต้องทำ` -> `เริ่มดำเนินการ`): ปุ่ม `allowedTransitions` และ Badge เปลี่ยนทันที 0ms (ทดสอบจงใจ Archive โครงการจากอีกแท็บแล้วกดเปลี่ยนสถานะเพื่อดู Auto Rollback + Error Toast)
4. แก้ไขรายละเอียด, เปลี่ยนผู้รับผิดชอบ, และเพิ่ม/ลบความคิดเห็น — ตรวจว่าเมื่อย้อนกลับหน้ารายการ `/tasks` ค่า `ความคิดเห็น` และ `ผู้รับผิดชอบ` อัปเดตตรงกันทันที 0ms
5. ลองเปลี่ยน URL เป็น Task UUID ที่ไม่มีอยู่จริงหรืออยู่คนละโครงการ — ต้องขึ้นหน้า `TaskRouteErrorScreen`
6. กด **"ลบงาน"** — Dialog แสดงสถานะโหลดจน Server ลบเสร็จโดย Header ไม่กะพริบ แล้วพากลับสู่ `/projects/$projectId/tasks`

เมื่อผ่านครบทั้งหมด ให้บันทึก Commit ปิดท้าย **Milestone 4**:

```bash
git add src/client/caches/ src/client/features/tasks/ src/routes/_auth/projects/
git commit -m "tanstack-db.milestone-4.frontend.step-2: Migrate Tasks and Comments to cross-collection live queries"
```
