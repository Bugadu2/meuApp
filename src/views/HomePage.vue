<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>🍕 Davi Gulosão</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">✨ Bem-vindo!</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
        <div class="emoji">🤤</div>
        <strong>Davi Gulosão Premium</strong>
        <p>Descubra as melhores receitas, dicas culinários e recomendações incríveis</p>
        <div class="botoes">
          <a target="_blank" rel="noopener noreferrer" href="https://ionicframework.com/docs/components">🍽️ Explorar Receitas</a>
          <button @click="router.push('/tarefas')" class="btn-tarefas">📋 Minhas Tarefas</button>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router';
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue';

const router = useRouter();
</script>

<style scoped>
#container {
  text-align: center;
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  padding: 40px 20px;
  animation: slideIn 0.6s ease-out;
  background: linear-gradient(135deg, rgba(255, 107, 107, 0.1) 0%, rgba(255, 165, 0, 0.1) 100%);
  border-radius: 20px;
  max-width: 90%;
  margin: 0 auto;
  box-shadow: 0 8px 32px rgba(255, 107, 107, 0.15);
  border: 2px solid rgba(255, 165, 0, 0.2);
}

.emoji {
  font-size: 80px;
  margin-bottom: 20px;
  animation: bounce 2s infinite;
}

#container strong {
  display: block;
  font-size: 32px;
  font-weight: 800;
  line-height: 38px;
  margin-bottom: 12px;
  background: linear-gradient(135deg, #ff6b6b 0%, #ff8e53 50%, #ffc837 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.5px;
  text-shadow: 0 2px 10px rgba(255, 107, 107, 0.1);
}

#container p {
  font-size: 16px;
  line-height: 26px;
  color: #555;
  margin: 0 0 28px 0;
  font-weight: 500;
  letter-spacing: 0.3px;
}

.botoes {
  display: flex;
  gap: 12px;
  justify-content: center;
  flex-wrap: wrap;
}

#container a,
.btn-tarefas {
  display: inline-block;
  padding: 14px 32px;
  background: linear-gradient(135deg, #ff6b6b 0%, #ff8e53 100%);
  color: white;
  text-decoration: none;
  border: none;
  border-radius: 12px;
  font-weight: 700;
  font-size: 16px;
  transition: all 0.3s ease;
  box-shadow: 0 6px 20px rgba(255, 107, 107, 0.4);
  letter-spacing: 0.5px;
  cursor: pointer;
  font-family: inherit;
}

#container a:hover,
.btn-tarefas:hover {
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 10px 30px rgba(255, 107, 107, 0.6);
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(-50%);
  }
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}
</style>
