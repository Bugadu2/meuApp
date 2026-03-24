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
              @keyup.enter="adicionarNova"
            ></ion-input>
          </ion-item>

          <ion-button expand="block" color="primary" @click="adicionarNova">
            <ion-icon :icon="addOutline" slot="start"></ion-icon>
            Adicionar
          </ion-button>
        </ion-card-content>
      </ion-card>

      <!-- CARD BUSCA E FILTROS -->
      <ion-card>
        <ion-card-content>
          <ion-item>
            <ion-input
              v-model="busca"
              label="Buscar tarefa"
              label-placement="floating"
              placeholder="Digite para filtrar"
            ></ion-input>
          </ion-item>

          <div class="ion-margin-top">
            <ion-segment v-model="filtroAtivo" expand="block">
              <ion-segment-button value="todas">Todas</ion-segment-button>
              <ion-segment-button value="pendentes">Pendentes ({{ totalPendentes }})</ion-segment-button>
              <ion-segment-button value="feitas">Feitas</ion-segment-button>
            </ion-segment>
          </div>
        </ion-card-content>
      </ion-card>

      <!-- CARD LISTA -->
      <ion-card>
        <ion-card-header>
          <ion-card-title>
            Tarefas ({{ filtradas.length }})
          </ion-card-title>
        </ion-card-header>

        <ion-card-content>
          <p v-if="!filtradas.length" class="ion-text-center ion-padding">
            Nenhuma tarefa encontrada.
          </p>

          <div v-else>
            <CardTarefa
              v-for="tarefa in filtradas"
              :key="tarefa.id"
              :tarefa="tarefa"
              @remover="remover"
              @concluir="concluir"
            />
          </div>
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
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent,
  IonSegment,
  IonSegmentButton
} from '@ionic/vue'
import { addOutline } from 'ionicons/icons'
import { useTarefas } from '../composable/useTarefas'
import CardTarefa from '../components/CardTarefa.vue'

const {
  busca,
  filtroAtivo,
  filtradas,
  totalPendentes,
  adicionar,
  remover,
  concluir
} = useTarefas()

const novaTarefa = ref('')

// ✅ VALIDAÇÃO
const erroTarefa = computed(() =>
  !novaTarefa.value.trim() ? "Campo obrigatório" : ""
)

const adicionarNova = () => {
  if (novaTarefa.value.trim()) {
    adicionar(novaTarefa.value)
    novaTarefa.value = ''
  }
}
</script>

<style scoped>
</style>