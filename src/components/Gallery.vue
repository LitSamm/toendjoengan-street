<script setup>
defineProps({
  photos: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['image-click'])

function handleImageClick(photo) {
  emit('image-click', photo)
}
</script>

<template>
  <div class="gallery">
    <div 
      v-for="photo in photos" 
      :key="photo.id"
      class="gallery-item"
      @click="handleImageClick(photo)"
    >
      <div class="image-wrapper">
        <img 
          :src="photo.src" 
          :alt="photo.title"
          class="gallery-image"
          loading="lazy"
        />
        <div class="image-overlay">
          <div class="overlay-content">
            <h3 class="image-title">{{ photo.title }}</h3>
            <p class="image-description">{{ photo.description }}</p>
            <span class="image-category">{{ photo.category }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
  padding: 0 20px 60px;
  max-width: 1600px;
  margin: 0 auto;
}

.gallery-item {
  cursor: pointer;
  border-radius: 16px;
  overflow: hidden;
  background: var(--card-bg);
  border: 1px solid var(--border);
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
}

.gallery-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(41, 217, 112, 0.1), transparent);
  opacity: 0;
  transition: opacity 0.5s ease;
  z-index: 1;
  pointer-events: none;
}

.gallery-item:hover {
  transform: translateY(-12px) scale(1.03);
  box-shadow: 
    0 24px 48px rgba(0, 0, 0, 0.5),
    0 0 0 1px rgba(41, 217, 112, 0.4),
    0 0 40px rgba(41, 217, 112, 0.1);
  border-color: var(--primary);
}

.gallery-item:hover::before {
  opacity: 1;
}

.image-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 3/4;
  overflow: hidden;
}

.gallery-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.gallery-item:hover .gallery-image {
  transform: scale(1.1);
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    to top,
    rgba(0, 0, 0, 0.95) 0%,
    rgba(0, 0, 0, 0.8) 40%,
    rgba(0, 0, 0, 0.4) 70%,
    transparent 100%
  );
  opacity: 0;
  transition: opacity 0.4s ease;
  display: flex;
  align-items: flex-end;
  padding: 24px;
  z-index: 2;
}

.gallery-item:hover .image-overlay {
  opacity: 1;
}

.overlay-content {
  width: 100%;
}

.image-title {
  font-size: 1.25rem;
  margin-bottom: 8px;
  color: var(--text);
}

.image-description {
  font-size: 0.9rem;
  color: var(--text-muted);
  margin-bottom: 12px;
  line-height: 1.5;
}

.image-category {
  display: inline-block;
  padding: 4px 12px;
  background: var(--primary);
  color: var(--bg);
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Responsive */
@media (max-width: 768px) {
  .gallery {
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 16px;
  }
}

@media (max-width: 480px) {
  .gallery {
    grid-template-columns: 1fr;
  }
}
</style>

