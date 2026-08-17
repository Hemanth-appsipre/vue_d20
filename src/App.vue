<script setup>
import { ErrorMessage, Field, Form } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'

import BaseInput from './components/BaseInput.vue'
import { registrationSchema } from './schemas/registrationSchema'

const schema = toTypedSchema(registrationSchema)

const onSubmit = async (values) => {
  console.log('Valid form:', values)

  await new Promise((resolve) => {
    setTimeout(resolve, 1500)
  })

  alert('Registration successful!')
}
</script>

<template>
  <div class="container">
    <h1>Create Account</h1>

    <Form
      v-slot="{ isSubmitting }"
      :validation-schema="schema"
      :initial-values="{ agreed: false }"
      @submit="onSubmit"
    >
      <BaseInput
        name="name"
        label="Full Name"
      />

      <BaseInput
        name="email"
        label="Email"
        type="email"
      />

      <BaseInput
        name="password"
        label="Password"
        type="password"
      />

      <BaseInput
        name="confirmPassword"
        label="Confirm Password"
        type="password"
      />

      <div class="terms">
        <Field
          id="agreed"
          name="agreed"
          type="checkbox"
          :value="true"
          :unchecked-value="false"
        />

        <label for="agreed">
          Remeber Me
        </label>
      </div>

      <ErrorMessage
        name="agreed"
        as="small"
        class="error-message"
      />

      <button
        type="submit"
        :disabled="isSubmitting"
      >
        {{ isSubmitting ? 'Creating...' : 'Create Account' }}
      </button>
    </Form>
  </div>
</template>

<style scoped>
.container {
  width: 500px;
  margin: 50px auto;
  padding: 30px;
  border: 1px solid #ddd;
  border-radius: 12px;
}

h1 {
  text-align: center;
  margin-bottom: 25px;
}

label {
  display: block;
  margin-bottom: 6px;
}

.error-message {
  display: block;
  margin-top: 5px;
  color: red;
}

.terms {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}

.terms input {
  width: auto;
  margin: 0;
}

.terms label {
  margin-bottom: 0;
}

button {
  width: 100%;
  padding: 12px;
  margin-top: 20px;
  cursor: pointer;
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
</style>
