<script setup lang="ts">
import BrandMark from '../../components/BrandMark.vue';
import { ref, onMounted, computed } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../../stores/auth.store';
import api from '../../api/axios';
import { Calendar, Clock, Users, ChevronRight, AlertCircle } from 'lucide-vue-next';

interface Game {
  id?: string;
  _id?: string;
  date: string;
  time: string;
  status: 'open' | 'scheduled' | 'closed' | 'cancelled' | 'finished';
  currentPlayers: number;
}

const statusLabels: Record<string, string> = { open: 'Aberto', scheduled: 'Agendado', closed: 'Fechado' };

const games = ref<Game[]>([]);
const loading = ref(true);
const error = ref('');
const router = useRouter();
const authStore = useAuthStore();

const fetchGames = async () => {
  loading.value = true;
  try {
    const response = await api.get('/games');
    // API returns { success: true, data: [...] }
    const gamesData = response.data.data || response.data;
    // Jogos que ainda podem ter times montados
    games.value = gamesData.filter((g: Game) => 
      ['open', 'scheduled', 'closed'].includes(g.status)
    );
  } catch (err: any) {
    error.value = 'Erro ao buscar jogos. Tente novamente mais tarde.';
    console.error(err);
  } finally {
    loading.value = false;
  }
};

const goToBuilder = (game: Game) => {
  const gameId = game.id || game._id;
  if (!gameId) {
    console.error('Game ID not found:', game);
    return;
  }
  const workspaceId = authStore.currentWorkspaceId;
  router.push({ name: 'admin-team-builder', params: { workspaceId, id: gameId } });
};

// Format date to e.g., "Sábado, 20 de Outubro"
const formatDate = (dateString: string) => {
  const date = new Date(dateString);
  const formatter = new Intl.DateTimeFormat('pt-BR', {
    weekday: 'long',
    day: '2-digit',
    month: 'long',
  });
  const parts = formatter.formatToParts(date);
  
  let result = '';
  // Capitalize first letter of weekday and month
  for (const part of parts) {
    if (part.type === 'weekday' || part.type === 'month') {
      result += part.value.charAt(0).toUpperCase() + part.value.slice(1);
    } else {
      result += part.value;
    }
  }
  return result;
};

const sortedGames = computed(() => {
  // Sort games by date ascending
  return [...games.value].sort((a, b) => new Date(a.date).getTime() - new Date(b.date).getTime());
});

onMounted(() => {

  fetchGames();
});
</script>

<template>
  <!-- Main container with dark theme integration and smooth entry animation -->
  <div class="min-h-[calc(100vh-4rem)] bg-neutral-50 dark:bg-neutral-950 text-neutral-900 dark:text-neutral-50 p-4 md:p-8 transition-colors duration-300">
    <div class="max-w-5xl mx-auto space-y-8 animate-in mt-4">
      
      <!-- Header Section -->
      <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
        <div>
          <h1 class="text-3xl font-bold tracking-tight text-neutral-900 dark:text-white flex items-center gap-3">
            Gestão de Jogos
          </h1>
          <p class="text-neutral-500 dark:text-neutral-400 mt-2 text-sm md:text-base">
            Selecione um jogo para organizar os times e gerenciar jogadores.
          </p>
        </div>

      </div>

      <!-- Loading State -->
      <div v-if="loading" class="flex flex-col items-center justify-center py-20 bg-white/40 dark:bg-neutral-900/40 rounded-2xl border border-neutral-200/60 dark:border-neutral-800/60 backdrop-blur-sm shadow-xl">
        <BrandMark :size="64" draw="loop" class="mx-auto" />
        <p class="mt-4 text-neutral-500 dark:text-neutral-400 font-medium tracking-wide">Carregando jogos disponíveis...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="flex flex-col items-center justify-center py-16 px-4 bg-red-50/50 dark:bg-red-950/20 border border-red-200/50 dark:border-red-900/50 rounded-2xl shadow-xl backdrop-blur-sm transition-all">
        <AlertCircle class="w-12 h-12 text-red-500 mb-3 drop-shadow-[0_0_15px_rgba(239,68,68,0.5)]" />
        <h3 class="text-lg font-semibold text-red-800 dark:text-red-200">Não foi possível carregar os jogos</h3>
        <p class="text-red-600 dark:text-red-400/80 mt-1 mb-6 text-center max-w-md">{{ error }}</p>
        <button @click="fetchGames" class="px-5 py-2.5 bg-red-100 dark:bg-red-900/40 hover:bg-red-200 dark:hover:bg-red-800/60 text-red-800 dark:text-red-100 rounded-lg font-medium transition-colors border border-red-200 dark:border-red-800/50 shadow-sm hover:shadow-md cursor-pointer">
          Tentar Novamente
        </button>
      </div>

      <!-- Empty State -->
      <div v-else-if="sortedGames.length === 0" class="flex flex-col items-center justify-center py-20 bg-white/30 dark:bg-neutral-900/30 border border-neutral-200/50 dark:border-neutral-800/50 border-dashed rounded-2xl backdrop-blur-sm">
        <div class="w-16 h-16 bg-neutral-100 dark:bg-neutral-800/50 rounded-full flex items-center justify-center mb-4 shadow-inner">
          <Calendar class="w-8 h-8 text-neutral-400 dark:text-neutral-500" />
        </div>
        <h3 class="text-lg font-medium text-neutral-700 dark:text-neutral-300">Nenhum Jogo Ativo</h3>
        <p class="text-neutral-500 mt-1 max-w-sm text-center text-sm md:text-base">
          Não existem jogos abertos ou agendados no momento.
        </p>
      </div>

      <!-- Jogos: o próximo em destaque, os demais em lista -->
      <div v-else class="space-y-4">
        <button
          v-for="(game, index) in sortedGames"
          :key="game.id || game._id"
          type="button"
          @click="goToBuilder(game)"
          class="ticket"
          :class="{ 'ticket-main': index === 0 }"
        >
          <span class="ticket-date">
            <span class="ticket-day">{{ new Date(game.date).getDate() }}</span>
            <span class="ticket-month">{{ new Date(game.date).toLocaleDateString('pt-BR', { month: 'short' }).replace('.', '') }}</span>
          </span>

          <span class="ticket-info">
            <span class="ticket-tag">{{ index === 0 ? 'Próximo jogo · ' : '' }}{{ statusLabels[game.status] }}</span>
            <span class="ticket-title">{{ formatDate(game.date).split(',')[0] }}</span>
            <span class="ticket-meta">
              <span><Clock class="w-4 h-4" aria-hidden="true" /> {{ game.time }}</span>
              <span><Users class="w-4 h-4" aria-hidden="true" /> {{ game.currentPlayers }} inscritos</span>
            </span>
          </span>

          <span class="ticket-cta">Montar times <ChevronRight class="w-5 h-5" aria-hidden="true" /></span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Custom animations that align with ui-ux-pro-max and frontend-ui-dark-ts */
.animate-in {
  animation: fadeIn 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards, slideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { transform: translateY(12px); }
  to { transform: translateY(0); }
}

.ticket { --preto: #0a0a0a; --verde: #00c853; --sombra: #00552a; display: flex; flex-wrap: wrap; align-items: stretch; width: 100%; text-align: left; cursor: pointer;
  background: #f5f7fa; color: var(--preto); border: 2px solid var(--preto); box-shadow: 6px 6px 0 var(--sombra); transition: transform .12s, box-shadow .12s; }
.ticket:hover { transform: translate(-2px, -2px); box-shadow: 9px 9px 0 var(--sombra); }
.ticket:active { transform: translate(4px, 4px); box-shadow: 2px 2px 0 var(--sombra); }
.ticket-date { display: flex; flex-direction: column; align-items: center; justify-content: center; min-width: 6.5rem; padding: 1rem; background: var(--preto); color: #f5f7fa; }
.ticket-day, .ticket-title, .ticket-cta { font-family: 'Barlow Condensed', sans-serif; font-weight: 900; text-transform: uppercase; line-height: 1; }
.ticket-day { font-size: 3.25rem; }
.ticket-month { color: var(--verde); font-weight: 700; text-transform: uppercase; letter-spacing: .15em; font-size: .8rem; }
.ticket-info { display: flex; flex-direction: column; justify-content: center; gap: .35rem; flex: 1; min-width: 0; padding: 1rem 1.25rem; }
.ticket-tag { font-size: .75rem; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; opacity: .75; }
.ticket-title { font-size: 2rem; }
.ticket-meta { display: flex; flex-wrap: wrap; gap: .25rem 1.25rem; font-weight: 600; }
.ticket-meta > span { display: inline-flex; align-items: center; gap: .4rem; }
.ticket-cta { display: flex; align-items: center; justify-content: center; gap: .25rem; flex: 1 0 100%; min-height: 3.25rem; padding: 0 1.75rem; background: var(--verde); border-top: 2px solid var(--preto); font-size: 1.35rem; }

/* destaque: gramado listrado, como no login */
.ticket-main { background: repeating-linear-gradient(90deg, #00c853 0 72px, #00bd4f 72px 144px); }
.ticket-main .ticket-tag { opacity: 1; }
.ticket-main .ticket-title { font-size: clamp(1.8rem, 8vw, 4rem); white-space: nowrap; }
.ticket-main .ticket-info { padding-block: 2rem; }
.ticket-main .ticket-cta { background: var(--preto); color: #f5f7fa; }

@media (max-width: 639px) { .ticket-date { min-width: 5rem; padding: .75rem; } .ticket-info { padding-inline: .9rem; } }
@media (min-width: 640px) {
  .ticket-cta { flex: 0 0 auto; border-top: 0; border-left: 2px solid var(--preto); }
}
</style>

