<script lang="ts" setup>
const { encodeBase64 } = useCustomParams()
const key = ref<string>('')
const channelId = ref<string>('')
const createdUrl = computed(() => {
  const params = encodeBase64({
    key: key.value,
    channelId: channelId.value,
  })
  return `/counter/overlay?value=${params}`
})
</script>

<template>
  <section>
    <h1 class="text-2xl">
      チャンネル登録者数カウンター
    </h1>
    <UFormField
      class="mt-2"
      label="Google API Key"
    >
      <UInput
        v-model="key"
        type="text"
      />
    </UFormField>

    <UFormField
      class="mt-2"
      label="Channel ID"
    >
      <UInput
        v-model="channelId"
        type="text"
      />
    </UFormField>

    <UFormField
      class="mt-2"
    >
      以下URLをコピーしてOBSに貼り付けてください
    </UFormField>

    <UFormField
      class="mt-2"
    >
      <UButton
        :to="createdUrl"
        color="warning"
      >
        チャンネル登録者数カウンター
      </UButton>
    </UFormField>

    <UCard class="mt-6">
      <template #header>
        生成パス
      </template>
      <div class="overflow-x-scroll">
        <pre>{{ createdUrl }}</pre>
      </div>
    </UCard>
  </section>
</template>

<style lang="scss"></style>
