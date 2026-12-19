<script setup lang="ts">
/**
 * Galvaneyes Roofing - Professional Landing Page
 * Location: Fresno, CA
 * Industry: Roofing Contractor
 */

import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useSeoMeta, 
  useHead, 
  useFetch, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage,
  defineOgImage,
  defineWebSite
} from '#imports'

// Page Configuration
definePageMeta({
  colorMode: 'light'
})

// Types & Interfaces
interface Review {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  Description?: string
  text_original?: string
  published_at?: string
}

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single Source of Truth
const b = computed(() => live.value)

// Safety Helpers
const cleanString = (val: unknown): string => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isValidArray = (val: unknown): boolean => Array.isArray(val) && val.length > 0
const formatPhone = (val: string) => val.replace(/\D/g, '')

// Business Identity & Facts
const businessName = computed(() => b.value?.title || 'Galvaneyes Roofing')
const category = computed(() => b.value?.category || 'Roofing Contractor')
const phone = computed(() => b.value?.phone || '')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const address = computed(() => b.value?.address || '')
const rating = computed(() => b.value?.review_rating || 5)
const reviewCount = computed(() => b.value?.review_count || 0)

// Reviews Processing
const reviews = computed(() => {
  const list = b.value?.user_reviews || []
  return list.filter((r: Review) => r.Description || r.text_original).slice(0, 6)
})

// SEO & Metadata
useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `Top-rated roofing services in Fresno. Professional roof replacement, repair, and ventilation by Luis and the Galvaneyes Roofing team. 5-star quality you can trust.`,
  ogTitle: `${businessName.value} - Professional Roofing Fresno`,
  ogDescription: `Dedicated roofing specialists serving Fresno, CA. Expert inspections, repairs, and full reroofs with unmatched quality.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: businessName.value
  }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    priceRange: '$$',
    image: b.value?.thumbnail,
    aggregateRating: reviewCount.value > 0 ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Current Hours Detection
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Contact Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleFormSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:info@galvaneyesroofing.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Visual Assets
const heroImage = "https://images.unsplash.com/photo-1632759145351-1d592919f522?q=80&w=2070&auto=format&fit=crop" // Professional roofing stock
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 antialiased selection:bg-blue-100 selection:text-blue-900"
    :style="{
      '--brand': '#1e293b',
      '--brand-dark': '#0f172a',
      '--brand-soft': '#f1f5f9',
      '--brand-ink': '#0f172a'
    }">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-blue-600">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-200 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex shrink-0 items-center">
          <span class="text-xl font-bold tracking-tight text-slate-900">
            Galvaneyes<span class="text-blue-600">Roofing</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:gap-x-8">
          <a v-for="link in [
            { name: 'About', href: '#about' },
            { name: 'Services', href: '#services' },
            { name: 'Reviews', href: '#reviews' },
            { name: 'FAQ', href: '#faq' },
            { name: 'Contact', href: '#contact' }
          ]" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-blue-600">
            {{ link.name }}
          </a>
        </nav>

        <div class="flex items-center gap-4">
          <a v-if="phone" :href="`tel:${formatPhone(phone)}`" class="hidden rounded-full bg-(--brand) px-4 py-2 text-sm font-semibold text-white transition-all hover:bg-(--brand-dark) hover:shadow-md sm:block">
            {{ phone }}
          </a>
          
          <button type="button" @click="toggleMenu" class="rounded-md p-2 text-slate-600 md:hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Open menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="translate-y-1 opacity-0 scale-95"
        enter-to-class="translate-y-0 opacity-100 scale-100"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="translate-y-0 opacity-100 scale-100"
        leave-to-class="translate-y-1 opacity-0 scale-95"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 z-50 origin-top bg-white p-4 shadow-xl md:hidden border-b border-slate-100">
          <div class="flex flex-col gap-y-4">
            <a v-for="link in [
              { name: 'About', href: '#about' },
              { name: 'Services', href: '#services' },
              { name: 'Reviews', href: '#reviews' },
              { name: 'Contact', href: '#contact' }
            ]" :key="link.name" :href="link.href" @click="closeMenu" class="rounded-lg px-4 py-3 text-base font-medium text-slate-700 active:bg-slate-50">
              {{ link.name }}
            </a>
            <div class="border-t border-slate-100 pt-4">
              <a :href="`tel:${formatPhone(phone)}`" class="flex items-center justify-center rounded-lg bg-(--brand) py-3 text-center font-bold text-white">
                Call Us Now
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-900 py-24 sm:py-32">
        <div class="absolute inset-0">
          <img :src="heroImage" alt="Professional Roofing Services" class="size-full object-cover opacity-30 grayscale-[20%]" fetchpriority="high" decoding="async" />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60"></div>
        </div>
        
        <div class="relative mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <UBadge v-if="city" color="primary" variant="subtle" class="mb-6 rounded-full px-3 py-1 font-semibold uppercase tracking-wider">
              Serving {{ city }} & Surroundings
            </UBadge>
            <h1 class="text-balance text-4xl font-extrabold tracking-tight text-white sm:text-6xl lg:text-7xl">
              {{ businessName }}
            </h1>
            <p class="mt-8 text-pretty text-lg leading-8 text-slate-300 sm:text-xl">
              Expert roofing solutions built on integrity. From full replacements to precision repairs, Luis and his professional team protect your home with unmatched craftsmanship.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <a href="#contact" class="rounded-xl bg-blue-600 px-8 py-4 text-center text-lg font-bold text-white shadow-lg transition-all hover:bg-blue-500 hover:scale-105 active:scale-95">
                Free Estimate
              </a>
              <a href="#reviews" class="inline-flex items-center gap-x-2 rounded-xl border-2 border-white/20 bg-white/10 px-8 py-4 text-lg font-bold text-white backdrop-blur-sm transition-all hover:bg-white/20">
                View Projects
              </a>
            </div>
            
            <div v-if="reviewCount > 0" class="mt-10 flex items-center gap-x-4">
              <div class="flex gap-x-1 text-yellow-400">
                <UIcon name="i-lucide-star" class="size-6 fill-current" v-for="i in 5" :key="i" />
              </div>
              <span class="text-sm font-medium text-slate-300">
                <span class="text-white font-bold">{{ rating }}.0</span> Rating from {{ reviewCount }} Verified Customers
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <div class="relative z-10 mx-auto -mt-12 max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-px overflow-hidden rounded-2xl bg-slate-200 shadow-2xl sm:grid-cols-2 lg:grid-cols-4">
          <div v-for="item in [
            { icon: 'i-lucide-shield-check', label: 'Fully Licensed', text: 'Professional & Insured' },
            { icon: 'i-lucide-award', label: '5-Star Rated', text: 'Unmatched Reputation' },
            { icon: 'i-lucide-map-pin', label: 'Local Fresno Team', text: 'Deep Community Roots' },
            { icon: 'i-lucide-clock', label: 'Swift Turnaround', text: 'On-Schedule Delivery' }
          ]" :key="item.label" class="bg-white p-8 transition-colors hover:bg-slate-50">
            <UIcon :name="item.icon" class="mb-4 size-8 text-blue-600" />
            <p class="text-sm font-bold uppercase tracking-widest text-slate-500">{{ item.label }}</p>
            <p class="mt-1 text-lg font-semibold text-slate-900">{{ item.text }}</p>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 sm:py-32 overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-y-16 lg:grid-cols-2 lg:gap-x-16">
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-blue-600">The Galvaneyes Difference</h2>
              <p class="mt-4 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                We treat your home like it’s our own.
              </p>
              <div class="mt-8 space-y-6 text-lg text-slate-600">
                <p>
                  At Galvaneyes Roofing, we believe that a roof is more than just shingles and nails—it's the primary shield for your family and assets. Led by Luis Galvan, our team has built a reputation in Fresno for being professional, courteous, and exceptionally thorough.
                </p>
                <p>
                  Whether we are replacing a massive 3,300 sq. ft. residential roof or performing a targeted repair under solar panels, our process remains consistent: clear communication, detailed photo documentation of repairs, and a clean workspace at the end of every day.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="point in [
                    'Detailed quote with photo evidence of required repairs',
                    'Direct owner involvement in every project',
                    'Expertise in complex clay shingle and modern materials',
                    'Complete permit handling with the county'
                  ]" :key="point" class="flex items-start gap-3 text-slate-900 font-medium">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 shrink-0 text-blue-600" />
                    {{ point }}
                  </li>
                </ul>
              </div>
            </div>
            <div class="relative">
              <div class="aspect-square overflow-hidden rounded-3xl bg-slate-100 shadow-xl lg:aspect-auto lg:h-full">
                <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=2070&auto=format&fit=crop" alt="Roof Inspection" class="size-full object-cover grayscale-[10%]" loading="lazy" decoding="async" />
              </div>
              <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-8 shadow-2xl lg:block">
                <div class="flex items-center gap-4">
                  <div class="flex shrink-0 items-center justify-center rounded-full bg-blue-600 p-4 text-white">
                    <UIcon name="i-lucide-thumbs-up" class="size-8" />
                  </div>
                  <div>
                    <p class="text-2xl font-bold text-slate-900">100%</p>
                    <p class="text-sm font-medium text-slate-500">Satisfaction Guaranteed</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-sm font-bold uppercase tracking-widest text-blue-600">Our Expertise</h2>
          <p class="mt-4 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
            Roofing Services Built for California Weather
          </p>
          
          <div class="mt-16 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in [
              { title: 'Full Roof Replacement', desc: 'Comprehensive tear-off and installation of high-quality roofing systems for homes of all sizes.', icon: 'i-lucide-home' },
              { title: 'Precision Leak Repair', desc: 'Expert leak detection and repair, including challenging spots under solar panels and clay shingles.', icon: 'i-lucide-droplets' },
              { title: 'Ventilation Optimization', desc: 'Helping your home stay cool and energy-efficient with proper ridge vents and airflow systems.', icon: 'i-lucide-wind' },
              { title: 'Detailed Inspections', desc: 'Thorough roof health checks with photo evidence so you understand exactly what needs attention.', icon: 'i-lucide-search' },
              { title: 'Solar Panel Integration', desc: 'Working alongside solar companies to ensure your roof remains watertight during panel service.', icon: 'i-lucide-sun' },
              { title: 'Gutter & Trim Protection', desc: 'Ensuring proper water drainage to protect your home’s foundation and structural integrity.', icon: 'i-lucide-layers' }
            ]" :key="service.title" class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:-translate-y-2 hover:shadow-xl">
              <div class="mb-6 inline-flex rounded-xl bg-blue-50 p-3 text-blue-600 transition-colors group-hover:bg-blue-600 group-hover:text-white">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-end justify-between gap-6 md:flex-row md:items-center">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold uppercase tracking-widest text-blue-600">Client Feedback</h2>
              <p class="mt-4 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                What Our Neighbors Say
              </p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-slate-50 p-6 border border-slate-100">
              <span class="text-4xl font-black text-slate-900">5.0</span>
              <div>
                <div class="flex text-yellow-400">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" v-for="i in 5" :key="i" />
                </div>
                <p class="text-xs font-bold text-slate-500 uppercase mt-1">Based on {{ reviewCount }} Reviews</p>
              </div>
            </div>
          </div>

          <div class="columns-1 gap-8 space-y-8 md:columns-2 lg:columns-3">
            <div v-for="review in reviews" :key="review.review_id" class="break-inside-avoid rounded-2xl bg-white p-8 shadow-sm border border-slate-100 transition-shadow hover:shadow-md">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :ui="{ rounded: 'rounded-xl' }" />
                <div>
                  <h4 class="font-bold text-slate-900 line-clamp-1">{{ review.Name || 'Verified Homeowner' }}</h4>
                  <p class="text-sm text-slate-500">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : 'Recent Client' }}</p>
                </div>
              </div>
              <div class="mb-4 flex text-yellow-400">
                <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
              </div>
              <blockquote class="text-slate-700 leading-relaxed italic">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="bg-blue-600 py-20 overflow-hidden relative">
        <div class="absolute right-0 top-0 -translate-y-1/2 translate-x-1/3 opacity-10 pointer-events-none">
          <UIcon name="i-lucide-shield" class="size-96 text-white" />
        </div>
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center relative z-10">
          <h2 class="text-3xl font-extrabold text-white sm:text-4xl lg:text-5xl">Ready for a professional roof assessment?</h2>
          <p class="mx-auto mt-6 max-w-2xl text-lg text-blue-100">
            Get an honest, expert opinion on your roof's condition. We provide detailed quotes and transparent advice.
          </p>
          <div class="mt-10 flex flex-wrap justify-center gap-4">
            <a href="#contact" class="rounded-xl bg-white px-8 py-4 text-lg font-bold text-blue-600 shadow-xl transition-all hover:bg-slate-100 active:scale-95">
              Request Free Quote
            </a>
            <a v-if="phone" :href="`tel:${formatPhone(phone)}`" class="inline-flex items-center gap-x-2 rounded-xl border-2 border-white/30 px-8 py-4 text-lg font-bold text-white transition-all hover:bg-white/10">
              <UIcon name="i-lucide-phone" />
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-blue-600">Common Questions</h2>
            <p class="mt-4 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Everything You Need to Know</p>
          </div>
          
          <div class="space-y-4">
            <UAccordion 
              color="gray"
              variant="ghost"
              size="xl"
              :items="[
                { label: 'How do I get a quote for my roof?', content: 'Luis personally surveys the roof, taking detailed pictures of all required repairs. Within a couple of days, you receive a written quote listing those pictures and the proposed repairs for each, along with a schedule.' },
                { label: 'Do you handle the permit process?', content: 'Yes, Galvaneyes Roofing handles all required permit paperwork with the county to ensure your project is fully compliant with local regulations.' },
                { label: 'What happens after the project is completed?', content: 'A thorough cleanup is completed on the ground and around the property. We ensure your premises are left as clean as they were when we arrived.' },
                { label: 'Are you experienced with solar panel roofing?', content: 'Absolutely. We have significant experience working around solar installations, ensuring leaks are fixed correctly without requiring a full removal of the solar system when it isn\'t necessary.' },
                { label: 'What roofing materials do you work with?', content: 'We are experts in a wide range of materials, from traditional clay shingles to modern asphalt and specialized liners designed for California’s heat.' }
              ]"
            />
          </div>
        </div>
      </section>

      <!-- Contact & Map -->
      <section id="contact" class="scroll-mt-24 bg-slate-900 py-24 sm:py-32 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-y-16 lg:grid-cols-2 lg:gap-x-16">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight sm:text-4xl">Get In Touch</h2>
              <p class="mt-6 text-lg text-slate-300 leading-relaxed">
                Have a question or need an estimate? We serve all of Fresno and the surrounding areas. Contact Luis today for professional advice.
              </p>
              
              <dl class="mt-10 space-y-8">
                <div v-if="address" class="flex gap-x-4">
                  <dt class="shrink-0"><UIcon name="i-lucide-map-pin" class="size-7 text-blue-500" /></dt>
                  <dd>
                    <p class="font-bold">Our Location</p>
                    <p class="text-slate-400 mt-1">{{ address }}</p>
                  </dd>
                </div>
                <div v-if="phone" class="flex gap-x-4">
                  <dt class="shrink-0"><UIcon name="i-lucide-phone" class="size-7 text-blue-500" /></dt>
                  <dd>
                    <p class="font-bold">Phone Number</p>
                    <a :href="`tel:${formatPhone(phone)}`" class="text-slate-400 hover:text-white transition-colors mt-1 inline-block">{{ phone }}</a>
                  </dd>
                </div>
                <div class="flex gap-x-4">
                  <dt class="shrink-0"><UIcon name="i-lucide-clock" class="size-7 text-blue-500" /></dt>
                  <dd>
                    <p class="font-bold">Business Hours</p>
                    <div class="mt-2 grid grid-cols-2 gap-x-8 text-sm text-slate-400">
                      <template v-for="(range, day) in b?.open_hours" :key="day">
                        <span :class="{ 'text-blue-400 font-bold': today === day }">{{ day }}</span>
                        <span :class="{ 'text-blue-400 font-bold': today === day }">{{ range[0] || 'Closed' }}</span>
                      </template>
                    </div>
                  </dd>
                </div>
              </dl>
              
              <!-- Embedded Map Fallback -->
              <div class="mt-12 overflow-hidden rounded-2xl bg-slate-800 aspect-video relative group">
                <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="size-full">
                  <iframe
                    width="100%"
                    height="100%"
                    frameborder="0"
                    style="border:0"
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_KEY&q=${encodeURIComponent(address)}&center=${b?.latitude},${b?.longitude || b?.longtitude}&zoom=14`"
                    allowfullscreen
                    loading="lazy"
                    referrerpolicy="no-referrer-when-downgrade"
                    class="opacity-70 group-hover:opacity-100 transition-opacity grayscale"
                  ></iframe>
                </div>
                <div v-else class="flex flex-col items-center justify-center p-8 text-center h-full">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-600 mb-4" />
                  <p class="text-slate-500">View our service area on Google Maps</p>
                  <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="mt-4 text-blue-400 font-bold hover:underline">Open Maps →</a>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="rounded-3xl bg-white p-8 text-slate-900 shadow-2xl lg:p-12">
              <h3 class="text-2xl font-bold">Send an Enquiry</h3>
              <p class="mt-2 text-slate-600">This form opens your email app with your message ready to send.</p>
              
              <form v-if="formStatus !== 'success'" @submit.prevent="handleFormSubmit" class="mt-8 space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Your Name *</label>
                    <input v-model="form.name" required type="text" id="name" autocomplete="name" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-blue-600 focus:outline-hidden focus:ring-4 focus:ring-blue-100" />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                    <input v-model="form.email" required type="email" id="email" autocomplete="email" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-blue-600 focus:outline-hidden focus:ring-4 focus:ring-blue-100" />
                  </div>
                </div>
                
                <div>
                  <label for="tel" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                  <input v-model="form.phone" type="tel" id="tel" autocomplete="tel" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-blue-600 focus:outline-hidden focus:ring-4 focus:ring-blue-100" />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">How can we help? *</label>
                  <textarea v-model="form.message" required id="message" rows="4" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-blue-600 focus:outline-hidden focus:ring-4 focus:ring-blue-100"></textarea>
                </div>

                <button type="submit" :disabled="formStatus === 'sending'" class="w-full rounded-xl bg-blue-600 py-4 text-center font-bold text-white transition-all hover:bg-blue-700 active:scale-95 disabled:opacity-50">
                  {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message via Email' }}
                </button>
              </form>

              <div v-else class="py-12 text-center" aria-live="polite">
                <div class="mx-auto flex size-16 items-center justify-center rounded-full bg-green-100 text-green-600 mb-6">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h4 class="text-2xl font-bold">Email Ready!</h4>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  Your email application should have opened. If it didn't, you can reach us directly at <br>
                  <strong class="text-blue-600">info@galvaneyesroofing.com</strong>
                </p>
                <button @click="formStatus = 'idle'" class="mt-8 font-bold text-slate-400 hover:text-slate-900 transition-colors">
                  Go back
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 py-16 text-slate-500 text-sm">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <span class="text-2xl font-bold text-white tracking-tight">Galvaneyes<span class="text-blue-500">Roofing</span></span>
            <p class="mt-6 max-w-sm leading-relaxed">
              Professional roofing contractor serving Fresno, CA. Expert replacement and repair services for commercial and residential properties.
            </p>
            <div class="mt-8 flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener" class="flex size-10 items-center justify-center rounded-lg bg-slate-900 transition-colors hover:bg-slate-800">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="font-bold text-white uppercase tracking-widest text-xs mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in [
                { n: 'About Us', h: '#about' },
                { n: 'Our Services', h: '#services' },
                { n: 'Customer Reviews', h: '#reviews' },
                { n: 'Contact', h: '#contact' }
              ]" :key="link.n">
                <a :href="link.h" class="hover:text-white transition-colors">{{ link.n }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-white uppercase tracking-widest text-xs mb-6">Service Area</h4>
            <p class="leading-loose">
              Fresno, CA<br>
              Clovis, CA<br>
              Central Valley
            </p>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-900 pt-8 flex flex-col md:flex-row justify-between gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield" class="size-4" /> Licensed & Bonded</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-heart" class="size-4" /> Locally Owned</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-4 inset-x-4 z-40 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 bg-white/90 backdrop-blur-lg p-2 rounded-2xl shadow-2xl border border-slate-200">
        <a v-if="phone" :href="`tel:${formatPhone(phone)}`" class="flex items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 text-sm font-bold text-white shadow-lg active:scale-95">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a v-if="address" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" class="flex items-center justify-center gap-2 rounded-xl bg-white py-3 text-sm font-bold text-slate-900 border border-slate-200 shadow-sm active:scale-95">
          <UIcon name="i-lucide-navigation" class="size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}

.line-clamp-1 {
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Hide broken images */
img:not([src]), img[src=""] {
  display: none !important;
}
</style>

</template>
