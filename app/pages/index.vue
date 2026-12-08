<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

// --- Types & Interfaces ---
interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  address?: string
  complete_address?: {
    street?: string
    city?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  phone?: string
  web_site?: string
  open_hours?: Record<string, string[]>
  review_count?: number
  review_rating?: number
  thumbnail?: string
  images?: string[]
  latitude?: number
  longitude?: number
  longtitude?: number
  timezone?: string
  user_reviews?: Array<{
    review_id: string
    Name?: string
    Rating?: number
    Description?: string
    text_original?: string
    published_at?: string
    ProfilePicture?: string
    Images?: string[]
  }>
  about?: Array<{
    id: string
    name: string
    options: Array<{ name: string; enabled: boolean }>
  }>
}

// --- Data Fetching ---
const { data: live } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

// --- Defensive Normalization Helpers ---
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? val as T[] : [])
const safeNum = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const b = computed(() => {
  const d = live.value
  return {
    title: cleanString(d?.title) || 'Gohar Jatoi',
    category: cleanString(d?.category) || 'Attorney',
    categories: safeArray<string>(d?.categories).filter(c => cleanString(c)),
    address: cleanString(d?.address),
    city: cleanString(d?.complete_address?.city),
    phone: cleanString(d?.phone),
    rating: safeNum(d?.review_rating),
    reviewCount: safeNum(d?.review_count),
    hours: d?.open_hours || {},
    reviews: safeArray<any>(d?.user_reviews).filter(r => cleanString(r.Description || r.text_original)),
    thumbnail: d?.thumbnail,
    images: safeArray<string>(d?.images),
    lat: safeNum(d?.latitude),
    lng: safeNum(d?.longitude ?? d?.longtitude),
    amenities: safeArray<any>(d?.about)
      .find(a => a.id === 'accessibility')
      ?.options?.filter((o: any) => o.enabled)
      .map((o: any) => o.name) || []
  }
})

// --- SEO & Meta ---
const pageTitle = computed(() => `${b.value.title} | ${b.value.category}${b.value.city ? ' in ' + b.value.city : ''}`)
const pageDesc = computed(() => `Professional legal services by ${b.value.title}. Specializing in Civil, Criminal, and Family Law in Lahore. Highly rated Advocate High Court.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- Schema.Org ---
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: live.value?.complete_address?.street,
      addressLocality: b.value.city,
      postalCode: live.value?.complete_address?.postal_code,
      addressCountry: live.value?.complete_address?.country
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount || 0
    } : undefined
  })
])

// --- UI State ---
const isMenuOpen = ref(false)
const mounted = ref(false)
const todayDay = ref('')
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  window.addEventListener('keydown', handleEsc)
})

onUnmounted(() => {
  if (import.meta.client) {
    window.removeEventListener('keydown', handleEsc)
  }
})

const handleEsc = (e: KeyboardEvent) => {
  if (e.key === 'Escape') isMenuOpen.value = false
}

const navLinks = [
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

const handleFormSubmit = () => {
  if (form.value.website) {
    contactStatus.value = 'success'
    return
  }

  const email = 'jatoigohar@gmail.com' // Derived from data or known contact
  const subject = encodeURIComponent(`Legal Inquiry from ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${email}?subject=${subject}&body=${body}`
  contactStatus.value = 'success'
}

const mapUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY_IF_NEEDED&q=${b.value.lat},${b.value.lng}`
  }
  return ''
})

const googleMapsLink = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

definePageMeta({ colorMode: 'light' })
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900" 
    style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
              <UIcon name="i-lucide-scale" class="text-white size-6" />
            </div>
            <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">Gohar Jatoi</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.label }}
            </a>
            <UButton :to="`tel:${b.phone}`" color="primary" class="rounded-full px-6">
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <button @click="isMenuOpen = !isMenuOpen" 
            class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-100 focus:outline-hidden"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
              @click="isMenuOpen = false"
              class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-lg">
              {{ link.label }}
            </a>
            <div class="pt-4 px-3">
              <UButton block size="xl" :to="`tel:${b.phone}`" color="primary" class="rounded-xl">
                Call Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-blue-50 text-blue-700 rounded-full text-sm font-semibold">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Advocate High Court</span>
              </div>
              
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Professional Legal Advocacy & Justice in Lahore
              </h1>
              
              <p class="text-lg md:text-xl text-slate-600 leading-relaxed text-pretty">
                Gohar Jatoi offers expert legal representation across civil, criminal, and family law. Committed to integrity, hard work, and achieving the best outcomes for every client.
              </p>

              <div class="flex flex-col sm:flex-row gap-4">
                <UButton size="xl" :to="`tel:${b.phone}`" color="primary" class="rounded-xl px-8 py-4 font-bold shadow-lg shadow-blue-900/20">
                  <template #leading>
                    <UIcon name="i-lucide-phone" />
                  </template>
                  Consult Now
                </UButton>
                <UButton size="xl" variant="outline" to="#contact" class="rounded-xl px-8 py-4 font-bold">
                  Send Message
                </UButton>
              </div>

              <div v-if="b.rating" class="flex items-center gap-6 pt-4">
                <div class="flex flex-col">
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-sm text-slate-500 font-medium mt-1">{{ b.reviewCount }} Perfect 5-Star Reviews</span>
                </div>
                <div class="h-10 w-px bg-slate-200"></div>
                <div class="text-sm text-slate-500 font-medium">
                  Verified Local Business<br/>Lahore, PK
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl bg-slate-100 border-8 border-white">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display='none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-(--brand-soft)">
                  <UIcon name="i-lucide-scale" class="size-32 text-(--brand-ink)/20" />
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block max-w-[240px]">
                <p class="text-sm font-bold text-slate-900 italic">"Highly recommend for exceptional legal expertise and professionalism."</p>
                <p class="text-xs text-slate-500 mt-2">— Mati Pitafi</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Comprehensive Legal Services</h2>
            <p class="text-lg text-slate-600">Expertise across a wide range of legal domains, providing strategic and effective representation.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="cat in b.categories" :key="cat" class="bg-white p-6 rounded-2xl border border-slate-200 hover:border-(--brand) transition-all group">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-4 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-gavel" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="font-bold text-lg text-slate-900 mb-2">{{ cat }}</h3>
              <p class="text-sm text-slate-500 leading-relaxed">Dedicated legal advocacy tailored to your specific case requirements and goals.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us -->
      <section id="about" class="py-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="relative z-10 grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="aspect-4/5 rounded-2xl bg-blue-600 shadow-xl flex items-end p-6">
                    <p class="text-white font-bold text-lg">Integrity & Justice</p>
                  </div>
                  <div class="aspect-square rounded-2xl bg-slate-100 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=800" alt="Law" class="w-full h-full object-cover grayscale opacity-50" />
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="aspect-square rounded-2xl bg-slate-100 overflow-hidden">
                     <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=800" alt="Consultation" class="w-full h-full object-cover" />
                  </div>
                  <div class="aspect-4/5 rounded-2xl bg-slate-900 shadow-xl flex items-end p-6">
                    <p class="text-white font-bold text-lg">Result Oriented</p>
                  </div>
                </div>
              </div>
              <div class="absolute -z-10 top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 size-full bg-(--brand-soft) rounded-full blur-3xl opacity-50"></div>
            </div>

            <div class="space-y-8">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 leading-tight">Representing Your Interests with Sharp Legal Insight</h2>
              <p class="text-lg text-slate-600">
                Advocate Gohar Jatoi is a highly respected legal professional in Lahore, known for his intelligence, hard work, and deep understanding of the law. He specializes in high-stakes litigation and trial advocacy at the High Court level.
              </p>
              
              <ul class="space-y-4">
                <li v-for="point in [
                  'Strategic and clear path forward for every case',
                  'Flawless preparation and sharp courtroom presence',
                  'Proven track record in bail matters and complex litigation',
                  'Competent, honest, and highly cooperative approach'
                ]" :key="point" class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 shrink-0 mt-0.5" />
                  <span class="text-slate-700 font-medium">{{ point }}</span>
                </li>
              </ul>

              <div v-if="b.amenities.length" class="pt-6">
                <h4 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-4">Accessibility Features</h4>
                <div class="flex flex-wrap gap-2">
                  <span v-for="item in b.amenities" :key="item" class="px-3 py-1 bg-slate-100 text-slate-600 text-xs font-semibold rounded-full border border-slate-200">
                    {{ item }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-bold mb-4">What Our Clients Say</h2>
              <p class="text-slate-400 text-lg">Trusted by individuals across Pakistan for reliable legal representation and sincere professional guidance.</p>
            </div>
            <div class="flex flex-col items-center md:items-end">
              <div class="text-5xl font-bold mb-2">5.0</div>
              <div class="flex gap-1 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400" />
              </div>
              <div class="text-slate-400 text-sm font-medium">Based on {{ b.reviewCount }} Google Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700 hover:border-slate-500 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-700" />
                <div>
                  <div class="font-bold">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-slate-300 leading-relaxed italic line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            <!-- Hours -->
            <div class="bg-slate-50 p-8 md:p-12 rounded-3xl">
              <h2 class="text-2xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Office Hours
              </h2>
              <div class="space-y-4">
                <div v-for="(times, day) in b.hours" :key="day" 
                  class="flex justify-between items-center py-3 border-b border-slate-200 last:border-0"
                  :class="{ 'font-bold text-(--brand-ink)': mounted && todayDay === day }">
                  <span class="text-slate-700">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span v-for="t in times" :key="t" class="text-slate-900">{{ t }}</span>
                  </div>
                </div>
              </div>
              <div class="mt-8 p-4 bg-white rounded-xl border border-slate-200 text-sm text-slate-500">
                <UIcon name="i-lucide-info" class="size-4 inline-block mr-1 text-blue-500" />
                Please note that Sunday is typically closed. Emergency consultations available on request.
              </div>
            </div>

            <!-- Location -->
            <div id="location" class="flex flex-col">
              <div class="mb-8">
                <h2 class="text-2xl font-bold mb-4 flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                  Our Location
                </h2>
                <p class="text-slate-600 mb-6">{{ b.address }}</p>
                <div class="flex flex-wrap gap-4">
                  <UButton :to="googleMapsLink" target="_blank" color="primary" class="rounded-xl">
                    Get Directions
                  </UButton>
                  <UButton :to="`tel:${b.phone}`" variant="outline" class="rounded-xl">
                    Call Office
                  </UButton>
                </div>
              </div>
              
              <div class="flex-grow rounded-3xl overflow-hidden shadow-inner bg-slate-100 min-h-[300px]">
                <iframe
                  v-if="b.lat && b.lng"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.lat},${b.lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                ></iframe>
                <div v-else class="size-full flex items-center justify-center p-8 text-center text-slate-400">
                  Map coordinates not available. Please use the address provided above.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-blue-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-6">Schedule a Consultation</h2>
              <p class="text-blue-200 text-lg mb-10">
                Contact our chambers for professional legal advice and dedicated representation. We are ready to assist you with your legal challenges.
              </p>

              <div class="space-y-6">
                <div v-if="b.phone" class="flex items-center gap-4 group">
                  <div class="size-12 bg-blue-800 rounded-full flex items-center justify-center group-hover:bg-blue-700 transition-colors">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-blue-300">Call Directly</div>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:underline">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex items-center gap-4 group">
                  <div class="size-12 bg-blue-800 rounded-full flex items-center justify-center group-hover:bg-blue-700 transition-colors">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-blue-300">Email Us</div>
                    <div class="text-xl font-bold">jatoigohar@gmail.com</div>
                  </div>
                </div>
                <div class="flex items-center gap-4 group">
                  <div class="size-12 bg-blue-800 rounded-full flex items-center justify-center group-hover:bg-blue-700 transition-colors">
                    <UIcon name="i-lucide-building" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-blue-300">Chambers Address</div>
                    <div class="text-lg font-medium leading-tight">{{ b.address }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-10 rounded-3xl text-slate-900 shadow-2xl">
              <form v-if="contactStatus !== 'success'" @submit.prevent="handleFormSubmit" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input v-model="form.name" type="text" id="name" required maxlength="100" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input v-model="form.email" type="email" id="email" required maxlength="254" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="form.phone" type="tel" id="phone" maxlength="30" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all" />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Inquiry *</label>
                  <textarea v-model="form.message" id="message" rows="4" required maxlength="2000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-600 focus:border-transparent outline-hidden transition-all"></textarea>
                </div>
                
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />

                <div class="pt-2">
                  <button type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all active:scale-[0.98]">
                    Open Email Application
                  </button>
                  <p class="text-xs text-slate-500 mt-4 text-center">
                    This form will open your default email application with the message prepared.
                  </p>
                </div>
              </form>

              <div v-else class="text-center py-12 space-y-6">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold">Email Ready to Send</h3>
                <p class="text-slate-600">
                  Your email application should have opened. If it did not, please contact us directly at <br/>
                  <span class="font-bold text-(--brand-ink)">jatoigohar@gmail.com</span>
                </p>
                <UButton @click="contactStatus = 'idle'" variant="soft" class="rounded-xl">Go Back</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="(faq, idx) in [
              { q: 'What areas of law do you specialize in?', a: 'Advocate Gohar Jatoi specializes in a wide range of legal areas including Civil, Criminal, Family, Divorce, and Estate Planning law, representing clients at the High Court.' },
              { q: 'How can I schedule a consultation?', a: 'You can schedule a consultation by calling us directly at +92 333 6455851 or by using the contact form on our website.' },
              { q: 'What are your office hours?', a: 'Our chambers are open 24 hours from Monday to Saturday to accommodate urgent legal matters. We are closed on Sundays.' },
              { q: 'Where are your chambers located?', a: 'We are located at Patiala Ground, Salam Chambers, Link McLeod Rd, Lahore, Pakistan.' }
            ]" :key="idx" class="bg-white rounded-2xl border border-slate-200 overflow-hidden group">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-900 group-open:bg-slate-50 transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="p-6 text-slate-600 leading-relaxed border-t border-slate-100">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-white size-5" />
              </div>
              <span class="font-bold text-lg tracking-tight">Gohar Jatoi</span>
            </div>
            <p class="text-slate-500 text-sm leading-relaxed">
              Professional legal advocacy in Lahore. High Court representation with a focus on integrity, intelligence, and justice.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-600 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5 text-slate-400" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-400" />
                <a :href="`tel:${b.phone}`" class="hover:underline">{{ b.phone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6">Legal Focus</h4>
            <div class="flex flex-wrap gap-2">
              <UBadge v-for="cat in b.categories.slice(0, 4)" :key="cat" variant="soft" class="rounded-lg">
                {{ cat }}
              </UBadge>
            </div>
          </div>
        </div>

        <div class="flex flex-col md:flex-row justify-between items-center gap-6 pt-8 border-t border-slate-100 text-xs text-slate-400 uppercase tracking-widest font-semibold">
          <div>&copy; {{ new Date().getFullYear() }} Gohar Jatoi Advocate. All rights reserved.</div>
          <div class="flex gap-8">
            <a :href="googleMapsLink" target="_blank" class="hover:text-(--brand-ink)">Google Maps</a>
            <span v-if="b.rating">Rating: {{ b.rating }}/5.0</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom,16px)] z-50 shadow-[0_-8px_30px_rgb(0,0,0,0.04)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton block size="xl" :to="`tel:${b.phone}`" color="primary" class="rounded-xl font-bold py-4">
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton block size="xl" :to="googleMapsLink" target="_blank" variant="outline" class="rounded-xl font-bold py-4">
          <template #leading>
            <UIcon name="i-lucide-map" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors - Tailwind v4 compatible usage */
:root {
  --brand: #1e3a8a;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }

/* Ensure content doesn't get hidden behind sticky bar */
main {
  padding-bottom: 5rem;
}
@media (min-width: 768px) {
  main {
    padding-bottom: 0;
  }
}
</style>
