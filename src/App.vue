<script setup>
import { ref, onUnmounted, nextTick } from 'vue'
import confetti from 'canvas-confetti'

const scene = ref('welcome')
const progress = ref(0)
const countdown = ref(3)
const songButtonVisible = ref(false)

let progressTimer
let countdownTimer
let sceneTimer
let confettiTimers = []

const birthdayAudio = ref(null)

const cameraOpen = ref(false)
const cameraError = ref('')
const videoRef = ref(null)
const canvasRef = ref(null)
const photoData = ref('')
const photoShared = ref(false)

let cameraStream = null
let partyTimer = null

// START BAKING
function startBaking() {
  clearInterval(progressTimer)

  scene.value = 'baking'
  progress.value = 0

  progressTimer = setInterval(() => {
    progress.value = Math.min(progress.value + 1, 100)

    if (progress.value >= 100) {
      clearInterval(progressTimer)
    }
  }, 120)
}

// BRING THE CAKE
function bringCake() {
  clearInterval(progressTimer)
  scene.value = 'bringing'
}

// MAKE A WISH
function showWish() {
  scene.value = 'wish'
}

// CONFETTI EFFECT
function launchConfetti() {
  const end = Date.now() + 5000

  function burst() {
    confetti({
      particleCount: 12,
      angle: 60,
      spread: 70,
      origin: { x: 0 },
      colors: ['#ff79ae', '#ffd166', '#b88be8', '#ffffff']
    })

    confetti({
      particleCount: 12,
      angle: 120,
      spread: 70,
      origin: { x: 1 },
      colors: ['#ff79ae', '#ffd166', '#b88be8', '#ffffff']
    })

    if (Date.now() < end) {
      const timer = setTimeout(burst, 180)
      confettiTimers.push(timer)
    }
  }

  burst()

  confetti({
    particleCount: 150,
    spread: 120,
    startVelocity: 45,
    origin: { y: 0.65 },
    colors: ['#ff79ae', '#ffd166', '#b88be8', '#ffffff']
  })
}

// PLAY SONG ON REPEAT
function playBirthdaySong() {
  songButtonVisible.value = false

  if (birthdayAudio.value) {
    birthdayAudio.value.currentTime = 0

    birthdayAudio.value.play().catch(() => {
      songButtonVisible.value = true
    })
  }
}

// COUNTDOWN
function makeWish() {
  clearInterval(countdownTimer)
  clearTimeout(sceneTimer)

  scene.value = 'countdown'
  countdown.value = 3

  countdownTimer = setInterval(() => {
    if (countdown.value > 1) {
      countdown.value--
    } else {
      clearInterval(countdownTimer)

      // THIRD GIF: CANDLE BLOWING
      scene.value = 'celebration'
      launchConfetti()
      startPartyEffects()
      playBirthdaySong()

      // Third GIF plays twice (assuming approximately 6.9 seconds per play)
      sceneTimer = setTimeout(() => {
        // FOURTH GIF: CUTTING AND SHARING CAKE
        scene.value = 'fourth'
        launchConfetti()

        // Move to fifth GIF after approximately 12 seconds
        sceneTimer = setTimeout(() => {
          // FIFTH GIF: FEEDING AND FROSTING FACES
          scene.value = 'fifth'
          launchConfetti()
        }, 12000)

      }, 13800)
    }
  }, 1000)
}

onUnmounted(() => {
  clearInterval(progressTimer)
  clearInterval(countdownTimer)
  clearTimeout(sceneTimer)
  clearInterval(partyTimer)
  stopCamera()

  confettiTimers.forEach(clearTimeout)

  if (birthdayAudio.value) {
    birthdayAudio.value.pause()
  }
})


function startPartyEffects() {
  clearInterval(partyTimer)

  partyTimer = setInterval(() => {
    confetti({
      particleCount: 10,
      spread: 75,
      startVelocity: 30,
      origin: {
        x: Math.random(),
        y: 0
      },
      colors: ['#ff79ae', '#ffd166', '#b88be8', '#ffffff']
    })
  }, 850)
}

async function startCamera() {
  cameraError.value = ''
  photoData.value = ''
  photoShared.value = false
  cameraOpen.value = true

  try {
    if (!navigator.mediaDevices?.getUserMedia) {
      throw new Error('Camera is unavailable. Please use HTTPS or localhost.')
    }

    cameraStream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'user' },
      audio: false
    })

    await nextTick()

    if (videoRef.value) {
      videoRef.value.srcObject = cameraStream
    }
  } catch (error) {
    cameraError.value = 'Please allow camera access to capture your birthday picture.'
  }
}

function stopCamera() {
  if (cameraStream) {
    cameraStream.getTracks().forEach(track => track.stop())
    cameraStream = null
  }

  cameraOpen.value = false
}

async function capturePhoto() {
  const video = videoRef.value
  const canvas = canvasRef.value

  if (!video || !canvas || !video.videoWidth) return

  // Portrait photo dimensions
  canvas.width = 1080
  canvas.height = 1350

  const context = canvas.getContext('2d')

  // Crop camera video to portrait ratio
  const targetRatio = 4 / 5
  const videoRatio = video.videoWidth / video.videoHeight

  let cropWidth
  let cropHeight
  let cropX
  let cropY

  if (videoRatio > targetRatio) {
    cropHeight = video.videoHeight
    cropWidth = cropHeight * targetRatio
    cropX = (video.videoWidth - cropWidth) / 2
    cropY = 0
  } else {
    cropWidth = video.videoWidth
    cropHeight = cropWidth / targetRatio
    cropX = 0
    cropY = (video.videoHeight - cropHeight) / 2
  }

  // Mirror selfie camera
  context.save()
  context.translate(canvas.width, 0)
  context.scale(-1, 1)

  context.drawImage(
    video,
    cropX,
    cropY,
    cropWidth,
    cropHeight,
    0,
    0,
    canvas.width,
    canvas.height
  )

  context.restore()

  // Add birthday frame
  try {
    const frame = new Image()
    frame.src = '/images/photo-booth-frame.png'
    await frame.decode()

    context.drawImage(
      frame,
      0,
      0,
      canvas.width,
      canvas.height
    )
  } catch {
    cameraError.value = 'Could not load the birthday frame.'
    return
  }

  photoData.value = canvas.toDataURL('image/png')
  stopCamera()
}

async function sharePhoto() {
  if (!photoData.value) return

  const blob = await (await fetch(photoData.value)).blob()
  const file = new File([blob], 'adnan-birthday-picture.png', {
    type: 'image/png'
  })

  try {
    if (navigator.canShare?.({ files: [file] })) {
      await navigator.share({
        files: [file],
        title: 'Happy Birthday Adnan Sir!',
        text: 'A little birthday memory with our little bakers! ❤️'
      })
    } else {
      const url = URL.createObjectURL(blob)
      const link = document.createElement('a')
      link.href = url
      link.download = 'adnan-birthday-picture.png'
      link.click()
      URL.revokeObjectURL(url)
    }

    photoShared.value = true
  } catch (error) {
    if (error.name !== 'AbortError') {
      cameraError.value = 'Could not share the picture. Please try again.'
    }
  }
}

function closePhotoBooth() {
  stopCamera()
  photoData.value = ''
  photoShared.value = false
  cameraError.value = ''
}

</script>

<template>
  <main class="birthday-page">

    <!-- WELCOME -->
    <section v-if="scene === 'welcome'" class="welcome-screen">
      <div class="welcome-card">
        <div class="welcome-decoration">🎂 ✨ 🎈</div>

        <p class="welcome-label">A LITTLE BIRTHDAY SURPRISE</p>

        <h1>
          Happy Birthday<br />
          <span>Adnan Sir!</span>
        </h1>

        <p class="welcome-subtitle">
          Our little bakers have something special...
        </p>

        <button class="surprise-button" @click="startBaking">
          Let's Bake! 🍰
        </button>
      </div>
    </section>

    <!-- BIRTHDAY EXPERIENCE -->
    <section v-else class="movie-page">

      <header class="movie-header">
        <p class="bakery-label">THE LITTLE BIRTHDAY BAKERY</p>

        <h1 v-if="scene === 'baking'">
          Our little bakers are busy! 🥣
        </h1>

        <h1 v-else-if="scene === 'bringing'">
          A special cake for you! 🎂
        </h1>

        <h1 v-else-if="scene === 'wish'">
          Make a wish, Adnan Sir! ✨
        </h1>

        <h1 v-else-if="scene === 'countdown'">
          Get ready! 🕯️
        </h1>

        <h1 v-else-if="scene === 'celebration'">
          Happy Birthday, Adnan Sir! 🎉
        </h1>

        <h1 v-else-if="scene === 'fourth'">
          A slice just for you! 🍰
        </h1>

        <h1 v-else>
          Cake, cream and laughter! 😂❤️
        </h1>
        <div v-if="['celebration', 'fourth', 'fifth'].includes(scene)" class="party-floaters">
          <span>🎈</span>
          <span>✨</span>
          <span>🎉</span>
          <span>💖</span>
          <span>🎈</span>
        </div>
      </header>

      <!-- ANIMATION FRAME -->
      <div class="movie-frame">

        <!-- FIRST GIF -->
        <img v-if="scene === 'baking'" src="/images/baking-movie.gif" class="baking-gif"
          alt="Little bakers making a birthday cake" />

        <!-- SECOND GIF -->
        <img v-else-if="scene === 'bringing'" src="/images/bring-the-cake.gif" class="baking-gif"
          alt="Little bakers bringing the birthday cake" />

        <!-- WISH IMAGE -->
        <div v-else-if="scene === 'wish'" class="wish-scene">
          <img src="/images/birthday-cake-bakers.png" class="wish-image" alt="Three bakers carrying a birthday cake" />

          <h2>Make a wish!</h2>
          <p>Close your eyes and wish for something wonderful ❤️</p>
        </div>

        <!-- COUNTDOWN -->
        <div v-else-if="scene === 'countdown'" class="countdown-display" :key="countdown">
          {{ countdown }}
          <div class="countdown-sparkle">✨ 🎉 ✨</div>
        </div>

        <!-- THIRD GIF: BLOWING CANDLES -->
        <img v-else-if="scene === 'celebration'" src="/images/bakers-blow-the-candles.gif"
          class="baking-gif celebration-gif" alt="Little bakers celebrating the birthday" />

        <!-- FOURTH GIF: CUTTING AND SHARING -->
        <img v-else-if="scene === 'fourth'" src="/images/cake-cutting-sharing.gif" class="baking-gif celebration-gif"
          alt="Little bakers cutting and sharing cake" />

        <!-- FIFTH GIF: CAKE FIGHT -->
        <img v-else-if="scene === 'fifth'" src="/images/cake-face-fun.gif" class="baking-gif celebration-gif"
          alt="Little bakers feeding each other and playing with cake cream" />

      </div>

      <!-- BAKING PROGRESS -->
      <div v-if="scene === 'baking'" class="movie-progress">
        <div class="progress-heading">
          <span>OUR BAKING ADVENTURE</span>
          <span>{{ progress }}%</span>
        </div>

        <div class="progress-track">
          <div class="progress-fill" :style="{ width: progress + '%' }"></div>
        </div>

        <p>
          {{ progress === 100
            ? 'The cake is ready! ❤️'
            : 'Preparing something delicious...' }}
        </p>

        <button v-if="progress === 100" class="surprise-button" @click="bringCake">
          Bring the Cake! 🎂
        </button>
      </div>

      <!-- CAKE BUTTON -->
      <div v-if="scene === 'bringing'" class="action-area">
        <button class="surprise-button" @click="showWish">
          Make a Wish! ✨
        </button>
      </div>

      <!-- WISH BUTTON -->
      <div v-if="scene === 'wish'" class="action-area">
        <button class="surprise-button" @click="makeWish">
          Wish is made! ❤️
        </button>
      </div>

      <!-- COUNTDOWN -->
      <div v-if="scene === 'countdown'" class="action-area">
        <p>Blow out your candles! 🕯️</p>
      </div>

      <!-- THIRD GIF MESSAGE -->
      <div v-if="scene === 'celebration'" class="action-area">
        <h2>Happy Birthday, Adnan Sir! 💗</h2>
        <p>Wishing you happiness, laughter and success!</p>
      </div>

      <!-- FOURTH GIF MESSAGE -->
      <div v-if="scene === 'fourth'" class="action-area">
        <h2>We saved the biggest slice for you! 🍓</h2>
      </div>

      <!-- FIFTH GIF MESSAGE -->
      <div v-if="scene === 'fifth'" class="action-area">
        <h2>Oops! Look at those creamy faces! 😂</h2>
        <p>Best birthday ever! ❤️</p>

        <button class="surprise-button" @click="startCamera">
          📸 Capture the Moment!
        </button>
      </div>

      <!-- CAMERA PHOTO BOOTH -->
      <div v-if="cameraOpen || photoData" class="camera-overlay">
        <div class="camera-card">

          <button class="camera-close" @click="closePhotoBooth">
            ✕
          </button>

          <h2>Our Birthday Memory! 📸</h2>

          <div v-if="cameraOpen" class="camera-preview">
            <video ref="videoRef" autoplay playsinline muted></video>

            <img src="/images/photo-booth-frame.png" class="camera-frame-overlay" alt="Birthday photo booth frame" />
          </div>

          <canvas ref="canvasRef" hidden></canvas>

          <p v-if="cameraError" class="camera-error">
            {{ cameraError }}
          </p>

          <button v-if="cameraOpen && !cameraError" class="surprise-button" @click="capturePhoto">
            📷 Take Picture
          </button>


          <div v-if="photoData" class="captured-photo">
            <img :src="photoData" alt="Birthday memory" />

            <div class="photo-actions">
              <button class="surprise-button" @click="sharePhoto">
                Share Picture ❤️
              </button>

              <button class="surprise-button" @click="startCamera">
                📸 Take Another Picture
              </button>
            </div>

            <h1 class="thank-you">
              THANK YOU! ❤️
            </h1>
          </div>


        </div>
      </div>

      <!-- SONG -->
      <button v-if="songButtonVisible" class="surprise-button" @click="playBirthdaySong">
        ▶ Play Birthday Song 🎵
      </button>

      <audio ref="birthdayAudio" src="/audio/birthday-song.mp3" preload="auto" loop></audio>

    </section>
  </main>
</template>
