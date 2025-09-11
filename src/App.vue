<script setup>
  import { reactive } from 'vue';
  import Cabecalho from './components/Cabecalho.vue';
  import Formulario from './components/Formulario.vue';
  import ListaDeTarefas from './components/ListaDeTarefas.vue';

  const estado = reactive({
    filtro: 'Todas',
    tarefaTenp: '',
    tarefas: [
      {
        titulo: 'Estudar ES6',
        finalizada: false,
      },
      {
        titulo: 'Estudar SASS',
        finalizada: false,
      },
      {
        titulo: 'Ir para academia',
        finalizada: true,
      }
    ]
  });
  const getTarefasPendentes = () => {
    return estado.tarefas.filter(tarefa => !tarefa.finalizada)
  };

  const getTarefasFinalizada = () => {
    return estado.tarefas.filter(tarefa => tarefa.finalizada)
  }

  const getTarefasFiltradas = () => {
    const {filtro} = estado;

    switch (filtro) {
      case 'pendentes':
       return getTarefasPendentes();
      case 'finalizadas':
       return getTarefasFinalizada();
      default:
        return estado.tarefas
    }
  }

  const cadastrarTarefas = () => {
    const tarefaNova = {
      titulo: estado.tarefaTenp,
      finalizada: false,
    }
    estado.tarefas.push(tarefaNova)
    estado.tarefaTenp = '';
  }
</script>

<template>
  <div class="container">
    <Cabecalho :tarefas-pendentes="getTarefasPendentes().length"/>
    <Formulario :trocar-filtro="e => estado.filtro = e.target.value" :tarefa-tenp="estado.tarefaTenp" :edita-tarefa-tenp="e => estado.tarefaTenp = e.target.value" :cadastar-tarefas="cadastrarTarefas"/>
    <ListaDeTarefas :tarefas="getTarefasFiltradas()"/>
  </div>
</template>
