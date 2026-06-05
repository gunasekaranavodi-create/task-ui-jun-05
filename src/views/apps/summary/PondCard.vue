<template>
  <div class="w-full p-1">
    <div class="overflow-x-auto">
      <h2 class="text-center font-bold text-lg uppercase mb-2">
        STATUS OF EFFLUENT PONDS AND UNLOADING TRACTORS
      </h2>
      <div class="flex justify-end mb-1">
        <span class="cursor-pointer text-sm" @click="expanded = !expanded">
          More {{ expanded ? '∧' : '∨' }}
        </span>
      </div>
      <h3 class="text-center mb-2">{{ currentTime }}</h3>

      <div v-if="loading" class="text-center">Loading...</div>
      <div v-else-if="error" class="text-center text-red-500">{{ error }}</div>

      <div class="grid md:grid-cols-3 grid-cols-1">
        <div
          class="flex justify-center"
          v-for="pond in ponds"
          :key="pond.deviceKey"
        >
          <div
            class="bg-white shadow rounded-lg mb-2 text-xl text-dark font-bold border-3 device-card p-1 cursor-pointer"
          >
            <h3 class="text-center mb-0 text-base">{{ pond.location }}</h3>
            <div class="flex flex-row justify-between items-center mt-1">
              <img
                class="pond-icon"
                :src="require('@/assets/images/diagrams/fuel-tank.svg')"
              />
              <div class="flex flex-col justify-center items-center">
                <div class="text-sm">Fill Percentage</div>
                <div class="text-sm text-center">
                  {{ pond.fillPercentage ? pond.fillPercentage : '--' }}
                </div>
              </div>
            </div>
            <div class="flex flex-row justify-between items-center mt-1">
              <div class="flex flex-col justify-center items-center">
                <img class="w-8" :src="appIcons['battery-' + pond.batteryStatus]" />
                <p class="mb-0 text-sm">{{ pond.battery ? pond.battery : '--' }}</p>
              </div>
              <div class="flex flex-col justify-center items-center">
                <img class="w-8" :src="appIcons['wifi-' + pond.communicationStatus]" />
                <p class="mb-0 text-sm">{{ pond.time ? pond.time : '--' }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import appIcons from "@/@leecom/app-icons";
import axios from "axios";

export default {
  data() {
    return {
      ponds: [],
      appIcons,
      currentTime: "loading...",
      loading: true,
      error: null,
      expanded: false,
    };
  },
  methods: {
    async fetchPondData() {
      try {
        const response = await axios.get(
          "https://www.waternet.lk/apps/watawala/api/summary/pond-status"
        );
        this.ponds = response.data.results;
        this.loading = false;
      } catch (err) {
        this.error = "Failed to load pond data.";
        this.loading = false;
        console.error(err);
      }
    },
    updateTime() {
      this.currentTime = this.$moment().format("HH:mm:ss  DD MMMM YYYY");
    },
  },
  created() {
    this.fetchPondData();
    this.updateTime();
    setInterval(() => {
      this.updateTime();
    }, 1000);
  },
};
</script>

<style scoped>
.device-card {
  border-color: #000000;
  max-width: 300px;
  width: 100%;
}
.pond-icon {
  max-height: 78px;
  max-width: 78px;
}
</style>