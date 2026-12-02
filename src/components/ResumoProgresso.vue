<script setup>
import { computed } from 'vue'

const props = defineProps({
  total: { type: Number, required: true },
  concluidas: { type: Number, required: true }
})

const percentual = computed(() => {
  if (props.total === 0) return 0
  return Math.round((props.concluidas / props.total) * 100)
})
</script>

<template>
  <section class="resumo">
    <p class="texto-resumo">
      {{ concluidas }} de {{ total }} tarefas concluídas ({{ percentual }}%)
    </p>
    <div class="trilha">
      <div class="barra" :style="{ width: percentual + '%' }"></div>
    </div>
  </section>
</template>

<style scoped>
.resumo {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.texto-resumo {
  margin: 0;
  font-size: 0.95rem;
  color: #334155;
  font-weight: 500;
}
.trilha {
  width: 100%;
  height: 10px;
  background: #cbd5e1;
  border-radius: 999px;
  overflow: hidden;
}
.barra {
  height: 100%;
  background: #22c55e;
  transition: width 0.25s ease;
}
</style>
