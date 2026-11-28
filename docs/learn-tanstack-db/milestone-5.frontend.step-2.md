# Milestone 5 — Frontend Step 2: Zero-Props Bulk Action Bar & Table Selection UI

ใน Step สุดท้ายของ Milestone 5 เราจะเชื่อม **`taskSelectionCollection`** และ **`useBatchTasksTransaction`** เข้ากับหน้าหลักรายการงาน (`/projects/$projectId/tasks`) โดย:
1. เพิ่ม Shared Query `buildSelectedTasksQuery` (ใช้ **`.innerJoin()`** กับ `tasksCollection`) เพื่อป้องกัน Stale/Ghost IDs
2. ต่อเติม Optional `renderHeader` ให้ `AppDataTable` แล้วสร้างคอลัมน์ Checkbox ใน `use-tasks-table.ts` และ `tasks-table.tsx` ด้วย **`@base-ui/react` `<Checkbox checked={...} indeterminate={...} />`**
3. สร้าง Hook `use-tasks-bulk-actions.ts` และ Zero-Props Component `tasks-bulk-action-bar.tsx` (1 ไฟล์ต่อ 1 Component, ใช้ `<Card>` ไม่มี Raw `border-*`/`ring-*` ตาม `client.md`) แล้วประกอบเข้า `project-tasks.screen.tsx`

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/caches/tasks/queries/task-live.queries.ts` | ต่อเติม | เพิ่ม `buildSelectedTasksQuery(q, projectId)` ที่ Join `taskSelectionCollection` กับ `tasksCollection` แบบ Inner Join |
| 2 | `src/client/shared/components/app-data-table.tsx` | แก้ไข | เพิ่ม Optional `renderHeader` Prop (ถ้าคืน `undefined`/`null` จะ Fallback ไปแสดงปุ่ม Sort ตามเดิม) |
| 3 | `src/client/features/tasks/models/task-ui.ts` | แก้ไข | เพิ่ม `KEEP_UNCHANGED_VALUE` และ `TASK_BULK_STATUS_OPTIONS` สำหรับ Dropdown แบบกลุ่ม |
| 4 | `src/client/features/tasks/hooks/use-tasks-table.ts` | แก้ไข | ซ่อน/แสดงคอลัมน์ Checkbox ตามสิทธิ์, คำนวณ `isAllPageSelected` / `isSomePageSelected`, และ `toggleTaskSelection` / `togglePageSelection` |
| 5 | `src/client/features/tasks/components/tasks-table.tsx` | แก้ไข | เรนเดอร์ Checkbox ผ่าน `renderHeader` และ `renderCell` โดยยังคงรูปแบบ Pure Zero-Props |
| 6 | `src/client/features/tasks/hooks/use-tasks-bulk-actions.ts` | สร้างใหม่ | จัดการ State และ Validation ของ Bulk Action Bar, อ่านรายชื่อสมาชิกจาก `buildProjectMembersByProjectQuery`, และเรียก `useBatchTasksTransaction` |
| 7 | `src/client/features/tasks/components/tasks-bulk-action-bar.tsx` | สร้างใหม่ | Zero-Props Component แถบคำสั่ง Bulk Update ด้วย `<Card>` และ Base UI `<Select>` |
| 8 | `src/client/features/tasks/screens/project-tasks.screen.tsx` | แก้ไข | ประกอบ `<TasksBulkActionBar />` ระหว่าง `<TasksToolbar />` และ `<TasksTable />` |

### แผนภาพ Reactive Flow ของตาราง Selection และ Bulk Action Bar

```mermaid
flowchart LR
    subgraph TableUI["TasksTable (Zero Props)"]
        HDR_CB["Header Checkbox\nchecked + indeterminate"]
        ROW_CB["Row Checkbox\ntoggleTaskSelection()"]
    end

    subgraph SelectionStore["TanStack DB (LocalOnly + Query)"]
        COL_SEL["taskSelectionCollection\n(localOnlyCollectionOptions)"]
        COL_TASK["tasksCollection\n(Eager Query Collection)"]
        Q_SEL["buildSelectedTasksQuery\n(innerJoin selection + tasks)"]
    end

    subgraph BulkUI["TasksBulkActionBar (Zero Props)"]
        HOOK_B["useTasksBulkActions\nselect status / assignee / submit"]
        TX_B["useBatchTasksTransaction\nrunDbTransaction + acceptMutations"]
    end

    HDR_CB & ROW_CB -->|"direct write 0ms"| COL_SEL
    COL_SEL & COL_TASK --> Q_SEL
    Q_SEL --> HOOK_B
    Q_SEL --> TableUI
    HOOK_B -->|submit| TX_B
    TX_B -->|"optimistic + commit/rollback"| COL_TASK & COL_SEL
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใด `buildSelectedTasksQuery` จึงต้องใช้ `.innerJoin(...)` แทน `.join(...)`?

ใน TanStack DB `@tanstack/db`:
1. **Default `.join(...)` คือ Left Join**: TypeScript จะตีความแถวที่ถูก Join เข้ามาว่าเป็น Nullable (`task.id` เป็น `string | undefined`) และจะคืนแถวของ `taskSelectionCollection` ออกมาแม้ `task` จริงจะถูกลบออกไปแล้วก็ตาม
2. **`.innerJoin({ task: tasksCollection }, ...)`**:
   - คัดกรองแถว Selection ที่ Task ต้นทางยังอยู่ใน `tasksCollection` ของโครงการนั้นจริงๆ เท่านั้น (ป้องกันส่ง Task ID ที่เพิ่งถูกลบไปหา Backend)
   - การ Select `id: selection.id` ทำให้ TypeScript Strict (`noImplicitAny`) ยืนยันว่า `id` เป็น `string` เสมอ (ไม่ใช่ `string | undefined`) ไม่ต้องเขียน Guard กรอง `undefined` ให้รกโค้ด

### 2.2 การจัดการ Base UI `Checkbox` (`@base-ui/react/checkbox`) และ Strict Design System (`client.md`)

1. **Base UI Checkbox API**: ต่างจาก Radix UI ที่ส่ง `checked="indeterminate"` โปรเจกต์ TaskFlow ใช้ `@base-ui/react/checkbox` ซึ่งแยก Prop **`checked={isAllPageSelected}`** (`boolean`) ออกจาก **`indeterminate={isSomePageSelected}`** (`boolean`) อย่างชัดเจน
2. **Design System Compliance (`client.md#15` & `#19`)**:
   - กฎใน `scripts/audit-architecture.ts` ห้ามใส่ `border-*` หรือ `ring-*` เองในไฟล์ภายใต้ `src/client/` (ยกเว้น `shared/shadcn/`): ใน `TasksBulkActionBar` จึงห่อด้วย **`<Card className="bg-muted/40">`** และ `<CardContent>` แทน `<div className="border ...">`
   - รักษา `1 ไฟล์ = 1 Component` โดยให้ `TasksTable` ส่ง `renderHeader` / `renderCell` เข้าไปใน `AppDataTable` แทนการแยก Component ซ้อนหลายตัวในไฟล์เดียว

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 ต่อเติม `buildSelectedTasksQuery` ใน `src/client/caches/tasks/queries/task-live.queries.ts`

เพิ่ม Import `taskSelectionCollection` และ Export ฟังก์ชัน `buildSelectedTasksQuery` ต่อท้ายไฟล์ `src/client/caches/tasks/queries/task-live.queries.ts`:

**ไฟล์: `src/client/caches/tasks/queries/task-live.queries.ts` (ส่วนที่เพิ่ม)**
```typescript
// เพิ่ม Import ด้านบนไฟล์
import { taskSelectionCollection } from "../collections/task-selection.collection";
```

```typescript
// เพิ่มต่อท้ายไฟล์
export function buildSelectedTasksQuery(
	q: InitialQueryBuilder,
	projectId: string,
) {
	return q
		.from({ selection: taskSelectionCollection })
		.innerJoin({ task: tasksCollection }, ({ selection, task }) =>
			eq(selection.id, task.id),
		)
		.where(({ task }) => eq(task.projectId, projectId))
		.select(({ selection, task }) => ({
			id: selection.id,
			code: task.code,
			status: task.status,
			assigneeId: task.assigneeId,
			selectedAt: selection.selectedAt,
		}))
		.orderBy(({ selection }) => selection.selectedAt, "asc");
}
```

---

### 3.2 เพิ่ม Optional `renderHeader` ใน `src/client/shared/components/app-data-table.tsx`

อัปเดต `AppDataTable` ให้รองรับ Custom Header Renderer อย่างปลอดภัยโดยไม่กระทบตารางอื่นๆ ในระบบ (Admin Roles, Users, Projects):

**ไฟล์: `src/client/shared/components/app-data-table.tsx` (ส่วนที่แก้ไข)**
```tsx
// 1. เพิ่ม Header ใน type import จาก "@tanstack/react-table"
import type { Cell, Header, ReactTable, RowData } from "@tanstack/react-table";
```

```tsx
// 2. เพิ่ม renderHeader ใน AppDataTableProps และ Destructure Arguments
interface AppDataTableProps<TData extends RowData> {
	table: ReactTable<typeof serverTableFeatures, TData>;
	columnCount: number;
	isLoading?: boolean;
	emptyMessage?: string;
	pageSizeOptions?: readonly number[];
	renderHeader?: (
		header: Header<typeof serverTableFeatures, TData, unknown>,
	) => ReactNode;
	renderCell?: (
		cell: Cell<typeof serverTableFeatures, TData, unknown>,
	) => ReactNode;
}

export function AppDataTable<TData extends RowData>({
	table,
	columnCount,
	isLoading = false,
	emptyMessage = "ไม่พบข้อมูล",
	pageSizeOptions = PAGE_SIZE_OPTIONS,
	renderHeader,
	renderCell,
}: AppDataTableProps<TData>) {
```

```tsx
// 3. ใน loop headerGroup.headers.map((header) => { ... })
								const canSort = header.column.getCanSort();
								const sortedState = header.column.getIsSorted();
								const customHeader = renderHeader?.(header);

								return (
									<TableHead key={header.id}>
										{customHeader !== undefined && customHeader !== null ? (
											customHeader
										) : canSort ? (
											<Button
												type="button"
												variant="ghost"
												size="sm"
												className="-ml-2 h-8 px-2 font-medium"
												onClick={header.column.getToggleSortingHandler()}
											>
												<table.FlexRender header={header} />
												{sortedState === "asc" ? (
													<ArrowUp className="size-3.5" aria-hidden="true" />
												) : sortedState === "desc" ? (
													<ArrowDown className="size-3.5" aria-hidden="true" />
												) : (
													<ArrowUpDown
														className="size-3.5 text-muted-foreground"
														aria-hidden="true"
													/>
												)}
											</Button>
										) : (
											<table.FlexRender header={header} />
										)}
									</TableHead>
								);
```

---

### 3.3 อัปเดต `src/client/features/tasks/models/task-ui.ts` และ `use-tasks-table.ts`

**ไฟล์: `src/client/features/tasks/models/task-ui.ts`**
```typescript
import type { TaskStatus } from "#/shared/schemas/task.schema";

export const UNASSIGNED_ASSIGNEE_VALUE = "__unassigned__";
export const KEEP_UNCHANGED_VALUE = "__keep__";

export const TASK_STATUS_TRANSITION_LABELS: Record<TaskStatus, string> = {
	todo: "ย้ายกลับไปต้องทำ",
	in_progress: "เริ่มดำเนินการ",
	in_review: "ส่งตรวจงาน",
	done: "ปิดงานเสร็จสิ้น",
	cancelled: "ยกเลิกงาน",
};

export const TASK_BULK_STATUS_OPTIONS = [
	{ label: "ไม่เปลี่ยนสถานะ", value: KEEP_UNCHANGED_VALUE },
	{ label: "ต้องทำ", value: "todo" },
	{ label: "กำลังดำเนินการ", value: "in_progress" },
	{ label: "รอตรวจสอบ", value: "in_review" },
	{ label: "เสร็จสิ้น", value: "done" },
	{ label: "ยกเลิก", value: "cancelled" },
] as const;

export const TASK_PRIORITY_OPTIONS = [
	{ label: "ต่ำ", value: "low" },
	{ label: "กลาง", value: "medium" },
	{ label: "สูง", value: "high" },
	{ label: "เร่งด่วน", value: "urgent" },
] as const;

export function toDateInputValue(isoDate: string | null): string {
	return isoDate ? isoDate.slice(0, 10) : "";
}
```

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
import { taskSelectionCollection } from "#/client/caches/tasks/collections/task-selection.collection";
import {
	buildSelectedTasksQuery,
	buildTaskSummaryQuery,
	mapTaskSummaryToListItem,
} from "#/client/caches/tasks/queries/task-live.queries";
import { useAppDb } from "#/client/caches/use-app-db";
import { useProjectDetail } from "#/client/features/projects/hooks/use-project-detail";
import {
	createServerColumnHelper,
	serverTableFeatures,
} from "#/client/shared/components/app-data-table";
import type { TaskListItemDto } from "#/shared/schemas/task.schema";
import { taskSortFieldSchema } from "#/shared/schemas/task.schema";
import { useTasksListContext } from "../contexts/tasks-list.context";
import { useTasksSearch } from "./use-tasks-search";

const taskColumnHelper = createServerColumnHelper<TaskListItemDto>();

const selectTaskColumn = taskColumnHelper.display({
	id: "select",
	header: "เลือก",
	enableSorting: false,
});

const baseTaskTableColumns = [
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
];

const fullTaskTableColumns = taskColumnHelper.columns([
	selectTaskColumn,
	...baseTaskTableColumns,
]);

const readOnlyTaskTableColumns = taskColumnHelper.columns(baseTaskTableColumns);

export function useTasksTable() {
	const dbClient = useAppDb();
	const { projectId, search, updateSearch } = useTasksSearch();
	const { isArchived, can } = useProjectDetail();
	const { searchInput } = useTasksListContext();

	const canSelectTasks =
		!isArchived && (can("task:update") || can("task:assign"));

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

	const { data: selectedRows = [] } = useLiveQuery({
		query: (q) => {
			if (!projectId || !canSelectTasks) {
				return undefined;
			}
			return buildSelectedTasksQuery(q, projectId);
		},
	});

	const selectedTaskIds = useMemo(
		() => new Set(selectedRows.map((row) => row.id)),
		[selectedRows],
	);

	const items: TaskListItemDto[] = useMemo(
		() => matchedRows.map(mapTaskSummaryToListItem),
		[matchedRows],
	);

	const effectivePage = searchInput.trim() !== search.search ? 1 : search.page;

	const pagedItems = useMemo(() => {
		const start = (effectivePage - 1) * search.pageSize;
		return items.slice(start, start + search.pageSize);
	}, [items, effectivePage, search.pageSize]);

	const selectedOnPageCount = useMemo(
		() => pagedItems.filter((item) => selectedTaskIds.has(item.id)).length,
		[pagedItems, selectedTaskIds],
	);

	const isAllPageSelected =
		pagedItems.length > 0 && selectedOnPageCount === pagedItems.length;
	const isSomePageSelected =
		selectedOnPageCount > 0 && selectedOnPageCount < pagedItems.length;

	const toggleTaskSelection = (taskId: string, checked: boolean) => {
		if (!projectId || !canSelectTasks) {
			return;
		}
		const selection = dbClient.collection(taskSelectionCollection);
		if (checked) {
			if (!selection.has(taskId)) {
				selection.insert({
					id: taskId,
					projectId,
					selectedAt: new Date().toISOString(),
				});
			}
			return;
		}
		if (selection.has(taskId)) {
			selection.delete(taskId);
		}
	};

	const togglePageSelection = (checked: boolean) => {
		if (!projectId || !canSelectTasks) {
			return;
		}
		const selection = dbClient.collection(taskSelectionCollection);
		if (checked) {
			const now = new Date().toISOString();
			const missingItems = pagedItems
				.filter((item) => !selection.has(item.id))
				.map((item) => ({
					id: item.id,
					projectId,
					selectedAt: now,
				}));
			if (missingItems.length > 0) {
				selection.insert(missingItems);
			}
			return;
		}

		const idsToRemove = pagedItems
			.map((item) => item.id)
			.filter((id) => selection.has(id));
		if (idsToRemove.length > 0) {
			selection.delete(idsToRemove);
		}
	};

	const columns = canSelectTasks
		? fullTaskTableColumns
		: readOnlyTaskTableColumns;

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
		columns,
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
		columnCount: columns.length,
		isPending: isLoading,
		selectedTaskIds,
		isAllPageSelected,
		isSomePageSelected,
		toggleTaskSelection,
		togglePageSelection,
	};
}
```

---

### 3.4 สร้าง Hook `use-tasks-bulk-actions.ts` และ Components สำหรับ Selection + Bulk Actions

**ไฟล์: `src/client/features/tasks/hooks/use-tasks-bulk-actions.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo, useState } from "react";
import { buildProjectMembersByProjectQuery } from "#/client/caches/projects/queries/project-live.queries";
import { useBatchTasksTransaction } from "#/client/caches/tasks/actions/batch-tasks.transaction";
import { taskSelectionCollection } from "#/client/caches/tasks/collections/task-selection.collection";
import { buildSelectedTasksQuery } from "#/client/caches/tasks/queries/task-live.queries";
import { useAppDb } from "#/client/caches/use-app-db";
import { useProjectDetail } from "#/client/features/projects/hooks/use-project-detail";
import type { TaskStatus } from "#/shared/schemas/task.schema";
import { taskStatusSchema } from "#/shared/schemas/task.schema";
import {
	KEEP_UNCHANGED_VALUE,
	TASK_BULK_STATUS_OPTIONS,
	UNASSIGNED_ASSIGNEE_VALUE,
} from "../models/task-ui";

export function useTasksBulkActions() {
	const dbClient = useAppDb();
	const { projectId, isArchived, can } = useProjectDetail();
	const { execute: runBatchUpdate, isPending: isSubmitting } =
		useBatchTasksTransaction();

	const [targetStatus, setTargetStatus] =
		useState<string>(KEEP_UNCHANGED_VALUE);
	const [targetAssigneeValue, setTargetAssigneeValue] =
		useState<string>(KEEP_UNCHANGED_VALUE);

	const canUpdateTask = can("task:update");
	const canAssignTask = can("task:assign");
	const canBulkManage = !isArchived && (canUpdateTask || canAssignTask);

	const { data: selectedTasks = [] } = useLiveQuery({
		query: (q) => {
			if (!projectId || !canBulkManage) {
				return undefined;
			}
			return buildSelectedTasksQuery(q, projectId);
		},
	});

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
			{ label: "ไม่เปลี่ยนผู้รับผิดชอบ", value: KEEP_UNCHANGED_VALUE },
			{
				label: "ถอดผู้รับผิดชอบ (Unassigned)",
				value: UNASSIGNED_ASSIGNEE_VALUE,
			},
			...memberOptions,
		];
	}, [members]);

	const resolvedStatus: TaskStatus | undefined = useMemo(() => {
		if (targetStatus === KEEP_UNCHANGED_VALUE) {
			return undefined;
		}
		const parsed = taskStatusSchema.safeParse(targetStatus);
		return parsed.success ? parsed.data : undefined;
	}, [targetStatus]);

	const resolvedAssigneeId: string | null | undefined = useMemo(() => {
		if (targetAssigneeValue === KEEP_UNCHANGED_VALUE) {
			return undefined;
		}
		if (targetAssigneeValue === UNASSIGNED_ASSIGNEE_VALUE) {
			return null;
		}
		return targetAssigneeValue;
	}, [targetAssigneeValue]);

	const hasPendingChanges =
		resolvedStatus !== undefined || resolvedAssigneeId !== undefined;

	const canSubmit =
		canBulkManage &&
		!isSubmitting &&
		selectedTasks.length > 0 &&
		hasPendingChanges;

	const handleStatusChange = (nextValue: string | null) => {
		setTargetStatus(nextValue ?? KEEP_UNCHANGED_VALUE);
	};

	const handleAssigneeChange = (nextValue: string | null) => {
		setTargetAssigneeValue(nextValue ?? KEEP_UNCHANGED_VALUE);
	};

	const handleClearSelection = () => {
		if (selectedTasks.length === 0) {
			return;
		}
		const selection = dbClient.collection(taskSelectionCollection);
		const idsToRemove = selectedTasks
			.map((task) => task.id)
			.filter((id) => selection.has(id));
		if (idsToRemove.length > 0) {
			selection.delete(idsToRemove);
		}
	};

	const handleApplyBulkUpdate = async () => {
		if (!projectId || !canSubmit) {
			return;
		}

		try {
			await runBatchUpdate({
				projectId,
				taskIds: selectedTasks.map((task) => task.id),
				status: resolvedStatus,
				assigneeId: resolvedAssigneeId,
			});
			setTargetStatus(KEEP_UNCHANGED_VALUE);
			setTargetAssigneeValue(KEEP_UNCHANGED_VALUE);
		} catch {
			// Error toast and full rollback (both tasks + checkboxes) are handled in client/caches/
			return;
		}
	};

	return {
		isVisible: canBulkManage && selectedTasks.length > 0,
		selectedCount: selectedTasks.length,
		canUpdateTask,
		canAssignTask,
		targetStatus,
		targetAssigneeValue,
		statusOptions: TASK_BULK_STATUS_OPTIONS,
		assigneeOptions,
		canSubmit,
		isSubmitting,
		handleStatusChange,
		handleAssigneeChange,
		handleClearSelection,
		handleApplyBulkUpdate,
	};
}
```

**ไฟล์: `src/client/features/tasks/components/tasks-table.tsx`**
```tsx
import { Calendar, MessageSquare, UserCheck } from "lucide-react";
import { AppDataTable } from "#/client/shared/components/app-data-table";
import { AppButtonLink } from "#/client/shared/components/app-link";
import {
	formatTaskDueDate,
	TASK_PRIORITY_BADGE_VARIANTS,
	TASK_PRIORITY_LABELS,
	TASK_STATUS_BADGE_VARIANTS,
	TASK_STATUS_LABELS,
} from "#/client/shared/helpers/task-display";
import { Badge } from "#/client/shared/shadcn/components/ui/badge";
import { Checkbox } from "#/client/shared/shadcn/components/ui/checkbox";
import { useTasksTable } from "../hooks/use-tasks-table";

export function TasksTable() {
	const {
		table,
		columnCount,
		isPending,
		selectedTaskIds,
		isAllPageSelected,
		isSomePageSelected,
		toggleTaskSelection,
		togglePageSelection,
	} = useTasksTable();

	return (
		<AppDataTable
			table={table}
			columnCount={columnCount}
			isLoading={isPending}
			emptyMessage="ไม่พบงานที่ตรงกับเงื่อนไขหรือยังไม่มีงานในโครงการนี้"
			renderHeader={(header) => {
				if (header.column.id === "select") {
					return (
						<Checkbox
							aria-label="เลือกงานทั้งหมดในหน้านี้"
							checked={isAllPageSelected}
							indeterminate={isSomePageSelected}
							onCheckedChange={(checked) => togglePageSelection(checked)}
						/>
					);
				}
				return undefined;
			}}
			renderCell={(cell) => {
				const task = cell.row.original;

				if (cell.column.id === "select") {
					return (
						<Checkbox
							aria-label={`เลือกงาน ${task.code}`}
							checked={selectedTaskIds.has(task.id)}
							onCheckedChange={(checked) =>
								toggleTaskSelection(task.id, checked)
							}
						/>
					);
				}

				if (cell.column.id === "code") {
					return (
						<AppButtonLink
							to="/projects/$projectId/tasks/$taskId"
							params={{ projectId: task.projectId, taskId: task.id }}
							variant="link"
							size="sm"
							className="h-auto p-0"
						>
							<Badge variant="outline">{task.code}</Badge>
						</AppButtonLink>
					);
				}

				if (cell.column.id === "title") {
					return (
						<div className="flex max-w-sm flex-col gap-0.5">
							<AppButtonLink
								to="/projects/$projectId/tasks/$taskId"
								params={{ projectId: task.projectId, taskId: task.id }}
								variant="link"
								size="sm"
								className="h-auto justify-start p-0 text-left font-medium"
							>
								<span className="truncate">{task.title}</span>
							</AppButtonLink>
							{task.description ? (
								<span className="truncate text-xs text-muted-foreground">
									{task.description}
								</span>
							) : null}
						</div>
					);
				}

				if (cell.column.id === "status") {
					return (
						<Badge variant={TASK_STATUS_BADGE_VARIANTS[task.status]}>
							{TASK_STATUS_LABELS[task.status]}
						</Badge>
					);
				}

				if (cell.column.id === "priority") {
					return (
						<Badge variant={TASK_PRIORITY_BADGE_VARIANTS[task.priority]}>
							{TASK_PRIORITY_LABELS[task.priority]}
						</Badge>
					);
				}

				if (cell.column.id === "assignee") {
					return task.assignee ? (
						<div className="flex items-center gap-1.5 text-sm">
							<UserCheck
								className="size-3.5 shrink-0 text-muted-foreground"
								aria-hidden="true"
							/>
							<span className="truncate">{task.assignee.name}</span>
						</div>
					) : (
						<span className="text-xs text-muted-foreground">ยังไม่มอบหมาย</span>
					);
				}

				if (cell.column.id === "dueDate") {
					return (
						<div className="flex items-center gap-1.5 text-xs text-muted-foreground">
							<Calendar className="size-3.5 shrink-0" aria-hidden="true" />
							<span>{formatTaskDueDate(task.dueDate)}</span>
						</div>
					);
				}

				if (cell.column.id === "commentCount") {
					return (
						<div className="flex items-center gap-1.5 text-muted-foreground">
							<MessageSquare className="size-3.5" aria-hidden="true" />
							<span>{task.commentCount}</span>
						</div>
					);
				}

				if (cell.column.id === "updatedAt") {
					return (
						<span className="text-xs text-muted-foreground">
							{new Date(task.updatedAt).toLocaleString()}
						</span>
					);
				}

				return null;
			}}
		/>
	);
}
```

**ไฟล์: `src/client/features/tasks/components/tasks-bulk-action-bar.tsx`**
```tsx
import { CheckSquare, Loader2, X } from "lucide-react";
import { Badge } from "#/client/shared/shadcn/components/ui/badge";
import { Button } from "#/client/shared/shadcn/components/ui/button";
import { Card, CardContent } from "#/client/shared/shadcn/components/ui/card";
import {
	Select,
	SelectContent,
	SelectItem,
	SelectTrigger,
	SelectValue,
} from "#/client/shared/shadcn/components/ui/select";
import { useTasksBulkActions } from "../hooks/use-tasks-bulk-actions";

export function TasksBulkActionBar() {
	const {
		isVisible,
		selectedCount,
		canUpdateTask,
		canAssignTask,
		targetStatus,
		targetAssigneeValue,
		statusOptions,
		assigneeOptions,
		canSubmit,
		isSubmitting,
		handleStatusChange,
		handleAssigneeChange,
		handleClearSelection,
		handleApplyBulkUpdate,
	} = useTasksBulkActions();

	if (!isVisible) {
		return null;
	}

	return (
		<Card className="bg-muted/40">
			<CardContent className="flex flex-wrap items-center justify-between gap-3 py-3">
				<div className="flex flex-wrap items-center gap-2.5">
					<Badge variant="secondary" className="gap-1.5">
						<CheckSquare className="size-3.5" aria-hidden="true" />
						<span>เลือกแล้ว {selectedCount} งาน</span>
					</Badge>
					<Button
						type="button"
						variant="ghost"
						size="sm"
						disabled={isSubmitting}
						onClick={handleClearSelection}
					>
						<X aria-hidden="true" />
						<span>ล้างการเลือก</span>
					</Button>
				</div>

				<div className="flex flex-wrap items-center gap-2">
					{canUpdateTask ? (
						<Select
							items={statusOptions}
							value={targetStatus}
							disabled={isSubmitting}
							onValueChange={handleStatusChange}
						>
							<SelectTrigger size="sm" aria-label="เปลี่ยนสถานะแบบกลุ่ม">
								<SelectValue />
							</SelectTrigger>
							<SelectContent alignItemWithTrigger={false}>
								{statusOptions.map((option) => (
									<SelectItem key={option.value} value={option.value}>
										{option.label}
									</SelectItem>
								))}
							</SelectContent>
						</Select>
					) : null}

					{canAssignTask ? (
						<Select
							items={assigneeOptions}
							value={targetAssigneeValue}
							disabled={isSubmitting}
							onValueChange={handleAssigneeChange}
						>
							<SelectTrigger size="sm" aria-label="เปลี่ยนผู้รับผิดชอบแบบกลุ่ม">
								<SelectValue />
							</SelectTrigger>
							<SelectContent alignItemWithTrigger={false}>
								{assigneeOptions.map((option) => (
									<SelectItem key={option.value} value={option.value}>
										{option.label}
									</SelectItem>
								))}
							</SelectContent>
						</Select>
					) : null}

					<Button
						type="button"
						size="sm"
						disabled={!canSubmit}
						onClick={() => void handleApplyBulkUpdate()}
					>
						{isSubmitting ? (
							<>
								<Loader2 className="size-4 animate-spin" aria-hidden="true" />
								<span>กำลังอัปเดต...</span>
							</>
						) : (
							<span>นำไปใช้ ({selectedCount})</span>
						)}
					</Button>
				</div>
			</CardContent>
		</Card>
	);
}
```

**ไฟล์: `src/client/features/tasks/screens/project-tasks.screen.tsx`**
```tsx
import {
	Card,
	CardContent,
	CardDescription,
	CardHeader,
	CardTitle,
} from "#/client/shared/shadcn/components/ui/card";
import { CreateTaskDialog } from "../components/create-task-dialog";
import { TasksBulkActionBar } from "../components/tasks-bulk-action-bar";
import { TasksTable } from "../components/tasks-table";
import { TasksToolbar } from "../components/tasks-toolbar";
import { TasksListProvider } from "../contexts/tasks-list.context";

export function ProjectTasksScreen() {
	return (
		<TasksListProvider>
			<Card>
				<CardHeader>
					<CardTitle>รายการงานภายในโครงการ</CardTitle>
					<CardDescription>
						ค้นหา กรองตามสถานะ ความสำคัญ ผู้รับผิดชอบ และเรียงลำดับข้อมูล
					</CardDescription>
				</CardHeader>
				<CardContent className="flex flex-col gap-4">
					<TasksToolbar />
					<TasksBulkActionBar />
					<TasksTable />
				</CardContent>
			</Card>
			<CreateTaskDialog />
		</TasksListProvider>
	);
}
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

รัน Static Checks ทั้งหมดเพื่อยืนยันว่าทั้ง UI, Hooks, Zero Props และ Audit ผ่าน 100%:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

**Checklist ทดสอบบน Browser (`bun run dev`):**
1. เข้า `/projects/$projectId/tasks` — ติ๊กเลือกงานหลายรายการในตาราง: `TasksBulkActionBar` ปรากฏขึ้นทันที 0ms พร้อมตัวนับ `"เลือกแล้ว N งาน"` และ Header Checkbox เปลี่ยนเป็นสถานะ Indeterminate เมื่อเลือกบางส่วน
2. ทดลองเปลี่ยนทั้ง **"สถานะ"** และ **"ผู้รับผิดชอบ"** พร้อมกันบนงานที่เลือกทั้งหมดผ่านกฎ FSM (เช่น จาก `ต้องทำ` -> `กำลังดำเนินการ`) — แถวทั้งหมดอัปเดต 0ms, Checkbox ถูกเคลียร์อัตโนมัติ, แจ้ง Toast สำเร็จ และเมื่อเข้า `/projects/$projectId/activity` พบ Activity Log บันทึกครบทุกงานใน Transaction เดียว
3. ทดลองเลือกงานที่มีสถานะไม่เข้ากัน (เช่น งานหนึ่งเป็น `เสร็จสิ้น` กับอีกงานเป็น `ต้องทำ`) แล้วสั่งเปลี่ยนเป็น `รอตรวจสอบ` (ผิดกฎ FSM `done -> in_review`) — ต้องขึ้น Error Toast, **สถานะงานทั้งหมด Rollback กลับเป็นค่าเดิม 100%**, และ **Checkbox ที่ติ๊กเลือกไว้ยังอยู่ครบ** เพื่อให้ผู้ใช้แก้ไขตัวเลือกได้ทันที
4. เข้าดูด้วยสิทธิ์ Read-only (`project_viewer`) หรือบนโครงการที่ `archived` — คอลัมน์ Checkbox และ `TasksBulkActionBar` ต้องไม่แสดงให้ใช้งาน

เมื่อผ่านครบทั้งหมด ให้บันทึก Commit ปิดท้าย **Milestone 5**:

```bash
git add src/client/shared/components/app-data-table.tsx src/client/caches/tasks/ src/client/features/tasks/
git commit -m "tanstack-db.milestone-5.frontend.step-2: Add zero-props bulk action bar and table selection UI"
```
