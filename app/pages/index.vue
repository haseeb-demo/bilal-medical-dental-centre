
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Bilal Medical & Dental Centre',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'R-620 opposite Waheed Real Estate Agency Jam-e-kausar, Hospital Street, Napier Quarter, Karachi, Pakistan',
  phone: '+92 321 8221070',
  review_count: 1,
  review_rating: 5,
  latitude: 24.860734299999997,
  longitude: 67.0011364,
  complete_address: {
    borough: 'Napier Quarter',
    street: 'R-620 opposite Waheed Real Estate Agency Jam-e-kausar, Hospital Street',
    city: 'Karachi',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'Sadia Nizam',
      Rating: 5,
      Description: 'Excellent care and professional dental services.',
      published_at: '2021-11-26T07:18:26.098651Z'
    }
  ]
})

const businessTitle = computed(() => b.value?.title || 'Bilal Medical & Dental Centre')
const category = computed(() => b.value?.category || 'Dental Clinic')
const phone = computed(() => b.value?.phone || '')
const address = computed(() => b.value?.address || '')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const borough = computed(() => b.value?.complete_address?.borough || '')
const reviewRating = computed(() => b.value?.review_rating || 5)
const reviewCount = computed(() => b.value?.review_count || 1)

const reviewsList = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r && (r.Description || r.text_original || r.text_translated))
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number' && Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = b.value?.address || b.value?.title
  if (typeof addr === 'string' && addr.trim()) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (typeof lat === 'number' && typeof lon === 'number') {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lon}`
  }
  const addr = b.value?.address
  if (typeof addr === 'string' && addr.trim()) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  }
  return ''
})

const currentYear = new Date().getFullYear()

useSeoMeta({
  title: `${businessTitle.value} | ${category.value} in ${city.value}`,
  description: `Professional medical and dental care services at ${businessTitle.value} in ${city.value}. Contact us for appointments and patient care.`,
  ogTitle: `${businessTitle.value} | ${category.value}`,
  ogDescription: `Professional medical and dental care services at ${businessTitle.value} in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${category.value}`,
  twitterDescription: `Professional medical and dental care services at ${businessTitle.value} in ${city.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || address.value,
      addressLocality: city.value,
      addressRegion: b.value?.complete_address?.state || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: (b.value?.latitude && b.value?.longitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    priceRange: '$$'
  })
])

const mobileMenuOpen = ref(false)

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been successfully prepared.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'info@bilalmedicaldental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipientEmail}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = `Unable to open email app. Please contact us directly at ${recipientEmail}.`
  }
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-semibold text-lg sm:text-xl tracking-tight text-stone-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">BM</span>
          <span class="truncate max-w-[240px] sm:max-w-none">{{ businessTitle }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-lg bg-(--brand-soft) text-(--brand-ink) hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ phone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-lg bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Reviews</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Location</a>
        <a href="#contact" @click="closeMobileMenu" class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 flex flex-col gap-2">
          <a v-if="phone" :href="`tel:${phone}`" class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-lg bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            {{ phone }}
          </a>
          <a href="#contact" @click="closeMobileMenu" class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-lg bg-(--brand) text-white">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/50 to-stone-50 py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100/80 text-teal-900 text-xs sm:text-sm font-medium">
              <UIcon name="i-lucide-shield-check" class="size-4" />
              <span>Professional Healthcare & Dental Practice</span>
            </div>
            
            <h1 class="text-4xl sm:text-6xl font-bold tracking-tight text-stone-900 text-balance">
              {{ businessTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-600 text-pretty leading-relaxed">
              Dedicated healthcare and dental care services located in {{ borough ? `${borough}, ` : '' }}{{ city }}. Committed to your family's health, wellness, and confident smiles.
            </p>

            <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
              <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm">
                Get in Touch
              </a>
              <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-xl bg-white border border-stone-300 text-stone-700 hover:bg-stone-50 transition-colors shadow-xs">
                <UIcon name="i-lucide-map-pin" class="size-4 mr-2 text-stone-500" />
                Get Directions
              </a>
            </div>

            <div v-if="reviewRating" class="pt-6 flex items-center justify-center gap-2 text-sm text-stone-600">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <span class="font-semibold text-stone-900">{{ reviewRating }}/5</span>
              <span>({{ reviewCount }} verified review{{ reviewCount === 1 ? '' : 's' }})</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-stone-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">{{ reviewRating }}★</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Patient Satisfaction</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">Clinic</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Medical & Dental Care</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">{{ city }}</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Convenient Location</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">Patient-First</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Personalized Approach</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Professional medical and dental care you can trust.
              </h2>
              <p class="text-base sm:text-lg text-stone-600 leading-relaxed">
                {{ businessTitle }} provides quality healthcare and specialized dental treatments designed to keep your family healthy. Located centrally in {{ borough ? `${borough}, ` : '' }}{{ city }}, our practice focuses on thorough examinations, compassionate care, and professional treatments.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm sm:text-base text-stone-700"><strong class="font-semibold text-stone-900">Experienced Care:</strong> Dedicated practitioners focused on patient comfort and health outcomes.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm sm:text-base text-stone-700"><strong class="font-semibold text-stone-900">Comprehensive Services:</strong> General medical consultations and professional dental treatments under one roof.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm sm:text-base text-stone-700"><strong class="font-semibold text-stone-900">Accessible Location:</strong> Conveniently situated in {{ city }} with easy access for local patients.</p>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-6">
              <h3 class="text-xl font-bold text-stone-900">Quick Practice Information</h3>
              <div class="divide-y divide-stone-100 text-sm">
                <div class="py-3 flex justify-between items-center">
                  <span class="text-stone-500 font-medium">Primary Category</span>
                  <span class="font-semibold text-stone-900">{{ category }}</span>
                </div>
                <div v-if="phone" class="py-3 flex justify-between items-center">
                  <span class="text-stone-500 font-medium">Telephone</span>
                  <a :href="`tel:${phone}`" class="font-semibold text-(--brand) hover:underline">{{ phone }}</a>
                </div>
                <div v-if="address" class="py-3 flex justify-between items-center">
                  <span class="text-stone-500 font-medium">Address</span>
                  <span class="font-semibold text-stone-900 text-right max-w-[240px] truncate">{{ address }}</span>
                </div>
                <div class="py-3 flex justify-between items-center">
                  <span class="text-stone-500 font-medium">Patient Rating</span>
                  <span class="font-semibold text-stone-900">{{ reviewRating }}/5.0</span>
                </div>
              </div>
              <a href="#contact" class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors">
                Contact Practice
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="bg-stone-100/70 py-20 sm:py-28 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Medical & Dental Healthcare Services
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Providing reliable professional care tailored to your health and dental requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">General Medical Consultations</h3>
              <p class="text-stone-600 text-sm sm:text-base leading-relaxed">
                Professional health evaluations, general medical check-ups, and patient guidance provided in a welcoming clinical environment.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Dental Clinic Services</h3>
              <p class="text-stone-600 text-sm sm:text-base leading-relaxed">
                Specialized dental care, cleanings, and treatments designed to maintain optimal oral hygiene and dental health.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Patient Reviews
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              See what patients have to say about their experience at {{ businessTitle }}.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-1 max-w-2xl mx-auto gap-6">
            <div v-for="(review, index) in reviewsList" :key="review.review_id || index" class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-semibold flex items-center justify-center text-sm">
                    {{ review.Name ? review.Name.charAt(0).toUpperCase() : 'P' }}
                  </div>
                  <div>
                    <h4 class="font-semibold text-stone-900">{{ review.Name || 'Verified Patient' }}</h4>
                    <p class="text-xs text-stone-500" v-if="review.published_at">{{ new Date(review.published_at).toLocaleDateString() }}</p>
                  </div>
                </div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
              </div>
              <p class="text-stone-700 text-sm sm:text-base leading-relaxed italic">
                "{{ review.text_original || review.text_translated || review.Description }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-8">
            <p>Verified reviews reflect our commitment to quality patient care.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" v-if="mapEmbedUrl || address" class="bg-stone-100/70 py-20 sm:py-28 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Our Location</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Visit Our Practice
            </h2>
            <p v-if="address" class="text-stone-600 text-base sm:text-lg">
              {{ address }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 items-stretch">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-6 flex flex-col justify-between">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Practice Details</h3>
                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3" v-if="address">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ address }}</span>
                  </div>
                  <div class="flex items-center gap-3" v-if="phone">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${phone}`" class="font-medium text-stone-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0" />
                    <span>Contact us for appointment timings</span>
                  </div>
                </div>
              </div>
              <div v-if="directionsUrl" class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div v-if="mapEmbedUrl" class="lg:col-span-2 bg-white rounded-2xl border border-stone-200 shadow-xs overflow-hidden min-h-[350px]">
              <iframe 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0; min-height: 350px;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Practice Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Contact Us Today
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Have questions or need to schedule an appointment? Reach out to our team.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-start max-w-5xl mx-auto">
            <div class="bg-white p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-xs space-y-6">
              <h3 class="text-xl font-bold text-stone-900">Contact Information</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Connect with us directly via phone or visit our clinic during working hours.
              </p>
              
              <div class="space-y-4 text-sm text-stone-700">
                <div class="flex items-center gap-3" v-if="phone">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-500 font-medium">Phone Number</span>
                    <a :href="`tel:${phone}`" class="font-semibold text-stone-900 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3" v-if="address">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-500 font-medium">Location</span>
                    <span class="font-semibold text-stone-900">{{ address }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-xs">
              <h3 class="text-xl font-bold text-stone-900 mb-6">Send an Enquiry</h3>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-1.5">
                  <label for="name" class="block text-sm font-medium text-stone-700">Your Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-2.5 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm"
                    placeholder="Enter your full name"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="email" class="block text-sm font-medium text-stone-700">Email Address <span class="text-red-500">*</span></label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-2.5 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm"
                    placeholder="your.email@example.com"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="phone-input" class="block text-sm font-medium text-stone-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone-input" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-2.5 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm"
                    placeholder="Your phone number"
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-sm font-medium text-stone-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm resize-y"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formMessage" aria-live="polite" :class="['p-3 rounded-lg text-sm', formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200']">
                  {{ formMessage }}
                </div>

                <button 
                  type="submit" 
                  class="w-full h-11 inline-flex items-center justify-center px-6 py-2.5 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2"
                >
                  Send Message
                </button>

                <p class="text-xs text-stone-500 text-center pt-2">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4">
            <span class="text-lg font-bold text-white tracking-tight flex items-center gap-2">
              <span class="size-7 rounded-md bg-(--brand) text-white flex items-center justify-center text-xs">BM</span>
              {{ businessTitle }}
            </span>
            <p class="text-sm leading-relaxed text-stone-400">
              Professional medical and dental healthcare services dedicated to patient wellness in {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-white">Contact Info</h4>
            <div class="space-y-2 text-sm">
              <p v-if="address"><strong class="text-stone-300">Address:</strong> {{ address }}</p>
              <p v-if="phone"><strong class="text-stone-300">Phone:</strong> <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#" class="hover:text-stone-400">Privacy Policy</a>
            <a href="#" class="hover:text-stone-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white border-t border-stone-200 px-4 py-3 flex items-center justify-around gap-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xl bg-(--brand-soft) text-(--brand-ink) hover:bg-teal-100 transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Us
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4 mr-2" />
        Book Now
      </a>
    </div>

  </div>
</template>
