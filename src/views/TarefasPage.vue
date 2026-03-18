<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>📋 Minhas Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">

      <!-- CARD FORMULÁRIO -->
      <ion-card>
        <ion-card-header>
          <ion-card-title>Nova Tarefa</ion-card-title>
        </ion-card-header>

        <ion-card-content>

          <ion-item>
            <ion-input 
              v-model="novaTarefa"
              label="Nome da tarefa"
              label-placement="floating"
              :clear-input="true"
              placeholder="Ex: Estudar Vue.js"
              :error-text="erroTarefa"
              :class="{'ion-invalid ion-touched': erroTarefa}"
              @keyup.enter="adicionarTarefa"
            ></ion-input>
          </ion-item>

          <ion-button expand="block" color="primary" @click="adicionarTarefa">
            <ion-icon :icon="addOutline" slot="start"></ion-icon>
            Adicionar
          </ion-button>

        </ion-card-content>
      </ion-card>

      <!-- CARD LISTA -->
      <ion-card>
        <ion-card-header>
          <ion-card-title>
            Minhas Tarefas ({{ tarefas.length }})
          </ion-card-title>
        </ion-card-header>

        <ion-card-content>

          <p v-if="!tarefas.length" class="ion-text-center ion-padding">
            Nenhuma tarefa cadastrada.
          </p>

          <ion-list v-else>
            <ion-item 
              v-for="(tarefa, index) in tarefas" 
              :key="index"
            >
              <ion-icon 
                slot="start" 
                :icon="checkmarkCircleOutline" 
              />

              <ion-label>
                {{ tarefa }}
              </ion-label>

              <ion-button 
                slot="end"
                fill="clear" 
                color="danger" 
                @click="removerTarefa(index)"
              >
                <ion-icon :icon="trashOutline"></ion-icon>
              </ion-button>
            </ion-item>
          </ion-list>

        </ion-card-content>
      </ion-card>

      <ion-button expand="block" fill="outline" router-link="/">
        Voltar para Página Inicial
      </ion-button>

    </ion-content>
  </ion-page>
</template>

<script setup lang='ts'>
import { ref, computed } from 'vue'

import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonItem,
  IonInput,
  IonButton,
  IonList,
  IonLabel,
  IonIcon,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent
} from '@ionic/vue'

import { addOutline, trashOutline, checkmarkCircleOutline } from 'ionicons/icons'


const novaTarefa = ref('')
const tarefas = ref<string[]>([])

// ✅ VALIDAÇÃO
const erroTarefa = computed(() => 
  !novaTarefa.value.trim() ? "Campo obrigatório" : ""
)

const adicionarTarefa = () => {
  if (novaTarefa.value.trim()) {
    tarefas.value.push(novaTarefa.value)
    novaTarefa.value = ''
  }
}

const removerTarefa = (index: number) => {
  tarefas.value.splice(index, 1)
}
</script>

<style scoped>
.concluida {
  text-decoration: line-through;
  opacity: 0.6;
}
</style>

<style scoped>
</style>