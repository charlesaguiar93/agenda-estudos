<script setup>
import { ref } from 'vue'

const props = defineProps({
  disciplinas: { type: Array, required: true }
})

const emit = defineEmits(['adicionar'])

const titulo = ref('')
const disciplina = ref(props.disciplinas[0] || 'Lógica')
const data = ref('')
const prioridade = ref('media')
const erro = ref('')

function enviar() {
  if (titulo.value.trim().length < 3) {
    erro.value = 'O título precisa ter pelo menos 3 letras.'
    return
  }
  if (!data.value) {
    erro.value = 'Informe a data de entrega.'
    return
  }

  erro.value = ''
  emit('adicionar', {
    titulo: titulo.value.trim(),
    disciplina: disciplina.value,
    data: data.value,
    prioridade: prioridade.value
  })

  titulo.value = ''
  disciplina.value = props.disciplinas[0] || 'Lógica'
  data.value = ''
  prioridade.value = 'media'
}
</script>

<template>
  <form class="card-form" @submit.prevent="enviar">
    <input
      v-model="titulo"
      type="text"
      class="campo-texto"
      placeholder="O que você precisa estudar?"
    />

    <div class="linha-controles">
      <select v-model="disciplina" class="campo-select">
        <option v-for="d in disciplinas" :key="d" :value="d">{{ d }}</option>
      </select>

      <input v-model="data" type="date" class="campo-data" />

      <div class="grupo-radio">
        <label><input v-model="prioridade" type="radio" value="baixa" /> Baixa</label>
        <label><input v-model="prioridade" type="radio" value="media" /> Média</label>
        <label><input v-model="prioridade" type="radio" value="alta" /> Alta</label>
      </div>
    </div>

    <p v-if="erro" class="mensagem-erro">{{ erro }}</p>

    <button type="submit" class="btn-adicionar">Adicionar</button>
  </form>
</template>

<style scoped>
.card-form {
  background: #ffffff;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.campo-texto, .campo-select, .campo-data {
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 0.95rem;
}
.linha-controles {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
}
.grupo-radio {
  display: flex;
  gap: 12px;
  font-size: 0.9rem;
}
.grupo-radio label {
  display: flex;
  align-items: center;
  gap: 4px;
  cursor: pointer;
}
.mensagem-erro {
  color: #dc2626;
  font-size: 0.88rem;
  font-weight: 600;
  margin: 0;
}
.btn-adicionar {
  align-self: flex-start;
  background: #1d8cf8;
  color: #fff;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}
.btn-adicionar:hover {
  background: #0f7ae5;
}
</style>
