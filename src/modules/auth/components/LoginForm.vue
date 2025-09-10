<template>
  <div
    class="card flex flex-col items-center gap-5 border-(--p-primary-400) border-1 border-solid rounded-xl p-6"
  >
    <Toast />
    <Fieldset
      class="flex items-center justify-center gap-2"
      legend="Iniciar Sesión"
    >
      <i class="pi pi-user"></i>
    </Fieldset>
    <Form
      v-slot="$form"
      :initialValues
      :resolver="resolver"
      @submit="onFormSubmit"
      class="flex flex-col gap-4 w-full sm:w-56"
    >
      <div class="flex flex-col gap-1">
        <InputText name="username" type="text" placeholder="Usuario" fluid />
        <Message
          v-if="$form.username?.invalid"
          severity="error"
          size="small"
          variant="simple"
          >{{ $form.username.error.message }}</Message
        >
      </div>
      <div class="flex flex-col gap-1">
        <InputText
          name="password"
          type="password"
          placeholder="Contraseña"
          fluid
        />
        <Message
          v-if="$form.password?.invalid"
          severity="error"
          size="small"
          variant="simple"
          >{{ $form.password.error.message }}</Message
        >
      </div>
      <Button type="submit" severity="secondary" label="Acceder" />
    </Form>
  </div>
</template>

<script setup>
import { ref, watch } from "vue";
import { zodResolver } from "@primevue/forms/resolvers/zod";
import { useRouter } from "vue-router";
import * as z from "zod";
import { useToast } from "primevue/usetoast";
import { Form } from "@primevue/forms";
import Fieldset from "primevue/fieldset";
import Message from "primevue/message";
import RadioButton from "primevue/radiobutton";
import RadioButtonGroup from "primevue/radiobuttongroup";
import Button from "primevue/button";
import InputText from "primevue/inputtext";
import Toast from "primevue/toast";

const router = useRouter();
const toast = useToast();

const initialValues = ref({
  username: "",
  password: "",
});

const resolver = ref(
  zodResolver(
    z.object({
      username: z
        .string()
        .min(1, { message: "Usuario es requerido." })
        .max(50, { message: "El usuario no puede tener más de 50 caracteres" })
        .regex(/^[a-zA-Z0-9_]+$/, {
          message: "Solo se permiten letras, números y guiones bajos",
        }),
      password: z
        .string()
        .min(1, { message: "Contraseña es requerida." })
        .max(100, {
          message: "La contraseña no puede exceder 100 caracteres.",
        }),
    })
  )
);

const onFormSubmit = ({ valid }) => {
  if (valid) {
    router.push({ name: "dashboard" });
  }
};
</script>
