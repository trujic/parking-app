<template>
  <div class="ar-container">
    <!-- Camera feed -->
    <video ref="video" autoplay playsinline class="camera"></video>

    <!-- Floating AR sign -->
    <div ref="sign" class="ar-sign">
      Zone: {{ zone.name }}<br />
      Max: {{ zone.maxDuration }} min<br />
      Tariff: {{ zone.tariff }} RSD
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, reactive } from "vue";

const video = ref(null);
const sign = ref(null);

// Example zone info, replace with dynamic data later
const zone = reactive({
  name: "Green",
  maxDuration: 120,
  tariff: 60,
});

onMounted(async () => {
  // --- Camera setup ---
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: "environment" },
    });
    video.value.srcObject = stream;
  } catch (err) {
    console.error("Camera error:", err);
  }

  // --- Device orientation for AR feel ---
  window.addEventListener("deviceorientation", (event) => {
    const alpha = event.alpha || 0; // compass rotation
    // Rotate sign slightly for realism
    sign.value.style.transform = `translateX(-50%) rotateY(${alpha}deg)`;
  });

  // --- GPS (optional, to load correct zone dynamically) ---
  if (navigator.geolocation) {
    navigator.geolocation.watchPosition(
      (pos) => {
        const lat = pos.coords.latitude;
        const lng = pos.coords.longitude;
        // TODO: use lat/lng to fetch correct zone
        console.log("Current GPS:", lat, lng);
      },
      (err) => console.error("GPS error:", err),
      { enableHighAccuracy: true }
    );
  }
});
</script>

<style scoped>
.ar-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.camera {
  position: absolute;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Floating AR sign */
.ar-sign {
  position: absolute;
  bottom: 25%;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(0, 128, 0, 0.8);
  color: white;
  font-weight: bold;
  padding: 12px 20px;
  border-radius: 8px;
  text-align: center;
  font-size: 1.1rem;
  pointer-events: none; /* don’t block touch events */
}
</style>
