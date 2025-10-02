<script setup>
    import { ref } from 'vue';

    const Name = ref('Almighty Larry!');
</script>

<template>
    <header>
        <h1 class="header">LIVING LIKE LARRY</h1>
        <p>My Name is : {{ Name }}</p>
    </header>
</template>

<style scoped>
header {
    background-color: aliceblue;
    padding: 10px 10px;
    text-align: center;
    border-radius: 10px;
}
</style>
