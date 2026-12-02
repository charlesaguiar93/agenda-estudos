<script setup>
import { ref, computed, watch } from 'vue'
import TarefaForm from './components/TarefaForm.vue'
import TarefaItem from './components/TarefaItem.vue'
import ResumoProgresso from './components/ResumoProgresso.vue'
import FiltroTarefas from './components/FiltroTarefas.vue'

const disciplinas = ['Lógica', 'Banco de Dados', 'Frontend', 'Inglês']

const tarefas = ref(JSON.parse(localStorage.getItem('agenda-estudos')) || [])
const filtro = ref('todas')
const busca = ref('')

watch(
  tarefas,
  (novas) => {
    localStorage.setItem('agenda-estudos', JSON.stringify(novas))
  },
  { deep: true }
)

function adicionar(nova) {
  tarefas.value.push({
    id: Date.now(),
    titulo: nova.titulo,
    disciplina: nova.disciplina,
    data: nova.data,
    prioridade: nova.prioridade,
    concluida: false
  })
}

function alternar(id) {
  const item = tarefas.value.find((t) => t.id === id)
  if (item) {
    item.concluida = !item.concluida
  }
}

function remover(id) {
  tarefas.value = tarefas.value.filter((t) => t.id !== id)
}

function removerConcluidas() {
  tarefas.value = tarefas.value.filter((t) => !t.concluida)
}

const totalConcluidas = computed(() => {
  return tarefas.value.filter((t) => t.concluida).length
})

const tarefasVisiveis = computed(() => {
  const termo = busca.value.trim().toLowerCase()

  return tarefas.value
    .filter((t) => {
      if (filtro.value === 'pendentes') return !t.concluida
      if (filtro.value === 'concluidas') return t.concluida
      return true
    })
    .filter((t) => t.titulo.toLowerCase().includes(termo))
    .sort((a, b) => a.data.localeCompare(b.data))
})
</script>

<template>
  <main class="container">
    <h1>📚 Agenda de Estudos</h1>

    <TarefaForm :disciplinas="disciplinas" @adicionar="adicionar" />

    <ResumoProgresso
      :total="tarefas.length"
      :concluidas="totalConcluidas"
    />

    <FiltroTarefas v-model:filtro="filtro" v-model:busca="busca" />

    <p v-if="tarefas.length === 0" class="aviso-lista">
      Nenhuma tarefa cadastrada.
    </p>

    <p v-else-if="tarefasVisiveis.length === 0" class="aviso-lista">
      Nenhuma tarefa encontrada com esse filtro.
    </p>

    <ul v-else class="lista-tarefas">
      <TarefaItem
        v-for="t in tarefasVisiveis"
        :key="t.id"
        :tarefa="t"
        @alternar="alternar"
        @remover="remover"
      />
    </ul>

    <button
      v-if="totalConcluidas > 0"
      type="button"
      class="btn-limpar"
      @click="removerConcluidas"
    >
      Remover concluídas ({{ totalConcluidas }})
    </button>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
  background: #f1f5f9;
  color: #1e293b;
}
.container {
  max-width: 720px;
  margin: 32px auto;
  padding: 0 16px;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
h1 {
  margin: 0;
  font-size: 1.8rem;
  color: #1e293b;
  text-align: left;
}

.lista-tarefas {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.aviso-lista {
  text-align: center;
  color: #64748b;
  background: #ffffff;
  padding: 20px;
  border-radius: 10px;
  margin: 0;
}
.btn-limpar {
  align-self: flex-start;
  background: #dc2626;
  color: #ffffff;
  border: none;
  padding: 10px 18px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}
.btn-limpar:hover {
  background: #b91c1c;
}
</style>
