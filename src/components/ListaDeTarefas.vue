<script setup>
    const props = defineProps(['tarefas']);
</script>

<template>
    <ul v-if="props.tarefas.length > 0" class="list-group mt-4">
        <li class="list-group-item" v-for="tarefa in props.tarefas">
            <input @change="evento => tarefa.finalizada = evento.target.checked" :checked="tarefa.finalizada" :id="tarefa.título" type="checkbox">
            <label :class="{done: tarefa.finalizada === true}" class="ms-3" :for="tarefa.título">
            {{ tarefa.título }}
            </label>
        </li>
    </ul>
    <p v-else="sem-tarefas" class="sem-tarefas ">
        Não há tarefas cadastradas nesta aba!
    </p>
</template>


<style scoped>
    .done {
        text-decoration: line-through;
    }

    .sem-tarefas {
        text-align: center;
        margin-top: 24px;
        font-size: 18px;
    }
</style>