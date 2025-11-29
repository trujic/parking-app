<template>
  <div class="app">
    <h2>AR Parking MVP – Camera + GPS Test</h2>

    <div class="video-wrapper">
      <video ref="video" autoplay playsinline></video>
    </div>

    <div class="info">
      <p><strong>Lat:</strong> {{ lat }}</p>
      <p><strong>Lng:</strong> {{ lng }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const video = ref(null);
const lat = ref(null);
const lng = ref(null);

// Request camera
async function initCamera() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: "environment" },
    });
    video.value.srcObject = stream;
  } catch (e) {
    console.error("Camera error:", e);
  }
}

// Request GPS
function initGPS() {
  if (!navigator.geolocation) return;

  navigator.geolocation.watchPosition(
    (pos) => {
      lat.value = pos.coords.latitude;
      lng.value = pos.coords.longitude;
    },
    (err) => console.error("GPS error:", err),
    { enableHighAccuracy: true }
  );
}

onMounted(() => {
  initCamera();
  initGPS();
});
</script>

<style scoped>
.app {
  padding: 20px;
  font-family: sans-serif;
}

.video-wrapper {
  width: 100%;
  max-width: 350px;
  margin: 20px auto;
  border-radius: 10px;
  overflow: hidden;
  background: #000;
}

video {
  width: 100%;
  display: block;
}

.info {
  margin-top: 15px;
}
</style>
