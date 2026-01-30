<script setup lang="ts">
import { useCounterStore } from "@/stores/counter.ts";

const counterStore = useCounterStore();
</script>

<template>
  <Message class="italic">{{ counterStore.doubleCount }}</Message>
  <Button @click="counterStore.increment()" icon="pi pi-plus" rounded />
</template>

<style scoped></style>
