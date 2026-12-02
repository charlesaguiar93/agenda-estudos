# Vue 3 + Vite

This template should help get you started developing with Vue 3 in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about IDE Support for Vue in the [Vue Docs Scaling up Guide](https://vuejs.org/guide/scaling-up/tooling.html#ide-support).

# 📚 Agenda de Estudos — Vue.js 3 + Vite

Aplicação SPA desenvolvida para registro, filtragem e acompanhamento de tarefas de estudo com persistência automática em `localStorage`.

## Como Executar o Projeto
```bash
npm install
npm run dev
```

## Capturas de Tela
### 1. Lista com Prioridades e Tarefa Atrasada
![Lista de tarefas](prints/print1-lista.png)

### 2. Filtro "Concluídas" em Uso
![Filtro concluídas](prints/print2-concluidas.png)

### 3. Validação de Erro no Formulário
![Mensagem de erro](prints/print3-erro.png)

## Perguntas de Reflexão
1. **Diferença entre `ref` e `computed`:** O `ref` armazena um estado reativo alterado diretamente pelo código (como `tarefas` e `busca`), enquanto o `computed` deriva um valor automaticamente de outras fontes reativas e só recalcula quando suas dependências mudam (como `tarefasVisiveis` e `percentual`).
2. **Por que `TarefaItem` não altera a tarefa diretamente:** As `props` são somente leitura para manter o fluxo unidirecional de dados. Ao clicar no checkbox, `TarefaItem` dispara `emit('alternar', tarefa.id)`, o `App.vue` inverte `item.concluida`, o `watch` persiste no `localStorage` e os `computed` atualizam a interface.
3. **Importância da `:key` única no `v-for`:** A `:key` identifica cada nó do DOM de forma estável. Usar o índice do array faria o Vue reaproveitar estados visuais errados ao remover ou reordenar itens.
4. **Papel do `deep: true` no `watch`:** Sem `deep: true`, o `watch` detectaria apenas `push` ou `filter` no array, ignorando alterações internas em propriedades de um objeto já existente (como `concluida: true`), o que perderia a marcação ao recarregar a página.
5. **Maior dificuldade e solução:** Evitar o deslocamento de fuso horário ao comparar datas vencidas com `toISOString()`; a solução foi montar a data local com `getFullYear()`, `getMonth() + 1` e `getDate()` usando `padStart(2, '0')`.
