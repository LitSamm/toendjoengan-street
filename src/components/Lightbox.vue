<script setup>
const props = defineProps({
  image: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['close', 'next', 'prev'])

function handleBackdropClick(e) {
  if (e.target === e.currentTarget) {
    emit('close')
  }
}
</script>

<template>
  <div class="lightbox" @click="handleBackdropClick">
    <button class="lightbox-close" @click="$emit('close')" aria-label="Tutup">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <line x1="18" y1="6" x2="6" y2="18"></line>
        <line x1="6" y1="6" x2="18" y2="18"></line>
      </svg>
    </button>
    
    <button class="lightbox-nav lightbox-prev" @click="$emit('prev')" aria-label="Sebelumnya">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <polyline points="15 18 9 12 15 6"></polyline>
      </svg>
    </button>
    
    <button class="lightbox-nav lightbox-next" @click="$emit('next')" aria-label="Selanjutnya">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <polyline points="9 18 15 12 9 6"></polyline>
      </svg>
    </button>

    <div class="lightbox-content" @click.stop>
      <div class="lightbox-image-wrapper">
        <img :src="image.src" :alt="image.title" class="lightbox-image" />
      </div>
      <div class="lightbox-info">
        <h2 class="lightbox-title">{{ image.title }}</h2>
        <p class="lightbox-description">{{ image.description }}</p>
        <span class="lightbox-category">{{ image.category }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.lightbox {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.95);
  backdrop-filter: blur(10px);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.lightbox-close {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 48px;
  height: 48px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid var(--border);
  border-radius: 50%;
  color: var(--text);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  z-index: 1001;
}

.lightbox-close:hover {
  background: var(--accent);
  border-color: var(--accent);
  transform: rotate(90deg);
}

.lightbox-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 56px;
  height: 56px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid var(--border);
  border-radius: 50%;
  color: var(--text);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  z-index: 1001;
}

.lightbox-nav:hover {
  background: var(--primary);
  border-color: var(--primary);
  transform: translateY(-50%) scale(1.1);
}

.lightbox-prev {
  left: 20px;
}

.lightbox-next {
  right: 20px;
}

.lightbox-content {
  max-width: 1200px;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 24px;
  animation: slideUp 0.4s ease;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.lightbox-image-wrapper {
  width: 100%;
  max-height: 70vh;
  border-radius: 12px;
  overflow: hidden;
  background: var(--card-bg);
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
}

.lightbox-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  max-height: 70vh;
}

.lightbox-info {
  text-align: center;
  padding: 0 20px;
}

.lightbox-title {
  font-size: 2rem;
  margin-bottom: 12px;
  color: var(--primary);
}

.lightbox-description {
  font-size: 1.125rem;
  color: var(--text-muted);
  margin-bottom: 16px;
  line-height: 1.6;
}

.lightbox-category {
  display: inline-block;
  padding: 6px 16px;
  background: var(--primary);
  color: var(--bg);
  border-radius: 16px;
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Responsive */
@media (max-width: 768px) {
  .lightbox-nav {
    width: 44px;
    height: 44px;
  }

  .lightbox-prev {
    left: 10px;
  }

  .lightbox-next {
    right: 10px;
  }

  .lightbox-close {
    width: 40px;
    height: 40px;
    top: 10px;
    right: 10px;
  }

  .lightbox-title {
    font-size: 1.5rem;
  }

  .lightbox-description {
    font-size: 1rem;
  }
}
</style>

