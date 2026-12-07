<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * ARCHETYPE: Dental Clinic
 * VISUAL DIRECTION: Clean, Medical, Trustworthy
 * ACCENT COLOR: Sky Blue (#0ea5e9)
 */

definePageMeta({
  colorMode: 'light'
})

// Single data source
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Computed business data with defensive normalization
const b = computed(() => {
  const data = live.value
  if (!data) return null

  const safeStr = (val: any) => (typeof val === 'string' ? val.trim() : '')
  const safeNum = (val: any) => {
    const n = Number(val)
    return Number.isFinite(n) ? n : null
  }

  return {
    title: safeStr(data.title) || 'The Dental Studio Clifton',
    category: safeStr(data.category) || 'Dental clinic',
    address: safeStr(data.address),
    complete_address: data.complete_address,
    phone: safeStr(data.phone),
    rating: safeNum(data.review_rating) || 5,
    reviewCount: safeNum(data.review_count) || 0,
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    hours: data.open_hours || {},
    thumbnail: safeStr(data.thumbnail),
    lat: safeNum(data.latitude),
    lng: safeNum(data.longitude) ?? safeNum(data.longtitude),
    timezone: safeStr(data.timezone) || 'Asia/Karachi',
    images: Array.isArray(data.images) ? data.images : [],
    plusCode: safeStr(data.plus_code),
    googleMapsLink: safeStr(data.link)
  }
})

// SEO & Metadata
const pageTitle = computed(() => {
  const city = b.value?.complete_address?.city || 'Karachi'
  return `${b.value?.title} | ${b.value?.category} in ${city}`
})

const pageDesc = computed(() => {
  return `Professional dental care at ${b.value?.title} in Clifton, Karachi. Highly rated for extraction, scaling, and polishing with a patient-centric approach.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

// Mandatory OG Declarations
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value?.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.lat && b.value?.lng ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    aggregateRating: b.value?.reviewCount ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// State for interaction
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

// Form handling
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const validateForm = () => {
  let isValid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message cannot be empty' : ''

  if (formErrors.name || formErrors.email || formErrors.message) {
    isValid = false
  }
  return isValid
}

const handleContactSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  const recipient = 'info@dentalstudio.com' // Fallback or provided
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Helpers
const formatDay = (day: string) => {
  const hours = b.value?.hours?.[day]
  if (!hours || !Array.isArray(hours) || hours.length === 0) return 'Closed'
  return hours.join(', ')
}

const navLinks = [
  { label: 'Services', to: '#services' },
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

const services = [
  { title: 'Tooth Extraction', icon: 'i-lucide-scissors', description: 'Safe and painless removal of problematic teeth.' },
  { title: 'Scaling & Polishing', icon: 'i-lucide-sparkles', description: 'Professional cleaning to maintain oral hygiene and a bright smile.' },
  { title: 'General Dentistry', icon: 'i-lucide-activity', description: 'Comprehensive checkups and dental care for the whole family.' }
]

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Map Helper
const mapUrl = computed(() => {
  if (b.value?.lat && b.value?.lng) {
    return `https://www.google.com/maps/embed/v1/view?key=NOT_NEEDED&center=${b.value.lat},${b.value.lng}&zoom=16`
  }
  if (b.value?.address) {
    return `https://www.google.com/maps?q=${encodeURIComponent(b.value.address)}&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (b.value?.lat && b.value?.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value?.address || b.value?.title || '')}`
})
</script>

<template>
  <div 
    class="min-h-screen font-sans text-neutral-900 bg-white selection:bg-sky-100 selection:text-sky-900"
    style="--brand: #0ea5e9; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;"
  >
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 rounded shadow-lg border border-neutral-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-1.5 rounded-lg">
            <UIcon name="i-lucide-stethoscope" class="size-6 text-white" />
          </div>
          <span class="font-bold text-lg tracking-tight text-neutral-900">{{ b?.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <a :href="`tel:${b?.phone}`" class="inline-flex items-center justify-center h-10 px-5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
            Call {{ b?.phone }}
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="lg:hidden p-2 rounded-md hover:bg-neutral-100 transition-colors" 
          @click="toggleMobileMenu"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="lg:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-xl px-4 py-6 flex flex-col gap-4">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to" 
            class="text-lg font-medium text-neutral-800 py-2 border-b border-neutral-50"
            @click="closeMobileMenu"
          >
            {{ link.label }}
          </a>
          <a :href="`tel:${b?.phone}`" class="mt-2 w-full inline-flex items-center justify-center h-12 rounded-xl bg-(--brand) text-white font-semibold shadow-md">
            Call Clinic
          </a>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-linear-to-b from-sky-50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 lg:items-center">
            <div class="max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-sky-100 shadow-xs mb-6">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs font-bold text-sky-900">{{ b?.rating }}.0 Rating</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight leading-tight mb-6 text-balance">
                {{ b?.title }}
              </h1>
              
              <p class="text-lg sm:text-xl text-neutral-600 mb-8 leading-relaxed text-pretty">
                Experience gentle, professional dental care in the heart of Clifton. From routine scaling to painless extractions, we prioritize your comfort and oral health.
              </p>

              <div class="flex flex-col sm:flex-row gap-4">
                <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg">
                  Book Appointment
                </a>
                <a href="#services" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white text-neutral-700 font-bold text-lg border border-neutral-200 hover:bg-neutral-50 transition-all shadow-sm">
                  View Services
                </a>
              </div>

              <div class="mt-10 flex items-center gap-4 text-sm text-neutral-500">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
                  <span>Clifton, Karachi</span>
                </div>
                <div class="size-1 rounded-full bg-neutral-300"></div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
                  <span>Mon - Sat: 10AM - 8PM</span>
                </div>
              </div>
            </div>

            <div class="relative lg:h-[500px]">
              <div class="absolute inset-0 bg-sky-200 rounded-3xl rotate-2 opacity-20 -z-10"></div>
              <div class="h-full rounded-3xl overflow-hidden shadow-2xl border border-white/50 relative">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="`${b?.title} clinic entrance`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e: Event) => (e.target as HTMLImageElement).style.display = 'none'"
                >
                <div v-else class="w-full h-full bg-sky-100 flex items-center justify-center">
                  <UIcon name="i-lucide-hospital" class="size-32 text-sky-300" />
                </div>
                
                <!-- Floating Info -->
                <div class="absolute bottom-6 right-6 left-6 bg-white/90 backdrop-blur-sm p-4 rounded-2xl shadow-lg border border-white max-w-sm ml-auto">
                  <p class="text-sm font-bold text-(--brand-ink) mb-1">Clinic Highlight</p>
                  <p class="text-xs text-neutral-600">"Dr. Karishma handled everything with great skill and patience. Painless treatment." — Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-3">Our Services</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-neutral-900 mb-4">Complete Oral Healthcare</p>
            <p class="text-lg text-neutral-600">We offer a range of specialized dental treatments delivered with precision and a gentle touch.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group p-8 rounded-3xl bg-white border border-neutral-100 shadow-xs hover:shadow-xl hover:border-sky-100 transition-all duration-300"
            >
              <div class="size-14 rounded-2xl bg-sky-50 flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-7 text-(--brand) group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
              <p class="text-neutral-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us Section -->
      <section id="about" class="py-20 lg:py-32 bg-neutral-50 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="aspect-square rounded-3xl bg-sky-200 overflow-hidden shadow-sm">
                    <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Dental Care" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer">
                    <div v-else class="w-full h-full bg-(--brand-soft)"></div>
                  </div>
                  <div class="aspect-4/5 rounded-3xl bg-neutral-200 overflow-hidden shadow-sm">
                    <div class="w-full h-full bg-linear-to-br from-sky-400 to-sky-600 p-6 flex flex-col justify-end">
                      <p class="text-white font-bold text-2xl">Karachi's Best Care</p>
                    </div>
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="aspect-4/5 rounded-3xl bg-neutral-200 overflow-hidden shadow-sm">
                    <div class="w-full h-full bg-white p-6 flex flex-col justify-center items-center text-center">
                      <span class="text-4xl font-black text-(--brand)">5.0</span>
                      <span class="text-sm font-medium text-neutral-500 uppercase tracking-widest mt-2">Rating</span>
                    </div>
                  </div>
                  <div class="aspect-square rounded-3xl bg-sky-100 overflow-hidden shadow-sm">
                    <div class="w-full h-full flex items-center justify-center">
                      <UIcon name="i-lucide-award" class="size-20 text-sky-300" />
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="order-1 lg:order-2">
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 mb-6 leading-tight">
                Patient Comfort is Our Highest Priority
              </h2>
              <div class="space-y-6 text-lg text-neutral-600 leading-relaxed">
                <p>
                  At {{ b?.title }}, we understand that dental visits can be intimidating. Our team, led by compassionate professionals like Dr. Karishma, is dedicated to making every procedure as comfortable and stress-free as possible.
                </p>
                <ul class="space-y-4">
                  <li class="flex items-start gap-3">
                    <div class="mt-1 bg-sky-100 p-1 rounded-full">
                      <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                    </div>
                    <span>Modern, clean, and pleasant clinic environment.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="mt-1 bg-sky-100 p-1 rounded-full">
                      <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                    </div>
                    <span>Expert guidance for smooth and quick recovery.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="mt-1 bg-sky-100 p-1 rounded-full">
                      <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                    </div>
                    <span>Conveniently located in Block 8, Clifton.</span>
                  </li>
                </ul>
              </div>
              <div class="mt-10">
                <a :href="`tel:${b?.phone}`" class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-white border border-neutral-200 text-neutral-700 font-bold hover:shadow-md transition-all">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  {{ b?.phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div class="max-w-2xl">
              <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-3">Testimonials</h2>
              <p class="text-3xl sm:text-4xl font-extrabold text-neutral-900 mb-4">Patient Experiences</p>
              <p class="text-lg text-neutral-600">Hear directly from those who have trusted us with their smiles.</p>
            </div>
            <div class="flex items-center gap-4 p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="text-center">
                <p class="text-3xl font-black text-neutral-900 leading-none">5.0</p>
                <p class="text-xs font-bold text-neutral-500 uppercase mt-1">Average</p>
              </div>
              <div class="w-px h-10 bg-neutral-200"></div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-sm font-medium text-neutral-600">Based on {{ b?.reviewCount }} reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="review in b?.reviews?.filter(r => r.Description || r.text_original).slice(0, 6)" 
              :key="review.review_id"
              class="p-6 rounded-3xl bg-white border border-neutral-100 shadow-xs flex flex-col"
            >
              <div class="flex items-center gap-3 mb-4">
                <div class="size-10 rounded-full overflow-hidden bg-sky-50 flex items-center justify-center border border-sky-100">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer">
                  <span v-else class="text-sm font-bold text-sky-700">{{ review.Name?.charAt(0) }}</span>
                </div>
                <div>
                  <p class="text-sm font-bold text-neutral-900">{{ review.Name }}</p>
                  <p class="text-xs text-neutral-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-3">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <blockquote class="text-neutral-700 text-sm leading-relaxed grow italic">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="location" class="py-20 lg:py-32 bg-neutral-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-extrabold mb-8">Visit Our Clinic</h2>
              
              <div class="space-y-8">
                <div>
                  <h3 class="flex items-center gap-2 text-sky-400 font-bold mb-4 uppercase text-xs tracking-widest">
                    <UIcon name="i-lucide-clock" class="size-4" />
                    Opening Hours
                  </h3>
                  <div class="grid grid-cols-1 gap-3">
                    <div 
                      v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" 
                      :key="day"
                      class="flex justify-between items-center py-2 border-b border-white/10"
                      :class="{ 'text-sky-300 font-bold': mounted && day === todayDay }"
                    >
                      <span class="text-neutral-400">{{ day }}</span>
                      <span>{{ formatDay(day) }}</span>
                    </div>
                  </div>
                </div>

                <div>
                  <h3 class="flex items-center gap-2 text-sky-400 font-bold mb-4 uppercase text-xs tracking-widest">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                    Our Address
                  </h3>
                  <p class="text-lg text-neutral-300 mb-4">{{ b?.address }}</p>
                  <div class="flex flex-wrap gap-4">
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white text-neutral-900 font-bold text-sm hover:bg-neutral-100 transition-all">
                      <UIcon name="i-lucide-navigation" class="size-4" />
                      Get Directions
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] lg:h-[550px] w-full rounded-3xl overflow-hidden shadow-2xl relative bg-neutral-800">
              <iframe
                v-if="mapUrl"
                :src="mapUrl"
                class="w-full h-full grayscale-[0.2] invert-[0.05]"
                style="border:0;"
                allowfullscreen="true"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center text-center p-8">
                <UIcon name="i-lucide-map" class="size-16 text-neutral-700 mb-4" />
                <p class="text-neutral-500">Map view is currently unavailable.<br>Please see the address listed.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 mb-6">Contact Us</h2>
              <p class="text-lg text-neutral-600 mb-10">Have questions about a treatment or want to schedule a visit? Fill out the form or reach out directly.</p>
              
              <div class="space-y-6">
                <div class="flex gap-4 p-6 rounded-3xl bg-sky-50 border border-sky-100">
                  <div class="bg-white p-3 rounded-2xl shadow-sm h-fit">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-sky-900 mb-1 uppercase tracking-wider">Call Us</p>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-neutral-900 hover:text-(--brand) transition-colors">{{ b?.phone }}</a>
                  </div>
                </div>

                <div class="flex gap-4 p-6 rounded-3xl bg-neutral-50 border border-neutral-100">
                  <div class="bg-white p-3 rounded-2xl shadow-sm h-fit">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-neutral-500 mb-1 uppercase tracking-wider">Location</p>
                    <p class="text-lg font-medium text-neutral-900">{{ b?.complete_address?.borough || 'Clifton' }}, {{ b?.complete_address?.city }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-xl">
              <form @submit.prevent="handleContactSubmit" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" aria-hidden="true">
                </div>

                <div v-if="formStatus === 'success'" class="p-6 rounded-2xl bg-green-50 border border-green-100 text-green-800" aria-live="polite">
                  <div class="flex gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-6 shrink-0" />
                    <div>
                      <p class="font-bold">Message Ready!</p>
                      <p class="text-sm">Your email application should have opened. If it did not, please contact us at {{ b?.phone }}.</p>
                    </div>
                  </div>
                </div>

                <div v-else class="space-y-5">
                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-1.5">
                      <label for="name" class="block text-sm font-bold text-neutral-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100" 
                        autocomplete="name"
                        :aria-invalid="!!formErrors.name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-sky-100 outline-hidden transition-all"
                      >
                      <p v-if="formErrors.name" class="text-xs text-red-600 font-medium">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="block text-sm font-bold text-neutral-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254" 
                        autocomplete="email"
                        :aria-invalid="!!formErrors.email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-sky-100 outline-hidden transition-all"
                      >
                      <p v-if="formErrors.email" class="text-xs text-red-600 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone" class="block text-sm font-bold text-neutral-700">Phone (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30" 
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-sky-100 outline-hidden transition-all"
                    >
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="block text-sm font-bold text-neutral-700">Your Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      :aria-invalid="!!formErrors.message"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-200 focus:border-(--brand) focus:ring-2 focus:ring-sky-100 outline-hidden transition-all resize-none"
                    ></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-600 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <p class="text-xs text-neutral-400 italic">This form will open your email application to send the message.</p>
                  
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-md disabled:opacity-50"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>Send Message</span>
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-50 pt-20 pb-10 border-t border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-12 gap-12 mb-16">
          <div class="lg:col-span-4">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-(--brand) p-1.5 rounded-lg">
                <UIcon name="i-lucide-stethoscope" class="size-5 text-white" />
              </div>
              <span class="font-bold text-lg tracking-tight">{{ b?.title }}</span>
            </div>
            <p class="text-neutral-600 mb-8 max-w-sm">
              Providing modern, compassionate dental services in Karachi. Your journey to a healthier, brighter smile starts here.
            </p>
            <div class="flex gap-4">
              <a :href="b?.googleMapsLink" target="_blank" rel="noopener noreferrer" class="size-10 rounded-full bg-white border border-neutral-200 flex items-center justify-center text-neutral-500 hover:text-(--brand) transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>

          <div class="lg:col-span-2">
            <p class="font-bold text-neutral-900 mb-6 uppercase text-xs tracking-widest">Navigation</p>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-neutral-600 hover:text-(--brand) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div class="lg:col-span-3">
            <p class="font-bold text-neutral-900 mb-6 uppercase text-xs tracking-widest">Contact</p>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-sky-500" />
                <a :href="`tel:${b?.phone}`" class="text-neutral-600 hover:text-(--brand)">{{ b?.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-sky-500" />
                <span class="text-neutral-600">{{ b?.address }}</span>
              </li>
            </ul>
          </div>

          <div class="lg:col-span-3">
            <p class="font-bold text-neutral-900 mb-6 uppercase text-xs tracking-widest">Working Hours</p>
            <ul class="space-y-2 text-sm text-neutral-600">
              <li class="flex justify-between">
                <span>Mon - Sat</span>
                <span>10:00 AM - 8:00 PM</span>
              </li>
              <li class="flex justify-between font-bold text-red-500">
                <span>Sunday</span>
                <span>Closed</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-neutral-400 font-medium uppercase tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-neutral-600">Privacy Policy</a>
            <a href="#" class="hover:text-neutral-600">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="lg:hidden fixed bottom-4 left-4 right-4 z-50 flex gap-3 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 inline-flex items-center justify-center gap-2 h-14 bg-(--brand) text-white font-bold rounded-2xl shadow-2xl">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Clinic
      </a>
      <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 h-14 bg-white text-neutral-800 font-bold border border-neutral-200 rounded-2xl shadow-2xl">
        <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
        Directions
      </a>
    </div>
  </div>
</template>

<style>
/* Custom typography refinements */
h1, h2, h3 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure branding variables are applied correctly */
:root {
  --brand: #0ea5e9;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #0c4a6e;
}
</style>
