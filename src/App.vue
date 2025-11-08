<script setup>
import { reactive } from "vue";
import FormGenerator from "./components/FormGenerator.vue";

const formSchema = {
  fields: [
    { type: "text", label: "Имя", model: "name", required: true },
    { type: "email", label: "Email", model: "email", required: true },
    { type: "password", label: "Пароль", model: "password", required: true, minLength: 6 },
    { type: "select", label: "Роль", model: "role", options: ["Админ", "Пользователь"], required: true },
    { type: "checkbox", label: "Согласен с условиями", model: "terms", required: true }
  ]
};

const formData = reactive({});
</script>

<template>
  <div class="glass-bg"></div>
  <FormGenerator
    :schema="formSchema"
    v-model="formData"
    @submit="data => console.log('Submitted:', data)"
  />
</template>

