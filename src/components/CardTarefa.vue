<script setup lang="ts">
import {
  IonCard,
  IonCardContent,
  IonItem,
  IonIcon,
  IonLabel,
  IonButton
} from '@ionic/vue'

import {
  checkmarkCircle,
  ellipseOutline,
  trashOutline
} from 'ionicons/icons'

interface Tarefa {
  id: number
  texto: string
  feita: boolean
}

const props = defineProps<{ tarefa: Tarefa }>()
const emit = defineEmits<{
  remover: [id: number]
  concluir: [id: number]
}>()

// opcional (deixa o código mais limpo)
const { tarefa } = props
</script>

<template>
  <IonCard>
    <IonCardContent>
      <IonItem lines="none">
        <IonIcon
          slot="start"
          :icon="tarefa.feita ? checkmarkCircle : ellipseOutline"
          :color="tarefa.feita ? 'success' : 'medium'"
          @click="emit('concluir', tarefa.id)"
        />

        <IonLabel :style="tarefa.feita ? 'text-decoration: line-through' : ''">
          {{ tarefa.texto }}
        </IonLabel>

        <IonButton
          slot="end"
          fill="clear"
          color="danger"
          @click="emit('remover', tarefa.id)"
        >
          <IonIcon :icon="trashOutline" />
        </IonButton>
      </IonItem>
    </IonCardContent>
  </IonCard>
</template>

<style scoped>
</style>