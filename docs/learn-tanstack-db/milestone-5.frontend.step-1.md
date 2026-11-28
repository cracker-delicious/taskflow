# Milestone 5 — Frontend Step 1: Local Selection Collection & Cross-Collection `createTransaction`

ใน Step นี้เราจะสร้าง **Local-Only Collection (`taskSelectionCollection`)** สำหรับเก็บรายการงานที่ถูกติ๊กเลือกใน Browser โดยไม่อาศัย Backend และผสานการทำงานร่วมกับ **`tasksCollection`** ผ่าน **`runDbTransaction` (`dbClient.createTransaction`)** เพื่อสร้าง **Atomic Client + Server Batch Transaction**

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | การดำเนินการ | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- | :--- |
| 1 | `src/client/caches/tasks/collections/task-selection.collection.ts` | สร้างใหม่ | `taskSelectionCollection` ด้วย `localOnlyCollectionOptions` + `BasicIndex` เก็บ `{ id, projectId, selectedAt }` แบบ Ephemeral per-request |
| 2 | `src/client/caches/tasks/actions/batch-tasks.transaction.ts` | สร้างใหม่ | `useBatchTasksTransaction` ใช้ `runDbTransaction` แก้ไข `tasksCollection` หลายแถวพร้อมลบ Checkbox ใน `taskSelectionCollection` และเรียก `selection.utils.acceptMutations(transaction)` |

### แผนภาพ Cross-Collection Optimistic Transaction (`tasks` + `task-selection`)

```mermaid
sequenceDiagram
    participant UI as "Bulk Action Bar Hook"
    participant TX as "runDbTransaction (dbClient.createTransaction)"
    participant TASKS as "tasksCollection (Query)"
    participant SEL as "taskSelectionCollection (LocalOnly)"
    participant RPC as "batchUpdateTasksFn"

    UI->>TX: "execute({ projectId, taskIds, status, assigneeId })"
    TX->>TASKS: "Optimistic update() หลายแถว (0ms)"
    TX->>SEL: "Optimistic delete() ล้าง Checkbox (0ms)"
    TX->>RPC: "POST batchUpdateTasksFn"
    alt Server Success
        RPC-->>TX: "200 OK (Updated Tasks)"
        TX->>SEL: "selection.utils.acceptMutations(transaction)"
        TX->>TASKS: "tasks.utils.refetch() + invalidateTaskDependents()"
        TX-->>UI: "Central Success Toast (db-helpers.ts)"
    else Server Rejects (e.g. Invalid FSM Transition)
        RPC-->>TX: "DomainError"
        TX-->>TASKS: "Auto Rollback สถานะ/ผู้รับผิดชอบเดิมทุกแถว"
        TX-->>SEL: "Auto Rollback คืน Checkbox ที่ติ๊กไว้ให้ทั้งหมด!"
        TX-->>UI: "Central Error Toast (db-helpers.ts)"
    end
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 เหตุใด Selection State จึงควรเป็น `localOnlyCollectionOptions` แทน React `useState`?

1. **Cross-Hook Reactivity ที่เป็น Relational จริง**: เมื่อเก็บ Selection ไว้ใน `taskSelectionCollection` เราสามารถนำไป **`.innerJoin()` กับ `tasksCollection`** ด้วย `useLiveQuery` (ใน Step 2) เพื่อกรองแถวที่ถูกลบทิ้งจากโครงการแล้วออกโดยอัตโนมัติ ไม่เกิดปัญหา Ghost/Stale Task IDs ค้างอยู่ใน `Set<string>`
2. **Scoped ต่อ Request & ต่อ Project**: การห่อ `localOnlyCollectionOptions` ด้วย `collectionOptions("task-selection", ...)` ทำให้ `DbClient` สร้าง Store แยกให้แต่ละ SSR Request โดยไม่แชร์ข้าม User และคอลัมน์ `projectId` ช่วยแยก State การเลือกระหว่างโครงการ A กับ B ได้สะอาด

### 2.2 ทำไมต้องเรียก `selection.utils.acceptMutations(transaction)` เมื่อใช้กับ `createTransaction`?

เมื่อเราเขียน/ลบลง `localOnlyCollectionOptions` **โดยตรง** นอก Transaction (เช่น ติ๊ก Checkbox ทีละแถว) TanStack DB จะใช้กลไก Direct Write บันทึกทันทีใน Store

แต่เมื่อเรานำคำสั่ง `selection.delete(taskId)` เข้าไปทำ **ร่วมกับ Query Collection ภายใน `dbClient.createTransaction` (`runDbTransaction`)**:
- ช่วงระหว่าง `onMutate` การลบจะอยู่ใน **Optimistic Layer** ของ Transaction เท่านั้น (ยังไม่เขียนถาวรลง Synced Store ของ Local Collection)
- **ข้อดีมหาศาล**: หาก `batchUpdateTasksFn` บน Server ล้มเหลว (เช่น มีงาน 1 ชิ้นในชุดที่เลือกเป็น `done` แล้วผู้ใช้กดเปลี่ยนไป `in_review` ทำให้ติด FSM Guard) TanStack DB จะ **Rollback ทั้งสถานะ Task และคืน Checkbox ทั้งหมดใน `taskSelectionCollection` กลับมาให้โดยอัตโนมัติ** ผู้ใช้ไม่ต้องมานั่งติ๊กใหม่!
- เมื่อ Server ตอบกลับสำเร็จ ภายใน `mutationFn({ transaction })` จึงจำเป็นต้องเรียก **`selection.utils.acceptMutations(transaction)`** เพื่อให้ Local Collection ยืนยันการ Commit Mutation ของตนเองอย่างถาวร (หากลืมเรียก Checkbox ที่ลบไว้ชั่วคราวจะเด้งกลับมาทันทีหลัง Transaction จบ!)

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้าง `src/client/caches/tasks/collections/task-selection.collection.ts`

**ไฟล์: `src/client/caches/tasks/collections/task-selection.collection.ts`**
```typescript
import {
	BasicIndex,
	collectionOptions,
	localOnlyCollectionOptions,
} from "@tanstack/db";
import { z } from "zod";

export const taskSelectionItemSchema = z.object({
	id: z.string(),
	projectId: z.string(),
	selectedAt: z.string(),
});
export type TaskSelectionItem = z.infer<typeof taskSelectionItemSchema>;

export const taskSelectionCollection = collectionOptions("task-selection", () =>
	localOnlyCollectionOptions({
		id: "task-selection",
		schema: taskSelectionItemSchema,
		getKey: (item) => item.id,
		autoIndex: "eager",
		defaultIndexType: BasicIndex,
	}),
);
```

---

### 3.2 สร้าง `src/client/caches/tasks/actions/batch-tasks.transaction.ts`

เรียกใช้ `runDbTransaction` จาก Milestone 1 (`#/client/caches/db-helpers`) เพื่อรวมศูนย์ Toast Feedback และ Exception Normalization ให้สอดคล้องกับ `client.md#8`:

**ไฟล์: `src/client/caches/tasks/actions/batch-tasks.transaction.ts`**
```typescript
import { useQueryClient } from "@tanstack/react-query";
import { useCallback, useMemo, useState } from "react";
import { runDbTransaction } from "#/client/caches/db-helpers";
import { useAppDb } from "#/client/caches/use-app-db";
import { batchUpdateTasksFn } from "#/server-functions/tasks/batch-update-tasks.fn";
import type {
	BatchUpdateTasksInput,
	TaskDto,
} from "#/shared/schemas/task.schema";
import { taskSelectionCollection } from "../collections/task-selection.collection";
import {
	invalidateTaskDependents,
	tasksCollection,
} from "../collections/tasks.collection";

export function useBatchTasksTransaction() {
	const dbClient = useAppDb();
	const queryClient = useQueryClient();
	const [isPending, setIsPending] = useState(false);

	const execute = useCallback(
		async (input: BatchUpdateTasksInput): Promise<void> => {
			setIsPending(true);
			try {
				await runDbTransaction({
					dbClient,
					meta: {
						successToast: "อัปเดตงานที่เลือกทั้งหมดสำเร็จ",
					},
					onMutate: () => {
						const tasks = dbClient.collection(tasksCollection);
						const selection = dbClient.collection(taskSelectionCollection);
						const now = new Date().toISOString();

						for (const taskId of input.taskIds) {
							if (tasks.has(taskId)) {
								tasks.update(taskId, (draft: TaskDto) => {
									if (
										input.status !== undefined &&
										draft.status !== input.status
									) {
										draft.status = input.status;
									}
									if (input.assigneeId !== undefined) {
										draft.assigneeId = input.assigneeId;
									}
									draft.updatedAt = now;
								});
							}

							if (selection.has(taskId)) {
								selection.delete(taskId);
							}
						}
					},
					mutationFn: async ({ transaction }) => {
						const tasks = dbClient.collection(tasksCollection);
						const selection = dbClient.collection(taskSelectionCollection);

						await batchUpdateTasksFn({ data: input });
						selection.utils.acceptMutations(transaction);

						await Promise.all([
							tasks.utils.refetch(),
							invalidateTaskDependents(queryClient, input.projectId),
						]);
					},
				});
			} finally {
				setIsPending(false);
			}
		},
		[dbClient, queryClient],
	);

	return useMemo(
		() => ({
			execute,
			isPending,
		}),
		[execute, isPending],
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
git add src/client/caches/tasks/
git commit -m "tanstack-db.milestone-5.frontend.step-1: Add local selection collection and batch tasks transaction"
```
