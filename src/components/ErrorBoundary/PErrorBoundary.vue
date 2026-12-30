<template>
  <slot v-if="!error" />
  <slot v-else name="fallback" v-bind="{ error, reset }" />
</template>

<script lang="ts" setup>
  import { onErrorCaptured, ref } from 'vue'

  const props = defineProps<{
    catch?: (error: Error) => boolean,
  }>()

  const emit = defineEmits<{
    (event: 'error', value: Error): void,
  }>()

  const error = ref<Error | null>(null)

  const reset = (): void => {
    error.value = null
  }

  onErrorCaptured((err) => {
    if (props.catch && !props.catch(err)) {
      return true
    }

    error.value = err
    emit('error', error.value)
    return false
  })
</script>
