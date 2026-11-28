# Milestone 6 — Frontend Step 2: Refactor Workspace & Activity Hooks, SSR Preload, Legacy Cleanup & Final Verification

นี่คือ **Step สุดท้ายของบทเรียนเสริม TanStack DB ทั้ง 6 Milestones**! เราจะเชื่อมทุกชิ้นส่วนเข้าด้วยกันอย่างสมบูรณ์:
1. เพิ่ม **`WorkspaceMyTasksProvider`** เพื่อทำ **0ms Instant Search** บนตารางงานของฉัน โดย **ไม่ต้องแตะต้อง Zero-Props UI Components ของ Workspace เลยแม้แต่ไฟล์เดียว**
2. Refactor Hooks ทั้ง 5 ตัว (`use-workspace-overview.ts`, `use-my-tasks-table.ts`, `use-my-tasks-toolbar.ts`, `use-project-activity.ts`, `use-task-activity.ts`) มาใช้ `useLiveQuery`
3. อัปเกรด Route Loaders ทั้ง 3 เส้นทาง (`/_auth/index.tsx`, `/_auth/projects/$projectId/activity.tsx`, `/_auth/projects/$projectId/tasks/$taskId.tsx`) ให้ใช้ **`context.dbClient.preloadLiveQuery(...)`** สำหรับ On-Demand Activity และตัด `loaderDeps` ออกจากการค้นหาบนหน้า Workspace
4. สลับ Invalidation Helpers ใน `projects.collection.ts`, `project-members.collection.ts` และ `tasks.collection.ts` ไปใช้ `invalidateActivitySubsets` พร้อมลบไฟล์ TanStack Query Cache เดิมที่ถูกแทนที่ทั้งหมด และรัน Verification ครบวงจรปิดท้ายโปรเจกต์

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/features/workspace/contexts/workspace-my-tasks.context.tsx` | สร้างใหม่ | Provider แชร์ `searchInput` แบบ 0ms ระหว่าง Toolbar กับ Table พร้อม Debounce 200ms ซิงก์ลง URL Search Params |
| 2 | `src/client/features/workspace/screens/workspace.screen.tsx` | แก้ไข | ครอบ `<WorkspaceMyTasksCard />` ด้วย `<WorkspaceMyTasksProvider>` |
| 3 | `src/client/features/workspace/hooks/use-workspace-overview.ts` | แก้ไข | คำนวณ `summary`, `activeProjects`, `recentActivities` แบบ Reactive จาก 4 Live Queries (ข้าม 6 Collections) |
| 4 | `src/client/features/workspace/hooks/use-my-tasks-table.ts` | แก้ไข | Query จาก `buildMyAssignedTasksQuery` + Client-Side Pagination/Sort/Search (0ms) |
| 5 | `src/client/features/workspace/hooks/use-my-tasks-toolbar.ts` | แก้ไข | อ่าน `searchInput` จาก Context และใช้ `useIsMyTasksSyncing()` แทน `useQuery` เดิม |
| 6 | `src/client/features/projects/hooks/use-project-activity.ts` | แก้ไข | Query `buildProjectActivityQuery` (`projectId` Predicate Pushdown) |
| 7 | `src/client/features/tasks/hooks/use-task-activity.ts` | แก้ไข | Query `buildTaskActivityQuery` (`projectId` + `taskId` Predicate Pushdown ตรงถึง PostgreSQL) |
| 8 | `src/routes/_auth/index.tsx` | แก้ไข | ลบ `loaderDeps`, Preload 5 Eager Collections + `preloadLiveQuery(buildWorkspaceRecentActivityQuery)` |
| 9 | `src/routes/_auth/projects/$projectId/activity.tsx` | แก้ไข | เปลี่ยน Loader เป็น `context.dbClient.preloadLiveQuery` ด้วย `buildProjectActivityQuery` |
| 10 | `src/routes/_auth/projects/$projectId/tasks/$taskId.tsx` | แก้ไข | แทนที่ `projectActivityQueryOptions` ด้วย `preloadLiveQuery(buildTaskActivityQuery)` |
| 11 | `src/client/caches/projects/collections/projects.collection.ts` | แก้ไข | สลับ `invalidateProjectDependents` ไปเรียก `invalidateActivitySubsets` และลบ `workspaceKeys` |
| 12 | `src/client/caches/projects/collections/project-members.collection.ts` | แก้ไข | สลับ `invalidateMemberDependents` ไปเรียก `invalidateActivitySubsets` และลบ Key เก่า |
| 13 | `src/client/caches/tasks/collections/tasks.collection.ts` | แก้ไข | สลับ `invalidateTaskDependents` ไปเรียก `invalidateActivitySubsets` และลบ `workspaceKeys` |
| 14 | `src/client/caches/projects/keys.ts` & `src/client/caches/tasks/keys.ts` | แก้ไข | ล้าง Legacy Query Keys ที่ไม่มีผู้ใช้งานเหลืออยู่ |
| 15 | 4 ไฟล์ Legacy Cache (`project-activity.query.ts`, `workspace-overview.query.ts`, `my-assigned-tasks.query.ts`, `workspace/keys.ts`) | ลบทิ้ง (`git rm`) | ลบ TanStack Query Cache เดิมที่ถูกแทนที่โดยสมบูรณ์ |

### แผนภาพ End-to-End Workspace & On-Demand Activity Flow

```mermaid
flowchart TB
    subgraph Routes["Route Loaders (SSR Safe per-request DbClient)"]
        R_WS["/_auth/index.tsx\n5 Eager .preload() + preloadLiveQuery(Recent)"]
        R_PA["/projects/$projectId/activity\npreloadLiveQuery(Project Activity)"]
        R_TA["/projects/$projectId/tasks/$taskId\n4 Eager .preload() + preloadLiveQuery(Task Activity)"]
    end

    subgraph Hooks["Feature Hooks (Zero-Props UI Components ไม่ต้องแก้ไข!)"]
        H_OV["useWorkspaceOverview\n4 useLiveQuery -> KPIs + Top 5 + Recent 10"]
        H_MT["useMyTasksTable + useMyTasksToolbar\nWorkspaceMyTasksProvider (0ms search)"]
        H_PA["useProjectActivity\nuseLiveQuery(projectId)"]
        H_TA["useTaskActivity\nuseLiveQuery(projectId + taskId)"]
    end

    subgraph Mutate["Mutation Cutover (M3–M5 Collections & Actions)"]
        INV["invalidateProjectDependents\ninvalidateMemberDependents\ninvalidateTaskDependents"]
        PRED["invalidateActivitySubsets(queryClient, projectId?)\nรีเฟรชเฉพาะ Workspace + Project เป้าหมาย"]
    end

    R_WS --> H_OV & H_MT
    R_PA --> H_PA
    R_TA --> H_TA
    INV --> PRED
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 SSR Preload สำหรับ On-Demand Collection: ทำไมต้องใช้ `dbClient.preloadLiveQuery(...)`?

สำหรับ **Eager Collection** (`projectsCollection`, `tasksCollection`) เราเรียก `context.dbClient.collection(col).preload()` ใน Route Loader ได้ตรงๆ เพราะ Collection นั้นตั้งใจดึงข้อมูลทั้งชุดอยู่แล้ว

แต่สำหรับ **On-Demand Collection** (`activityLogsCollection`) **ห้ามเรียก `.preload()` เปล่าๆ โดยไม่มี Predicate** เพราะจะทำให้ไม่มีเงื่อนไข `projectId`/`taskId` ส่งไป! ใน TanStack DB v1 เราใช้เมธอดเฉพาะทาง **`context.dbClient.preloadLiveQuery({ query: (q) => ... })`**:
1. `preloadLiveQuery` จะสร้าง Live Query ชั่วคราวด้วย `query` ที่ระบุ -> ดัน Predicate (`projectId`, `taskId`) ลงไปยัง `syncActivityFn` ระหว่าง SSR
2. `routerWithDbClient` จะ `dehydrate()` ทั้งแถวของ `activity-logs` และ Snapshot ของ Live Query ส่งต่อไปยัง Browser
3. เมื่อ React Component เรียก `useLiveQuery` ด้วย Builder ฟังก์ชันเดียวกัน (`buildWorkspaceRecentActivityQuery`, `buildProjectActivityQuery`, `buildTaskActivityQuery`) จะ **Cache Hit ทันที 0ms โดยไม่ยิง Request ซ้ำ** ภายในช่วง `staleTime`

### 2.2 ทำไม Zero-Props Architecture จึงทรงพลังในจังหวะ Refactor?

สังเกตว่าแม้เราจะเปลี่ยนโครงสร้าง Data Layer ของหน้า Workspace และ Activity ตั้งแต่รากฐาน (จาก Server-Side Pagination + Monolithic Overview DTO มาเป็น Normalized Cross-Module Joins + On-Demand Predicate Pushdown):
- **Zero-Props UI Components ทั้ง 8 ไฟล์ ไม่ต้องแก้โค้ดแม้แต่บรรทัดเดียว!**
  - `workspace-summary-cards.tsx`
  - `workspace-active-projects-card.tsx`
  - `workspace-recent-activity-card.tsx`
  - `workspace-my-tasks-card.tsx`
  - `workspace-my-tasks-table.tsx`
  - `workspace-my-tasks-toolbar.tsx`
  - `project-activity-feed-card.tsx`
  - `task-activity-card.tsx`
- ทุก Component ยังคงอ่านข้อมูลผ่าน Contract เดิมของ Feature Hooks อย่างสมบูรณ์ เป็นบทพิสูจน์ชัดเจนว่าทำไมกฎ `client.md#2` และ `architecture.md` จึงช่วยลด Blast Radius ของการ Refactor ระดับใหญ่ได้มหาศาล

### 2.3 สิ่งที่จงใจคงไว้หลังจบ Milestone 6

- **`src/client/caches/auth/`** (`session.query.ts`, `sign-in/up/out.mutate.ts`, `verify-auth-check.mutate.ts`) และ **`src/client/caches/rbac/queries/my-permissions.query.ts`**: ยังคงอยู่บน TanStack Query ตามแผนแม่บทเพราะเป็น Session/Auth Lifecycle
- **Server Functions เดิมบางตัว** (เช่น `list-project-activity.fn.ts`, `get-workspace-overview.fn.ts`, `list-my-assigned-tasks.fn.ts`): เรายังเก็บฝั่ง Backend ไว้เป็นตัวเลือก API เดิมได้โดยไม่กระทบ Typecheck หรือ Bundle ของ Client (เนื่องจาก Client ไม่ได้ Import ไฟล์เหล่านั้นแล้ว) หรือจะลบออกในภายหลังหากไม่ต้องการรองรับ Legacy Endpoint

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้าง `WorkspaceMyTasksProvider` และเชื่อมเข้า `workspace.screen.tsx`

**ไฟล์: `src/client/features/workspace/contexts/workspace-my-tasks.context.tsx`**
```tsx
import type { ReactNode } from "react";
import { createContext, useContext, useEffect, useState } from "react";
import { useWorkspaceSearch } from "../hooks/use-workspace-search";

interface WorkspaceMyTasksContextValue {
	searchInput: string;
	setSearchInput: (value: string) => void;
	clearSearch: () => void;
}

const WorkspaceMyTasksContext =
	createContext<WorkspaceMyTasksContextValue | null>(null);

export function WorkspaceMyTasksProvider({
	children,
}: {
	children: ReactNode;
}) {
	const { search, updateSearch } = useWorkspaceSearch();
	const [searchInput, setSearchInput] = useState(search.search);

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

	const value: WorkspaceMyTasksContextValue = {
		searchInput,
		setSearchInput,
		clearSearch,
	};

	return (
		<WorkspaceMyTasksContext.Provider value={value}>
			{children}
		</WorkspaceMyTasksContext.Provider>
	);
}

export function useWorkspaceMyTasksContext(): WorkspaceMyTasksContextValue {
	const ctx = useContext(WorkspaceMyTasksContext);
	if (!ctx) {
		throw new Error(
			"useWorkspaceMyTasksContext must be used inside <WorkspaceMyTasksProvider>",
		);
	}
	return ctx;
}
```

**ไฟล์: `src/client/features/workspace/screens/workspace.screen.tsx`**
```tsx
import { LayoutDashboard } from "lucide-react";
import { AppButtonLink } from "#/client/shared/components/app-link";
import { AppShellMain } from "#/client/shared/components/app-shell";
import {
	Card,
	CardDescription,
	CardHeader,
	CardTitle,
} from "#/client/shared/shadcn/components/ui/card";
import { WorkspaceActiveProjectsCard } from "../components/workspace-active-projects-card";
import { WorkspaceMyTasksCard } from "../components/workspace-my-tasks-card";
import { WorkspaceRecentActivityCard } from "../components/workspace-recent-activity-card";
import { WorkspaceSessionCard } from "../components/workspace-session-card";
import { WorkspaceSummaryCards } from "../components/workspace-summary-cards";
import { WorkspaceMyTasksProvider } from "../contexts/workspace-my-tasks.context";

export function WorkspaceScreen() {
	return (
		<AppShellMain className="mx-auto max-w-6xl py-8">
			<Card>
				<CardHeader>
					<div className="flex flex-wrap items-center justify-between gap-3">
						<div className="flex items-center gap-2">
							<LayoutDashboard
								className="size-5 text-primary"
								aria-hidden="true"
							/>
							<div className="flex flex-col gap-0.5">
								<CardTitle className="text-xl">
									ภาพรวมพื้นที่ทำงาน TaskFlow
								</CardTitle>
								<CardDescription>
									ติดตามงานที่ได้รับมอบหมาย โครงการล่าสุด และความเคลื่อนไหวทั้งหมดในที่เดียว
								</CardDescription>
							</div>
						</div>
						<AppButtonLink to="/projects" variant="outline" size="sm">
							จัดการโครงการทั้งหมด
						</AppButtonLink>
					</div>
				</CardHeader>
			</Card>

			<WorkspaceSummaryCards />
			<WorkspaceMyTasksProvider>
				<WorkspaceMyTasksCard />
			</WorkspaceMyTasksProvider>

			<div className="grid gap-4 lg:grid-cols-2">
				<WorkspaceActiveProjectsCard />
				<WorkspaceRecentActivityCard />
			</div>

			<WorkspaceSessionCard />
		</AppShellMain>
	);
}
```

---

### 3.2 Refactor Workspace Feature Hooks (`use-workspace-overview`, `use-my-tasks-table`, `use-my-tasks-toolbar`)

**ไฟล์: `src/client/features/workspace/hooks/use-workspace-overview.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo } from "react";
import {
	buildWorkspaceRecentActivityQuery,
	WORKSPACE_RECENT_ACTIVITY_LIMIT,
} from "#/client/caches/activity/queries/activity-live.queries";
import {
	buildWorkspaceActiveProjectsQuery,
	buildWorkspaceAssignedTaskStatusCountsQuery,
	buildWorkspaceProjectStatusCountsQuery,
	computeWorkspaceSummary,
	mapWorkspaceActiveProjectRow,
} from "#/client/caches/workspace/queries/workspace-live.queries";
import { useSession } from "#/client/features/auth/hooks/use-session";
import { formatActivityLogItem } from "#/client/shared/helpers/activity-formatter";

export function useWorkspaceOverview() {
	const { session } = useSession();
	const currentUserId = session?.user.id ?? "";

	const { data: projectStatusCounts = [], isLoading: isProjectCountsLoading } =
		useLiveQuery({
			query: (q) => buildWorkspaceProjectStatusCountsQuery(q),
		});

	const {
		data: assignedTaskStatusCounts = [],
		isLoading: isTaskCountsLoading,
	} = useLiveQuery({
		query: (q) => {
			if (!currentUserId) {
				return undefined;
			}
			return buildWorkspaceAssignedTaskStatusCountsQuery(q, currentUserId);
		},
	});

	const { data: activeProjectRows = [], isLoading: isActiveProjectsLoading } =
		useLiveQuery({
			query: (q) => {
				if (!currentUserId) {
					return undefined;
				}
				return buildWorkspaceActiveProjectsQuery(q, currentUserId);
			},
		});

	const {
		data: recentActivityRows = [],
		isLoading: isRecentActivitiesLoading,
	} = useLiveQuery({
		query: (q) => buildWorkspaceRecentActivityQuery(q),
	});

	const canCreateProject =
		session?.user.systemPermissions.includes("project:create") ?? false;

	const summary = useMemo(
		() =>
			computeWorkspaceSummary(projectStatusCounts, assignedTaskStatusCounts),
		[projectStatusCounts, assignedTaskStatusCounts],
	);

	const activeProjects = useMemo(
		() =>
			activeProjectRows.map((row) => {
				const dto = mapWorkspaceActiveProjectRow(row);
				return {
					...dto,
					updatedAtLabel: new Date(dto.updatedAt).toLocaleString(),
				};
			}),
		[activeProjectRows],
	);

	const recentActivities = useMemo(
		() =>
			recentActivityRows
				.slice(0, WORKSPACE_RECENT_ACTIVITY_LIMIT)
				.map((log) => ({
					...formatActivityLogItem(log),
					projectId: log.projectId,
					taskId: log.taskId,
				})),
		[recentActivityRows],
	);

	const isPending =
		isProjectCountsLoading ||
		isTaskCountsLoading ||
		isActiveProjectsLoading ||
		isRecentActivitiesLoading;

	return {
		summary,
		activeProjects,
		recentActivities,
		canCreateProject,
		isPending,
	};
}
```

**ไฟล์: `src/client/features/workspace/hooks/use-my-tasks-table.ts`**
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
	buildMyAssignedTasksQuery,
	mapMyAssignedTaskRow,
} from "#/client/caches/workspace/queries/workspace-live.queries";
import { useSession } from "#/client/features/auth/hooks/use-session";
import {
	createServerColumnHelper,
	serverTableFeatures,
} from "#/client/shared/components/app-data-table";
import type { MyAssignedTaskItemDto } from "#/shared/schemas/workspace.schema";
import { myTasksSortFieldSchema } from "#/shared/schemas/workspace.schema";
import { useWorkspaceMyTasksContext } from "../contexts/workspace-my-tasks.context";
import { useWorkspaceSearch } from "./use-workspace-search";

const myTaskColumnHelper = createServerColumnHelper<MyAssignedTaskItemDto>();

const myTaskTableColumns = myTaskColumnHelper.columns([
	myTaskColumnHelper.accessor("projectKey", {
		header: "โครงการ",
		enableSorting: true,
	}),
	myTaskColumnHelper.accessor("code", {
		header: "รหัสงาน",
		enableSorting: true,
	}),
	myTaskColumnHelper.accessor("title", {
		header: "ชื่องาน",
		enableSorting: true,
	}),
	myTaskColumnHelper.accessor("status", {
		header: "สถานะ",
		enableSorting: true,
	}),
	myTaskColumnHelper.accessor("priority", {
		header: "ความสำคัญ",
		enableSorting: true,
	}),
	myTaskColumnHelper.accessor("dueDate", {
		header: "วันครบกำหนด",
		enableSorting: true,
	}),
	myTaskColumnHelper.accessor("commentCount", {
		header: "ความคิดเห็น",
		enableSorting: false,
	}),
	myTaskColumnHelper.accessor("updatedAt", {
		header: "อัปเดตล่าสุด",
		enableSorting: true,
	}),
]);

export function useMyTasksTable() {
	const { session } = useSession();
	const currentUserId = session?.user.id ?? "";
	const { search, updateSearch } = useWorkspaceSearch();
	const { searchInput } = useWorkspaceMyTasksContext();

	const { data: matchedRows = [], isLoading } = useLiveQuery({
		query: (q) => {
			if (!currentUserId) {
				return undefined;
			}
			return buildMyAssignedTasksQuery(q, {
				currentUserId,
				status: search.status,
				priority: search.priority,
				search: searchInput,
				sortBy: search.sortBy,
				sortOrder: search.sortOrder,
			});
		},
	});

	const items: MyAssignedTaskItemDto[] = useMemo(
		() => matchedRows.map(mapMyAssignedTaskRow),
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

		const parsedField = myTasksSortFieldSchema.safeParse(firstSort.id);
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
		columns: myTaskTableColumns,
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
		columnCount: myTaskTableColumns.length,
		isPending: isLoading,
	};
}
```

**ไฟล์: `src/client/features/workspace/hooks/use-my-tasks-toolbar.ts`**
```typescript
import { useIsMyTasksSyncing } from "#/client/caches/workspace/queries/workspace-live.queries";
import {
	TASK_PRIORITY_FILTER_OPTIONS,
	TASK_STATUS_FILTER_OPTIONS,
} from "#/client/shared/helpers/task-display";
import {
	taskPriorityFilterSchema,
	taskStatusFilterSchema,
} from "#/shared/schemas/task.schema";
import { useWorkspaceMyTasksContext } from "../contexts/workspace-my-tasks.context";
import { useWorkspaceSearch } from "./use-workspace-search";

export function useMyTasksToolbar() {
	const { search, updateSearch } = useWorkspaceSearch();
	const { searchInput, setSearchInput, clearSearch } =
		useWorkspaceMyTasksContext();
	const isFetching = useIsMyTasksSyncing();

	const hasActiveFilters =
		searchInput.trim() !== "" ||
		search.status !== "all" ||
		search.priority !== "all";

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

	const handleResetFilters = () => {
		setSearchInput("");
		updateSearch({
			search: "",
			status: "all",
			priority: "all",
			page: 1,
		});
	};

	return {
		searchInput,
		status: search.status,
		priority: search.priority,
		statusOptions: TASK_STATUS_FILTER_OPTIONS,
		priorityOptions: TASK_PRIORITY_FILTER_OPTIONS,
		hasActiveFilters,
		isFetching,
		setSearchInput,
		handleClearSearch: clearSearch,
		handleStatusChange,
		handlePriorityChange,
		handleResetFilters,
	};
}
```

---

### 3.3 Refactor Activity Feature Hooks (`use-project-activity`, `use-task-activity`)

**ไฟล์: `src/client/features/projects/hooks/use-project-activity.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo } from "react";
import {
	buildProjectActivityQuery,
	PROJECT_ACTIVITY_LIMIT,
} from "#/client/caches/activity/queries/activity-live.queries";
import { formatActivityLogItem } from "#/client/shared/helpers/activity-formatter";
import { useProjectId } from "./use-project-id";

export function useProjectActivity() {
	const projectId = useProjectId();
	const { data: logs = [], isLoading } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildProjectActivityQuery(q, projectId);
		},
	});

	const items = useMemo(
		() => logs.slice(0, PROJECT_ACTIVITY_LIMIT).map(formatActivityLogItem),
		[logs],
	);

	return {
		items,
		isPending: isLoading,
	};
}
```

**ไฟล์: `src/client/features/tasks/hooks/use-task-activity.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useMemo } from "react";
import {
	buildTaskActivityQuery,
	PROJECT_ACTIVITY_LIMIT,
} from "#/client/caches/activity/queries/activity-live.queries";
import { formatActivityLogItem } from "#/client/shared/helpers/activity-formatter";
import { useTaskDetail } from "./use-task-detail";

export function useTaskActivity() {
	const { projectId, taskId } = useTaskDetail();
	const { data: logs = [], isLoading } = useLiveQuery({
		query: (q) => {
			if (!projectId || !taskId) {
				return undefined;
			}
			return buildTaskActivityQuery(q, projectId, taskId);
		},
	});

	const items = useMemo(
		() => logs.slice(0, PROJECT_ACTIVITY_LIMIT).map(formatActivityLogItem),
		[logs],
	);

	return {
		items,
		isPending: isLoading,
	};
}
```

---

### 3.4 อัปเดต Route Loaders ทั้ง 3 เส้นทาง (`preloadLiveQuery`)

**ไฟล์: `src/routes/_auth/index.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { buildWorkspaceRecentActivityQuery } from "#/client/caches/activity/queries/activity-live.queries";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { projectRolesCollection } from "#/client/caches/projects/collections/project-roles.collection";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { taskCommentsCollection } from "#/client/caches/tasks/collections/task-comments.collection";
import { tasksCollection } from "#/client/caches/tasks/collections/tasks.collection";
import { WorkspaceScreen } from "#/client/features/workspace/screens/workspace.screen";
import { myTasksSearchSchema } from "#/shared/schemas/workspace.schema";

export const Route = createFileRoute("/_auth/")({
	validateSearch: myTasksSearchSchema,
	loader: async ({ context }) => {
		await Promise.all([
			context.dbClient.collection(projectsCollection).preload(),
			context.dbClient.collection(projectMembersCollection).preload(),
			context.dbClient.collection(projectRolesCollection).preload(),
			context.dbClient.collection(tasksCollection).preload(),
			context.dbClient.collection(taskCommentsCollection).preload(),
			context.dbClient.preloadLiveQuery({
				query: (q) => buildWorkspaceRecentActivityQuery(q),
			}),
		]);
	},
	component: WorkspaceScreen,
});
```

**ไฟล์: `src/routes/_auth/projects/$projectId/activity.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { buildProjectActivityQuery } from "#/client/caches/activity/queries/activity-live.queries";
import { ProjectActivityScreen } from "#/client/features/projects/screens/project-activity.screen";

export const Route = createFileRoute("/_auth/projects/$projectId/activity")({
	loader: ({ context, params }) =>
		context.dbClient.preloadLiveQuery({
			query: (q) => buildProjectActivityQuery(q, params.projectId),
		}),
	component: ProjectActivityScreen,
});
```

**ไฟล์: `src/routes/_auth/projects/$projectId/tasks/$taskId.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { buildTaskActivityQuery } from "#/client/caches/activity/queries/activity-live.queries";
import { projectDirectoryUsersCollection } from "#/client/caches/projects/collections/project-directory-users.collection";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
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
			context.dbClient.preloadLiveQuery({
				query: (q) =>
					buildTaskActivityQuery(q, params.projectId, params.taskId),
			}),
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

### 3.5 Cutover Invalidation Helpers และล้าง Unused Keys

เปลี่ยน Invalidation Helpers ของทั้ง 3 Collections หลักให้ชี้มายัง `invalidateActivitySubsets` (โดยคง Signature เดิมไว้ทั้งหมด ทำให้ Actions ทั้งหมดใน Milestones 3–5 ทำงานต่อได้ทันทีโดยไม่ต้องแก้) และลบ Import `workspaceKeys` ที่ไม่จำเป็นแล้ว:

**ไฟล์: `src/client/caches/projects/collections/projects.collection.ts` (ส่วนบนและ `invalidateProjectDependents`)**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { invalidateActivitySubsets } from "#/client/caches/activity/keys";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { deleteProjectFn } from "#/server-functions/projects/delete-project.fn";
import { syncProjectsFn } from "#/server-functions/projects/sync-projects.fn";
import { updateProjectFn } from "#/server-functions/projects/update-project.fn";
import { projectSyncItemDtoSchema } from "#/shared/schemas/project.schema";
import { projectsKeys } from "../keys";

export async function invalidateProjectDependents(
	queryClient: QueryClient,
	projectId?: string,
): Promise<void> {
	await invalidateActivitySubsets(queryClient, projectId);
}
```

**ไฟล์: `src/client/caches/projects/collections/project-members.collection.ts` (ส่วนบนและ `invalidateMemberDependents`)**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { invalidateActivitySubsets } from "#/client/caches/activity/keys";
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
	await invalidateActivitySubsets(queryClient, projectId);
}
```

**ไฟล์: `src/client/caches/tasks/collections/tasks.collection.ts` (ส่วนบนและ `invalidateTaskDependents`)**
```typescript
import { BasicIndex, collectionOptions } from "@tanstack/db";
import { queryCollectionOptions } from "@tanstack/query-db-collection";
import type { QueryClient } from "@tanstack/react-query";
import { invalidateActivitySubsets } from "#/client/caches/activity/keys";
import { runWithDbFeedback } from "#/client/caches/db-helpers";
import { projectsKeys } from "#/client/caches/projects/keys";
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
		invalidateActivitySubsets(queryClient, projectId),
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
```

ทำความสะอาด Keys ที่ไม่มีผู้ใช้งานเหลืออยู่ใน `projects/keys.ts` และ `tasks/keys.ts`:

**ไฟล์: `src/client/caches/projects/keys.ts`**
```typescript
export const projectsKeys = {
	all: ["projects"] as const,
	syncList: () => [...projectsKeys.all, "sync-list"] as const,
	syncMembers: () => [...projectsKeys.all, "sync-members"] as const,
};
```

**ไฟล์: `src/client/caches/tasks/keys.ts`**
```typescript
export const tasksKeys = {
	all: ["tasks"] as const,
	syncList: () => [...tasksKeys.all, "sync-list"] as const,
	syncComments: () => [...tasksKeys.all, "sync-comments"] as const,
};
```

---

### 3.6 ลบไฟล์ Legacy TanStack Query Cache ที่ถูกแทนที่ทั้งหมด

ลบ 4 ไฟล์ Cache เดิมที่ไม่มีผู้เรียกใช้งานหลงเหลืออยู่อีกต่อไป:

```bash
git rm \
  src/client/caches/projects/queries/project-activity.query.ts \
  src/client/caches/workspace/queries/workspace-overview.query.ts \
  src/client/caches/workspace/queries/my-assigned-tasks.query.ts \
  src/client/caches/workspace/keys.ts
```

---

## 4. การตรวจสอบความถูกต้องครบวงจรและ Git Commit (Final Verification & Commit)

### 4.1 รันชุดคำสั่งตรวจสอบระดับ Production ครบทั้ง 6 ด่าน

```bash
bun run generate-routes
bun run typecheck
bun run format
bun run check
bun run audit
bun run build
```

### 4.2 เช็กลิสต์ทดสอบใน Browser (`bun run dev`)

1. **Workspace Dashboard (`/`) — Zero Extra Requests & Live KPIs**:
   - เปิด DevTools -> Network Tab แล้วเข้าหน้า `/` -> ตรวจพบ `syncActivityFn` ถูกเรียกพร้อม Payload **`{ limit: 10 }`** (ไม่ใช่โหลด Activity ทั้งฐานข้อมูล!)
   - พิมพ์ค้นหาในช่อง **"ค้นหารหัสงาน ชื่องาน หรือโครงการ..."**, สลับตัวกรองสถานะ/ความสำคัญ และกดเรียงคอลัมน์ `โครงการ` หรือ `วันครบกำหนด` -> ตารางตอบสนอง **0ms** โดย **ไม่มี Network Request เกิดขึ้นเลย**
   - ตรวจตัวเลข **"สมาชิก"** และ **"งานค้าง"** บนการ์ด **"โครงการที่กำลังดำเนินการ"** ว่าตรงกับจำนวนจริง (ไม่มีอาการตัวเลขคูณไขว้แบบ Cartesian Fan-Out)
2. **Predicate Pushdown บน Project Activity & Task Detail**:
   - เปิด `/projects/$projectId/activity` -> Network Tab แสดง `syncActivityFn` พร้อม **`{ projectId, limit: 50 }`**
   - เปิด `/projects/$projectId/tasks/$taskId` -> Network Tab แสดง `syncActivityFn` พร้อม **`{ projectId, taskId, limit: 50 }`** (ดึงเฉพาะกิจกรรมของงานนั้นโดยตรงจาก PostgreSQL)
3. **End-to-End Cross-Module Reactivity & Targeted Invalidation**:
   - เปลี่ยนสถานะงานที่มอบหมายให้ตัวเองจาก `ต้องทำ` -> `เสร็จสิ้น` (หรือทำ Bulk Update จาก Milestone 5) -> เมื่อกลับมาที่ `/` (Workspace Dashboard):
     - การ์ด **งานค้างของฉัน** ลดลง 1 และ **งานที่ปิดเสร็จแล้ว** เพิ่มขึ้น 1 ทันทีโดยไม่รอ Server Overview API
     - จำนวน **งานค้าง** บนการ์ด Active Projects ลดลงตรงกันทันที
     - การ์ด **กิจกรรมล่าสุดในพื้นที่ทำงาน** แสดง Log เหตุการณ์ที่เพิ่งเกิดขึ้นล่าสุดอัตโนมัติ (จาก `invalidateActivitySubsets`) โดยไม่ไปกวน Cache กิจกรรมของโครงการอื่น

### 4.3 บันทึก Commit ปิดท้ายบทเรียนเสริม

```bash
git add -A
git commit -m "tanstack-db.milestone-6.frontend.step-2: Migrate workspace and activity feeds to TanStack DB and clean legacy caches"
```

---

## บทสรุปความสำเร็จตลอดทั้ง 6 Milestones

ยินดีด้วย! คุณได้ยกระดับ **TaskFlow** จากสถาปัตยกรรม Page-by-Page Cache มาเป็น **Full-Stack Normalized Client Store ด้วย TanStack DB** อย่างสมบูรณ์ภายใต้กฎสถาปัตยกรรมที่เข้มงวดทุกประการ:

- **Milestone 1**: Request-Scoped `DbClient` + `routerWithDbClient` (SSR Safe 100%) และ `db-helpers.ts` รวมศูนย์ Mutation Toast ตาม `client.md#8`
- **Milestone 2**: Eager Reference Collections (`roles`, `permissions`, `assignableRoles`, `users`) พร้อม Client-Side Filtering/Sorting
- **Milestone 3**: Normalized `projects` + `projectMembers` + Cross-Collection Joins และ `createOptimisticAction`
- **Milestone 4**: Normalized `tasks` + `taskComments` พร้อม Optimistic Finite State Machine (FSM) และ Server Sequence `KEY-N` Reconciliation
- **Milestone 5**: Local-Only `taskSelectionCollection` ผสาน `dbClient.createTransaction` + PostgreSQL `IUnitOfWork` Batch Upsert (Zero N+1)
- **Milestone 6**: `syncMode: "on-demand"` + `parseLoadSubsetOptions` Predicate Pushdown, Targeted Subset Invalidation และ Workspace Cross-Module Live Dashboard (ปลอด Cartesian Fan-Out)

กลับไปดูภาพรวมทั้งหมดได้ที่ [แผนแม่บทบทเรียนเสริม TanStack DB](./development-roadmap.md)
