# Milestone 1 — Frontend Step 1: Cache Feedback & Optimistic Mutation Helpers (src/client/caches/db-helpers.ts)

ในโปรเจกต์ **TaskFlow** กฎเหล็กข้อหนึ่งของฝั่ง Frontend คือ **`client.md#8`** ซึ่งบังคับให้การแจ้งเตือน Toast ของ Server Mutations ทั้งหมดต้องถูกรวมศูนย์ไว้ภายใน **`src/client/caches/`** เท่านั้น (และถูกตรวจจับโดย `scripts/audit-architecture.ts`)

แต่เมื่อเราเปลี่ยนจากการเรียก `useMutation(...)` ของ TanStack Query มาใช้ **Optimistic Mutations ของ TanStack DB** (`collection.insert`, `collection.update`, `collection.delete`, และ `dbClient.createTransaction`) คำสั่งเหล่านี้ **ไม่ได้วิ่งผ่าน `MutationCache` ใน `global.ts`** ดังนั้นใน Step นี้เราจะสร้าง `src/client/caches/db-helpers.ts` เพื่อทำหน้าที่เป็นกลไกกลางสำหรับจัดการ Toast Feedback, Optimistic Rollback, และ Request-Scoped Transactions ให้อยู่ภายใต้กฎสถาปัตยกรรมเดิมอย่างสมบูรณ์

---

## 1. เป้าหมายและขอบเขต Boundary (Boundary Context & Goal)

### ตารางสรุปไฟล์ใน Step นี้

| ลำดับ | เส้นทางไฟล์ (File Path) | หน้าที่ความรับผิดชอบ (Responsibility) |
| :--- | :--- | :--- |
| 1 | `src/client/caches/db-helpers.ts` | รวมศูนย์ Notification Toast Wrapper (`withDbMutationFeedback`), ตัวสร้าง Action ผูก Request Scope (`createDbOptimisticAction`) และตัวรัน Multi-Mutation Transaction (`runDbTransaction`) |

### แผนภาพการทำงานของ Mutation Lifecycle & Toast Gateway

```mermaid
flowchart TD
    HOOK["Feature Hook\n(src/client/features/**/hooks/)"] -->|1. optimistic mutate / action| HELPER["db-helpers.ts\n(src/client/caches/)"]
    HELPER -->|2. apply immediately in memory| DBCLIENT["Request-Scoped DbClient\n(TransactionScope)"]
    DBCLIENT -->|3. execute persistence| RPC["Server Function\n(src/server-functions/)"]

    RPC -->|Success| OK["notifyDbSuccess()\nยิง toast.add({ type: 'success' })"]
    RPC -->|Error / DomainError| ERR["notifyDbError()\nยิง toast.add({ type: 'error' })"]
    ERR -->|4. MUST re-throw Error| ROLLBACK["TanStack DB Auto-Rollback\nคืนค่า UI กลับสู่สถานะก่อนหน้าอัตโนมัติ"]
```

---

## 2. ทฤษฎี ความสำคัญ และกฎสถาปัตยกรรมเฉพาะ Boundary นี้

### 2.1 ทำไม `MutationCache` ใน `global.ts` จึงไม่ดักจับ TanStack DB Mutations?

- **`useMutation` (TanStack Query)**: เก็บ state ของ mutation ใน `QueryClient.getMutationCache()` จึงสามารถอ่าน `mutation.meta.successToast` จากจุดเดียวใน `global.ts` ได้
- **TanStack DB (`onInsert` / `onUpdate` / `onDelete` / `createTransaction`)**: จัดการ Lifecycle ผ่าน `Transaction` ภายใน `TransactionScope` ของ `DbClient` เอง เพื่อให้รองรับ **Optimistic State Merging** (เช่น insert แล้วรีบ update ต่อทันที) และ **Automatic Conflict Rollback** ทำให้ไม่ผ่าน `MutationCache` ของ React Query

หากปล่อยให้ Feature Hooks เรียก `toast.add(...)` เองใน `try/catch` จะละเมิด `client.md#8` และไม่ผ่าน `bun run audit` เราจึงสร้าง Wrapper ไว้ใน `src/client/caches/db-helpers.ts` แทน

### 2.2 กฎเหล็ก 3 ข้อของ TanStack DB Transaction & Rollback

1. **ห้ามกลืน Error ใน `onInsert` / `onUpdate` / `onDelete` (Re-throw Invariant)**
   - TanStack DB ใช้ผลลัพธ์ของ Promise จาก `onInsert`/`onUpdate`/`onDelete` เป็นตัวตัดสินว่า Persistence สำเร็จหรือไม่
   - หากเกิด Error แล้วเราแสดง `toast.add({ type: "error" })` **แต่ลืม `throw` Error ต่อ** TanStack DB จะเข้าใจว่า Server บันทึกสำเร็จและจะ **ไม่ Rollback** สถานะ Optimistic กลับคืน ดังนั้น `withDbMutationFeedback` จึงต้อง `throw notifyDbError(...)` เสมอ
2. **ห้ามใช้ `createTransaction()` / `createOptimisticAction()` ระดับ Global กับ `DbClient` ของ SSR**
   - ฟังก์ชัน `createOptimisticAction` แบบ Global ใน `@tanstack/db` ผูกอยู่กับ `defaultTransactionScope` กลางของโปรเซส ซึ่งหากใช้ร่วมกับ `DbClient` ที่สร้างแยกต่อ Request ใน SSR อาจเกิดข้อผิดพลาดเรื่อง Scope ข้าม Client ได้
   - วิธีที่ถูกต้องสำหรับแอป SSR คือเรียก **`dbClient.createTransaction(...)`** ผ่าน `DbClient` ของ Request นั้นๆ โดยตรง ซึ่งเป็นสิ่งที่ `createDbOptimisticAction` และ `runDbTransaction` ในไฟล์นี้ทำให้โดยอัตโนมัติ
3. **`onMutate` ต้องเป็น Synchronous เสมอ**
   - `transaction.mutate(() => ...)` เปิด Ambient Transaction Scope เฉพาะระหว่างที่ Callback ทำงานแบบ Synchronous เท่านั้น หากเผลอใส่ `async/await` ภายใน `onMutate` คำสั่งที่เกิดหลัง `await` จะหลุดออกจาก Transaction ทันที เราจึงใส่ตัวตรวจ `runSyncMutationCallback` ดักจับไว้ล่วงหน้า

---

## 3. ลงมือเขียนโค้ด (Step-by-Step Implementation)

### 3.1 สร้างไฟล์ `src/client/caches/db-helpers.ts`

สร้างไฟล์ใหม่ที่ `src/client/caches/db-helpers.ts` พร้อมฟังก์ชันและ Type Contract ที่ปลอดจาก `any`, แยก `import type` ชัดเจนตามกฎ Biome และ `globals.md`:

**ไฟล์: `src/client/caches/db-helpers.ts`**
```typescript
import type { DbClient, MutationFnParams } from "@tanstack/db";
import { toast } from "#/client/shared/shadcn/components/ui/toast";

export interface DbMutationToastMeta<TResult = void> {
	readonly successToast?: string | ((result: TResult) => string);
	readonly errorToast?: string | ((error: Error) => string) | false;
}

export interface DbOptimisticActionOptions<TVariables, TResult = void> {
	readonly dbClient: DbClient;
	readonly onMutate: (variables: TVariables) => void;
	readonly mutationFn: (variables: TVariables) => Promise<TResult>;
	readonly meta?: DbMutationToastMeta<TResult>;
	readonly metadata?: Record<string, unknown>;
}

export interface RunDbTransactionOptions {
	readonly dbClient: DbClient;
	readonly onMutate: () => void;
	readonly mutationFn: (params: MutationFnParams) => Promise<void>;
	readonly meta?: DbMutationToastMeta<void>;
	readonly metadata?: Record<string, unknown>;
}

type CapturedResult<T> =
	| { readonly hasValue: true; readonly value: T }
	| { readonly hasValue: false };

/** Encapsulates closure-assigned results so TypeScript CFA does not narrow away `hasValue: true`. */
function createResultCapture<TResult>() {
	let captured: CapturedResult<TResult> = { hasValue: false };
	return {
		set(value: TResult): void {
			captured = { hasValue: true, value };
		},
		get(): CapturedResult<TResult> {
			return captured;
		},
	};
}

function resolveError(error: unknown): Error {
	if (error instanceof Error) {
		return error;
	}
	return new Error("เกิดข้อผิดพลาดในการดำเนินการ");
}

function notifyDbSuccess<TResult>(
	meta: DbMutationToastMeta<TResult> | undefined,
	result: TResult,
): void {
	if (!meta?.successToast) {
		return;
	}

	const description =
		typeof meta.successToast === "function"
			? meta.successToast(result)
			: meta.successToast;

	toast.add({
		description,
		type: "success",
	});
}

function notifyDbError<TResult>(
	meta: DbMutationToastMeta<TResult> | undefined,
	error: unknown,
): Error {
	const normalized = resolveError(error);
	if (meta?.errorToast === false) {
		return normalized;
	}

	const description =
		typeof meta?.errorToast === "function"
			? meta.errorToast(normalized)
			: (meta?.errorToast ?? normalized.message);

	toast.add({
		description,
		type: "error",
	});

	return normalized;
}

function runSyncMutationCallback(callback: () => unknown): void {
	const maybeReturn = callback();
	if (
		(typeof maybeReturn === "object" || typeof maybeReturn === "function") &&
		maybeReturn !== null &&
		"then" in maybeReturn &&
		typeof maybeReturn.then === "function"
	) {
		throw new Error(
			"onMutate ต้องทำงานแบบ Synchronous เท่านั้น ห้ามใช้ async/await ภายใน callback",
		);
	}
}

export function withDbMutationFeedback<TParams>(
	handler: (params: TParams) => Promise<void>,
	meta?: DbMutationToastMeta<void>,
): (params: TParams) => Promise<void> {
	return async (params) => {
		try {
			await handler(params);
			notifyDbSuccess(meta, undefined);
		} catch (error) {
			throw notifyDbError(meta, error);
		}
	};
}

export function createDbOptimisticAction<TVariables, TResult = void>(
	options: DbOptimisticActionOptions<TVariables, TResult>,
): (variables: TVariables) => Promise<TResult> {
	return async (variables) => {
		const captured = createResultCapture<TResult>();

		const transaction = options.dbClient.createTransaction({
			metadata: options.metadata,
			mutationFn: async () => {
				const result = await options.mutationFn(variables);
				captured.set(result);
			},
		});

		try {
			transaction.mutate(() => {
				runSyncMutationCallback(() => options.onMutate(variables));
			});

			await transaction.when("settled");

			const current = captured.get();
			const finalResult = current.hasValue
				? current.value
				: await options.mutationFn(variables);

			notifyDbSuccess(options.meta, finalResult);
			return finalResult;
		} catch (error) {
			throw notifyDbError(options.meta, error);
		}
	};
}

export async function runDbTransaction(
	options: RunDbTransactionOptions,
): Promise<void> {
	const transaction = options.dbClient.createTransaction({
		metadata: options.metadata,
		mutationFn: async (params) => {
			await options.mutationFn(params);
		},
	});

	try {
		transaction.mutate(() => {
			runSyncMutationCallback(options.onMutate);
		});

		if (transaction.mutations.length === 0) {
			await transaction.when("settled");
			return;
		}

		await transaction.when("settled");
		notifyDbSuccess(options.meta, undefined);
	} catch (error) {
		throw notifyDbError(options.meta, error);
	}
}
```

**คำอธิบายโค้ด:**
- **`DbMutationToastMeta<TResult>`**: กำหนด Signature เดียวกับ `mutationMeta` ใน `src/client/caches/global.ts` รองรับทั้งข้อความคงที่ ฟังก์ชันคำนวณข้อความจากผลลัพธ์/ข้อผิดพลาด และ `errorToast: false` สำหรับกรณีที่ไม่ต้องการแสดง Toast
- **`withDbMutationFeedback`**: ใช้ห่อ `onInsert`, `onUpdate`, `onDelete` ภายใน `queryCollectionOptions(...)` ของทุก Collection โดย TypeScript จะอนุมาน Type ของ `TParams` ให้ตรงกับ Handler ปลายทางโดยอัตโนมัติ (ไม่ต้องระบุ Type Parameter เอง และไม่ใช้ `any`) พร้อม `throw notifyDbError(...)` เพื่อให้ TanStack DB ทำ Rollback ทันทีเมื่อ Server ปฏิเสธคำขอ
- **`createResultCapture<TResult>`**: ห่อหุ้มตัวแปร `captured` ไว้ใน Closure Container ที่มีเมธอด `set()` และ `get(): CapturedResult<TResult>` เพื่อป้องกันไม่ให้ Control Flow Analysis (CFA) ของ TypeScript 7 บีบ (Narrow) ตัวแปร `let` ที่กำหนดค่าเริ่มต้นเป็น `{ hasValue: false }` ให้กลายเป็น `{ readonly hasValue: false }` ถาวร (เนื่องจาก TypeScript ไม่ติดตามการ Reassign ค่าภายใน Async Callback `mutationFn`) จนทำให้ `captured.value` กลายเป็น Type `never`
- **`createDbOptimisticAction`**: ใช้แทน `createOptimisticAction` ระดับ Global สำหรับ Domain Actions ที่มีความซับซ้อน (เช่น เปลี่ยนสถานะงานด้วย FSM, Archive/Restore โครงการ, สร้าง Task เพื่อรับรหัส `KEY-N` จาก Server) โดยผูก `dbClient.createTransaction` เข้ากับ Request Scope จริง และมี Fallback เรียก `options.mutationFn(variables)` แม้ในกรณีที่ `onMutate` ไม่พบแถวข้อมูลเดิมอยู่ในแคช (ซึ่งปกติ `Transaction.commit()` ของ TanStack DB จะข้าม `mutationFn` หาก `mutations.length === 0`)
- **`runDbTransaction`**: ออกแบบไว้สำหรับ Bulk Operations (ใน Milestone 5) ที่ต้องส่ง `params.transaction.mutations` ทั้งก้อนไปยัง Batch API ของ Server หากไม่มีการเปลี่ยนแปลงใดๆ (`mutations.length === 0`) จะคืนค่าอย่างปลอดภัยโดยไม่ยิง Toast หลอก

> [!TIP]
> **รูปแบบการใช้งานใน Feature Hooks (ตัวอย่างล่วงหน้าสำหรับ Milestone 2–5)**:
> เมื่อ Form หรือ Dialog Hook เรียก `await action(input)` สามารถคงรูปแบบ `try { await action(input); closeDialog(); } catch { return; }` ได้เหมือน `useMutation.mutateAsync` เดิมทุกประการ เพราะ Error Toast ถูกจัดการที่ `db-helpers.ts` แล้ว และ `throw` จะป้องกันไม่ให้ Dialog ปิดตัวลงเมื่อ Server Validation ไม่ผ่าน

---

## 4. การตรวจสอบความถูกต้องและ Git Commit (Verification & Commit)

ตรวจสอบ Type Safety, การจัดรูปแบบ, Lint และ Boundary Audit:

```bash
bun run typecheck
bun run format
bun run check
bun run audit
```

เมื่อทุกคำสั่งผ่านเรียบร้อยแล้ว ให้บันทึก Commit ประจำ Step นี้:

```bash
git add src/client/caches/db-helpers.ts
git commit -m "tanstack-db.milestone-1.frontend.step-1: Add centralized TanStack DB toast and transaction helpers"
```
