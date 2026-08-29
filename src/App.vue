<script setup>

import {ref} from "vue";

const todoText = ref('')
const todos = ref([])

function addTodo() {
    if (todoText.value.trim() === '') return;
    todos.value.unshift({id: Date.now(), text: todoText.value})
    todoText.value = ''
}

function deleteTodo(id) {
    todos.value = todos.value.filter(t => t.id !== id)
}
</script>

<template>
    <div class="container justify-center text-center shadow col-sm-10 col-md-8 col-lg-6 p-4">
        <form @submit.prevent="addTodo" action="" class="p-4 d-flex">
            <input v-model="todoText" type="text" name="" id="" class="form-control mx-4">
            <button type="submit" class="btn btn-dark px-4">Add</button>
        </form>
        <ul>
            <li v-for="todo in todos" :key="todo.id" class="list-unstyled m-4 d-flex justify-content-between">
                <div class="alert alert-secondary m-0 col-9" role="alert">
                    {{todo.text}}
                </div>
                <button @click="deleteTodo(todo.id)" type="submit" class="btn btn-dark px-4 col-2">Delete</button>
            </li>
        </ul>
    </div>
</template>

<style scoped>
:global(body) {
    background-color: rgb(73 113 161 / 0.32) !important;
}

.container {
    background-color: white;
    margin-top: 100px;
    border-radius: 25px;
}
</style>
