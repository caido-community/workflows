<script setup lang="ts">
import Button from "primevue/button";
import type { Workflow } from "shared";
import { computed } from "vue";

import { useSDK } from "@/plugins/sdk";
import { useWorkflowStore } from "@/stores/workflows";

const { workflow } = defineProps<{
  workflow: Workflow;
}>();

const store = useWorkflowStore();
const sdk = useSDK();

const handleInstall = async () => {
  const result = await store.installWorkflow(workflow.id);
  if (result.error !== undefined && result.error === true) {
    sdk.window.showToast(result.message, {
      variant: "error",
    });
  } else {
    sdk.window.showToast("Workflow installed successfully", {
      variant: "success",
    });
  }
};

const isInstalled = computed(() => {
  return store.isWorkflowInstalled(workflow.name);
});
</script>

<template>
  <Button
    label="Install"
    size="small"
    :disabled="isInstalled"
    :class="{ 'p-button-outlined': isInstalled }"
    @click="handleInstall"
  />
</template>
