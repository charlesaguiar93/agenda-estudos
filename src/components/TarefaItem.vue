<script setup>
import { computed } from 'vue'

const props = defineProps({
  tarefa: { type: Object, required: true }
})

const emit = defineEmits(['alternar', 'remover'])

function hojeLocal() {
  const agora = new Date()
  const ano = agora.getFullYear()
  const mes = String(agora.getMonth() + 1).padStart(2, '0')
  const dia = String(agora.getDate()).padStart(2, '0')
  return `${ano}-${mes}-${dia}`
}

const atrasada = computed(() => {
  return !props.tarefa.concluida && props.tarefa.data < hojeLocal()
})

const dataFormatada = computed(() => {
  const [ano, mes, dia] = props.tarefa.data.split('-')
  return `${dia}/${mes}/${ano}`
})
</script>

<template>
  <li
    class="item-tarefa"
    :class="{
      concluida: tarefa.concluida,
      atrasada: atrasada,
      alta: tarefa.prioridade === 'alta',
      media: tarefa.prioridade === 'media'
    }"
  >
    <div class="lado-esquerdo">
      <input
        type="checkbox"
        :checked="tarefa.concluida"
        @change="emit('alternar', tarefa.id)"
      />
      <div>
        <strong class="titulo">{{ tarefa.titulo }}</strong>
        <p class="detalhes">
          {{ tarefa.disciplina }} · entrega {{ dataFormatada }}
          <span v-if="atrasada" class="tag-atrasada">· ATRASADA</span>
        </p>
      </div>
    </div>

    <button
      type="button"
      class="btn-remover"
      title="Remover tarefa"
      @click="emit('remover', tarefa.id)"
    >
      ✕
    </button>
  </li>
</template>

<style scoped>
.item-tarefa {
  background: #ffffff;
  border-radius: 10px;
  padding: 14px 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-left: 5px solid #94a3b8;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.05);
}
.item-tarefa.media {
  border-left-color: #eab308;
}
.item-tarefa.alta,
.item-tarefa.atrasada {
  border-left-color: #ef4444;
}
.lado-esquerdo {
  display: flex;
  align-items: center;
  gap: 12px;
}
.lado-esquerdo input[type='checkbox'] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}
.titulo {
  font-size: 1rem;
  color: #1e293b;
}
.detalhes {
  margin: 3px 0 0;
  font-size: 0.85rem;
  color: #64748b;
}
.tag-atrasada {
  color: #dc2626;
  font-weight: 700;
}
.item-tarefa.concluida .titulo,
.item-tarefa.concluida .detalhes {
  text-decoration: line-through;
  color: #94a3b8;
}
.btn-remover {
  background: transparent;
  border: none;
  color: #94a3b8;
  font-size: 1.1rem;
  cursor: pointer;
  padding: 4px 8px;
}
.btn-remover:hover {
  color: #dc2626;
}
</style>
