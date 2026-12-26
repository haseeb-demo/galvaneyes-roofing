<script setup lang="ts">
import { ref, reactive, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') {
    return ''
  }
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') {
    return null
  }
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function isValidExternalUrl(url: unknown): boolean {
  if (typeof url !== 'string') return false
  const trimmed = url.trim()
  return trimmed.startsWith('http://') || trimmed.startsWith('https://')
}

function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

function formatDate(dateStr: string): string {
  if (!dateStr) return ''
  if (dateStr.includes('-')) {
    try {
      const d = new Date(dateStr)
      if (!isNaN(d.getTime())) {
        return new Intl.DateTimeFormat('en-US', { month: 'short', day: 'numeric', year: 'numeric' }).format(d)
      }
    } catch {
      // ignore
    }
  }
  return dateStr
}

function getInitials(name: string): string {
  if (!name) return 'VC'
  const parts = name.trim().split(/\s+/)
  if (parts.length >= 2) {
    return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase()
  }
  return name.slice(0, 2).toUpperCase()
}

// Embedded verbatim business data
const rawEmbedded = {
  "longitude": -119.81151639999999,
  "input_id": "f49fb4a4-4b35-443d-b8d2-1e1feee133ca",
  "link": "https://www.google.com/maps/place/Galvaneyes+Roofing/data=!4m7!3m6!1s0x80946772cfbb1a27:0xc3534d7c31d1ab2d!8m2!3d36.7809982!4d-119.8115164!16s%2Fg%2F11fll6m2rh!19sChIJJxq7z3JnlIARLavRMXxNU8M?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  "cid": "14074678456270039853",
  "title": "Galvaneyes Roofing",
  "categories": [
    "Roofing contractor"
  ],
  "category": "Roofing contractor",
  "address": "74 E Fountain Way, Fresno, CA 93704",
  "open_hours": {
    "Friday": [
      "8 AM–5 PM"
    ],
    "Monday": [
      "8 AM–5 PM"
    ],
    "Saturday": [
      "Closed"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "8 AM–5 PM"
    ],
    "Tuesday": [
      "8 AM–5 PM"
    ],
    "Wednesday": [
      "8 AM–5 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "(559) 283-8534",
  "plus_code": "Q5JQ+99 Fresno, California",
  "review_count": 16,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 16
  },
  "latitude": 36.7809982,
  "longtitude": -119.81151639999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=qvJWcnmdK51JygtQpInJmg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=176.10826&pitch=0&thumbfov=100",
  "timezone": "America/Los_Angeles",
  "price_range": "",
  "data_id": "0x80946772cfbb1a27:0xc3534d7c31d1ab2d",
  "street_view_url": "",
  "place_id": "ChIJJxq7z3JnlIARLavRMXxNU8M",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "116909114431349151326",
    "name": "Galvaneyes Roofing (Owner)",
    "link": "https://www.google.com/maps/contrib/116909114431349151326"
  },
  "complete_address": {
    "borough": "",
    "street": "74 E Fountain Way",
    "city": "Fresno",
    "postal_code": "93704",
    "state": "California",
    "country": "US"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Sarah Themins - Sanderson",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVWQFFSMRlT8JycHAmYJVcMyNJM9x2ptub1OMUpwu41Oe5LNzbGjg=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Wonderful Guy. Great friendly team. They are worked hard and made my roof look great. They went the extra mile to make sure that the roof doesn't just look great, but that it also has proper ventilation to help our house stay cool when it is hot outside. I feel like they took care of the house as if it were their own. They kept to the agreement, kept to the time frame and kept the property clean on the ground as they completed the tearoff. Mid project, I found out he had completed the roof of a family member of mine. He too raved about how great he was and how good of a job he did. So 5 stars (2x) well earned. Thank you, Galvaneyes Roofing!",
      "Images": null,
      "When": "6 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xoWWEyNVZZMmR6VjBSbFZtTktjMUZ5ZVc5UVNXYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/101842079020501098079/reviews?hl=en-US",
      "posted_at_unix_micros": 1779431416440128,
      "updated_at_unix_micros": 1779431416440128,
      "language": "en",
      "translated_lang": "",
      "text_original": "Wonderful Guy. Great friendly team. They are worked hard and made my roof look great. They went the extra mile to make sure that the roof doesn't just look great, but that it also has proper ventilation to help our house stay cool when it is hot outside. I feel like they took care of the house as if it were their own. They kept to the agreement, kept to the time frame and kept the property clean on the ground as they completed the tearoff. Mid project, I found out he had completed the roof of a family member of mine. He too raved about how great he was and how good of a job he did. So 5 stars (2x) well earned. Thank you, Galvaneyes Roofing!",
      "text_translated": "",
      "published_at": "2026-05-22T06:30:16.440128Z"
    },
    {
      "Name": "James Nelson",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocITMh_BI0bZlU183aWYxlInR-1sOF2fUTL-NhTckK7hl0SBuA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Luis and his crew did an excellent job of replacing my entire roof, all 3300 sq. ft., in the the fall of 2023. He and his crew were very professional and courteous and were able to answer all my questions as they arose. He handled all permit paperwork with the county and after completion, cleanup was thoroughly completed.\nI would recommend Galvaneyes Roofing without any hesitation. In all said, a very excellent and pleasing job.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUNkdEt1TnVnRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109772486637804535482/reviews?hl=en-US",
      "posted_at_unix_micros": 1707771424777810,
      "updated_at_unix_micros": 1707771424777810,
      "language": "en",
      "translated_lang": "",
      "text_original": "Luis and his crew did an excellent job of replacing my entire roof, all 3300 sq. ft., in the the fall of 2023. He and his crew were very professional and courteous and were able to answer all my questions as they arose. He handled all permit paperwork with the county and after completion, cleanup was thoroughly completed.\nI would recommend Galvaneyes Roofing without any hesitation. In all said, a very excellent and pleasing job.",
      "text_translated": "",
      "published_at": "2024-02-12T20:57:04.77781Z"
    },
    {
      "Name": "Hector Garza",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIxGmzP3qRBkIAZQvwXVWtXmOCFMtjjXPzpi09qgAWARjnMWw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "My wife and I are very pleased with our experience with “Galvaneyes Roofing”: the owner Luis Galvin is polite, curious and a professional. We were impressed on how he generated the quote for our home; he first surveyed the roof by talking pictures of all the required repairs and within a couple of days, he sent us a quote listing the repair pictures and the proposed repairs for each picture; along with the estimated completion date. We agreed to the quote and the job was completed on the proposed schedule. We are very pleased with the results. Galvaneyes Roofing did an excellent job. We would highly recommend Luis, with Galvaneyes Roofing.",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURSaE43V2NBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100596779881242825830/reviews?hl=en-US",
      "posted_at_unix_micros": 1681768043585996,
      "updated_at_unix_micros": 1681768043585996,
      "language": "en",
      "translated_lang": "",
      "text_original": "My wife and I are very pleased with our experience with “Galvaneyes Roofing”: the owner Luis Galvin is polite, curious and a professional. We were impressed on how he generated the quote for our home; he first surveyed the roof by talking pictures of all the required repairs and within a couple of days, he sent us a quote listing the repair pictures and the proposed repairs for each picture; along with the estimated completion date. We agreed to the quote and the job was completed on the proposed schedule. We are very pleased with the results. Galvaneyes Roofing did an excellent job. We would highly recommend Luis, with Galvaneyes Roofing.",
      "text_translated": "",
      "published_at": "2023-04-17T21:47:23.585996Z"
    },
    {
      "Name": "J.A. ALEXANDER",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXYbgAItOm7SEuQkTySb23w4kUUTwyEBSOtyKcFFvVwxdZ6Iq4v=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "The level of quality and service is UNMATCHED. I discovered an issue that turned out to be not roof related. However Luis was quick to respond. Instead of saying \"Not my problem\", he walked me through what was wrong and how to correct it. The only thing better than their customer service is their roof work. Solid work from a solid business! 20/10",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnTURBMGZmTUh3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113211326909297516252/reviews?hl=en-US",
      "posted_at_unix_micros": 1739134711942043,
      "updated_at_unix_micros": 1739134711942043,
      "language": "en",
      "translated_lang": "",
      "text_original": "The level of quality and service is UNMATCHED. I discovered an issue that turned out to be not roof related. However Luis was quick to respond. Instead of saying \"Not my problem\", he walked me through what was wrong and how to correct it. The only thing better than their customer service is their roof work. Solid work from a solid business! 20/10",
      "text_translated": "",
      "published_at": "2025-02-09T20:58:31.942043Z"
    },
    {
      "Name": "Ron Driggs",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJ8VDnglSsSrfEVNAsim-sq8ihsXgnWZl17S3mEmOU4yJBkRw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Thanks to Luis and team. Had leaks under our solor panels that are over my 400sqft shop. Luis assured me to have only a few panels removed by my solar company instead of a full removal and full re-roof of my clay shingles. We replaced a large patch of roofing liner a few  broken shingles. We just weathered our first storm, we happy to report completly dry. What a relief. Luis also fixed my leaking 2500 sq ft roof 5 years ago over my house after 3 different failed attemps from his competators. Luis has always been proffessional, reliable and competative. He has never taken advantage of me like other contractors and always delivers what he says. I highly reccomend Galvaneyes roofing and will never call on anyine else.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNQLXE2V2Z3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/118265093671534448549/reviews?hl=en-US",
      "posted_at_unix_micros": 1732378075936621,
      "updated_at_unix_micros": 1732378075936621,
      "language": "en",
      "translated_lang": "",
      "text_original": "Thanks to Luis and team. Had leaks under our solor panels that are over my 400sqft shop. Luis assured me to have only a few panels removed by my solar company instead of a full removal and full re-roof of my clay shingles. We replaced a large patch of roofing liner a few  broken shingles. We just weathered our first storm, we happy to report completly dry. What a relief. Luis also fixed my leaking 2500 sq ft roof 5 years ago over my house after 3 different failed attemps from his competators. Luis has always been proffessional, reliable and competative. He has never taken advantage of me like other contractors and always delivers what he says. I highly reccomend Galvaneyes roofing and will never call on anyine else.",
      "text_translated": "",
      "published_at": "2024-11-23T16:07:55.936621Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null,
  "site_kind": "none"
}

// Data fetching with fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return live.value && typeof live.value === 'object' ? live.value : rawEmbedded
})

// Brand variables
const brandStyles = {
  '--brand': '#c2410c',
  '--brand-dark': '#9a3412',
  '--brand-soft': '#fff7ed',
  '--brand-ink': '#9a3412',
}

// Reactive states
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const isMounted = ref(false)
const activeFaq = ref<number | null>(0)

const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})
const formFeedback = ref('')

// Computed properties
const businessTitle = computed(() => cleanString(b.value?.title) || 'Galvaneyes Roofing')
const businessPhone = computed(() => cleanString(b.value?.phone) || '(559) 283-8534')
const businessPhoneHref = computed(() => `tel:${businessPhone.value.replace(/[^\d+]/g, '')}`)
const businessCategory = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || 'Roofing contractor')

const formattedAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr
  const comp = b.value?.complete_address
  if (comp) {
    const parts = [comp.street, comp.city, comp.state, comp.postal_code].map(cleanString).filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return '74 E Fountain Way, Fresno, CA 93704'
})

const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city) || 'Fresno'
  const state = cleanString(b.value?.complete_address?.state) || 'California'
  return `${city}, ${state}`
})

const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 5.0)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 16)

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = formattedAddress.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (isValidExternalUrl(link)) return link
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

const formattedHours = computed(() => {
  const hoursObj = b.value?.open_hours
  if (!hoursObj || typeof hoursObj !== 'object') return []
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const rawTimes = hoursObj[day as keyof typeof hoursObj]
    let timeText = 'Closed'
    if (Array.isArray(rawTimes) && rawTimes.length > 0) {
      const cleaned = rawTimes.map(t => cleanString(t)).filter(Boolean).join(', ')
      if (cleaned && cleaned.toLowerCase() !== 'closed') {
        timeText = cleaned
      }
    }
    return {
      day,
      times: timeText,
      isToday: todayDay.value === day
    }
  })
})

const isOpenToday = computed(() => {
  if (!todayDay.value || !formattedHours.value.length) return null
  const current = formattedHours.value.find(h => h.day === todayDay.value)
  if (!current) return null
  return current.times !== 'Closed'
})

const reviewsList = computed(() => {
  const raw = safeArray<any>(b.value?.user_reviews)
  const seen = new Set<string>()
  const result = []
  for (const r of raw) {
    if (!r) continue
    const id = cleanString(r.review_id) || cleanString(r.Name)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)
    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue
    result.push({
      id: id || `rev-${result.length}`,
      name: cleanString(r.Name) || 'Verified Customer',
      profilePicture: cleanString(r.ProfilePicture),
      rating: safeNumber(r.Rating) || safeNumber(r.rating_float) || 5,
      text,
      publishedAt: formatDate(cleanString(r.published_at) || cleanString(r.When))
    })
  }
  return result.slice(0, 6)
})

const faqs = computed(() => [
  {
    question: `What roofing services does ${businessTitle.value} provide in ${cityState.value.split(',')[0]}?`,
    answer: `We specialize in complete residential roof replacements (shingle and clay tile), precision roof leak diagnostics, solar panel roof patching, underlayment repairs, attic ventilation upgrades, and comprehensive photo-documented roof surveys.`
  },
  {
    question: `How do I request a roof inspection or estimate?`,
    answer: `You can call us directly at ${businessPhone.value} or submit an enquiry through our contact form. We conduct detailed on-site roof surveys and generate quotes featuring photos of every problem area before work begins.`
  },
  {
    question: `Do you handle municipal and county building permits?`,
    answer: `Yes. Galvaneyes Roofing manages all required county and municipal permit paperwork for complete residential re-roofing projects.`
  },
  {
    question: `What are your business operating hours?`,
    answer: `We are open Monday through Friday from 8:00 AM to 5:00 PM. We are closed on Saturdays and Sundays.`
  },
  {
    question: `Where is ${businessTitle.value} located?`,
    answer: `Our office is located at ${formattedAddress.value}. We proudly serve homeowners across Fresno and the surrounding Central Valley communities.`
  }
])

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Highlights', href: '#highlights' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location', href: '#location' },
  { label: 'FAQ', href: '#faq' },
  { label: 'Contact', href: '#contact' }
]

// SEO Metadata
useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${cityState.value}`,
  description: `${businessTitle.value} is a 5.0-star rated roofing contractor in Fresno, CA. Expert roof replacements, leak repairs, solar panel roof patching, and attic ventilation.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value} in ${cityState.value}`,
  ogDescription: `5.0-star rated roofing contractor in Fresno, CA. Specializing in complete roof replacements, leak diagnostics, and photo-documented estimates.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value} in ${cityState.value}`,
  twitterDescription: `Top-rated residential roofing contractor in Fresno, CA. Professional roof replacements, repairs, and permit handling.`
})

// Mandatory Open Graph declarations (MUST be top level in script setup)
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
const faqSchemaItems = computed(() => {
  return faqs.value.map(faq => ({
    '@type': 'Question',
    'name': faq.question,
    'acceptedAnswer': {
      '@type': 'Answer',
      'text': faq.answer
    }
  }))
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'RoofingContractor',
    name: businessTitle.value,
    description: `5.0-star rated roofing contractor in Fresno, CA specializing in residential roof replacements, leak repairs, solar panel patching, and attic ventilation.`,
    category: businessCategory.value,
    telephone: businessPhone.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || '74 E Fountain Way',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Fresno',
      addressRegion: cleanString(b.value?.complete_address?.state) || 'California',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '93704',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'US'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude ?? b.value?.longtitude)
    },
    aggregateRating: {
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  }),
  defineWebPage({
    name: `${businessTitle.value} | ${businessCategory.value} in ${cityState.value}`
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  {
    '@type': 'FAQPage',
    'mainEntity': faqSchemaItems.value
  }
])

// Keyboard navigation & lifecycle
function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

function handleImageError(event: Event) {
  const target = event.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

onMounted(() => {
  isMounted.value = true
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeydown)
  }
  try {
    const tz = cleanString(b.value?.timezone) || 'America/Los_Angeles'
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayDay.value = formatter.format(now)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDay.value = days[new Date().getDay()] || null
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

// Contact Form Processing
function handleContactSubmit() {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  formFeedback.value = ''

  // Honeypot trap check
  if (cleanString(formState.website)) {
    formStatus.value = 'success'
    formFeedback.value = 'Thank you for your enquiry. We will review your message promptly.'
    return
  }

  const trimmedName = cleanString(formState.name)
  const trimmedEmail = cleanString(formState.email)
  const trimmedPhone = cleanString(formState.phone)
  const trimmedMessage = cleanString(formState.message)

  let valid = true
  if (!trimmedName) {
    formErrors.name = 'Please enter your full name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name must be 100 characters or less.'
    valid = false
  }

  if (!trimmedEmail) {
    formErrors.email = 'Please enter your email address.'
    valid = false
  } else if (!validateEmail(trimmedEmail)) {
    formErrors.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.email = 'Email must be 254 characters or less.'
    valid = false
  }

  if (trimmedPhone && trimmedPhone.length > 30) {
    formErrors.message = 'Phone number must be 30 characters or less.'
    valid = false
  }

  if (!trimmedMessage) {
    formErrors.message = 'Please describe your roofing project or leak enquiry.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or less.'
    valid = false
  }

  if (!valid) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = cleanString(b.value?.emails?.[0]) || 'info@galvaneyesroofing.com'
  const subject = `Enquiry from ${trimmedName} via website`
  const body = `Name: ${trimmedName}\nEmail: ${trimmedEmail}\nPhone: ${trimmedPhone || 'Not provided'}\n\nMessage:\n${trimmedMessage}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedback.value = `Your email app should have opened with your request ready to send. If it did not open, please call us directly at ${businessPhone.value}.`
}

function toggleFaq(index: number) {
  activeFaq.value = activeFaq.value === index ? null : index
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-slate-50 text-slate-800 antialiased font-sans selection:bg-(--brand) selection:text-white">
    <!-- Skip to Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-3 focus:bg-white focus:text-slate-900 focus:ring-2 focus:ring-(--brand) focus:rounded-lg focus:shadow-xl"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-xs border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Title -->
        <a href="#" class="flex items-center gap-3 group focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-md">
          <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center font-black text-xl shadow-md group-hover:bg-(--brand-dark) transition-colors">
            GR
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">
              {{ businessCategory }} • Fresno, CA
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden lg:flex items-center gap-6" aria-label="Main Navigation">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand) rounded-md px-1 py-0.5"
          >
            {{ link.label }}
          </a>
        </nav>

        <!-- Desktop Phone Call CTA -->
        <div class="hidden sm:flex items-center gap-4">
          <a
            :href="businessPhoneHref"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm hover:bg-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="lg:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus-visible:outline-2 focus-visible:outline-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="lg:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-2 shadow-lg"
      >
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="mobileMenuOpen = false"
        >
          {{ link.label }}
        </a>
        <div class="pt-4 border-t border-slate-100">
          <a
            :href="businessPhoneHref"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-semibold text-base shadow-sm hover:bg-(--brand-dark)"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <!-- Subtle Overlay Pattern -->
        <div class="absolute inset-0 bg-linear-to-r from-slate-950 via-slate-900/90 to-slate-900/80 z-10"></div>
        <img
          src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&w=1600&q=80"
          alt="Illustrative professional residential roof installation"
          class="absolute inset-0 w-full h-full object-cover object-center opacity-30 z-0"
          loading="eager"
          fetchpriority="high"
          decoding="async"
          @error="handleImageError"
        />

        <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <!-- 5-Star Rating Pill -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-300 text-sm font-semibold">
              <div class="flex items-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                <span>5.0 Star Rating</span>
              </div>
              <span class="text-slate-400">•</span>
              <span class="text-slate-200">16 Customer Reviews</span>
              <span class="text-slate-400">•</span>
              <span class="text-slate-200">Fresno, CA</span>
            </div>

            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black tracking-tight text-white leading-tight">
              Unmatched Roofing Quality & Precision in Fresno
            </h1>

            <p class="text-lg sm:text-xl text-slate-300 leading-relaxed text-pretty">
              Residential re-roofing, solar panel leak repairs, clay shingle restoration, and attic ventilation built to protect your home through every storm.
            </p>

            <!-- Key Features Micro List -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2 text-sm text-slate-300">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-400 shrink-0" />
                <span>Photo-documented estimates</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-400 shrink-0" />
                <span>County permit paperwork handled</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-400 shrink-0" />
                <span>Solar panel area leak specialist</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-400 shrink-0" />
                <span>Thorough property ground cleanup</span>
              </div>
            </div>

            <!-- Action Buttons -->
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <a
                href="#contact"
                class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-(--brand) text-white font-bold text-base shadow-lg hover:bg-(--brand-dark) transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white"
              >
                <UIcon name="i-lucide-clipboard-check" class="size-5 shrink-0" />
                <span>Request Roof Estimate</span>
              </a>
              <a
                :href="businessPhoneHref"
                class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-base border border-white/20 transition-colors"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                <span>Call {{ businessPhone }}</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR SECTION -->
      <section id="highlights" class="scroll-mt-24 bg-white border-b border-slate-200 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-extrabold text-slate-900">5.0 / 5.0</div>
                <p class="text-xs font-medium text-slate-500 mt-0.5">100% 5-Star Verified Ratings</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-extrabold text-slate-900">Fresno, CA</div>
                <p class="text-xs font-medium text-slate-500 mt-0.5">74 E Fountain Way</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-extrabold text-slate-900">Mon – Fri</div>
                <p class="text-xs font-medium text-slate-500 mt-0.5">8:00 AM – 5:00 PM</p>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-extrabold text-slate-900">Permits Handled</div>
                <p class="text-xs font-medium text-slate-500 mt-0.5">County paperwork included</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                About Galvaneyes Roofing
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Dedicated Craftsmanship & Transparent Roofing Solutions
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                At Galvaneyes Roofing, we treat every home with the exact care we would give our own. Under the leadership of Luis Galvin, our experienced crew handles residential roofing replacement, leak diagnostics, solar underlayment repairs, and attic ventilation across Fresno, California.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Our customers consistently highlight our thorough diagnostic approach: we conduct detailed photographic roof surveys before issuing quotes so you see exactly what needs repair. From managing county permit documentation to meticulous ground cleanup after tear-off, we ensure a seamless and dependable experience.
              </p>

              <!-- Editorial Quote Highlight -->
              <blockquote class="p-5 rounded-xl bg-white border-l-4 border-(--brand) shadow-xs space-y-2">
                <p class="text-sm font-medium italic text-slate-700">
                  "Luis has always been professional, reliable and competitive. He has never taken advantage of me like other contractors and always delivers what he says."
                </p>
                <cite class="block text-xs font-bold text-slate-900 not-italic">— Ron Driggs, Homeowner</cite>
              </blockquote>
            </div>

            <!-- Image Composition Card -->
            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-slate-800">
                <img
                  src="https://images.unsplash.com/photo-1628744876497-eb30460be9f6?auto=format&fit=crop&w=1000&q=80"
                  alt="Illustrative professional roof repair work on residential shingles"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImageError"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block max-w-xs">
                <div class="flex items-center gap-3">
                  <div class="p-3 rounded-xl bg-emerald-100 text-emerald-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Complete Clean-Up</p>
                    <p class="text-xs text-slate-500">Property kept clean throughout tear-off</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Professional Roofing Services
            </h2>
            <p class="text-lg text-slate-600">
              Comprehensive residential roofing solutions tailored for Fresno homes and Central Valley weather conditions.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand) hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-home" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Full Roof Replacement</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Complete tear-off and replacement for residential properties up to 3,300+ sq. ft. We manage architectural shingles, clay tiles, underlayment installation, and county permit paperwork.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand) hover:text-(--brand-dark)">
                  <span>Request Quote</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 2 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand) hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-sun" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Solar Panel Area Leak Repairs</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Specialized leak repairs underneath solar array mountings. We work alongside your solar provider to repair clay shingles and underlayment liners without requiring costly full array tear-downs.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand) hover:text-(--brand-dark)">
                  <span>Fix Solar Roof Leak</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 3 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand) hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-wind" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Attic Ventilation Upgrades</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Proper attic ventilation installation to reduce heat buildup during hot Fresno summers, extend roof shingle lifespan, and improve indoor cooling efficiency.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand) hover:text-(--brand-dark)">
                  <span>Improve Ventilation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 4 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand) hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-camera" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Photo-Documented Roof Surveys</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Detailed roof inspections with clear photographic proof of required repairs included directly inside your written proposal before any commitment.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand) hover:text-(--brand-dark)">
                  <span>Schedule Inspection</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 5 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand) hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-droplets" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Roof Leak Diagnostics & Patching</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Fast, accurate leak troubleshooting for persistent water intrusion issues that other contractors have failed to locate and resolve.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand) hover:text-(--brand-dark)">
                  <span>Report A Leak</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service 6 -->
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-(--brand) hover:shadow-md transition-all flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-file-text" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">County Permit Management</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Full handling of local Fresno building permits and county inspection paperwork so your roofing project remains fully compliant.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-bold text-(--brand) hover:text-(--brand-dark)">
                  <span>Ask About Permits</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 lg:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-500/10 border border-amber-500/30 text-amber-300 text-xs font-bold uppercase tracking-wider">
              Why Fresno Homeowners Trust Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
              Proven Excellence & Client Satisfaction
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-xl font-bold text-white">Photo-Documented Surveys</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Before you spend a dollar, we inspect your entire roof and provide clear photographs of every damaged shingle or flashing issue inside your estimate.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-xl font-bold text-white">Unmatched Responsiveness</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Even if an issue turns out to be non-roof related, we take the time to inspect it, explain what is happening, and help you find the proper solution.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-800/80 border border-slate-700/60 space-y-4">
              <div class="size-10 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-xl font-bold text-white">Clean Work Sites</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                We respect your house as if it were our own. We keep the ground completely clean of debris and old shingle nails throughout tear-off and replacement.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Selected Reviews
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                What Our Customers Say
              </h2>
              <p class="text-slate-600">
                100% verified 5.0-star reviews from real homeowners across Fresno.
              </p>
            </div>

            <div class="flex items-center gap-4 bg-white p-4 rounded-xl border border-slate-200 shadow-xs">
              <div class="text-4xl font-black text-slate-900">5.0</div>
              <div>
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <p class="text-xs font-semibold text-slate-500 mt-1">Based on 16 Google reviews</p>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="p-6 rounded-2xl bg-white border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.publishedAt }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 mt-6 flex items-center gap-3">
                <img
                  v-if="rev.profilePicture"
                  :src="rev.profilePicture"
                  :alt="rev.name"
                  class="size-10 rounded-full object-cover"
                  referrerpolicy="no-referrer"
                  loading="lazy"
                  @error="handleImageError"
                />
                <div
                  v-else
                  class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-sm flex items-center justify-center shrink-0"
                >
                  {{ getInitials(rev.name) }}
                </div>
                <div>
                  <h4 class="text-sm font-bold text-slate-900">{{ rev.name }}</h4>
                  <p class="text-xs text-slate-500">Homeowner in Fresno</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-linear-to-r from-(--brand-dark) to-(--brand) text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Need a Professional Roof Inspection in Fresno?
          </h2>
          <p class="text-lg text-amber-100 max-w-2xl mx-auto">
            Contact Galvaneyes Roofing today for a photo-documented survey and transparent estimate.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              href="#contact"
              class="px-8 py-3.5 rounded-xl bg-white text-slate-900 font-bold text-base shadow-lg hover:bg-slate-100 transition-colors"
            >
              Request Free Proposal
            </a>
            <a
              :href="businessPhoneHref"
              class="px-8 py-3.5 rounded-xl bg-slate-900/40 text-white font-semibold text-base border border-white/30 hover:bg-slate-900/60 transition-colors"
            >
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center mb-12 space-y-3">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Operating Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Business Hours
              </h2>
              <p class="text-slate-600">
                We respond to calls and project enquiries during standard business hours.
              </p>
            </div>

            <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
              <div
                v-for="h in formattedHours"
                :key="h.day"
                class="flex items-center justify-between px-6 py-4 border-b border-slate-200/70 last:border-b-0 transition-colors"
                :class="{ 'bg-(--brand-soft)/60 font-bold': h.isToday }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-base text-slate-900 font-semibold">{{ h.day }}</span>
                  <span
                    v-if="h.isToday"
                    class="px-2 py-0.5 rounded-full text-xs font-bold bg-(--brand) text-white"
                  >
                    Today
                  </span>
                </div>
                <span class="text-sm" :class="h.times === 'Closed' ? 'text-slate-400 font-medium' : 'text-slate-700 font-bold'">
                  {{ h.times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                Location & Service Area
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Serving Fresno & Surrounding Communities
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Our main office is located in Fresno, California. We provide full roofing replacements, leak diagnostics, and maintenance across all local neighborhoods.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-slate-600 text-sm mt-0.5">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200">
                  <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Phone</h3>
                    <a :href="businessPhoneHref" class="text-slate-700 hover:text-(--brand) font-semibold text-sm mt-0.5 block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>
              </div>

              <div>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-slate-900 text-white font-bold text-sm hover:bg-slate-800 transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-md border border-slate-200 bg-slate-200 relative">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                title="Galvaneyes Roofing Location Map"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="flex items-center justify-center h-full text-slate-500 font-medium">
                Map view available via Get Directions link
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600">
              Clear answers to help you plan your roofing replacement or repair project.
            </p>
          </div>

          <div class="space-y-4">
            <div
              v-for="(faq, idx) in faqs"
              :key="idx"
              class="border border-slate-200 rounded-xl overflow-hidden transition-all bg-slate-50/50"
            >
              <button
                type="button"
                class="w-full text-left px-6 py-5 flex items-center justify-between gap-4 font-bold text-slate-900 text-lg hover:text-(--brand) focus-visible:outline-2 focus-visible:outline-(--brand)"
                :aria-expanded="activeFaq === idx"
                @click="toggleFaq(idx)"
              >
                <span>{{ faq.question }}</span>
                <UIcon
                  name="i-lucide-chevron-down"
                  class="size-5 text-slate-400 transition-transform shrink-0"
                  :class="{ 'rotate-180 text-(--brand)': activeFaq === idx }"
                />
              </button>
              <div
                v-if="activeFaq === idx"
                class="px-6 pb-6 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4 bg-white"
              >
                {{ faq.answer }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
            <!-- Left Info Column -->
            <div class="space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                  Contact Us
                </div>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                  Get In Touch With Luis & Team
                </h2>
                <p class="text-slate-600 leading-relaxed">
                  Have a question about your roof, need a leak repaired under solar panels, or want to schedule a photo-documented roof replacement estimate? We are here to help.
                </p>
              </div>

              <div class="space-y-4">
                <div class="p-5 rounded-2xl bg-white border border-slate-200 shadow-xs flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold uppercase text-slate-400 tracking-wider">Direct Phone</h3>
                    <a :href="businessPhoneHref" class="text-lg font-bold text-slate-900 hover:text-(--brand)">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="p-5 rounded-2xl bg-white border border-slate-200 shadow-xs flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold uppercase text-slate-400 tracking-wider">Office Address</h3>
                    <p class="text-sm font-bold text-slate-900">{{ formattedAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 text-sm mb-6">
                Fill out the details below to prepare an email directly to our team.
              </p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Field -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website">Website</label>
                  <input
                    id="website"
                    v-model="formState.website"
                    type="text"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Input -->
                <div>
                  <label for="contact-name" class="block text-sm font-bold text-slate-700 mb-1">
                    Full Name <span class="text-rose-500">*</span>
                  </label>
                  <input
                    id="contact-name"
                    v-model="formState.name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Jane Doe"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Input -->
                <div>
                  <label for="contact-email" class="block text-sm font-bold text-slate-700 mb-1">
                    Email Address <span class="text-rose-500">*</span>
                  </label>
                  <input
                    id="contact-email"
                    v-model="formState.email"
                    type="email"
                    required
                    maxlength="254"
                    autocomplete="email"
                    placeholder="jane@example.com"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Input -->
                <div>
                  <label for="contact-phone" class="block text-sm font-bold text-slate-700 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="contact-phone"
                    v-model="formState.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="(559) 000-0000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm"
                  />
                </div>

                <!-- Message Input -->
                <div>
                  <label for="contact-message" class="block text-sm font-bold text-slate-700 mb-1">
                    Message / Project Details <span class="text-rose-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Please describe your roof replacement or leak repair needs..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all text-sm resize-y"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="text-xs text-slate-500">
                  This form opens your default email app with your message ready to send.
                </div>

                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full py-4 rounded-xl bg-(--brand) text-white font-bold text-base hover:bg-(--brand-dark) transition-colors shadow-md disabled:opacity-50 min-h-[44px] cursor-pointer"
                >
                  <span v-if="formStatus === 'sending'">Preparing Email...</span>
                  <span v-else>Open Email App to Send</span>
                </button>

                <!-- Accessible Status Feedback -->
                <div v-if="formFeedback" aria-live="polite" class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-xs font-medium leading-relaxed">
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-6 pb-8 border-b border-slate-800">
          <div>
            <span class="text-2xl font-bold text-white tracking-tight block">
              {{ businessTitle }}
            </span>
            <span class="text-sm text-slate-500">
              5.0 Star Residential Roofing Contractor in Fresno, CA
            </span>
          </div>
          <div class="flex flex-wrap gap-6 text-sm font-medium">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="hover:text-white transition-colors">
              {{ link.label }}
            </a>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ formattedAddress }} • {{ businessPhone }}</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-2xl">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="businessPhoneHref"
          class="flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Now</span>
        </a>
        <a
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-mail" class="size-4 shrink-0" />
          <span>Get Quote</span>
        </a>
      </div>
    </div>
  </div>
</template>
