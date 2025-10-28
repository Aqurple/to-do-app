<script setup lang="ts">
const props = defineProps<{ task: { title: string; text: string }; }>();
</script>

<template>
    <div class="task-item">
        <header>
            <h2><b>{{ props.task.title }}</b></h2>
        </header>

        <main>
            <div>{{ props.task.text }}</div>
        </main>
    </div>
</template>

<style>
.task-item {
    display: flex;
    flex-direction: column;
    align-items: start;
    border: 2px dashed #0000ff;
    border-radius: 20px;
    padding: 0 10px 10px 10px;
    color: #000000;
}
</style>