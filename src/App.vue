<script setup>
import { ref, computed, onMounted } from 'vue'
import Gallery from './components/Gallery.vue'
import Lightbox from './components/Lightbox.vue'

const selectedImage = ref(null)
const showLightbox = ref(false)

// Animation states
const stat1920 = ref(0)
const stat1945 = ref(0)
const stat100 = ref(0)
const statsAnimated = ref(false)

// Tunjungan Street Photo Data
const photos = ref([
  {
    id: 1,
    src: '/images/heritage.JPG',
    title: 'Tunjungan Heritage Building',
    category: 'heritage',
    description: 'Historic building in Tunjungan Street that has witnessed the development of Surabaya since the colonial era'
  },
  {
    id: 2,
    src: '/images/heritage1.JPG',
    title: 'Colonial Heritage Architecture',
    category: 'heritage',
    description: 'Preserved colonial architecture showcasing the rich history of Tunjungan Street'
  },
  {
    id: 3,
    src: '/images/heritage (2).JPG',
    title: 'Historic Building Facade',
    category: 'heritage',
    description: 'Historic building facade that reflects the architectural heritage of Surabaya'
  },
  {
    id: 4,
    src: '/images/heritage (3).JPG',
    title: 'Heritage District',
    category: 'heritage',
    description: 'The heritage district of Tunjungan that serves as the center of history and culture in Surabaya'
  },
  {
    id: 5,
    src: '/images/heritage (4).JPG',
    title: 'Cultural Heritage',
    category: 'heritage',
    description: 'Cultural and historical heritage reflected in every building in the Tunjungan area'
  },
  {
    id: 6,
    src: '/images/heritage (5).JPG',
    title: 'Historic Architecture',
    category: 'heritage',
    description: 'Historic architecture that tells the long journey of Tunjungan Street as an icon of Surabaya'
  },
  {
    id: 7,
    src: '/images/architecture.JPG',
    title: 'Colonial Architecture',
    category: 'architecture',
    description: 'Building facade with distinctive Dutch colonial architectural style featuring elegant ornamental details'
  },
  {
    id: 8,
    src: '/images/architecture2.JPG',
    title: 'Classic Ornamental Details',
    category: 'architecture',
    description: 'Ornamental details and decorations on heritage buildings reflecting the beauty of European architecture'
  },
  {
    id: 9,
    src: '/images/street.JPG',
    title: 'Tunjungan Street Heritage',
    category: 'street',
    description: 'View of Tunjungan Street with historic sidewalks and well-preserved heritage buildings'
  },
  {
    id: 10,
    src: '/images/street1.JPG',
    title: 'Tunjungan Street',
    category: 'street',
    description: 'View of Tunjungan Street connecting the colonial past with modern Surabaya life'
  },
  {
    id: 11,
    src: '/images/street2.JPG',
    title: 'Urban Heritage',
    category: 'street',
    description: 'Urban view that combines heritage buildings with modern urban activities'
  },
  {
    id: 12,
    src: '/images/street3.JPG',
    title: 'Historic Street Scene',
    category: 'street',
    description: 'Street scene depicting the harmony between historical heritage and modern city development'
  },
  {
    id: 13,
    src: '/images/street4.JPG',
    title: 'Tunjungan Street View',
    category: 'street',
    description: 'Panoramic view of Tunjungan Street showcasing its historical significance'
  },
  {
    id: 14,
    src: '/images/street5.JPG',
    title: 'Heritage Street',
    category: 'street',
    description: 'The heritage street that preserves the legacy of colonial-era Surabaya'
  },
  {
    id: 15,
    src: '/images/street6.JPG',
    title: 'Modern Heritage Street',
    category: 'street',
    description: 'Modern Tunjungan Street maintaining its heritage character while embracing contemporary urban life'
  }
])

const categories = ['all', 'heritage', 'architecture', 'street']
const selectedCategory = ref('all')
const searchQuery = ref('')

const categoryLabels = {
  'all': 'All',
  'heritage': 'Heritage',
  'architecture': 'Architecture',
  'street': 'Street'
}

const filteredPhotos = computed(() => {
  let filtered = photos.value

  // Filter by category
  if (selectedCategory.value !== 'all') {
    filtered = filtered.filter(photo => photo.category === selectedCategory.value)
  }

  // Filter by search query
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    filtered = filtered.filter(photo => 
      photo.title.toLowerCase().includes(query) ||
      photo.description.toLowerCase().includes(query)
    )
  }

  return filtered
})

function openLightbox(photo) {
  selectedImage.value = photo
  showLightbox.value = true
  document.body.style.overflow = 'hidden'
}

function closeLightbox() {
  showLightbox.value = false
  document.body.style.overflow = 'auto'
}

function navigateLightbox(direction) {
  const currentFiltered = filteredPhotos.value
  const currentIndex = currentFiltered.findIndex(p => p.id === selectedImage.value.id)
  let newIndex
  
  if (direction === 'next') {
    newIndex = (currentIndex + 1) % currentFiltered.length
  } else {
    newIndex = (currentIndex - 1 + currentFiltered.length) % currentFiltered.length
  }
  
  selectedImage.value = currentFiltered[newIndex]
}

function scrollToSection(sectionId) {
  const el = document.getElementById(sectionId)
  if (el) {
    const headerOffset = 80
    const elementPosition = el.getBoundingClientRect().top
    const offsetPosition = elementPosition + window.pageYOffset - headerOffset

    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth'
    })
  }
}

// Counter animation function
function animateCounter(start, end, duration, callback) {
  const startTime = performance.now()
  const difference = end - start
  
  function update(currentTime) {
    const elapsed = currentTime - startTime
    const progress = Math.min(elapsed / duration, 1)
    
    // Easing function (ease-out)
    const easeOut = 1 - Math.pow(1 - progress, 3)
    const current = Math.floor(start + difference * easeOut)
    
    callback(current)
    
    if (progress < 1) {
      requestAnimationFrame(update)
    } else {
      callback(end)
    }
  }
  
  requestAnimationFrame(update)
}

// Animate stats
function animateStats() {
  if (statsAnimated.value) return
  statsAnimated.value = true
  
  animateCounter(0, 1920, 2000, (value) => {
    stat1920.value = value
  })
  
  setTimeout(() => {
    animateCounter(0, 1945, 2000, (value) => {
      stat1945.value = value
    })
  }, 300)
  
  setTimeout(() => {
    animateCounter(0, 100, 1500, (value) => {
      stat100.value = value
    })
  }, 600)
}

onMounted(() => {
  // Keyboard navigation
  const handleKeyPress = (e) => {
    if (!showLightbox.value) return
    
    if (e.key === 'Escape') {
      closeLightbox()
    } else if (e.key === 'ArrowRight') {
      navigateLightbox('next')
    } else if (e.key === 'ArrowLeft') {
      navigateLightbox('prev')
    }
  }
  
  window.addEventListener('keydown', handleKeyPress)
  
  // Scroll animations
  const observerOptions = {
    threshold: 0.2,
    rootMargin: '0px 0px -100px 0px'
  }
  
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
        
        // Trigger stats animation if it's the stats section
        if (entry.target.classList.contains('history-stats')) {
          animateStats()
        }
        
        observer.unobserve(entry.target)
      }
    })
  }, observerOptions)
  
  // Observe elements with animation class
  setTimeout(() => {
    const animatedElements = document.querySelectorAll('.animate-on-scroll')
    animatedElements.forEach(el => observer.observe(el))
  }, 100)
  
  return () => {
    window.removeEventListener('keydown', handleKeyPress)
  }
})
</script>

<template>
  <div class="app">
    <header class="header">
      <div class="header-content">
        <div class="logo">
          <h1>TUNJUNGAN</h1>
          <p class="subtitle">Heritage Gallery</p>
        </div>
        <nav class="nav">
          <a href="#about" class="nav-link" @click.prevent="scrollToSection('about')">History</a>
          <a href="#gallery" class="nav-link" @click.prevent="scrollToSection('gallery')">Gallery</a>
        </nav>
      </div>
    </header>

    <section class="hero">
      <div class="hero-background">
        <div class="hero-bg-image hero-bg-1"></div>
        <div class="hero-bg-image hero-bg-2"></div>
      </div>
      <div class="hero-content">
        <span class="section-label">Explore the Heritage</span>
        <h2 class="hero-title accent">Tunjungan Street</h2>
        <p class="hero-description">
          A collection of photo documentation of the Tunjungan heritage area, 
          showcasing the beauty of colonial architecture and urban life rich in history.
        </p>
      </div>
    </section>

    <section id="about" class="about-section">
      <div class="about-background">
        <div class="about-bg-image about-bg-1"></div>
        <div class="about-bg-image about-bg-2"></div>
      </div>
      <div class="container">
        <div class="history-header animate-on-scroll">
          <span class="section-label">HISTORY</span>
          <h2 class="section-title">Tunjungan Street</h2>
          <p class="section-subtitle">Legendary Icon of Surabaya City</p>
        </div>
        
        <div class="history-content">
          <div class="history-text">
            <div class="history-paragraph animate-on-scroll">
              <h3>Origin</h3>
              <p>
                Tunjungan Street has been a commercial and trading center in Surabaya since the early 20th century. 
                The name "Tunjungan" itself has deep historical meaning, reflecting the street's role as an important 
                point in Surabaya's development from a port city to a modern metropolis.
              </p>
            </div>
            
            <div class="history-paragraph animate-on-scroll">
              <h3>Colonial Era</h3>
              <p>
                During the Dutch colonial period, Tunjungan Street became an elite area with magnificent buildings 
                in European architectural style. Buildings such as Hotel Majapahit (formerly Hotel Oranje) and 
                Gedung Siola were built in the 1920s, becoming symbols of prosperity and modernity of their time. 
                The colonial architecture that is still preserved today is a silent witness to Surabaya's urban development.
              </p>
            </div>
            
            <div class="history-paragraph animate-on-scroll">
              <h3>Historic Event</h3>
              <p>
                Hotel Majapahit on Tunjungan Street witnessed the heroic event of the tearing of the Dutch flag on 
                September 19, 1945. This event marked the fighting spirit of the people of Surabaya in defending 
                Indonesia's independence, making Tunjungan not only a commercial area, but also a symbol of struggle and nationalism.
              </p>
            </div>
            
            <div class="history-paragraph animate-on-scroll">
              <h3>Modern Transformation</h3>
              <p>
                Today, Tunjungan Street is undergoing a harmonious transformation between heritage preservation and 
                modernization. The historic Gedung Siola is now the Surabaya Museum and Public Service Mall, 
                demonstrating how heritage buildings can be adapted for contemporary needs while maintaining their historical value.
              </p>
            </div>
          </div>
          
          <div class="history-stats animate-on-scroll">
            <div class="stat-card">
              <div class="stat-number">{{ stat1920 }}</div>
              <div class="stat-label">Development Era</div>
            </div>
            <div class="stat-card">
              <div class="stat-number">{{ stat1945 }}</div>
              <div class="stat-label">Historic Event</div>
            </div>
            <div class="stat-card">
              <div class="stat-number">{{ stat100 }}+</div>
              <div class="stat-label">Years of History</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="gallery" class="gallery-section">
      <div class="gallery-wrapper">
        <div class="gallery-header animate-on-scroll">
          <div class="gallery-header-content">
            <span class="gallery-label">GALLERY</span>
            <h2 class="gallery-title">Documentation</h2>
            <p class="gallery-subtitle">Exploring the architectural heritage and history of Tunjungan Street</p>
          </div>
        </div>
        
        <div class="gallery-controls-wrapper animate-on-scroll">
          <div class="gallery-controls">
            <div class="search-box">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="11" cy="11" r="8"></circle>
                <path d="m21 21-4.35-4.35"></path>
              </svg>
              <input 
                type="text" 
                v-model="searchQuery"
                placeholder="Search photos..." 
                class="search-input"
              />
            </div>
            <div class="category-filters">
              <button
                v-for="category in categories"
                :key="category"
                @click="selectedCategory = category"
                :class="['filter-btn', { active: selectedCategory === category }]"
              >
                {{ categoryLabels[category] }}
              </button>
            </div>
          </div>

          <div class="gallery-info">
            <p class="photo-count">
              <span class="count-number">{{ filteredPhotos.length }}</span>
              <span class="count-label">of {{ photos.length }} photos</span>
            </p>
          </div>
        </div>

        <div class="gallery-container animate-on-scroll">
          <Gallery 
            :photos="filteredPhotos" 
            @image-click="openLightbox"
          />
        </div>
      </div>
    </section>

    <footer class="footer">
      <div class="footer-content">
        <div class="footer-info animate-on-scroll">
          <div class="footer-logo">
            <h3>TUNJUNGAN</h3>
            <p class="footer-subtitle">Heritage Gallery</p>
            <p class="footer-description">
              Discover the rich history and architectural heritage of Tunjungan Street, 
              one of Surabaya's most iconic historical districts.
            </p>
          </div>
          
          <div class="footer-links">
            <h4>Quick Links</h4>
            <ul>
              <li><a href="#about" @click.prevent="scrollToSection('about')">History</a></li>
              <li><a href="#gallery" @click.prevent="scrollToSection('gallery')">Gallery</a></li>
            </ul>
          </div>
          
          <div class="footer-contact">
            <h4>Location</h4>
            <p>Tunjungan Street</p>
            <p>Surabaya, East Java</p>
            <p>Indonesia</p>
          </div>
        </div>
        
        <div class="footer-map animate-on-scroll">
          <h4>Find Us on Map</h4>
          <div class="map-container">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3957.715!2d112.7400!3d-7.2575!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e78c1b1b1b1b1b1%3A0x2e78c1b1b1b1b1b1!2sJalan%20Tunjungan%2C%20Surabaya%2C%20Jawa%20Timur!5e0!3m2!1sen!2sid!4v1234567890123!5m2!1sen!2sid"
              width="100%"
              height="300"
              style="border:0; border-radius: 12px;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              title="Tunjungan Street Location"
            ></iframe>
          </div>
        </div>
        
        <div class="footer-bottom animate-on-scroll">
          <p>&copy; 2026 Tunjungan Heritage Gallery. Built with Love.</p>
        </div>
      </div>
    </footer>

    <Lightbox
      v-if="showLightbox && selectedImage"
      :image="selectedImage"
      @close="closeLightbox"
      @next="() => navigateLightbox('next')"
      @prev="() => navigateLightbox('prev')"
    />
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: var(--bg);
  position: relative;
}

/* Header */
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(20px) saturate(180%);
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  padding: 0;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
}

.header::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--primary), transparent);
  opacity: 0.3;
}

.header-content {
  max-width: 1600px;
  margin: 0 auto;
  padding: 18px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
}

.logo {
  display: flex;
  flex-direction: column;
  gap: 4px;
  position: relative;
  z-index: 1;
}

.logo::before {
  content: '';
  position: absolute;
  left: -12px;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 0;
  background: var(--primary);
  transition: height 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  border-radius: 2px;
}

.logo:hover::before {
  height: 60%;
}

.logo h1 {
  font-size: 1.6rem;
  color: var(--primary);
  margin: 0;
  letter-spacing: 0.12em;
  font-weight: 700;
  line-height: 1.2;
  transition: all 0.3s ease;
  position: relative;
}

.logo:hover h1 {
  transform: translateX(4px);
  text-shadow: 0 0 20px rgba(41, 217, 112, 0.3);
}

.logo .subtitle {
  font-size: 0.7rem;
  color: var(--text-muted);
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-weight: 500;
  transition: color 0.3s ease;
}

.logo:hover .subtitle {
  color: var(--text);
}

.nav {
  display: flex;
  gap: 8px;
  align-items: center;
  background: rgba(255, 255, 255, 0.03);
  padding: 8px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
}

.nav-link {
  color: var(--text);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.95rem;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  overflow: hidden;
}

.nav-link::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(41, 217, 112, 0.1), rgba(41, 217, 112, 0.05));
  opacity: 0;
  transition: opacity 0.3s ease;
  border-radius: 8px;
}

.nav-link:hover::before {
  opacity: 1;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 2px;
  background: var(--primary);
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border-radius: 2px;
}

.nav-link:hover {
  color: var(--primary);
  transform: translateY(-1px);
}

.nav-link:hover::after {
  width: 80%;
}

.nav-link:active {
  transform: translateY(0);
}

/* Hero Section */
.hero {
  padding: 140px 20px 80px;
  text-align: center;
  position: relative;
  overflow: hidden;
  background: 
    radial-gradient(800px 400px at 50% 0%, rgba(41, 217, 112, 0.15), transparent),
    linear-gradient(180deg, var(--bg) 0%, var(--bg-secondary) 100%);
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 0;
}

.hero-bg-image {
  position: absolute;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 0;
}

.hero-bg-1 {
  background-image: url('/images/architecture.JPG');
  opacity: 0.3;
  filter: grayscale(100%) brightness(0.3);
  mix-blend-mode: multiply;
}

.hero-bg-2 {
  background-image: url('/images/architecture2.JPG');
  opacity: 0.25;
  filter: grayscale(100%) brightness(0.3);
  background-position: right center;
  mix-blend-mode: multiply;
  animation: float 20s ease-in-out infinite;
}

.hero-background::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    180deg,
    rgba(0, 0, 0, 0.5) 0%,
    rgba(0, 0, 0, 0.3) 50%,
    rgba(0, 0, 0, 0.5) 100%
  );
  z-index: 1;
  pointer-events: none;
}

@keyframes float {
  0%, 100% {
    transform: translateX(0) scale(1);
  }
  50% {
    transform: translateX(-20px) scale(1.05);
  }
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.hero-title {
  font-size: clamp(2.5rem, 6vw, 5rem);
  margin-bottom: 16px;
  line-height: 1.1;
}

.hero-title.accent {
  color: var(--text);
  margin-bottom: 24px;
}

.hero-description {
  font-size: 1.125rem;
  color: var(--text-muted);
  line-height: 1.7;
  max-width: 600px;
  margin: 0 auto;
}

/* Gallery Section - Full Width */
.gallery-section {
  padding: 0;
  background: var(--bg-secondary);
  position: relative;
  overflow: hidden;
}

.gallery-wrapper {
  width: 100%;
  position: relative;
}

.gallery-header {
  padding: 100px 20px 60px;
  text-align: center;
  background: 
    radial-gradient(1200px 600px at 50% 0%, rgba(41, 217, 112, 0.08), transparent),
    linear-gradient(180deg, var(--bg) 0%, var(--bg-secondary) 100%);
  position: relative;
}

.gallery-header::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--primary), transparent);
  opacity: 0.3;
}

.gallery-header-content {
  max-width: 800px;
  margin: 0 auto;
}

.gallery-label {
  display: inline-block;
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--primary);
  margin-bottom: 16px;
  font-weight: 600;
}

.gallery-title {
  font-size: clamp(2.5rem, 5vw, 4rem);
  margin-bottom: 16px;
  color: var(--text);
  line-height: 1.1;
}

.gallery-subtitle {
  font-size: 1.125rem;
  color: var(--text-muted);
  line-height: 1.7;
}

.gallery-controls-wrapper {
  padding: 0 20px 40px;
  max-width: 1400px;
  margin: 0 auto;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.gallery-controls {
  margin-bottom: 32px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.search-box {
  width: 100%;
  max-width: 450px;
  position: relative;
  display: flex;
  align-items: center;
}

.search-box svg {
  position: absolute;
  left: 18px;
  color: var(--text-muted);
  pointer-events: none;
  z-index: 1;
}

.search-input {
  width: 100%;
  padding: 14px 20px 14px 50px;
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 12px;
  color: var(--text);
  font-size: 1rem;
  font-family: inherit;
  transition: all 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(41, 217, 112, 0.1);
}

.search-input::placeholder {
  color: var(--text-muted);
}

.category-filters {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 10px 24px;
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 24px;
  color: var(--text);
  font-family: inherit;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: capitalize;
}

.filter-btn:hover {
  border-color: var(--primary);
  background: rgba(41, 217, 112, 0.1);
}

.filter-btn.active {
  background: var(--primary);
  border-color: var(--primary);
  color: var(--bg);
}

.gallery-info {
  margin-bottom: 40px;
  display: flex;
  justify-content: flex-end;
}

.photo-count {
  display: flex;
  align-items: baseline;
  gap: 8px;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.count-number {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary);
  font-family: 'Orbitron', sans-serif;
}

.count-label {
  font-size: 0.9rem;
}

/* About Section - Sebelum Gallery */
.about-section {
  padding: 100px 20px;
  background: 
    radial-gradient(1000px 500px at 50% 0%, rgba(41, 217, 112, 0.08), transparent),
    linear-gradient(180deg, var(--bg-secondary) 0%, var(--bg) 100%);
  position: relative;
  overflow: hidden;
}

.about-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 0;
}

.about-bg-image {
  position: absolute;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 0;
}

.about-bg-1 {
  background-image: url('/images/heritage.JPG');
  opacity: 0.25;
  filter: grayscale(100%) brightness(0.3);
  mix-blend-mode: multiply;
  background-position: left center;
}

.about-bg-2 {
  background-image: url('/images/heritage1.JPG');
  opacity: 0.2;
  filter: grayscale(100%) brightness(0.3);
  mix-blend-mode: multiply;
  background-position: right center;
  animation: float-slow 25s ease-in-out infinite;
}

.about-background::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    180deg,
    rgba(0, 0, 0, 0.4) 0%,
    rgba(0, 0, 0, 0.2) 50%,
    rgba(0, 0, 0, 0.4) 100%
  );
  z-index: 1;
  pointer-events: none;
}

@keyframes float-slow {
  0%, 100% {
    transform: translateX(0) scale(1);
  }
  50% {
    transform: translateX(15px) scale(1.03);
  }
}

.about-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--primary), transparent);
  opacity: 0.2;
}

.history-header {
  text-align: center;
  margin-bottom: 60px;
  position: relative;
  z-index: 2;
}

.section-label {
  display: inline-block;
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--primary);
  margin-bottom: 16px;
  font-weight: 600;
}

.section-title {
  font-size: clamp(2.5rem, 5vw, 4rem);
  margin-bottom: 12px;
  color: var(--text);
  line-height: 1.1;
}

.section-subtitle {
  font-size: 1.25rem;
  color: var(--text-muted);
  font-weight: 400;
}

.history-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: 60px;
  align-items: start;
  position: relative;
  z-index: 2;
}

.history-text {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.history-paragraph h3 {
  font-size: 1.5rem;
  color: var(--primary);
  margin-bottom: 16px;
  font-weight: 700;
}

.history-paragraph p {
  font-size: 1.125rem;
  line-height: 1.9;
  color: var(--text-muted);
}

.history-stats {
  display: flex;
  flex-direction: column;
  gap: 20px;
  position: sticky;
  top: 100px;
}

.stat-card {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 32px;
  text-align: center;
  transition: all 0.4s ease;
}

.stat-card:hover {
  transform: translateY(-4px);
  border-color: var(--primary);
  box-shadow: 0 12px 32px rgba(41, 217, 112, 0.15);
}

.stat-number {
  font-size: 3rem;
  font-weight: 900;
  color: var(--primary);
  font-family: 'Orbitron', sans-serif;
  margin-bottom: 8px;
  line-height: 1;
}

.stat-label {
  font-size: 0.9rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Animation Styles */
.animate-on-scroll {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.animate-on-scroll.animate-in {
  opacity: 1;
  transform: translateY(0);
}

.history-paragraph.animate-on-scroll {
  transition-delay: 0.1s;
}

.history-paragraph.animate-on-scroll:nth-child(2) {
  transition-delay: 0.2s;
}

.history-paragraph.animate-on-scroll:nth-child(3) {
  transition-delay: 0.3s;
}

.history-paragraph.animate-on-scroll:nth-child(4) {
  transition-delay: 0.4s;
}

.history-stats.animate-on-scroll {
  transition-delay: 0.2s;
}

.history-stats.animate-on-scroll .stat-card {
  opacity: 0;
  transform: translateY(20px) scale(0.95);
  transition: opacity 0.5s ease-out, transform 0.5s ease-out;
}

.history-stats.animate-in .stat-card {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.history-stats.animate-in .stat-card:nth-child(1) {
  transition-delay: 0.1s;
}

.history-stats.animate-in .stat-card:nth-child(2) {
  transition-delay: 0.3s;
}

.history-stats.animate-in .stat-card:nth-child(3) {
  transition-delay: 0.5s;
}

/* Gallery Section Animations */
.gallery-header.animate-on-scroll {
  transition-delay: 0s;
}

.gallery-controls-wrapper.animate-on-scroll {
  transition-delay: 0.2s;
}

.gallery-container.animate-on-scroll {
  transition-delay: 0.3s;
}

.gallery-container.animate-on-scroll .gallery {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.8s ease-out, transform 0.8s ease-out;
}

.gallery-container.animate-in .gallery {
  opacity: 1;
  transform: translateY(0);
}

/* Footer Animations */
.footer-info.animate-on-scroll {
  transition-delay: 0.1s;
}

.footer-info.animate-on-scroll .footer-logo,
.footer-info.animate-on-scroll .footer-links,
.footer-info.animate-on-scroll .footer-contact {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.footer-info.animate-in .footer-logo {
  opacity: 1;
  transform: translateY(0);
  transition-delay: 0.1s;
}

.footer-info.animate-in .footer-links {
  opacity: 1;
  transform: translateY(0);
  transition-delay: 0.2s;
}

.footer-info.animate-in .footer-contact {
  opacity: 1;
  transform: translateY(0);
  transition-delay: 0.3s;
}

.footer-map.animate-on-scroll {
  transition-delay: 0.4s;
}

.footer-map.animate-on-scroll .map-container {
  opacity: 0;
  transform: scale(0.95) translateY(20px);
  transition: opacity 0.7s ease-out, transform 0.7s ease-out;
}

.footer-map.animate-in .map-container {
  opacity: 1;
  transform: scale(1) translateY(0);
}

.footer-bottom.animate-on-scroll {
  transition-delay: 0.5s;
}

@media (max-width: 968px) {
  .history-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .history-stats {
    position: static;
    flex-direction: row;
    flex-wrap: wrap;
  }
  
  .stat-card {
    flex: 1;
    min-width: 150px;
  }
}

/* Footer */
.footer {
  padding: 0;
  background: var(--bg-secondary);
  border-top: 1px solid var(--border);
}

.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 60px 24px 40px;
}

.footer-info {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 60px;
  margin-bottom: 50px;
}

.footer-logo h3 {
  font-size: 1.5rem;
  color: var(--primary);
  margin: 0 0 8px;
  letter-spacing: 0.1em;
  font-weight: 700;
}

.footer-subtitle {
  font-size: 0.75rem;
  color: var(--text-muted);
  margin: 0 0 20px;
  text-transform: uppercase;
  letter-spacing: 0.15em;
}

.footer-description {
  font-size: 0.95rem;
  color: var(--text-muted);
  line-height: 1.7;
  margin: 0;
  max-width: 400px;
}

.footer-links h4,
.footer-contact h4 {
  font-size: 1rem;
  color: var(--text);
  margin: 0 0 20px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.footer-links ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer-links ul li a {
  color: var(--text-muted);
  text-decoration: none;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  cursor: pointer;
}

.footer-links ul li a:hover {
  color: var(--primary);
  transform: translateX(4px);
}

.footer-contact p {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin: 0 0 8px;
  line-height: 1.6;
}

.footer-map {
  margin-bottom: 40px;
}

.footer-map h4 {
  font-size: 1rem;
  color: var(--text);
  margin: 0 0 20px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.map-container {
  width: 100%;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid var(--border);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  background: var(--card-bg);
}

.map-container iframe {
  display: block;
  width: 100%;
  height: 300px;
  border: none;
}

.footer-bottom {
  padding-top: 30px;
  border-top: 1px solid var(--border);
  text-align: center;
}

.footer-bottom p {
  color: var(--text-muted);
  font-size: 0.85rem;
  margin: 0;
}

@media (max-width: 968px) {
  .footer-info {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .footer-description {
    max-width: 100%;
  }
}

/* Responsive */
@media (max-width: 768px) {
  .header {
    padding: 0;
  }

  .header-content {
    padding: 14px 20px;
    flex-wrap: wrap;
    gap: 12px;
  }

  .logo h1 {
    font-size: 1.3rem;
  }

  .logo .subtitle {
    font-size: 0.65rem;
  }

  .logo::before {
    left: -8px;
  }

  .nav {
    gap: 4px;
    padding: 6px;
    flex-wrap: wrap;
    justify-content: center;
    width: 100%;
    margin-top: 8px;
  }

  .nav-link {
    font-size: 0.85rem;
    padding: 8px 16px;
  }
}

@media (max-width: 480px) {
  .header-content {
    padding: 12px 16px;
  }

  .logo h1 {
    font-size: 1.1rem;
  }

  .nav {
    gap: 2px;
    padding: 4px;
  }

  .nav-link {
    font-size: 0.8rem;
    padding: 6px 12px;
  }

  .hero {
    padding: 100px 20px 60px;
  }

  .gallery-controls {
    gap: 16px;
  }

  .category-filters {
    justify-content: center;
  }
  
  .gallery-header {
    padding: 60px 20px 40px;
  }
  
  .gallery-controls-wrapper {
    padding: 0 20px 32px;
  }
  
  .history-content {
    grid-template-columns: 1fr;
  }
  
  .history-stats {
    flex-direction: row;
    flex-wrap: wrap;
  }
  
  .stat-card {
    flex: 1;
    min-width: 120px;
  }
}
</style>

