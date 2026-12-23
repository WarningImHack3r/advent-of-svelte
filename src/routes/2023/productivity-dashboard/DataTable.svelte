<script lang="ts">
	import { createRawSnippet } from "svelte";
	import {
		columnFilteringFeature,
		columnVisibilityFeature,
		createColumnHelper,
		createFilteredRowModel,
		createPaginatedRowModel,
		createSortedRowModel,
		createTable,
		filterFn_includesString,
		FlexRender,
		renderComponent,
		renderSnippet,
		rowPaginationFeature,
		rowSelectionFeature,
		rowSortingFeature,
		sortFn_alphanumeric,
		sortFn_text,
		tableFeatures
	} from "@tanstack/svelte-table";
	import { ChevronDown, ChevronLeft, ChevronRight } from "@lucide/svelte";
	import type { Task } from "#lib/components/days/2023/Day5.svelte";
	import { Button } from "#lib/components/ui/button/index.ts";
	import { Input } from "#lib/components/ui/input/index.ts";
	import * as DropdownMenu from "#lib/components/ui/dropdown-menu/index.ts";
	import * as Pagination from "#lib/components/ui/pagination/index.ts";
	import * as Table from "#lib/components/ui/table/index.ts";
	import SortingButton from "./SortingButton.svelte";

	let { tableData }: { tableData: Task[] } = $props();

	const features = tableFeatures({
		columnFilteringFeature,
		columnVisibilityFeature,
		rowPaginationFeature,
		rowSelectionFeature,
		rowSortingFeature,
		filteredRowModel: createFilteredRowModel(),
		paginatedRowModel: createPaginatedRowModel(),
		sortedRowModel: createSortedRowModel(),
		filterFns: { includesString: filterFn_includesString },
		sortFns: { alphanumeric: sortFn_alphanumeric, text: sortFn_text }
	});

	const columnHelper = createColumnHelper<typeof features, Task>();
	const columns = columnHelper.columns([
		columnHelper.accessor("elf", {
			header: ({ column }) =>
				renderComponent(SortingButton, {
					name: "Elf",
					sortingOrder: column.getIsSorted(),
					onclick: () => {
						const next = column.getNextSortingOrder();
						if (next === false) column.clearSorting();
						else column.toggleSorting(next === "desc");
					}
				}),
			cell: ({ getValue }) =>
				renderSnippet(
					createRawSnippet(getName => ({
						render: () => `<div class="font-semibold">${getName()}</div>`
					})),
					getValue()
				)
		}),
		columnHelper.accessor("task", {
			header: "Task",
			cell: ({ getValue }) => {
				return renderSnippet(
					createRawSnippet(getAmount => ({
						render: () => `<div class="text-muted-foreground">${getAmount()}</div>`
					})),
					(() => {
						switch (getValue()) {
							case "CREATED_TOY":
								return "created a toy";
							case "WRAPPED_PRESENT":
								return "wrapped a present";
						}
					})()
				);
			}
		}),
		columnHelper.accessor("minutesTaken", {
			header: "Minutes Taken",
			cell: ({ getValue }) =>
				renderSnippet(
					createRawSnippet(getMinutes => ({
						render: () => `<div>${getMinutes()}</div>`
					})),
					`${getValue()} minutes`
				)
		}),
		columnHelper.accessor("date", {
			header: "Date",
			cell: ({ getValue }) =>
				renderSnippet(
					createRawSnippet(getDate => {
						const d = new Date(getDate());
						return {
							render: () => `${d.toLocaleDateString()} @ ${d.toLocaleTimeString()}`
						};
					}),
					getValue()
				)
		})
	]);
	const table = createTable({
		features,
		get data() {
			return tableData;
		},
		columns
	});
</script>

<div>
	<div class="flex items-center py-4">
		<Input
			class="max-w-sm"
			placeholder="Filter elves..."
			value={(table.getColumn("elf")?.getFilterValue() as string) ?? ""}
			onchange={e => {
				table.getColumn("elf")?.setFilterValue(e.currentTarget.value);
			}}
			oninput={e => {
				table.getColumn("elf")?.setFilterValue(e.currentTarget.value);
			}}
		/>
		<DropdownMenu.Root>
			<DropdownMenu.Trigger>
				{#snippet child({ props })}
					<Button {...props} variant="outline" class="ml-auto">
						Columns <ChevronDown class="ml-2 size-4" />
					</Button>
				{/snippet}
			</DropdownMenu.Trigger>
			<DropdownMenu.Content align="end">
				{#each table.getAllColumns().filter(col => col.getCanHide()) as column (column.id)}
					<DropdownMenu.CheckboxItem
						class="cursor-pointer capitalize"
						closeOnSelect={false}
						bind:checked={() => column.getIsVisible(), v => column.toggleVisibility(v)}
					>
						{column.id.replace(/([A-Z][a-z])/g, " $1").replace(/(\d)/g, " $1")}
					</DropdownMenu.CheckboxItem>
				{/each}
			</DropdownMenu.Content>
		</DropdownMenu.Root>
	</div>
	<div class="rounded-md border">
		<Table.Root>
			<Table.Header>
				{#each table.getHeaderGroups() as headerGroup (headerGroup.id)}
					<Table.Row>
						{#each headerGroup.headers as header (header.id)}
							<Table.Head colspan={header.colSpan}>
								{#if !header.isPlaceholder}
									<FlexRender {header} />
								{/if}
							</Table.Head>
						{/each}
					</Table.Row>
				{/each}
			</Table.Header>
			<Table.Body>
				{#each table.getRowModel().rows as row (row.id)}
					<Table.Row data-state={row.getIsSelected() && "selected"}>
						{#each row.getVisibleCells() as cell (cell.id)}
							<Table.Cell>
								<FlexRender {cell} />
							</Table.Cell>
						{/each}
					</Table.Row>
				{:else}
					<Table.Row>
						<Table.Cell colspan={columns.length} class="h-24 text-center">No results.</Table.Cell>
					</Table.Row>
				{/each}
			</Table.Body>
		</Table.Root>
	</div>
	<div class="flex items-center justify-end space-x-2 py-4">
		<div class="flex-1 text-sm text-muted-foreground">
			{#if table.getColumn("elf")?.getFilterValue()}
				<strong>{table.getFilteredRowModel().rows.length}</strong> out of
				<strong>{tableData.length}</strong> rows
			{:else}
				<strong>{table.getRowCount()}</strong> rows
			{/if}
		</div>
		<Pagination.Root
			class="mx-0 w-auto flex-row"
			count={table.getFilteredRowModel().rows.length}
			perPage={table.atoms.pagination.get().pageSize}
			onPageChange={page => table.setPageIndex(page - 1)}
		>
			{#snippet children({ pages, currentPage })}
				<Pagination.Content>
					<Pagination.Item>
						<Pagination.PrevButton>
							<ChevronLeft class="size-4" />
							<span class="hidden sm:block">Previous</span>
						</Pagination.PrevButton>
					</Pagination.Item>
					{#each pages as page (page.key)}
						{#if page.type === "ellipsis"}
							<Pagination.Item>
								<Pagination.Ellipsis />
							</Pagination.Item>
						{:else}
							<Pagination.Item>
								<Pagination.Link {page} isActive={currentPage === page.value}>
									{page.value}
								</Pagination.Link>
							</Pagination.Item>
						{/if}
					{/each}
					<Pagination.Item>
						<Pagination.NextButton>
							<span class="hidden sm:block">Next</span>
							<ChevronRight class="size-4" />
						</Pagination.NextButton>
					</Pagination.Item>
				</Pagination.Content>
			{/snippet}
		</Pagination.Root>
	</div>
</div>
