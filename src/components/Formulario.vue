<script setup>
  const props = defineProps(['cadastarTarefas', 'tarefaTenp', 'trocarFiltro', 'editaTarefaTenp'])
</script>

<template>
    <form @submit.prevent="props.cadastrarTarefas">
      <div class="row">
        <div class="col">
          <input :value="props.tarefaTenp" @change="e => props.editaTarefaTenp = e.target.value" type="text" required placeholder="Digite aqui a descrição da tarefa" class="form-control">
        </div>
        <div class="col-md-1">
          <button type="submit" class="btn btn-primary">Cadastrar</button>
        </div>
        <div class="col-md-2">
          <select class="form-control" @change="props.trocarFiltro">
            <option value="todas">Todas tarefas</option>
            <option value="pendentes">Pendentes</option>
            <option value="finalizadas">Finalizadas</option>
          </select>
        </div>
      </div>
    </form>
</template>