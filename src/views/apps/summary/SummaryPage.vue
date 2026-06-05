<template>
  <div class="max-w-6xl mx-auto mb-20">
    <pond-card />
    <busy-modal :card="busyCard" />
  </div>
</template>

<script>
import BusyModal from "@/@leecom/components/busy-modal/BusyModal.vue";
import SummaryStoreModule from "./SummaryStoreModule";
import store from "@/store";
import { ref, onUnmounted, computed } from "@vue/composition-api";
import PondCard from "./PondCard.vue";

export default {
  components: {
    PondCard,
    BusyModal,
  },
  setup() {
    const MODULE_NAME = "summaryModule";
    if (!store.hasModule(MODULE_NAME)) {
      store.registerModule(MODULE_NAME, SummaryStoreModule);
    }
    onUnmounted(() => {
      if (store.hasModule(MODULE_NAME)) store.unregisterModule(MODULE_NAME);
    });
    const busyCard = computed(() => store.state[MODULE_NAME].busyCard);
    return { busyCard };
  },
};
</script>