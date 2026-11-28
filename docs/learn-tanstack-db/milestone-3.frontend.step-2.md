# Milestone 3 — Frontend Step 2: Cross-Collection Live Queries, Hooks Refactor & Project Route Loaders

ใน Step สุดท้ายของ Milestone 3 เราจะประกอบ **Shared Cross-Collection Live Query Helpers** บน `projectsCollection`, `projectMembersCollection`, `projectRolesCollection` และ `projectDirectoryUsersCollection` เข้ากับ Context, Feature Hooks ทั้ง 11 ไฟล์ และ Route Loaders ของโมดูล **Projects** โดยยังคง **Zero-Props UI Components (`.tsx`) เดิมไว้ครบทั้งหมดโดยไม่ต้องแก้ไขแม้แต่ไฟล์เดียว** และรักษาไฟล์ Query เดิมที่โมดูล Tasks (Milestone 4) และ Activity (Milestone 6) ยังใช้งานอยู่

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ที่สร้าง แก้ไข และลบใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/caches/projects/queries/project-live.queries.ts` | สร้างใหม่ | ศูนย์รวม Cross-Collection Query Builders (`buildProjectSummaryQuery`, `buildProjectMembersByProjectQuery`, `buildProjectRolesListQuery`) และ `useIsProjectsSyncing` |
| 2 | `src/client/features/projects/contexts/projects.context.tsx` | แก้ไข | รวมสถานะ `searchInput` ร่วมกับ URL Search Param (200ms Debounce sync) เพื่อให้งานตารางกรองได้แบบ 0ms |
| 3 | `src/client/features/projects/hooks/use-projects-table.ts` | แก้ไข | รัน `useLiveQuery` ข้าม 3 Collections พร้อมคำนวณ `memberCount`, `myRoleName`, `canUpdate` และการแบ่งหน้า/เรียงลำดับฝั่ง Client |
| 4 | `src/client/features/projects/hooks/use-projects-toolbar.ts` | แก้ไข | อ่าน `searchInput` จาก Context และติดตามสถานะ Background Sync ผ่าน `useIsProjectsSyncing()` |
| 5 | `src/client/features/projects/hooks/use-create-project-form.ts` | แก้ไข | เปลี่ยนมาใช้ `useCreateProjectAction()` |
| 6 | `src/client/features/projects/hooks/use-edit-project-form.ts` | แก้ไข | เปลี่ยนมาใช้ `dbClient.collection(projectsCollection).update(...)` + `tx.when("settled")` |
| 7 | `src/client/features/projects/hooks/use-archive-project-dialog.ts` | แก้ไข | เปลี่ยนมาใช้ `useToggleProjectArchiveAction()` |
| 8 | `src/client/features/projects/hooks/use-project-detail.ts` | แก้ไข | ประกอบ `ProjectDetailDto` แบบ Reactive ด้วย `buildProjectSummaryQuery` และ Role Permissions lookup |
| 9 | `src/client/features/projects/hooks/use-project-settings-form.ts` | แก้ไข | ใช้ `projectsCollection.update(...)` และ `useToggleProjectArchiveAction()` |
| 10 | `src/client/features/projects/hooks/use-delete-project-dialog.ts` | แก้ไข | ใช้ `projectsCollection.delete(id, { optimistic: false })` เพื่อรอให้เซิร์ฟเวอร์ลบสำเร็จก่อน Redirect |
| 11 | `src/client/features/projects/hooks/use-project-members-table.ts` | แก้ไข | อ่านรายชื่อสมาชิกของโครงการจาก `projectMembersCollection` ผ่าน `useLiveQuery` |
| 12 | `src/client/features/projects/hooks/use-add-project-member-form.ts` | แก้ไข | กรองรายชื่อผู้ที่ยังไม่เป็นสมาชิกจาก `projectDirectoryUsersCollection` เทียบกับ `projectMembersCollection` แบบ 0ms |
| 13 | `src/client/features/projects/hooks/use-change-member-role-form.ts` | แก้ไข | อัปเดต `roleId` พร้อม Snapshot บทบาท (`roleName`, `roleSlug`, `isOwnerRole`) แบบ Optimistic + Auto Rollback |
| 14 | `src/client/features/projects/hooks/use-remove-member-dialog.ts` | แก้ไข | ใช้ `projectMembersCollection.delete(...)` + Auto Rollback เมื่อติดกฎ `LastProjectOwnerError` |
| 15 | `src/routes/_auth/projects/index.tsx` | แก้ไข | Preload `projectsCollection`, `projectMembersCollection`, `projectRolesCollection` ใน SSR/Loader |
| 16 | `src/routes/_auth/projects/$projectId/route.tsx` | แก้ไข | Preload 3 Collections และเช็ก `projects.has(params.projectId)` เพื่อรักษา `ProjectRouteErrorScreen` |
| 17 | `src/routes/_auth/projects/$projectId/members.tsx` | แก้ไข | Preload `projectMembersCollection`, `projectRolesCollection`, `projectDirectoryUsersCollection` |
| 18 | ไฟล์ Query/Mutate เดิมใน `caches/projects/` (10 ไฟล์) | ลบทิ้ง | ถอดไฟล์เดิมที่ถูกแทนที่ออกทั้งหมด *(คง `project-members.query.ts` และ `project-activity.query.ts` ไว้)* |

> **หมายเหตุ Boundary สำหรับ Milestone ถัดไป**:
> ฟิลด์ `taskCount` ใน `projectsCollection` ยังคงอ่านค่าตั้งต้นที่ Server Sync มาใน Milestone 3 และจะอัปเกรดเป็น Cross-Collection Count จาก `tasksCollection` แบบ Live 0ms ใน **Milestone 4**

### แผนภาพการทำงานหลัง Refactor (Projects Cross-Collection Flow)

```mermaid
flowchart TD
    subgraph Routes["Project Routes (SSR Preload)"]
        R_LIST["/projects\npreload(projects, members, roles)"]
        R_DETAIL["/projects/$projectId\npreload + projects.has guard"]
        R_MEM["/projects/$projectId/members\npreload(members, roles, directoryUsers)"]
    end

    subgraph SharedQueries["src/client/caches/projects/queries/project-live.queries.ts"]
        Q_SUM["buildProjectSummaryQuery\nleftJoin(myMemberRoles) + leftJoin(member) + count(member?.id)"]
        Q_MEM["buildProjectMembersByProjectQuery"]
        Q_ROLE["buildProjectRolesListQuery"]
    end

    subgraph FeatureHooks["Feature Contexts & Hooks"]
        H_TBL["useProjectsTable + ProjectsProvider\n0ms search / slice pagination / canUpdate"]
        H_DET["useProjectDetail\nProjectHeader & Overview Permissions"]
        H_MEM["Members Hooks\nAdd / Change Role / Remove (Auto Rollback)"]
    end

    subgraph ZeroPropsUI["Zero-Props UI Components (Unchanged)"]
        UI_LIST["ProjectsToolbar / ProjectsTable / Dialogs"]
        UI_DET["ProjectHeader / ProjectSummaryCard / Settings"]
        UI_MEM["ProjectMembersTable / AddMember / Dialogs"]
    end

    R_LIST --> H_TBL
    R_DETAIL --> H_DET
    R_MEM --> H_MEM
    Q_SUM --> H_TBL
    Q_SUM --> H_DET
    Q_MEM --> H_MEM
    Q_ROLE --> H_TBL
    Q_ROLE --> H_DET
    Q_ROLE --> H_MEM
    H_TBL --> UI_LIST
    H_DET --> UI_DET
    H_MEM --> UI_MEM
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 DRY Cross-Collection Join และหลีกเลี่ยง Array ใน `groupBy`

ทั้งหน้าตารางรายการโครงการ (`useProjectsTable`) และหน้ารายละเอียดโครงการ (`useProjectDetail`) ต่างต้อง Join `projectsCollection` เข้ากับ:
1. **Subquery `myMemberRoles`**: Join `projectMembersCollection` กับ `projectRolesCollection` กรองเฉพาะ `eq(member.userId, currentUserId)`
2. **`projectMembersCollection`**: เพื่อคำนวณจำนวนสมาชิกต่อโครงการด้วย `count(member?.id)` (ใน TanStack DB ผลลัพธ์ของ `count(member?.id)` บน `leftJoin` ที่ไม่มีแถวตรงกันจะคืน `0` เช่นเดียวกับ `COUNT(col)` ใน SQL)

การรวมโครงสร้าง Join/Filter/GroupBy ไว้ใน `buildProjectSummaryQuery` ภายใน `src/client/caches/projects/queries/project-live.queries.ts` ช่วยให้มี Source of Truth เดียวโดยไม่คัดลอก Logic ซ้ำ

นอกจากนี้ เรายัง **ไม่ใส่ฟิลด์ประเภท Array (`permissions: string[]`) ลงใน `.groupBy(...)`** แต่เลือก Group เฉพาะค่า Scalar (`id`, `my?.roleId`, `my?.roleName`, `my?.roleSlug`) แล้วค่อยนำ `myRoleId` ไปเปิดสิทธิ์จาก `projectRolesCollection`:
- ใน `useProjectsTable`: สร้าง `updatableRoleIds` Set จาก `projectRolesCollection` เพื่อคำนวณ `canUpdate` ของแต่ละแถวอย่างรวดเร็ว
- ใน `useProjectDetail`: Query `projectRolesCollection` ด้วย `eq(role.id, summaryRow.myRoleId)` เพื่อดึง `myPermissions`
- สำหรับ System Admin ที่เข้าดูโครงการด้วยสิทธิ์ `project:read_all` โดยไม่ได้เป็นสมาชิกในโครงการนั้น Left Join `my` จะไม่มีค่า (`undefined`) ซึ่ง Hook จะแปลงเป็น `myRole: null`, `myPermissions: []` และ `canUpdate: false` ได้ตรงตามสัญญา `shared/schemas/project.schema.ts`

### 2.2 0ms Search ควบคู่ Shareable URL Search Params

ใน UI เดิม `ProjectsToolbar` ถือ `useState(searchInput)` แยกจากตาราง จึงต้องรอ 300ms Debounce ให้ URL เปลี่ยนก่อนจึงจะยิง Query ใหม่ เมื่อย้ายมาใช้ TanStack DB:
- เราย้าย `searchInput` เข้ามาไว้ใน `ProjectsProvider` (`projects.context.tsx`) เพื่อส่งต่อค่าล่าสุดไปยัง `useProjectsTable` ทันทีที่ผู้ใช้พิมพ์ (**0ms Client Search**)
- ยังคง `setTimeout(..., 200)` เพื่อ Sync URL `?search=...&page=1` สำหรับการแชร์ลิงก์, Refresh หน้า, หรือกดปุ่ม Back/Forward ของเบราว์เซอร์
- ระหว่างที่พิมพ์ค้าง (ก่อน Debounce Sync URL ครบ 200ms) `effectivePage` จะสลับเป็นหน้า `1` ทันทีเพื่อไม่ให้ผู้ใช้ติดอยู่บนหน้า 2 ที่ว่างเปล่า
- ใน `useProjectsTable` เราใช้ `AppDataTable` (`serverTableFeatures`, `manualPagination: true`, `manualSorting: true`) ตามเดิม แต่ให้ `rowCount: items.length` และ `data: items.slice(...)` จากผลลัพธ์ `useLiveQuery` ทำให้ **ไม่จำเป็นต้องแก้ Component UI ของตารางเลย**

### 2.3 Non-Optimistic Delete (`{ optimistic: false }`) และ Loader Guard

เมื่อผู้ใช้กดยืนยันลบโครงการใน `useDeleteProjectDialog` ขณะอยู่บน Route `/projects/$projectId`:
- หากลบแบบ Optimistic ทันที `projectsCollection` จะนำแถวของโครงการนั้นออกก่อนที่ Server จะตอบกลับ ส่งผลให้ `useProjectDetail()` คืน `project = null` ชั่วขณะ ทำให้ `ProjectHeader` และ `ProjectSummaryCard` กะพริบเป็น `<Skeleton />` ก่อน Redirect
- การส่ง **`{ optimistic: false }`** ให้ `projects.delete(project.id, { optimistic: false })` ร่วมกับ `await tx.when("settled")` จะคงสถานะแถวเดิมไว้ระหว่างแสดง Loading Spinner จนกว่า Server ลบและ Refetch เสร็จสิ้น แล้วจึงปิด Dialog และ `navigate({ to: "/projects" })` ทันที
- ส่วนใน `src/routes/_auth/projects/$projectId/route.tsx` เนื่องจาก `syncProjectsFn()` คืนลิสต์โครงการทั้งหมดที่เข้าถึงได้ (ไม่ได้โยน Error ราย ID เหมือน `getProjectByIdFn`) เราจึงเพิ่มการตรวจ `if (!projects.has(params.projectId)) throw new Error(...)` หลัง `preload()` เพื่อให้ `errorComponent: ProjectRouteErrorScreen` ทำงานเหมือนเดิมทุกประการ

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้าง `src/client/caches/projects/queries/project-live.queries.ts`

รวม Helper สร้าง Query ข้าม Collections และการเช็กสถานะ Fetching ไว้ในชั้น `client/caches/` ตาม Boundary Rule:

**ไฟล์: `src/client/caches/projects/queries/project-live.queries.ts`**
```typescript
import type { InitialQueryBuilder } from "@tanstack/db";
import { count, eq, ilike, or } from "@tanstack/db";
import { useIsFetching } from "@tanstack/react-query";
import type {
	ProjectSortField,
	ProjectStatusFilter,
} from "#/shared/schemas/project.schema";
import { projectMembersCollection } from "../collections/project-members.collection";
import { projectRolesCollection } from "../collections/project-roles.collection";
import { projectsCollection } from "../collections/projects.collection";
import { projectsKeys } from "../keys";

export interface ProjectSummaryQueryOptions {
	readonly currentUserId: string;
	readonly projectId?: string;
	readonly status?: ProjectStatusFilter;
	readonly search?: string;
	readonly sortBy?: ProjectSortField;
	readonly sortOrder?: "asc" | "desc";
}

export function buildProjectSummaryQuery(
	q: InitialQueryBuilder,
	options: ProjectSummaryQueryOptions,
) {
	const myMemberRoles = q
		.from({ m: projectMembersCollection })
		.join({ r: projectRolesCollection }, ({ m, r }) => eq(m.roleId, r.id))
		.where(({ m }) => eq(m.userId, options.currentUserId))
		.select(({ m, r }) => ({
			projectId: m.projectId,
			roleId: r.id,
			roleName: r.name,
			roleSlug: r.slug,
		}));

	let query = q
		.from({ project: projectsCollection })
		.leftJoin({ my: myMemberRoles }, ({ project, my }) =>
			eq(project.id, my.projectId),
		)
		.leftJoin({ member: projectMembersCollection }, ({ project, member }) =>
			eq(project.id, member.projectId),
		);

	if (options.projectId) {
		const targetProjectId = options.projectId;
		query = query.where(({ project }) => eq(project.id, targetProjectId));
	}

	if (options.status && options.status !== "all") {
		const targetStatus = options.status;
		query = query.where(({ project }) => eq(project.status, targetStatus));
	}

	const trimmedSearch = options.search?.trim() ?? "";
	if (trimmedSearch) {
		const pattern = `%${trimmedSearch}%`;
		query = query.where(({ project }) =>
			or(ilike(project.key, pattern), ilike(project.name, pattern)),
		);
	}

	const sortBy = options.sortBy ?? "updatedAt";
	const sortOrder = options.sortOrder ?? "desc";

	return query
		.groupBy(({ project, my }) => [
			project.id,
			project.key,
			project.name,
			project.description,
			project.status,
			project.taskSequence,
			project.createdById,
			project.createdByName,
			project.taskCount,
			project.createdAt,
			project.updatedAt,
			my?.roleId,
			my?.roleName,
			my?.roleSlug,
		])
		.select(({ project, my, member }) => ({
			id: project.id,
			key: project.key,
			name: project.name,
			description: project.description,
			status: project.status,
			taskSequence: project.taskSequence,
			createdById: project.createdById,
			createdByName: project.createdByName,
			taskCount: project.taskCount,
			createdAt: project.createdAt,
			updatedAt: project.updatedAt,
			memberCount: count(member?.id),
			myRoleId: my?.roleId,
			myRoleName: my?.roleName,
			myRoleSlug: my?.roleSlug,
		}))
		.orderBy(({ project }) => project[sortBy], sortOrder);
}

export function buildProjectMembersByProjectQuery(
	q: InitialQueryBuilder,
	projectId: string,
) {
	return q
		.from({ member: projectMembersCollection })
		.where(({ member }) => eq(member.projectId, projectId))
		.orderBy(({ member }) => member.joinedAt, "asc");
}

export function buildProjectRolesListQuery(q: InitialQueryBuilder) {
	return q
		.from({ role: projectRolesCollection })
		.orderBy(({ role }) => role.name, "asc");
}

export function useIsProjectsSyncing(): boolean {
	return useIsFetching({ queryKey: projectsKeys.syncList() }) > 0;
}
```

---

### 3.2 อัปเดต `src/client/features/projects/contexts/projects.context.tsx`

เพิ่มการจัดการ `searchInput` ร่วมกับ `useProjectsSearch()` ใน `ProjectsProvider` เพื่อให้ Toolbar และ Table ใช้ค่าค้นหาสดตัวเดียวกัน:

**ไฟล์: `src/client/features/projects/contexts/projects.context.tsx`**
```tsx
import type { ReactNode } from "react";
import { createContext, useContext, useEffect, useState } from "react";
import type { ProjectListItemDto } from "#/shared/schemas/project.schema";
import { useProjectsSearch } from "../hooks/use-projects-search";

export interface ArchiveDialogTarget {
	readonly project: ProjectListItemDto;
	readonly mode: "archive" | "restore";
}

interface ProjectsContextValue {
	searchInput: string;
	isCreateDialogOpen: boolean;
	editingProject: ProjectListItemDto | null;
	archiveTarget: ArchiveDialogTarget | null;
	setSearchInput: (value: string) => void;
	clearSearch: () => void;
	openCreateDialog: () => void;
	closeCreateDialog: () => void;
	openEditDialog: (project: ProjectListItemDto) => void;
	closeEditDialog: () => void;
	requestArchiveToggle: (project: ProjectListItemDto) => void;
	closeArchiveDialog: () => void;
}

const ProjectsContext = createContext<ProjectsContextValue | null>(null);

export function ProjectsProvider({ children }: { children: ReactNode }) {
	const { search, updateSearch } = useProjectsSearch();
	const [searchInput, setSearchInput] = useState(search.search);
	const [isCreateDialogOpen, setIsCreateDialogOpen] = useState(false);
	const [editingProject, setEditingProject] =
		useState<ProjectListItemDto | null>(null);
	const [archiveTarget, setArchiveTarget] =
		useState<ArchiveDialogTarget | null>(null);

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

	const value: ProjectsContextValue = {
		searchInput,
		isCreateDialogOpen,
		editingProject,
		archiveTarget,
		setSearchInput,
		clearSearch,
		openCreateDialog: () => setIsCreateDialogOpen(true),
		closeCreateDialog: () => setIsCreateDialogOpen(false),
		openEditDialog: (project) => setEditingProject(project),
		closeEditDialog: () => setEditingProject(null),
		requestArchiveToggle: (project) =>
			setArchiveTarget({
				project,
				mode: project.status === "active" ? "archive" : "restore",
			}),
		closeArchiveDialog: () => setArchiveTarget(null),
	};

	return (
		<ProjectsContext.Provider value={value}>
			{children}
		</ProjectsContext.Provider>
	);
}

export function useProjectsContext(): ProjectsContextValue {
	const ctx = useContext(ProjectsContext);
	if (!ctx) {
		throw new Error(
			"useProjectsContext must be used inside <ProjectsProvider>",
		);
	}
	return ctx;
}
```

---

### 3.3 อัปเดต Hooks หน้าหลักรายการโครงการ (`/projects`)

**ไฟล์: `src/client/features/projects/hooks/use-projects-table.ts`**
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
	buildProjectRolesListQuery,
	buildProjectSummaryQuery,
} from "#/client/caches/projects/queries/project-live.queries";
import { useSession } from "#/client/features/auth/hooks/use-session";
import {
	createServerColumnHelper,
	serverTableFeatures,
} from "#/client/shared/components/app-data-table";
import type { ProjectListItemDto } from "#/shared/schemas/project.schema";
import { projectSortFieldSchema } from "#/shared/schemas/project.schema";
import { useProjectsContext } from "../contexts/projects.context";
import { useProjectsSearch } from "./use-projects-search";

const projectColumnHelper = createServerColumnHelper<ProjectListItemDto>();

const projectTableColumns = projectColumnHelper.columns([
	projectColumnHelper.accessor("key", {
		header: "Key",
		enableSorting: true,
	}),
	projectColumnHelper.accessor("name", {
		header: "ชื่อโปรเจกต์",
		enableSorting: true,
	}),
	projectColumnHelper.accessor("status", {
		header: "สถานะ",
		enableSorting: true,
	}),
	projectColumnHelper.accessor("memberCount", {
		header: "สมาชิก",
		enableSorting: false,
	}),
	projectColumnHelper.accessor("taskCount", {
		header: "งานทั้งหมด",
		enableSorting: false,
	}),
	projectColumnHelper.accessor("myRoleName", {
		header: "บทบาทของฉัน",
		enableSorting: false,
	}),
	projectColumnHelper.accessor("updatedAt", {
		header: "อัปเดตล่าสุด",
		enableSorting: true,
	}),
	projectColumnHelper.display({
		id: "actions",
		header: "จัดการ",
		enableSorting: false,
	}),
]);

export function useProjectsTable() {
	const { session } = useSession();
	const { search, updateSearch } = useProjectsSearch();
	const { searchInput, openEditDialog, requestArchiveToggle } =
		useProjectsContext();
	const currentUserId = session?.user.id ?? "";

	const { data: matchedRows = [], isLoading } = useLiveQuery({
		query: (q) =>
			buildProjectSummaryQuery(q, {
				currentUserId,
				status: search.status,
				search: searchInput,
				sortBy: search.sortBy,
				sortOrder: search.sortOrder,
			}),
	});

	const { data: projectRoles = [], isLoading: isRolesLoading } = useLiveQuery({
		query: (q) => buildProjectRolesListQuery(q),
	});

	const updatableRoleIds = useMemo(
		() =>
			new Set(
				projectRoles
					.filter((role) => role.permissions.includes("project:update"))
					.map((role) => role.id),
			),
		[projectRoles],
	);

	const items: ProjectListItemDto[] = useMemo(
		() =>
			matchedRows.map((row) => ({
				id: row.id,
				key: row.key,
				name: row.name,
				description: row.description,
				status: row.status,
				taskSequence: row.taskSequence,
				createdById: row.createdById,
				createdByName: row.createdByName,
				memberCount: row.memberCount,
				taskCount: row.taskCount,
				myRoleName: row.myRoleName ?? null,
				canUpdate: row.myRoleId ? updatableRoleIds.has(row.myRoleId) : false,
				createdAt: row.createdAt,
				updatedAt: row.updatedAt,
			})),
		[matchedRows, updatableRoleIds],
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

		const parsedField = projectSortFieldSchema.safeParse(firstSort.id);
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
		columns: projectTableColumns,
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
		columnCount: projectTableColumns.length,
		isPending: isLoading || isRolesLoading,
		openEditDialog,
		requestArchiveToggle,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-projects-toolbar.ts`**
```typescript
import { useIsProjectsSyncing } from "#/client/caches/projects/queries/project-live.queries";
import { useSession } from "#/client/features/auth/hooks/use-session";
import { projectStatusFilterSchema } from "#/shared/schemas/project.schema";
import { useProjectsContext } from "../contexts/projects.context";
import { useProjectsSearch } from "./use-projects-search";

export function useProjectsToolbar() {
	const { session } = useSession();
	const { searchInput, setSearchInput, clearSearch, openCreateDialog } =
		useProjectsContext();
	const { search, updateSearch } = useProjectsSearch();
	const isFetching = useIsProjectsSyncing();

	const canCreateProject =
		session?.user.systemPermissions.includes("project:create") ?? false;

	const handleStatusChange = (nextValue: unknown) => {
		const parsed = projectStatusFilterSchema.safeParse(nextValue);
		if (!parsed.success || parsed.data === search.status) {
			return;
		}
		updateSearch({ status: parsed.data, page: 1 });
	};

	return {
		searchInput,
		status: search.status,
		isFetching,
		canCreateProject,
		setSearchInput,
		handleClearSearch: clearSearch,
		handleStatusChange,
		openCreateDialog,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-create-project-form.ts`**
```typescript
import { useCreateProjectAction } from "#/client/caches/projects/actions/create-project.action";
import { useAppForm } from "#/client/shared/components/app-form";
import { createProjectInputSchema } from "#/shared/schemas/project.schema";
import { useProjectsContext } from "../contexts/projects.context";

export function useCreateProjectForm() {
	const { isCreateDialogOpen, closeCreateDialog } = useProjectsContext();
	const createProject = useCreateProjectAction();

	const form = useAppForm({
		defaultValues: {
			key: "",
			name: "",
			description: "",
		},
		validators: {
			onBlur: createProjectInputSchema,
			onSubmit: createProjectInputSchema,
		},
		onSubmit: async ({ value }) => {
			try {
				await createProject(value);
				form.reset();
				closeCreateDialog();
			} catch {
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
		handleOpenChange,
		form,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-edit-project-form.ts`**
```typescript
import { useEffect } from "react";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useAppForm } from "#/client/shared/components/app-form";
import { updateProjectInputSchema } from "#/shared/schemas/project.schema";
import { useProjectsContext } from "../contexts/projects.context";

export function useEditProjectForm() {
	const dbClient = useAppDb();
	const { editingProject, closeEditDialog } = useProjectsContext();

	const form = useAppForm({
		defaultValues: {
			projectId: editingProject?.id ?? "",
			name: editingProject?.name ?? "",
			description: editingProject?.description ?? "",
		},
		validators: {
			onBlur: updateProjectInputSchema,
			onSubmit: updateProjectInputSchema,
		},
		onSubmit: async ({ value }) => {
			try {
				const projects = dbClient.collection(projectsCollection);
				const tx = projects.update(value.projectId, (draft) => {
					draft.name = value.name.trim();
					draft.description = value.description.trim();
					draft.updatedAt = new Date().toISOString();
				});
				await tx.when("settled");
				closeEditDialog();
			} catch {
				return;
			}
		},
	});

	useEffect(() => {
		if (!editingProject) {
			return;
		}
		form.reset({
			projectId: editingProject.id,
			name: editingProject.name,
			description: editingProject.description,
		});
	}, [editingProject, form]);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeEditDialog();
		}
	};

	return {
		editingProject,
		handleOpenChange,
		form,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-archive-project-dialog.ts`**
```typescript
import { useState } from "react";
import { useToggleProjectArchiveAction } from "#/client/caches/projects/actions/archive-project.action";
import { useProjectsContext } from "../contexts/projects.context";

export function useArchiveProjectDialog() {
	const { archiveTarget, closeArchiveDialog } = useProjectsContext();
	const toggleProjectArchive = useToggleProjectArchiveAction();
	const [isSubmitting, setIsSubmitting] = useState(false);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeArchiveDialog();
		}
	};

	const handleConfirm = async () => {
		if (!archiveTarget) {
			return;
		}

		setIsSubmitting(true);
		try {
			await toggleProjectArchive({
				projectId: archiveTarget.project.id,
				mode: archiveTarget.mode,
			});
			closeArchiveDialog();
		} catch {
			return;
		} finally {
			setIsSubmitting(false);
		}
	};

	return {
		archiveTarget,
		isSubmitting,
		handleOpenChange,
		handleConfirm,
	};
}
```

---

### 3.4 อัปเดต Hooks ภาพรวมและตั้งค่าโครงการ (`/projects/$projectId`)

**ไฟล์: `src/client/features/projects/hooks/use-project-detail.ts`**
```typescript
import { eq } from "@tanstack/db";
import { useLiveQuery } from "@tanstack/react-db";
import { useCallback, useMemo } from "react";
import { projectRolesCollection } from "#/client/caches/projects/collections/project-roles.collection";
import { buildProjectSummaryQuery } from "#/client/caches/projects/queries/project-live.queries";
import { useSession } from "#/client/features/auth/hooks/use-session";
import type { ProjectDetailDto } from "#/shared/schemas/project.schema";
import type { ProjectPermissionCode } from "#/shared/schemas/rbac.schema";
import { useProjectId } from "./use-project-id";

export function useProjectDetail() {
	const projectId = useProjectId();
	const { session } = useSession();
	const currentUserId = session?.user.id ?? "";

	const { data: projectRows = [], isLoading: isSummaryLoading } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildProjectSummaryQuery(q, {
				currentUserId,
				projectId,
			});
		},
	});

	const summaryRow = projectRows[0] ?? null;

	const { data: myRoleRows = [], isLoading: isRoleLoading } = useLiveQuery({
		query: (q) => {
			if (!summaryRow?.myRoleId) {
				return undefined;
			}
			const targetRoleId = summaryRow.myRoleId;
			return q
				.from({ role: projectRolesCollection })
				.where(({ role }) => eq(role.id, targetRoleId));
		},
	});

	const myRoleRow = myRoleRows[0] ?? null;

	const myPermissions = useMemo(
		() => myRoleRow?.permissions ?? [],
		[myRoleRow?.permissions],
	);

	const myRole = useMemo(() => {
		if (
			!summaryRow?.myRoleId ||
			!summaryRow.myRoleName ||
			!summaryRow.myRoleSlug
		) {
			return null;
		}
		return {
			id: summaryRow.myRoleId,
			name: summaryRow.myRoleName,
			slug: summaryRow.myRoleSlug,
		};
	}, [summaryRow?.myRoleId, summaryRow?.myRoleName, summaryRow?.myRoleSlug]);

	const project: ProjectDetailDto | null = useMemo(() => {
		if (!summaryRow) {
			return null;
		}
		return {
			id: summaryRow.id,
			key: summaryRow.key,
			name: summaryRow.name,
			description: summaryRow.description,
			status: summaryRow.status,
			taskSequence: summaryRow.taskSequence,
			createdById: summaryRow.createdById,
			createdByName: summaryRow.createdByName,
			memberCount: summaryRow.memberCount,
			taskCount: summaryRow.taskCount,
			myRole,
			myPermissions,
			createdAt: summaryRow.createdAt,
			updatedAt: summaryRow.updatedAt,
		};
	}, [summaryRow, myRole, myPermissions]);

	const can = useCallback(
		(permission: ProjectPermissionCode) => myPermissions.includes(permission),
		[myPermissions],
	);

	return {
		projectId,
		project,
		isPending:
			isSummaryLoading || (Boolean(summaryRow?.myRoleId) && isRoleLoading),
		isArchived: project?.status === "archived",
		myRole,
		myPermissions,
		can,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-project-settings-form.ts`**
```typescript
import { useEffect, useState } from "react";
import { useToggleProjectArchiveAction } from "#/client/caches/projects/actions/archive-project.action";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useAppForm } from "#/client/shared/components/app-form";
import { updateProjectInputSchema } from "#/shared/schemas/project.schema";
import { useProjectOverviewContext } from "../contexts/project-overview.context";
import { useProjectDetail } from "./use-project-detail";

export function useProjectSettingsForm() {
	const dbClient = useAppDb();
	const { project, isArchived, can } = useProjectDetail();
	const { openDeleteDialog } = useProjectOverviewContext();
	const toggleProjectArchive = useToggleProjectArchiveAction();
	const [isTogglingStatus, setIsTogglingStatus] = useState(false);

	const canUpdate = can("project:update");
	const canDelete = can("project:delete");

	const form = useAppForm({
		defaultValues: {
			projectId: project?.id ?? "",
			name: project?.name ?? "",
			description: project?.description ?? "",
		},
		validators: {
			onBlur: updateProjectInputSchema,
			onSubmit: updateProjectInputSchema,
		},
		onSubmit: async ({ value }) => {
			try {
				const projects = dbClient.collection(projectsCollection);
				const tx = projects.update(value.projectId, (draft) => {
					draft.name = value.name.trim();
					draft.description = value.description.trim();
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
		if (!project) {
			return;
		}
		form.reset({
			projectId: project.id,
			name: project.name,
			description: project.description,
		});
	}, [project, form]);

	const handleToggleStatus = async () => {
		if (!project) {
			return;
		}
		setIsTogglingStatus(true);
		try {
			await toggleProjectArchive({
				projectId: project.id,
				mode: isArchived ? "restore" : "archive",
			});
		} catch {
			// Error toast and rollback are handled in client/caches/
			return;
		} finally {
			setIsTogglingStatus(false);
		}
	};

	return {
		project,
		isArchived,
		canUpdate,
		canDelete,
		isTogglingStatus,
		form,
		handleToggleStatus,
		openDeleteDialog,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-delete-project-dialog.ts`**
```typescript
import { useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useProjectOverviewContext } from "../contexts/project-overview.context";
import { useProjectDetail } from "./use-project-detail";

export function useDeleteProjectDialog() {
	const dbClient = useAppDb();
	const navigate = useNavigate();
	const { project } = useProjectDetail();
	const { isDeleteDialogOpen, closeDeleteDialog } = useProjectOverviewContext();
	const [isDeleting, setIsDeleting] = useState(false);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeDeleteDialog();
		}
	};

	const handleConfirmDelete = async () => {
		if (!project) {
			return;
		}
		setIsDeleting(true);
		try {
			const projects = dbClient.collection(projectsCollection);
			const tx = projects.delete(project.id, { optimistic: false });
			await tx.when("settled");
			closeDeleteDialog();
			await navigate({ to: "/projects" });
		} catch {
			// Error toast is centrally handled in client/caches/
			return;
		} finally {
			setIsDeleting(false);
		}
	};

	return {
		project,
		isOpen: isDeleteDialogOpen,
		isDeleting,
		handleOpenChange,
		handleConfirmDelete,
	};
}
```

---

### 3.5 อัปเดต Hooks จัดการสมาชิกโครงการ (`/projects/$projectId/members`)

**ไฟล์: `src/client/features/projects/hooks/use-project-members-table.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import {
	createColumnHelper,
	tableFeatures,
	useTable,
} from "@tanstack/react-table";
import { useMemo } from "react";
import { buildProjectMembersByProjectQuery } from "#/client/caches/projects/queries/project-live.queries";
import type { ProjectMemberDto } from "#/shared/schemas/project.schema";
import { useProjectMembersContext } from "../contexts/project-members.context";
import { useProjectDetail } from "./use-project-detail";

const membersTableFeatures = tableFeatures({});
const memberColumnHelper = createColumnHelper<
	typeof membersTableFeatures,
	ProjectMemberDto
>();

const memberTableColumns = memberColumnHelper.columns([
	memberColumnHelper.accessor("userName", {
		header: "สมาชิก",
	}),
	memberColumnHelper.accessor("roleName", {
		header: "Project Role",
	}),
	memberColumnHelper.accessor("joinedAt", {
		header: "วันที่เข้าร่วม",
	}),
	memberColumnHelper.display({
		id: "actions",
		header: "จัดการ",
	}),
]);

export function useProjectMembersTable() {
	const { projectId, isArchived, can } = useProjectDetail();
	const { openChangeRoleDialog, openRemoveDialog } = useProjectMembersContext();

	const { data: members = [], isLoading } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildProjectMembersByProjectQuery(q, projectId);
		},
	});

	const tableData = useMemo(() => [...members], [members]);
	const canManageMembers = can("project:manage_members");

	const table = useTable({
		features: membersTableFeatures,
		columns: memberTableColumns,
		data: tableData,
		getRowId: (row) => row.id,
	});

	return {
		table,
		columnCount: memberTableColumns.length,
		memberCount: members.length,
		isPending: isLoading,
		canManageMembers,
		isArchived,
		openChangeRoleDialog,
		openRemoveDialog,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-add-project-member-form.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useEffect, useMemo } from "react";
import { useAddProjectMemberAction } from "#/client/caches/projects/actions/add-project-member.action";
import { projectDirectoryUsersCollection } from "#/client/caches/projects/collections/project-directory-users.collection";
import {
	buildProjectMembersByProjectQuery,
	buildProjectRolesListQuery,
} from "#/client/caches/projects/queries/project-live.queries";
import type { AppFormSelectOption } from "#/client/shared/components/app-form";
import { useAppForm } from "#/client/shared/components/app-form";
import { addProjectMemberInputSchema } from "#/shared/schemas/project.schema";
import { useProjectDetail } from "./use-project-detail";

export function useAddProjectMemberForm() {
	const { projectId, isArchived, can } = useProjectDetail();
	const addProjectMember = useAddProjectMemberAction();

	const canManageMembers = can("project:manage_members");

	const { data: members = [] } = useLiveQuery({
		query: (q) => {
			if (!projectId) {
				return undefined;
			}
			return buildProjectMembersByProjectQuery(q, projectId);
		},
	});

	const { data: directoryUsers = [] } = useLiveQuery({
		query: (q) =>
			q
				.from({ user: projectDirectoryUsersCollection })
				.orderBy(({ user }) => user.name, "asc"),
	});

	const { data: availableRoles = [] } = useLiveQuery({
		query: (q) => buildProjectRolesListQuery(q),
	});

	const existingMemberUserIds = useMemo(
		() => new Set(members.map((member) => member.userId)),
		[members],
	);

	const userOptions: AppFormSelectOption[] = useMemo(
		() =>
			directoryUsers
				.filter((user) => !existingMemberUserIds.has(user.id))
				.map((invitableUser) => ({
					label: `${invitableUser.name} (${invitableUser.email})`,
					value: invitableUser.id,
				})),
		[directoryUsers, existingMemberUserIds],
	);

	const roleOptions: AppFormSelectOption[] = useMemo(
		() =>
			availableRoles.map((role) => ({
				label: `${role.name} (${role.permissions.length} permissions)`,
				value: role.id,
			})),
		[availableRoles],
	);

	const form = useAppForm({
		defaultValues: {
			projectId,
			userId: "",
			roleId: "",
		},
		validators: {
			onSubmit: addProjectMemberInputSchema,
		},
		onSubmit: async ({ value }) => {
			try {
				await addProjectMember(value);
				form.reset({
					projectId,
					userId: "",
					roleId: "",
				});
			} catch {
				return;
			}
		},
	});

	useEffect(() => {
		form.setFieldValue("projectId", projectId);
	}, [projectId, form]);

	return {
		canManageMembers,
		isArchived,
		userOptions,
		roleOptions,
		hasInvitableUsers: userOptions.length > 0,
		form,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-change-member-role-form.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useEffect, useMemo } from "react";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { buildProjectRolesListQuery } from "#/client/caches/projects/queries/project-live.queries";
import { useAppDb } from "#/client/caches/use-app-db";
import type { AppFormSelectOption } from "#/client/shared/components/app-form";
import { useAppForm } from "#/client/shared/components/app-form";
import { changeProjectMemberRoleInputSchema } from "#/shared/schemas/project.schema";
import { useProjectMembersContext } from "../contexts/project-members.context";
import { useProjectId } from "./use-project-id";

export function useChangeMemberRoleForm() {
	const dbClient = useAppDb();
	const projectId = useProjectId();
	const { changingMember, closeChangeRoleDialog } = useProjectMembersContext();

	const { data: availableRoles = [] } = useLiveQuery({
		query: (q) => {
			if (!changingMember) {
				return undefined;
			}
			return buildProjectRolesListQuery(q);
		},
	});

	const roleOptions: AppFormSelectOption[] = useMemo(
		() =>
			availableRoles.map((role) => ({
				label: `${role.name} (${role.permissions.length} permissions)`,
				value: role.id,
			})),
		[availableRoles],
	);

	const form = useAppForm({
		defaultValues: {
			projectId,
			memberId: changingMember?.id ?? "",
			roleId: changingMember?.roleId ?? "",
		},
		validators: {
			onSubmit: changeProjectMemberRoleInputSchema,
		},
		onSubmit: async ({ value }) => {
			const selectedRole = availableRoles.find(
				(role) => role.id === value.roleId,
			);
			try {
				const members = dbClient.collection(projectMembersCollection);
				const tx = members.update(value.memberId, (draft) => {
					draft.roleId = value.roleId;
					if (selectedRole) {
						draft.roleName = selectedRole.name;
						draft.roleSlug = selectedRole.slug;
						draft.isOwnerRole = selectedRole.slug === "project_owner";
					}
				});
				await tx.when("settled");
				closeChangeRoleDialog();
			} catch {
				// Error toast and rollback are handled in client/caches/
				return;
			}
		},
	});

	useEffect(() => {
		if (!changingMember) {
			return;
		}
		form.reset({
			projectId: changingMember.projectId,
			memberId: changingMember.id,
			roleId: changingMember.roleId,
		});
	}, [changingMember, form]);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeChangeRoleDialog();
		}
	};

	return {
		changingMember,
		roleOptions,
		handleOpenChange,
		form,
	};
}
```

**ไฟล์: `src/client/features/projects/hooks/use-remove-member-dialog.ts`**
```typescript
import { useState } from "react";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useProjectMembersContext } from "../contexts/project-members.context";

export function useRemoveMemberDialog() {
	const dbClient = useAppDb();
	const { removingMember, closeRemoveDialog } = useProjectMembersContext();
	const [isRemoving, setIsRemoving] = useState(false);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeRemoveDialog();
		}
	};

	const handleConfirmRemove = async () => {
		if (!removingMember) {
			return;
		}
		setIsRemoving(true);
		try {
			const members = dbClient.collection(projectMembersCollection);
			const tx = members.delete(removingMember.id);
			await tx.when("settled");
			closeRemoveDialog();
		} catch {
			// Error toast and rollback are handled in client/caches/
			return;
		} finally {
			setIsRemoving(false);
		}
	};

	return {
		removingMember,
		isRemoving,
		handleOpenChange,
		handleConfirmRemove,
	};
}
```

---

### 3.6 อัปเดต Route Loaders (`/projects`, `/projects/$projectId`, `/projects/$projectId/members`)

**ไฟล์: `src/routes/_auth/projects/index.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { projectRolesCollection } from "#/client/caches/projects/collections/project-roles.collection";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { ProjectsScreen } from "#/client/features/projects/screens/projects.screen";
import { projectsSearchSchema } from "#/shared/schemas/project.schema";

export const Route = createFileRoute("/_auth/projects/")({
	validateSearch: projectsSearchSchema,
	loader: async ({ context }) => {
		await Promise.all([
			context.dbClient.collection(projectsCollection).preload(),
			context.dbClient.collection(projectMembersCollection).preload(),
			context.dbClient.collection(projectRolesCollection).preload(),
		]);
	},
	component: ProjectsScreen,
});
```

**ไฟล์: `src/routes/_auth/projects/$projectId/route.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { projectRolesCollection } from "#/client/caches/projects/collections/project-roles.collection";
import { projectsCollection } from "#/client/caches/projects/collections/projects.collection";
import { ProjectDetailLayout } from "#/client/features/projects/screens/project-detail.layout";
import { ProjectRouteErrorScreen } from "#/client/features/projects/screens/project-route-error.screen";

export const Route = createFileRoute("/_auth/projects/$projectId")({
	loader: async ({ context, params }) => {
		const projects = context.dbClient.collection(projectsCollection);
		await Promise.all([
			projects.preload(),
			context.dbClient.collection(projectMembersCollection).preload(),
			context.dbClient.collection(projectRolesCollection).preload(),
		]);
		if (!projects.has(params.projectId)) {
			throw new Error("Project not found or access denied");
		}
	},
	errorComponent: ProjectRouteErrorScreen,
	component: ProjectDetailLayout,
});
```

**ไฟล์: `src/routes/_auth/projects/$projectId/members.tsx`**
```tsx
import { createFileRoute } from "@tanstack/react-router";
import { projectDirectoryUsersCollection } from "#/client/caches/projects/collections/project-directory-users.collection";
import { projectMembersCollection } from "#/client/caches/projects/collections/project-members.collection";
import { projectRolesCollection } from "#/client/caches/projects/collections/project-roles.collection";
import { ProjectMembersScreen } from "#/client/features/projects/screens/project-members.screen";

export const Route = createFileRoute("/_auth/projects/$projectId/members")({
	loader: async ({ context }) => {
		await Promise.all([
			context.dbClient.collection(projectMembersCollection).preload(),
			context.dbClient.collection(projectRolesCollection).preload(),
			context.dbClient.collection(projectDirectoryUsersCollection).preload(),
		]);
	},
	component: ProjectMembersScreen,
});
```

---

### 3.7 ลบไฟล์ Query & Mutation เดิมที่ถูกแทนที่แล้ว

เมื่อโค้ดทุกไฟล์ข้างต้นเรียกใช้ Collections ใหม่หมดแล้ว ให้ลบไฟล์เดิม 10 ไฟล์ต่อไปนี้ออก *(อย่าเพิ่งลบ `queries/project-members.query.ts` และ `queries/project-activity.query.ts` เพราะ `tasks` และหน้า Activity ยังใช้อยู่)*:

```bash
git rm src/client/caches/projects/queries/projects.query.ts
git rm src/client/caches/projects/queries/project-detail.query.ts
git rm src/client/caches/projects/mutates/create-project.mutate.ts
git rm src/client/caches/projects/mutates/update-project.mutate.ts
git rm src/client/caches/projects/mutates/archive-project.mutate.ts
git rm src/client/caches/projects/mutates/restore-project.mutate.ts
git rm src/client/caches/projects/mutates/delete-project.mutate.ts
git rm src/client/caches/projects/mutates/add-project-member.mutate.ts
git rm src/client/caches/projects/mutates/change-project-member-role.mutate.ts
git rm src/client/caches/projects/mutates/remove-project-member.mutate.ts
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

รัน Static Checks ทั้งหมดเพื่อยืนยันว่าทั้ง `projects/`, `tasks/` และ `routes/` ไม่มี Broken Import, Type Error หรือ Rule Violation ใดๆ:

```bash
bun run generate-routes
bun run typecheck
bun run format
bun run check
bun run audit
```

**Checklist ทดสอบบน Browser (`bun run dev`):**
1. เข้า `/projects` — ตรวจ Network tab พบว่ายิงเพียง `syncProjectsFn` และ `syncProjectMembersFn` (1 ครั้งต่อชุด แม้จะมี 3 Collections แชร์อยู่) และเมื่อพิมพ์ค้นหา/สลับแท็บ Active-Archived/เปลี่ยน Sort-Page ตารางตอบสนอง 0ms โดยไม่ยิง Request ใหม่
2. สร้างโครงการใหม่ (`CreateProjectDialog`) — แถวใหม่ปรากฏบนตารางทันทีพร้อม `สมาชิก = 1` และ `บทบาทของฉัน = Project Owner`
3. เข้า `/projects/$projectId` — แก้ไขชื่อโครงการหรือกดเก็บถาวร/คืนค่า แล้วตรวจว่า Header และหน้ารายการ `/projects` อัปเดตสอดคล้องกันทันที
4. เข้า `/projects/$projectId/members` — ลองเพิ่มสมาชิก, เปลี่ยนบทบาท และลองถอด Project Owner คนสุดท้ายออก (ตรวจว่าขึ้น Error Toast และ Rollback แถวกลับอัตโนมัติ)
5. ลองเปลี่ยน URL เป็น ID โครงการที่ไม่มีอยู่จริง (เช่น `/projects/00000000-0000-0000-0000-000000000000`) — ต้องแสดงหน้า `ProjectRouteErrorScreen` อย่างถูกต้อง
6. ทดสอบลบโครงการใน Overview Settings — Dialog แสดง Spinner จน Server ตอบกลับโดย Header ไม่กะพริบ แล้วนำทางกลับสู่ `/projects` พร้อม Toast สำเร็จ

เมื่อผ่านครบทั้งหมด ให้บันทึก Commit ปิดท้าย **Milestone 3**:

```bash
git add src/client/caches/projects/ src/client/features/projects/ src/routes/_auth/projects/
git commit -m "tanstack-db.milestone-3.frontend.step-2: Migrate Projects and Members to cross-collection live queries"
```
