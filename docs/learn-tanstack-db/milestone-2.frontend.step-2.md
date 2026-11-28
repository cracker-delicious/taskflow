# Milestone 2 — Frontend Step 2: Refactor RBAC & Users Contexts, Hooks & Route Loaders

ใน Step สุดท้ายของ Milestone 2 เราจะเชื่อม **Collections** ที่สร้างไว้เข้ากับ Context, Feature Hooks และ Route Loaders ของหน้าผู้ดูแลระบบ (`/admin/roles` และ `/admin/users`) พร้อมทั้งถอดไฟล์ Query/Mutation เดิมที่ถูกแทนที่ออกทั้งหมด โดย **ไม่ต้องแก้ไฟล์ Zero-Props Components (`.tsx`) แม้แต่ไฟล์เดียว**

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ที่แก้ไขและลบใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/features/rbac/contexts/roles-admin.context.tsx` | แก้ไข | แทน `useQuery(rolesListQueryOptions())` ด้วย `useLiveQuery` บน `rolesCollection` และ `permissionsCollection` |
| 2 | `src/client/features/rbac/hooks/use-create-role-form.ts` | แก้ไข | เปลี่ยนมาเรียก `useCreateRoleAction()` |
| 3 | `src/client/features/rbac/hooks/use-permission-matrix-form.ts` | แก้ไข | เปลี่ยนมาใช้ `dbClient.collection(rolesCollection).update(...)` + `tx.when("settled")` |
| 4 | `src/client/features/rbac/hooks/use-delete-role-dialog.ts` | แก้ไข | เปลี่ยนมาใช้ `dbClient.collection(rolesCollection).delete(...)` + `tx.when("settled")` |
| 5 | `src/client/features/users/contexts/users-admin.context.tsx` | แก้ไข | รวมศูนย์ `useLiveQuery` + `ilike` Filter แบบ 0ms Instant Search (ตัด 250ms Network Debounce ออก) |
| 6 | `src/client/features/users/hooks/use-users-table.ts` | แก้ไข | อ่าน `users` และ `isPending` จาก `useUsersAdminContext()` |
| 7 | `src/client/features/users/hooks/use-users-toolbar.ts` | แก้ไข | อ่าน `totalCount` และ `isFetching` จาก `useUsersAdminContext()` |
| 8 | `src/client/features/users/hooks/use-assign-user-roles-form.ts` | แก้ไข | ใช้ Conditional `useLiveQuery` บน `assignableRolesCollection` และ `users.update(...)` |
| 9 | `src/routes/_auth/admin/roles/index.tsx` | แก้ไข | Preload ด้วย `context.dbClient.collection(...).preload()` |
| 10 | `src/routes/_auth/admin/users/index.tsx` | แก้ไข | Preload `usersCollection` และ `assignableRolesCollection` ผ่าน `context.dbClient` |
| 11 | ไฟล์ Query/Mutate เดิมใน `caches/rbac/` & `caches/users/` (7 ไฟล์) | ลบทิ้ง | ลบไฟล์ TanStack Query เดิมที่ถูกแทนที่ด้วย Collections แล้ว |

### แผนภาพการทำงานหลัง Refactor (RBAC & Users Reactive Flow)

```mermaid
flowchart TD
    subgraph Routes["Admin File Routes (SSR Preload)"]
        R_ROLES["/admin/roles\npreload(roles, permissions)"]
        R_USERS["/admin/users\npreload(users, assignableRoles)"]
    end

    subgraph FeatureLayer["Contexts & Hooks (No Component Changes!)"]
        CTX_R["RolesAdminProvider\nuseLiveQuery(roles & permissions)"]
        CTX_U["UsersAdminProvider\nuseLiveQuery(users + ilike 0ms filter)"]
        H_PERM["usePermissionMatrixForm\nroles.update() + Auto Rollback"]
        H_ASSIGN["useAssignUserRolesForm\nusers.update() + Auto Rollback"]
    end

    subgraph ZeroPropsUI["Pure Zero-Props UI Components (Unchanged)"]
        UI_R["RolesListCard / PermissionMatrixCard"]
        UI_U["UsersToolbar / UsersTable / AssignUserRolesDialog"]
    end

    R_ROLES --> CTX_R --> UI_R
    H_PERM --> UI_R
    R_USERS --> CTX_U --> UI_U
    H_ASSIGN --> UI_U
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 Zero-Latency Client Search ด้วย `ilike` และ `or` (ไม่ต้องใช้ Debounce Timer)

ในสถาปัตยกรรมเดิม `UsersAdminProvider` ต้องหน่วงเวลาพิมพ์ `setTimeout(..., 250)` (`debouncedSearch`) เพื่อไม่ให้ยิง HTTP Request ไปหา PostgreSQL ทุกครั้งที่ผู้ใช้กดคีย์บอร์ด แต่เมื่อย้ายมาใช้ TanStack DB Eager Collection:
- ข้อมูลผู้ใช้ทั้งหมดอยู่ใน Normalized Memory Store ของ Browser แล้ว
- `useLiveQuery` ใช้เอนจิน Incremental View Maintenance (Differential Dataflow) ประเมิน `or(ilike(user.name, pattern), ilike(user.email, pattern))` เสร็จภายในเสี้ยววินาที
- ทั้ง `UsersTable` และ `UsersToolbar` จึงตอบสนองต่อการพิมพ์ค้นหาได้ **ทันที (0ms)** และรวม Query ไว้ที่ `UsersAdminProvider` เพียงจุดเดียวเพื่อไม่ให้สร้าง Query ซ้ำซ้อน

### 2.2 Automatic Optimistic Rollback ร่วมกับ `useEffect` Sync ของ Form

จุดเด่นของหน้า `/admin/roles` คือเมื่อผู้ดูแลระบบลองติ๊กเอาสิทธิ์ที่ถูกปกป้องออกจากบทบาท `super_admin` (เช่น เอา `role:manage` ออก) แล้วกดบันทึก:
1. `roles.update(...)` อัปเดตแถวใน Memory ทันที (จำนวนสิทธิ์ที่แสดงในรายการด้านซ้ายเปลี่ยนทันที)
2. Server ปฏิเสธด้วย `SystemRoleImmutableError` และ `runWithDbFeedback` แสดง Toast แจ้งเตือนข้อผิดพลาด
3. TanStack DB Rollback `selectedRole` กลับเป็นค่าจริงทันที ทำให้ `useEffect([selectedRole, form])` ใน `usePermissionMatrixForm` รีเซ็ตช่อง Checkbox กลับสู่สภาพเดิมอัตโนมัติ

### 2.3 Conditional `useLiveQuery` ใน Dialog Hook

ใน `useAssignUserRolesForm` เราต้องการโหลด `assignableRolesCollection` เฉพาะเมื่อผู้ใช้มีสิทธิ์ `user:assign_role` และเปิด Dialog (`Boolean(editingUser)`) เท่านั้น:
- แทนที่จะแยก Component หรือยิง Query ทิ้งไว้ล่วงหน้า เราสามารถ `return undefined` ภายใน `query: (q) => { if (!canAssignRoles || !editingUser) return undefined; ... }`
- `useLiveQuery` จะเปลี่ยนสถานะเป็น `isEnabled: false` (`status: "disabled"`) โดยไม่ละเมิดกฎ Rules of Hooks ของ React

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 อัปเดต `src/client/features/rbac/contexts/roles-admin.context.tsx`

เปลี่ยนการดึงข้อมูลจาก `useQuery(rolesListQueryOptions())` เป็น `useLiveQuery` บน `rolesCollection` และ `permissionsCollection`:

**ไฟล์: `src/client/features/rbac/contexts/roles-admin.context.tsx`**
```tsx
import { useLiveQuery } from "@tanstack/react-db";
import type { ReactNode } from "react";
import { createContext, useContext, useMemo, useState } from "react";
import { permissionsCollection } from "#/client/caches/rbac/collections/permissions.collection";
import { rolesCollection } from "#/client/caches/rbac/collections/roles.collection";
import { useSession } from "#/client/features/auth/hooks/use-session";
import type { PermissionDto, RoleDto } from "#/shared/schemas/rbac.schema";

interface RolesAdminContextValue {
	roles: readonly RoleDto[];
	permissions: readonly PermissionDto[];
	selectedRole: RoleDto | null;
	isPending: boolean;
	canManageRoles: boolean;
	isCreateDialogOpen: boolean;
	deletingRole: RoleDto | null;
	selectRole: (roleId: string) => void;
	openCreateDialog: () => void;
	closeCreateDialog: () => void;
	requestDeleteRole: (role: RoleDto) => void;
	closeDeleteDialog: () => void;
}

const RolesAdminContext = createContext<RolesAdminContextValue | null>(null);

export function RolesAdminProvider({ children }: { children: ReactNode }) {
	const { session } = useSession();

	const { data: roles = [], isLoading: isLoadingRoles } = useLiveQuery({
		query: (q) =>
			q
				.from({ role: rolesCollection })
				.orderBy(({ role }) => role.scope, "asc")
				.orderBy(({ role }) => role.name, "asc"),
	});

	const { data: permissions = [], isLoading: isLoadingPermissions } =
		useLiveQuery({
			query: (q) =>
				q
					.from({ permission: permissionsCollection })
					.orderBy(({ permission }) => permission.code, "asc"),
		});

	const [activeRoleId, setActiveRoleId] = useState<string | null>(null);
	const [isCreateDialogOpen, setIsCreateDialogOpen] = useState(false);
	const [deletingRole, setDeletingRole] = useState<RoleDto | null>(null);

	const canManageRoles =
		session?.user.systemPermissions.includes("role:manage") ?? false;

	const selectedRole = useMemo(() => {
		if (roles.length === 0) {
			return null;
		}
		return roles.find((role) => role.id === activeRoleId) ?? roles[0];
	}, [roles, activeRoleId]);

	const value: RolesAdminContextValue = {
		roles,
		permissions,
		selectedRole,
		isPending: isLoadingRoles || isLoadingPermissions,
		canManageRoles,
		isCreateDialogOpen,
		deletingRole,
		selectRole: (roleId) => setActiveRoleId(roleId),
		openCreateDialog: () => setIsCreateDialogOpen(true),
		closeCreateDialog: () => setIsCreateDialogOpen(false),
		requestDeleteRole: (role) => setDeletingRole(role),
		closeDeleteDialog: () => setDeletingRole(null),
	};

	return (
		<RolesAdminContext.Provider value={value}>
			{children}
		</RolesAdminContext.Provider>
	);
}

export function useRolesAdminContext(): RolesAdminContextValue {
	const ctx = useContext(RolesAdminContext);
	if (!ctx) {
		throw new Error(
			"useRolesAdminContext must be used inside <RolesAdminProvider>",
		);
	}
	return ctx;
}
```

---

### 3.2 อัปเดต RBAC Feature Hooks (`use-create-role-form`, `use-permission-matrix-form`, `use-delete-role-dialog`)

**ไฟล์: `src/client/features/rbac/hooks/use-create-role-form.ts`**
```typescript
import { useCreateRoleAction } from "#/client/caches/rbac/actions/create-role.action";
import type { AppFormSelectOption } from "#/client/shared/components/app-form";
import { useAppForm } from "#/client/shared/components/app-form";
import type { RoleScope } from "#/shared/schemas/rbac.schema";
import { createRoleInputSchema } from "#/shared/schemas/rbac.schema";
import { useRolesAdminContext } from "../contexts/roles-admin.context";

export const ROLE_SCOPE_OPTIONS: readonly AppFormSelectOption[] = [
	{ label: "System Level (system)", value: "system" },
	{ label: "Project Level (project)", value: "project" },
];

export function useCreateRoleForm() {
	const { isCreateDialogOpen, closeCreateDialog, selectRole } =
		useRolesAdminContext();
	const createRole = useCreateRoleAction();

	const form = useAppForm({
		defaultValues: {
			name: "",
			slug: "",
			scope: "system" as RoleScope,
			description: "",
			permissionIds: [] as string[],
		},
		validators: {
			onBlur: createRoleInputSchema,
			onSubmit: createRoleInputSchema,
		},
		onSubmit: async ({ value }) => {
			try {
				const createdRole = await createRole(value);
				selectRole(createdRole.id);
				form.reset();
				closeCreateDialog();
			} catch {
				// Error toast is centrally handled by client/caches/db-helpers.ts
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

**ไฟล์: `src/client/features/rbac/hooks/use-permission-matrix-form.ts`**
```typescript
import { useEffect, useMemo } from "react";
import { rolesCollection } from "#/client/caches/rbac/collections/roles.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useAppForm } from "#/client/shared/components/app-form";
import type { RoleDto } from "#/shared/schemas/rbac.schema";
import { updateRolePermissionsInputSchema } from "#/shared/schemas/rbac.schema";
import { useRolesAdminContext } from "../contexts/roles-admin.context";

export function usePermissionMatrixForm() {
	const dbClient = useAppDb();
	const { selectedRole, permissions, canManageRoles, isPending } =
		useRolesAdminContext();

	const scopedPermissions = useMemo(() => {
		if (!selectedRole) {
			return [];
		}
		return permissions.filter(
			(permission) => permission.scope === selectedRole.scope,
		);
	}, [permissions, selectedRole]);

	const form = useAppForm({
		defaultValues: {
			roleId: selectedRole?.id ?? "",
			permissionIds: selectedRole?.permissionIds ?? [],
		},
		validators: {
			onSubmit: updateRolePermissionsInputSchema,
		},
		onSubmit: async ({ value }) => {
			const permissionCodes = value.permissionIds
				.map(
					(id) => permissions.find((permission) => permission.id === id)?.code,
				)
				.filter((code): code is RoleDto["permissionCodes"][number] =>
					Boolean(code),
				);

			try {
				const roles = dbClient.collection(rolesCollection);
				const tx = roles.update(value.roleId, (draft) => {
					draft.permissionIds = value.permissionIds;
					draft.permissionCodes = permissionCodes;
					draft.updatedAt = new Date().toISOString();
				});
				await tx.when("settled");
			} catch {
				// Error toast and automatic rollback are handled in client/caches/
				return;
			}
		},
	});

	useEffect(() => {
		if (!selectedRole) {
			return;
		}
		form.reset({
			roleId: selectedRole.id,
			permissionIds: selectedRole.permissionIds,
		});
	}, [selectedRole, form]);

	const togglePermissionId = (
		currentIds: readonly string[],
		targetId: string,
		checked: boolean,
	): string[] => {
		if (checked) {
			return currentIds.includes(targetId)
				? [...currentIds]
				: [...currentIds, targetId];
		}
		return currentIds.filter((id) => id !== targetId);
	};

	return {
		isPending,
		selectedRole,
		scopedPermissions,
		canManageRoles,
		form,
		togglePermissionId,
	};
}
```

**ไฟล์: `src/client/features/rbac/hooks/use-delete-role-dialog.ts`**
```typescript
import { useState } from "react";
import { rolesCollection } from "#/client/caches/rbac/collections/roles.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { useRolesAdminContext } from "../contexts/roles-admin.context";

export function useDeleteRoleDialog() {
	const dbClient = useAppDb();
	const { deletingRole, closeDeleteDialog } = useRolesAdminContext();
	const [isDeleting, setIsDeleting] = useState(false);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeDeleteDialog();
		}
	};

	const handleConfirmDelete = async () => {
		if (!deletingRole) {
			return;
		}
		setIsDeleting(true);
		try {
			const roles = dbClient.collection(rolesCollection);
			const tx = roles.delete(deletingRole.id);
			await tx.when("settled");
			closeDeleteDialog();
		} catch {
			// Error toast and automatic rollback are handled in client/caches/
			return;
		} finally {
			setIsDeleting(false);
		}
	};

	return {
		deletingRole,
		isDeleting,
		handleOpenChange,
		handleConfirmDelete,
	};
}
```

---

### 3.3 อัปเดต `src/client/features/users/contexts/users-admin.context.tsx` และ Users Hooks

รวมศูนย์ `useLiveQuery` ที่กรอง `usersCollection` ด้วย `ilike` และ `or` ไว้ที่ `UsersAdminProvider` เพียงจุดเดียว เพื่อให้ `useUsersTable` และ `useUsersToolbar` ใช้งานผลลัพธ์ร่วมกันโดยไม่เขียน Query ซ้ำ (DRY):

**ไฟล์: `src/client/features/users/contexts/users-admin.context.tsx`**
```tsx
import { ilike, or, useLiveQuery } from "@tanstack/react-db";
import type { ReactNode } from "react";
import { createContext, useContext, useState } from "react";
import { usersCollection } from "#/client/caches/users/collections/users.collection";
import type { AdminUserDto } from "#/shared/schemas/user.schema";

interface UsersAdminContextValue {
	searchInput: string;
	users: readonly AdminUserDto[];
	isLoadingUsers: boolean;
	editingUser: AdminUserDto | null;
	setSearchInput: (value: string) => void;
	openAssignRolesDialog: (user: AdminUserDto) => void;
	closeAssignRolesDialog: () => void;
}

const UsersAdminContext = createContext<UsersAdminContextValue | null>(null);

export function UsersAdminProvider({ children }: { children: ReactNode }) {
	const [searchInput, setSearchInput] = useState("");
	const [editingUser, setEditingUser] = useState<AdminUserDto | null>(null);

	const trimmedSearch = searchInput.trim();
	const searchPattern = `%${trimmedSearch}%`;

	const { data: users = [], isLoading: isLoadingUsers } = useLiveQuery({
		query: (q) => {
			const base = q.from({ user: usersCollection });
			if (!trimmedSearch) {
				return base.orderBy(({ user }) => user.createdAt, "asc");
			}
			return base
				.where(({ user }) =>
					or(ilike(user.name, searchPattern), ilike(user.email, searchPattern)),
				)
				.orderBy(({ user }) => user.createdAt, "asc");
		},
	});

	const value: UsersAdminContextValue = {
		searchInput,
		users,
		isLoadingUsers,
		editingUser,
		setSearchInput,
		openAssignRolesDialog: (user) => setEditingUser(user),
		closeAssignRolesDialog: () => setEditingUser(null),
	};

	return (
		<UsersAdminContext.Provider value={value}>
			{children}
		</UsersAdminContext.Provider>
	);
}

export function useUsersAdminContext(): UsersAdminContextValue {
	const ctx = useContext(UsersAdminContext);
	if (!ctx) {
		throw new Error(
			"useUsersAdminContext must be used inside <UsersAdminProvider>",
		);
	}
	return ctx;
}
```

**ไฟล์: `src/client/features/users/hooks/use-users-table.ts`**
```typescript
import {
	createColumnHelper,
	tableFeatures,
	useTable,
} from "@tanstack/react-table";
import { useMemo } from "react";
import { useSession } from "#/client/features/auth/hooks/use-session";
import type { AdminUserDto } from "#/shared/schemas/user.schema";
import { useUsersAdminContext } from "../contexts/users-admin.context";

const userTableFeatures = tableFeatures({});
const userColumnHelper = createColumnHelper<
	typeof userTableFeatures,
	AdminUserDto
>();

const userTableColumns = userColumnHelper.columns([
	userColumnHelper.accessor("name", {
		header: "ชื่อผู้ใช้งาน",
	}),
	userColumnHelper.accessor("email", {
		header: "อีเมล",
	}),
	userColumnHelper.accessor("systemRoles", {
		header: "System Roles",
	}),
	userColumnHelper.accessor("createdAt", {
		header: "วันที่สร้างบัญชี",
	}),
	userColumnHelper.display({
		id: "actions",
		header: "จัดการสิทธิ์",
	}),
]);

export function useUsersTable() {
	const { session } = useSession();
	const { users, isLoadingUsers, openAssignRolesDialog } =
		useUsersAdminContext();

	const tableData = useMemo(() => [...users], [users]);

	const canAssignRoles =
		session?.user.systemPermissions.includes("user:assign_role") ?? false;

	const table = useTable({
		features: userTableFeatures,
		columns: userTableColumns,
		data: tableData,
		getRowId: (row) => row.id,
	});

	return {
		table,
		columnCount: userTableColumns.length,
		isPending: isLoadingUsers,
		canAssignRoles,
		openAssignRolesDialog,
	};
}
```

**ไฟล์: `src/client/features/users/hooks/use-users-toolbar.ts`**
```typescript
import { useUsersAdminContext } from "../contexts/users-admin.context";

export function useUsersToolbar() {
	const { searchInput, users, isLoadingUsers, setSearchInput } =
		useUsersAdminContext();

	return {
		searchInput,
		totalCount: users.length,
		isFetching: isLoadingUsers,
		handleSearchChange: (value: string) => setSearchInput(value),
		handleClearSearch: () => setSearchInput(""),
	};
}
```

**ไฟล์: `src/client/features/users/hooks/use-assign-user-roles-form.ts`**
```typescript
import { useLiveQuery } from "@tanstack/react-db";
import { useEffect } from "react";
import { assignableRolesCollection } from "#/client/caches/rbac/collections/assignable-roles.collection";
import { useAppDb } from "#/client/caches/use-app-db";
import { usersCollection } from "#/client/caches/users/collections/users.collection";
import { useSession } from "#/client/features/auth/hooks/use-session";
import { useAppForm } from "#/client/shared/components/app-form";
import { assignUserSystemRolesInputSchema } from "#/shared/schemas/user.schema";
import { useUsersAdminContext } from "../contexts/users-admin.context";

export function useAssignUserRolesForm() {
	const dbClient = useAppDb();
	const { session } = useSession();
	const { editingUser, closeAssignRolesDialog } = useUsersAdminContext();
	const canAssignRoles =
		session?.user.systemPermissions.includes("user:assign_role") ?? false;

	const {
		data: systemRoles = [],
		isLoading,
		isEnabled,
	} = useLiveQuery({
		query: (q) => {
			if (!canAssignRoles || !editingUser) {
				return undefined;
			}
			return q
				.from({ role: assignableRolesCollection })
				.orderBy(({ role }) => role.name, "asc");
		},
	});

	const form = useAppForm({
		defaultValues: {
			userId: editingUser?.id ?? "",
			roleIds: editingUser?.systemRoles.map((role) => role.id) ?? [],
		},
		validators: {
			onSubmit: assignUserSystemRolesInputSchema,
		},
		onSubmit: async ({ value }) => {
			const selectedRoles = systemRoles
				.filter((role) => value.roleIds.includes(role.id))
				.map((role) => ({ id: role.id, name: role.name, slug: role.slug }));

			try {
				const users = dbClient.collection(usersCollection);
				const tx = users.update(value.userId, (draft) => {
					draft.systemRoles = selectedRoles;
				});
				await tx.when("settled");
				closeAssignRolesDialog();
			} catch {
				// Error toast and automatic rollback are handled in client/caches/
				return;
			}
		},
	});

	useEffect(() => {
		if (!editingUser) {
			return;
		}
		form.reset({
			userId: editingUser.id,
			roleIds: editingUser.systemRoles.map((role) => role.id),
		});
	}, [editingUser, form]);

	const handleOpenChange = (open: boolean) => {
		if (!open) {
			closeAssignRolesDialog();
		}
	};

	const toggleRoleId = (
		currentIds: readonly string[],
		roleId: string,
		checked: boolean,
	): string[] => {
		if (checked) {
			return currentIds.includes(roleId)
				? [...currentIds]
				: [...currentIds, roleId];
		}
		return currentIds.filter((id) => id !== roleId);
	};

	return {
		editingUser,
		systemRoles,
		isLoadingRoles: isEnabled && isLoading,
		handleOpenChange,
		form,
		toggleRoleId,
	};
}
```

**คำอธิบายโค้ด:**
- ใน `useUsersTable` ใช้ `useMemo(() => [...users], [users])` เพื่อให้ `TanStack Table` ได้ Mutable Array ใหม่เสมอเมื่อ `useLiveQuery` ส่ง Readonly Result มา
- ใน `useAssignUserRolesForm` เมื่อกดบันทึก `users.update(...)` จะเปลี่ยน `draft.systemRoles` บนหน้าตารางทันที (0ms) และหาก Admin ลบสิทธิ์ตัวเองจนติด `SelfRoleLockoutError` บน Server ตัว TanStack DB จะ Rollback Badge บนตารางกลับให้อัตโนมัติ

---

### 3.4 อัปเดต Route Loaders (`/admin/roles` และ `/admin/users`)

เปลี่ยน `context.queryClient.query(...)` เป็นการ Preload ผ่าน `context.dbClient.collection(...).preload()`:

**ไฟล์: `src/routes/_auth/admin/roles/index.tsx`**
```tsx
import { createFileRoute, redirect } from "@tanstack/react-router";
import { permissionsCollection } from "#/client/caches/rbac/collections/permissions.collection";
import { rolesCollection } from "#/client/caches/rbac/collections/roles.collection";
import { RolesAdminScreen } from "#/client/features/rbac/screens/roles-admin.screen";

export const Route = createFileRoute("/_auth/admin/roles/")({
	beforeLoad: ({ context }) => {
		const canReadRoles = context.user.systemPermissions.includes("role:read");
		if (!canReadRoles) {
			throw redirect({ to: "/" });
		}
	},
	loader: async ({ context }) => {
		await Promise.all([
			context.dbClient.collection(rolesCollection).preload(),
			context.dbClient.collection(permissionsCollection).preload(),
		]);
	},
	component: RolesAdminScreen,
});
```

**ไฟล์: `src/routes/_auth/admin/users/index.tsx`**
```tsx
import { createFileRoute, redirect } from "@tanstack/react-router";
import { assignableRolesCollection } from "#/client/caches/rbac/collections/assignable-roles.collection";
import { usersCollection } from "#/client/caches/users/collections/users.collection";
import { UsersAdminScreen } from "#/client/features/users/screens/users-admin.screen";

export const Route = createFileRoute("/_auth/admin/users/")({
	beforeLoad: ({ context }) => {
		const canReadUsers = context.user.systemPermissions.includes("user:read");
		if (!canReadUsers) {
			throw redirect({ to: "/" });
		}
	},
	loader: async ({ context }) => {
		const preloads: Array<Promise<void>> = [
			context.dbClient.collection(usersCollection).preload(),
		];
		if (context.user.systemPermissions.includes("user:assign_role")) {
			preloads.push(
				context.dbClient.collection(assignableRolesCollection).preload(),
			);
		}
		await Promise.all(preloads);
	},
	component: UsersAdminScreen,
});
```

---

### 3.5 ลบไฟล์ Query & Mutation เดิมที่ถูกแทนที่แล้ว

เมื่อไม่มีไฟล์ใดในระบบเรียกใช้แล้ว ให้ลบไฟล์เก่าทั้ง 7 ไฟล์ออก (คง `keys.ts` และ `rbac/queries/my-permissions.query.ts` ไว้):

```bash
git rm src/client/caches/rbac/queries/roles.query.ts
git rm src/client/caches/rbac/queries/assignable-roles.query.ts
git rm src/client/caches/rbac/mutates/create-role.mutate.ts
git rm src/client/caches/rbac/mutates/update-role-permissions.mutate.ts
git rm src/client/caches/rbac/mutates/delete-role.mutate.ts
git rm src/client/caches/users/queries/users.query.ts
git rm src/client/caches/users/mutates/assign-user-roles.mutate.ts
```

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบทั้งหมดทั้ง Static Checks และทดลองเปิดใช้งานจริงผ่าน Browser:

```bash
bun run generate-routes
bun run typecheck
bun run format
bun run check
bun run audit
```

**Checklist ทดสอบบน Browser (`bun run dev`):**
1. เข้า `/admin/roles` — ตรวจว่า Network ยิง `listRolesFn` เพียง 1 ครั้งแม้มีทั้ง `rolesCollection` และ `permissionsCollection`
2. ลองสร้างบทบาทใหม่ (`CreateRoleDialog`) — รายการปรากฏขึ้นและเลือกอัตโนมัติทันทีด้วย ID จริงจาก Server
3. ลองเอาสิทธิ์ `role:manage` ออกจาก `super_admin` — ตรวจว่าขึ้น Error Toast และ Checkbox Rollback กลับอัตโนมัติ
4. เข้า `/admin/users` และพิมพ์ค้นหา — ตารางกรองทันที (0ms) โดยไม่มียิง Network Request ใหม่

เมื่อผ่านครบทั้งหมด ให้บันทึก Commit ปิดท้าย **Milestone 2**:

```bash
git add src/client/features/rbac/ src/client/features/users/ src/routes/_auth/admin/
git commit -m "tanstack-db.milestone-2.frontend.step-2: Migrate RBAC and Users features to TanStack DB live queries"
```
