<script setup>
const filtro = defineModel('filtro', { default: 'todas' })
const busca = defineModel('busca', { default: '' })

const opcoes = [
  { id: 'todas', label: 'Todas' },
  { id: 'pendentes', label: 'Pendentes' },
  { id: 'concluidas', label: 'Concluídas' }
]
</script>

<template>
  <div class="barra-filtros">
    <div class="botoes">
      <button
        v-for="op in opcoes"
        :key="op.id"
        type="button"
        class="btn-filtro"
        :class="{ ativo: filtro === op.id }"
        @click="filtro = op.id"
      >
        {{ op.label }}
      </button>
    </div>

    <input
      v-model="busca"
      type="text"
      class="campo-busca"
      placeholder="Buscar pelo título..."
    />
  </div>
</template>

<style scoped>
.barra-filtros {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
}
.botoes {
  display: flex;
  gap: 8px;
}
.btn-filtro {
  padding: 8px 16px;
  border-radius: 999px;
  border: 1px solid #cbd5e1;
  background: #ffffff;
  color: #334155;
  font-weight: 500;
  cursor: pointer;
}
.btn-filtro.ativo {
  background: #1e293b;
  color: #ffffff;
  border-color: #1e293b;
}
.campo-busca {
  flex: 1;
  min-width: 200px;
  padding: 8px 14px;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
  font-size: 0.95rem;
}
</style>
