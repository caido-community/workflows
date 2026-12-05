<script setup lang="ts">
import Column from "primevue/column";
import DataTable from "primevue/datatable";
import type { Workflow } from "shared";
import { ref } from "vue";

import WorkflowActions from "@/components/workflows/actions/WorkflowActions.vue";
import WorkflowDetails from "@/components/workflows/list/WorkflowDetails.vue";

const { workflows } = defineProps<{
  workflows: Workflow[];
}>();

const expandedRows = ref({});
</script>

<template>
  <DataTable
    v-model:expanded-rows="expandedRows"
    :value="workflows"
    striped-rows
    data-key="id"
    expanded-row-icon="fas fa-chevron-down"
    collapsed-row-icon="fas fa-chevron-right"
    scrollable
    class="h-full [&_th]:border-t-0!"
  >
    <Column :expander="true" class="w-1/50" />
    <Column field="name" header="Name" class="w-1/5" />
    <Column field="description" header="Description" class="w-2/5" />
    <Column field="version" header="Version" class="w-1/10" />
    <Column header="Author" class="w-3/20">
      <template #body="slotProps">
        {{ slotProps.data.author.name }}
        <span
          v-if="slotProps.data.author.email"
          class="text-fg-muted text-caption"
        >
          ({{ slotProps.data.author.email }})
        </span>
      </template>
    </Column>
    <Column field="kind" header="Kind" class="w-1/10" />
    <Column header="Actions" class="w-1/10">
      <template #body="slotProps">
        <WorkflowActions :workflow="slotProps.data" />
      </template>
    </Column>
    <template #expansion="slotProps">
      <WorkflowDetails :workflow="slotProps.data" />
    </template>
  </DataTable>
</template>
