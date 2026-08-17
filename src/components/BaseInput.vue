<script setup>
import { useField } from 'vee-validate'

const props = defineProps({
  name: {
    type: String,
    required: true,
  },
  label: {
    type: String,
    required: true,
  },
  type: {
    type: String,
    default: 'text',
  },
})

const {
  value,
  errorMessage,
  handleBlur,
  meta,
} = useField(() => props.name)
</script>

<template>
  <div class="field">
    <label :for="name">{{ label }}</label>
    <input
      :id="name"
      v-model="value"
      :type="type"
      :class="{ error: meta.touched && errorMessage }"
      @blur="handleBlur"
    />
    <small
      v-if="meta.touched && errorMessage"
      class="error-message"
    >
      {{ errorMessage }}
    </small>
  </div>
</template>

<style scoped>
.field {
  margin-bottom: 18px;
}

label {
  display: block;
  margin-bottom: 6px;
}

input {
  width: 100%;
  padding: 10px;
  box-sizing: border-box;
}

.error {
  border: 1px solid red;
}

.error-message {
  display: block;
  margin-top: 5px;
  color: red;
}
</style>
