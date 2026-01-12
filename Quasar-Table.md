Adding Action Buttons
```
v-slot:body-cell-[name-of-field]
```
```
<template>
    <q-page class="flex">
        <div class="q-pa-lg" style="width: 100%">
            <!-- <div class="text-subtitle1 q-pa-sm">Use <kbd>SHIFT</kbd> to select / deselect a range and <kbd>CTRL</kbd> to add to selection</div> -->
            <q-table
                flat bordered
                ref="tableRef"
                title="Chat List"
                :rows="rows"
                :columns="columns"
                :loading="loading"
                row-key="chatnumber"
                selection="multiple"
                v-model:selected="selected"
                @selection="handleSelection"
            >
            <template v-slot:header-selection="scope">
                <q-checkbox v-model="scope.selected" />
            </template>
            <template v-slot:body-selection="scope">
                <q-checkbox :model-value="scope.selected" @update:model-value="(val, evt) => { Object.getOwnPropertyDescriptor(scope, 'selected').set(val, evt) }" />
            </template>
            <template v-slot:top-right>
                <q-input borderless dense debounce="300" v-model="filter" placeholder="Search">
                <template v-slot:append>
                    <q-icon name="search" />
                </template>
                </q-input>
            </template>
             <template v-slot:body-cell-chatnumber="props">
                <q-td :props="props">
                    <q-btn unelevated color="primary" :label="props.row.chatnumber" />
                </q-td>
             </template>
            <template v-slot:body-cell-action="props">
                <q-td :props="props">
                    <q-btn
                        dense
                        round
                        flat
                        icon="edit"
                        @click="editRow(props.row)"
                        color="primary"
                    />
                    <q-btn
                        dense
                        round
                        flat
                        icon="delete"
                        @click="deleteRow(props.row)"
                        color="negative"
                        class="q-ml-sm"
                        />
                </q-td>
            </template>
            </q-table>
        </div>
        </q-page>
    <!-- </div> -->
</template>
<script>
import { ref, toRaw, nextTick } from 'vue'

const columns = [
  { name: 'chatnumber', align: 'center', label: 'Chat Number', field: 'chatnumber', sortable: true },
  { name: 'inquiry', label: 'Inquiry', field: 'inquiry', sortable: true },
  { name: 'chatstatus', label: 'Chat Status', field: 'chatstatus', sortable: true },
  { name: 'chatby', label: 'Chat By', field: 'chatby', sortable: true },
  { name: 'createddate', label: 'Created Date', field: 'createddate', sortable: true },
  { name: 'updateddate', label: 'Updated Date', field: 'updateddate', sortable: true},
  { name: 'action', label: 'Action', field: 'action', sortable: true }

]
const rows = [
    {
        chatnumber: '0000000001',
        inquiry: 'TOP-UP',
        chatstatus: 'Open',
        chatby: 'User1',
        createddate: '2026/01/08',
        updateddate: '2026/01/04',
        action: ''
    },
    {
        chatnumber: '0000000002',
        inquiry: "HOW TO's",
        chatstatus: 'Close',
        chatby: 'User2',
        createddate: '2026/01/08',
        updateddate: '2026/01/04',
        action: ''
    },
    {
        chatnumber: '0000000003',
        inquiry: "HOW TO's",
        chatstatus: 'Close',
        chatby: 'User2',
        createddate: '2026/01/08',
        updateddate: '2026/01/04',
        action: ''
    }
]

export default {
  setup () {
    const loading = ref(false);
    const tableRef = ref();
    const selected = ref([]);
    let storedSelectedRow;

    const editRow = (row) => {
        console.log(row)
    }
    const deleteRow = (row) => {
        console.log(row)
    }

    return {
        editRow,
        deleteRow,
        loading,
        tableRef,
        selected,
        columns,
        rows,

      handleSelection ({ rows, added, evt }) {
        // ignore selection change from header of not from a direct click event
        if (rows.length !== 1 || evt === void 0) return

        const oldSelectedRow = storedSelectedRow
        const [newSelectedRow] = rows
        const { ctrlKey, shiftKey, metaKey } = evt

        if (shiftKey !== true) {
          storedSelectedRow = newSelectedRow
        }

        // wait for the default selection to be performed
        nextTick(() => {
          if (shiftKey === true) {
            const tableRows = tableRef.value.filteredSortedRows
            let firstIndex = tableRows.indexOf(oldSelectedRow)
            let lastIndex = tableRows.indexOf(newSelectedRow)

            if (firstIndex < 0) {
              firstIndex = 0
            }

            if (firstIndex > lastIndex) {
              [ firstIndex, lastIndex ] = [ lastIndex, firstIndex ]
            }

            const rangeRows = tableRows.slice(firstIndex, lastIndex + 1)
            // we need the original row object so we can match them against the rows in range
            const selectedRows = selected.value.map(toRaw)

            selected.value = added === true
              ? selectedRows.concat(rangeRows.filter(row => selectedRows.includes(row) === false))
              : selectedRows.filter(row => rangeRows.includes(row) === false)
          }
          else if ((ctrlKey || metaKey) !== true && added === true) {
            selected.value = [newSelectedRow]
          }
        })
      }
    }
  }
}
</script>
```