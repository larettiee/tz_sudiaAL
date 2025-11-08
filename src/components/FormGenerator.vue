<template>
  <form @submit.prevent="handleSubmit" class="form-generator">
    <div
      v-for="(field, index) in schema.fields"
      :key="index"
      class="form-field"
    >
      <!-- Текстовые поля -->
      <label v-if="['text','email','password'].includes(field.type)">
        {{ field.label }}
        <input
          :type="field.type"
          v-model="formData[field.model]"
          :required="field.required"
          :minlength="field.minLength"
          :pattern="field.pattern"
          class="border rounded p-2 w-full"
        />
      </label>

      <!-- Выпадающий список -->
      <label v-else-if="field.type === 'select'">
        {{ field.label }}
        <select
          v-model="formData[field.model]"
          :required="field.required"
          class="border rounded p-2 w-full"
        >
          <option value="" disabled>Выберите...</option>
          <option
            v-for="(opt, idx) in field.options"
            :key="idx"
            :value="opt"
          >
            {{ opt }}
          </option>
        </select>
      </label>

      <!-- Чекбокс -->
      <label v-else-if="field.type === 'checkbox'" class="flex items-center gap-2">
        <input
          type="checkbox"
          v-model="formData[field.model]"
          :required="field.required"
        />
        {{ field.label }}
      </label>

      <!-- Ошибки -->
      <p v-if="errors[field.model]" class="text-red-600 text-sm mt-1">
        {{ errors[field.model] }}
      </p>
    </div>

    <button
      type="submit"
      class="mt-4 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded"
    >
      Отправить
    </button>
  </form>
</template>

<script setup>
import { reactive, watch } from "vue";

const props = defineProps({
  schema: { type: Object, required: true },
  modelValue: { type: Object, default: () => ({}) },
});

const emit = defineEmits(["update:modelValue", "submit"]);

const formData = reactive({});
const errors = reactive({});

// Инициализация formData по схеме
props.schema.fields.forEach((field) => {
  if (props.modelValue[field.model] !== undefined) {
    formData[field.model] = props.modelValue[field.model];
  } else if (field.type === "checkbox") {
    formData[field.model] = false;
  } else {
    formData[field.model] = "";
  }
});

// Синхронизация с родителем
watch(
  formData,
  (newVal) => {
    emit("update:modelValue", { ...newVal });
  },
  { deep: true }
);

// Валидация поля
function validateField(field, value) {
  if (field.required) {
    if (field.type === "checkbox") {
      if (!value) return "Поле обязательно для заполнения";
    } else if (!value || value.toString().trim() === "") {
      return "Поле обязательно для заполнения";
    }
  }
  if (field.minLength && value?.length < field.minLength)
    return `Минимум ${field.minLength} символов`;
  if (field.pattern && !new RegExp(field.pattern).test(value))
    return "Некорректный формат";
  return "";
}

// Сабмит формы
function handleSubmit() {
  let isValid = true;
  props.schema.fields.forEach((field) => {
    const value = formData[field.model];
    const error = validateField(field, value);
    errors[field.model] = error;
    if (error) isValid = false;
  });

  if (isValid) {
    console.log("Форма отправлена:", formData);
    alert("Форма успешно отправлена!");
    emit("submit", { ...formData });
  } else {
    console.log("Форма невалидна:", errors);
  }
}
</script>

<style scoped>
.form-generator {
  max-width: 400px;
  margin: auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.form-field {
  display: flex;
  flex-direction: column;
}
input, select {
  margin-top: 4px;
}
</style>
