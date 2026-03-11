<template>
  <div class="box has-background-dark-soft p-5 shadow-smooth">
    <h2 class="title is-5 has-text-white mb-4">Monitor de Presença RCC</h2>
    
    <div class="level is-mobile mb-5">
      <div class="level-left">
        <div class="avatar-mini mr-3">
          <img :src="avatarUrl" alt="Avatar">
        </div>
        <div>
          <p class="is-size-7 has-text-grey-light">MONITORANDO:</p>
          <p class="has-text-weight-bold has-text-white">{{ targetNick }}</p>
        </div>
      </div>
      <div class="level-right">
        <span :class="['tag', isOnline ? 'is-success' : 'is-danger']">
          {{ isOnline ? 'ONLINE' : 'OFFLINE' }}
        </span>
      </div>
    </div>

    <div class="log-container">
      <div v-for="(log, index) in logs" :key="index" class="log-entry mb-2">
        <span class="has-text-grey-light is-size-7">[{{ log.time }}]</span>
        <span :class="log.type === 'entrou' ? 'has-text-success' : 'has-text-danger'" class="ml-2 is-size-6">
          <strong>{{ targetNick }}</strong> {{ log.message }}
        </span>
      </div>
      <p v-if="logs.length === 0" class="has-text-grey is-size-7 has-text-centered mt-4">
        Aguardando alterações de status...
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue';

const props = defineProps<{ targetNick: string }>();

const isOnline = ref<boolean | null>(null);
const logs = ref<{ time: string; message: string; type: 'entrou' | 'saiu' }[]>([]);
let intervalId: number | null = null;

const avatarUrl = computed(() => 
  `https://www.habbo.com.br/habbo-imaging/avatarimage?user=${props.targetNick}&direction=3&head_direction=3&gesture=sml&size=s&headonly=1`
);

const checkStatus = async () => {
  try {
    const response = await fetch(`/api-habbo?name=${props.targetNick}`);
    if (!response.ok) return;

    const data = await response.json();
    const currentTime = new Date().toLocaleTimeString();

    // Detectar mudança de OFFLINE para ONLINE
    if (data.online && isOnline.value === false) {
      logs.value.unshift({ time: currentTime, message: 'entrou no jogo', type: 'entrou' });
    } 
    // Detectar mudança de ONLINE para OFFLINE
    else if (!data.online && isOnline.value === true) {
      logs.value.unshift({ time: currentTime, message: 'saiu do jogo', type: 'saiu' });
    }

    isOnline.value = data.online;
  } catch (err) {
    console.error("Erro no monitoramento:", err);
  }
};

onMounted(() => {
  checkStatus(); // Checagem inicial
  // Verifica a cada 10 segundos (evita sobrecarga na API e no seu sistema)
  intervalId = window.setInterval(checkStatus, 10000);
});

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId);
});
</script>

<style scoped>
.has-background-dark-soft { background-color: #1a1c22 !important; border-radius: 12px; }
.log-container {
  max-height: 200px;
  overflow-y: auto;
  background: #0d0e12;
  padding: 15px;
  border-radius: 8px;
  border: 1px solid #2a2d35;
}
.avatar-mini {
  width: 40px;
  height: 40px;
  background: #2a2d35;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.log-entry {
  border-bottom: 1px solid #1a1c22;
  padding-bottom: 5px;
}
</style>