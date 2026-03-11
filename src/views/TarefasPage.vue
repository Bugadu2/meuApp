<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>📋 Minhas Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <div class="container">
        <div class="input-group">
          <input 
            v-model="novaTarefa" 
            @keyup.enter="adicionarTarefa"
            type="text" 
            placeholder="Adicione uma nova tarefa..."
            class="input-tarefa"
          />
          <button @click="adicionarTarefa" class="btn-adicionar">➕</button>
          
          
          <button onclick="window.location.href='/'" class="back-button">Voltar para Página Inicial</button>

        </div>

        <div v-if="tarefas.length === 0" class="vazio">
          <p>Nenhuma tarefa por enquanto! 🎉</p>
        </div>

        <div v-else class="lista-tarefas">
          <div 
            v-for="(tarefa, index) in tarefas" 
            :key="index"
            class="tarefa-item"
            :class="{ concluida: tarefa.concluida }"
          >
            <input 
              type="checkbox" 
              v-model="tarefa.concluida"
              class="checkbox"
            />
            <span class="texto-tarefa">{{ tarefa.texto }}</span>
            <button @click="removerTarefa(index)" class="btn-remover">🗑️</button>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang='ts'>
import { ref } from 'vue'
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue'

interface Tarefa {
  texto: string
  concluida: boolean
}

const novaTarefa = ref('')
const tarefas = ref<Tarefa[]>([])

const adicionarTarefa = () => {
  if (novaTarefa.value.trim()) {
    tarefas.value.push({
      texto: novaTarefa.value,
      concluida: false
    })
    novaTarefa.value = ''
  }
}

const removerTarefa = (index: number) => {
  tarefas.value.splice(index, 1)
}
</script>

<style scoped>
.container {
  padding: 20px;
  max-width: 600px;
  margin: 0 auto;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.input-tarefa {
  flex: 1;
  padding: 12px 16px;
  border: 2px solid #ff6b6b;
  border-radius: 10px;
  font-size: 16px;
  font-family: inherit;
  transition: all 0.3s ease;
}

.input-tarefa:focus {
  outline: none;
  border-color: #ff8e53;
  box-shadow: 0 0 10px rgba(255, 107, 107, 0.3);
}

.btn-adicionar {
  padding: 12px 20px;
  background: linear-gradient(135deg, #ff6b6b 0%, #ff8e53 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 700;
}

.btn-adicionar:hover {
  transform: scale(1.1);
  box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
}

.lista-tarefas {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.tarefa-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  background: linear-gradient(135deg, rgba(255, 107, 107, 0.1) 0%, rgba(255, 165, 0, 0.1) 100%);
  border-radius: 12px;
  border-left: 4px solid #ff6b6b;
  transition: all 0.3s ease;
}

.tarefa-item:hover {
  box-shadow: 0 4px 12px rgba(255, 107, 107, 0.2);
}

.tarefa-item.concluida {
  opacity: 0.6;
  border-left-color: #4caf50;
}

.checkbox {
  width: 20px;
  height: 20px;
  cursor: pointer;
  accent-color: #ff6b6b;
}

.texto-tarefa {
  flex: 1;
  font-size: 16px;
  color: #333;
}

.tarefa-item.concluida .texto-tarefa {
  text-decoration: line-through;
  color: #999;
}

.btn-remover {
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.2s ease;
  padding: 4px;
}

.btn-remover:hover {
  transform: scale(1.3);
}

.vazio {
  text-align: center;
  padding: 40px 20px;
  color: #999;
  font-size: 18px;
}
.back-button {
    background-color: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
    border-radius: 5px;
    transition: background-color 0.3s;
}

.back-button:hover {
    background-color: #0056b3;
}
</style>

