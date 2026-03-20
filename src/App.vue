<script setup>
import { ref, computed } from 'vue';

const novaDesc = ref('');
let posicao = ref(-1);
let filtro = ref('');
let tarefas = ref([
  { id: 1, desc: 'Estudar Vue', status: 'pendente' },
  { id: 2, desc: 'Fazer trabalho de portugues', status: 'pendente' },
  { id: 3, desc: 'prova de fisica', status: 'concluida' }
])

let pendentes = computed(() => {
  return tarefas.value.filter(item => item.status.includes('pendente')).length;
})
let concluidas = computed(() => {
  return tarefas.value.filter(item => item.status.includes('concluida')).length;
})

let tarefasFiltradas = computed(() => {
  if (filtro.value.trim().length > 0) {
    return tarefas.value.filter(item => item.desc.toLowerCase().includes(filtro.value.toLowerCase()));
  } else {
    return tarefas.value;
  }
})

function novatarefa() {
  if (novaDesc.value.length >= 5) {
    if (posicao.value == -1) {
      let maiorNumero = Math.max(...tarefas.value.map(item => item.id));
      tarefas.value.push({ id: maiorNumero + 1, desc: novaDesc.value, status: 'pendente' });
      novaDesc.value = '';
    } else {
      tarefas.value[posicao.value].desc = novaDesc.value;
      novaDesc.value = '';
      posicao.value = -1;
    }

  }
} 

function concluida(id) {
  let posicao = tarefas.value.findIndex(item => item.id === id);
  if (tarefas.value[posicao].status === 'concluida') {
    tarefas.value[posicao].status = 'pendente';
  } else {
    tarefas.value[posicao].status = 'concluida';
  }
}

function deletar(id) {
  let posicao = tarefas.value.findIndex(item => item.id === id);
  tarefas.value.splice(posicao, 1);
}

function editar(id) {
  let position = tarefas.value.findIndex(item => item.id === id);
  posicao.value = position;
  novaDesc.value = tarefas.value[position].desc
}

</script>

<template>
  <div class="container">
    <h1>Tarefas</h1>
    <div class="botao">
      <input type="text" v-model="novaDesc" placeholder="Insira uma nova tarefa" @keyup.enter="novatarefa">
      <button v-on:click="novatarefa" :disabled="novaDesc.length < 5"><span v-show="posicao === -1">Inserir</span><span
          v-show="posicao != -1">Editar</span></button>
    </div>
    <ul>
      <li v-for="item in tarefasFiltradas" :key="item.id">
        <span v-on:click="concluida(item.id)" :class="{ concluida: item.status === 'concluida' }">{{ item.desc
          }}</span>
        <a v-on:click="deletar(item.id)">Deletar</a>
        <a v-on:click="editar(item.id)">Editar</a>
      </li>
    </ul>
    <input type="text" placeholder="Filtrar tarefa" v-model="filtro">
    <button v-on:click="tarefas.sort((a, b) => a.desc.localeCompare(b.desc, 'pt-BR'))">Ordenar</button>
    <div class="contagem">
      <p>Pendentes: {{ pendentes }}</p>
      <p>Concluidas: {{ concluidas }}</p>
    </div>
  </div>
</template>

<style scoped>
.container ul li {
  cursor: pointer;
}

.concluida {
  text-decoration: line-through;
}
 template .container h1 {
  
}
</style>