<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Teste Trabalho - Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">

      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">✨ Bem-vindo!</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
        <div class="emoji">📋</div>

        <strong>Coloque suas tarefas</strong>
        <p>Coloque suas tarefas do dia a dia</p>

        <ion-button expand="block" router-link="/tarefas">
          <ion-icon :icon="listOutline" slot="start"></ion-icon>
          Minhas Tarefas
        </ion-button>

      </div>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonButton,
  IonIcon
} from '@ionic/vue';

import { listOutline } from 'ionicons/icons'
</script>