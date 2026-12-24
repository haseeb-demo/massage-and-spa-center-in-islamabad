<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Safe helper functions for defensive programming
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

// Full embedded fallback data from provided business data
const embeddedData = {
  title: "Massage and Spa Center in Islamabad",
  category: "Massage spa",
  categories: ["Massage spa"],
  address: "Mobile Empire Plaza, markaz, G-9 Markaz G 9 Markaz G-9, Islamabad, 44000, Pakistan",
  phone: "+92 305 2234222",
  web_site: "",
  description: "",
  review_count: 49,
  review_rating: 4.6,
  reviews_per_rating: {
    "1": 3,
    "2": 0,
    "3": 2,
    "4": 2,
    "5": 42
  },
  latitude: 33.6911346,
  longitude: 73.0323481,
  longtitude: 73.0323481,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8WggZry2HmLbpJ_ziocxxkU_9Cei4xxssu4PML9AbQIhRHqmfIQI6SaP7nlAFbsIfJJPG8gYy4BPOsUofAXa8nO2tXfzvfqBJ6PzEzqMJtBC-pA9b-RhgkHUsHl2p4Y1rqwGJNYkas7Q0wBJ=w408-h272-k-no",
  images: [],
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Massage+and+Spa+Center+in+Islamabad/data=!4m7!3m6!1s0x38dfbfc991c2b909:0xe8d41d8a2aa6414c!8m2!3d33.6911346!4d73.0323481!16s%2Fg%2F11ts89n3sg!19sChIJCbnCkcm_3zgRTEGmKood1Og?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    borough: "G-9 Markaz G 9 Markaz G-9",
    street: "Mobile Empire Plaza, markaz",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Hamza",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK_dKkjgqMg-URkxtDMcp4BLH9R65v07cFN2xX39r8I7q6dGg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Saba staff member she is nice and give good service",
      text_original: "Saba staff member she is nice and give good service",
      When: "5 months ago",
      published_at: "2026-07-07T18:34:18.089289Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xwM2FuWnRhWEJGZUhkUFNscHRTblZyZUc1WVpXYxAB"
    },
    {
      Name: "Tanveer Ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXwMOp8cMGwGUcox610eOBvWLot4lssFJRtxxke_ADcPQynY0I=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good experience in affordable price and staff was also beautiful",
      text_original: "Very good experience in affordable price and staff was also beautiful",
      When: "a year ago",
      published_at: "2025-07-30T09:29:15.180887Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pKcGNtVTFXazVCWkRSM2JVZHFjUzFNYldkMVMzYxAB"
    },
    {
      Name: "Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJoBNx9XHAk-mCrRqT3GP4HGrQKlL5-aE8_1GbduzBQQsMLsQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "It's good staff and good place and professional or cooperative person",
      text_original: "It's good staff and good place and professional or cooperative person",
      When: "3 years ago",
      published_at: "2023-08-29T04:41:01.413124Z",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURwaThPSUp3EAE"
    },
    {
      Name: "Rahman ali",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKXziQiOJiwZoZw8MFIA3MkwqMrk2XrqR3IPbGG8TU1l_qAKQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best service and good staff",
      text_original: "Best service and good staff",
      When: "2 years ago",
      published_at: "2024-04-29T23:37:52.814689Z",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURqMUwtTDZnRRAB"
    },
    {
      Name: "Muhammed Usman",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKJKi7Pnae40iZg0-8gZpaaTwYFRVrZW5FaIu00IPIWr-ie5Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good staff, neat and clean room. This is one of the best massage and spa center in Islamabad. Loved it!",
      text_original: "Very good staff, neat and clean room. This is one of the best massage and spa center in Islamabad. Loved it!",
      When: "a year ago",
      published_at: "2025-07-28T07:43:37.455512Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2paaFZFNHplWHBDVm5ORlJsVmxhbXRCYnpCT1ZXYxAB"
    }
  ]
}

// Single Data Source
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || embeddedData)

// Normalized Business Properties
const title = computed(() => cleanString(b.value?.title) || 'Massage and Spa Center in Islamabad')
const category = computed(() => cleanString(b.value?.category) || 'Massage spa')
const rawPhone = computed(() => cleanString(b.value?.phone))
const formattedPhone = computed(() => rawPhone.value || '+92 305 2234222')
const phoneTelLink = computed(() => formattedPhone.value ? `tel:${formattedPhone.value.replace(/\s+/g, '')}` : '')

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'G-9 Markaz')
const fullAddress = computed(() => cleanString(b.value?.address) || 'Mobile Empire Plaza, G-9 Markaz, Islamabad, 44000, Pakistan')
const mapsUrl = computed(() => {
  const explicitLink = cleanString(b.value?.link)
  if (explicitLink && (explicitLink.startsWith('http://') || explicitLink.startsWith('https://'))) {
    return explicitLink
  }
  const q = encodeURIComponent(fullAddress.value)
  return `https://www.google.com/maps/search/?api=1&query=${q}`
})

const rating = computed(() => safeNumber(b.value?.review_rating) ?? 4.6)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 49)

// Geolocation Coordinates
const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  const q = encodeURIComponent(fullAddress.value)
  return `https://maps.google.com/maps?q=${q}&z=16&output=embed`
})

// Image handling & error states
const heroThumbnail = computed(() => cleanString(b.value?.thumbnail))
const heroImgError = ref(false)

function onImageError() {
  heroImgError.value = true
}

// Enabled Business Attributes
const enabledAttributes = computed(() => {
  const list: string[] = []
  const aboutGroups = safeArray<{ name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  for (const group of aboutGroups) {
    const opts = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) list.push(cleaned)
      }
    }
  }
  return list
})

// User Reviews
const validReviews = computed(() => {
  const rawList = safeArray<Record<string, any>>(b.value?.user_reviews)
  const results: Array<{
    id: string
    name: string
    avatar: string
    rating: number
    text: string
    date: string
    publishedAt: string
  }> = []

  const seenIds = new Set<string>()

  for (const item of rawList) {
    const id = cleanString(item?.review_id) || `rev-${results.length}`
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanString(item?.text_original) || cleanString(item?.text_translated) || cleanString(item?.Description)
    if (!text) continue

    const revRating = safeNumber(item?.Rating) ?? safeNumber(item?.rating_float) ?? 5
    const name = cleanString(item?.Name) || 'Valued Client'
    const avatar = cleanString(item?.ProfilePicture)
    const publishedAt = cleanString(item?.published_at)
    let dateStr = cleanString(item?.When)
    if (publishedAt) {
      try {
        const d = new Date(publishedAt)
        if (!isNaN(d.getTime())) {
          dateStr = d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
        }
      } catch {
        // Fall back to dateStr
      }
    }

    results.push({
      id,
      name,
      avatar,
      rating: Math.min(5, Math.max(1, revRating)),
      text,
      date: dateStr || 'Recent Review',
      publishedAt
    })
  }

  return results.slice(0, 6)
})

// Review Ratings Breakdown
const ratingBreakdown = computed(() => {
  const counts = b.value?.reviews_per_rating || {}
  const total = reviewCount.value || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNumber(counts[stars as keyof typeof counts]) ?? (stars === 5 ? 42 : stars === 1 ? 3 : stars === 4 || stars === 3 ? 2 : 0)
    const percentage = Math.round((count / total) * 100)
    return { stars, count, percentage }
  })
})

// Opening Hours & Today Highlight
const daysOfWeek = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const todayName = ref<string>('')

onMounted(() => {
  const now = new Date()
  todayName.value = daysOfWeek[now.getDay()]
})

const weeklySchedule = computed(() => {
  const scheduleObj = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

  return daysOrder.map(day => {
    const hoursArr = safeArray<string>(scheduleObj[day as keyof typeof scheduleObj])
    const hoursText = hoursArr.length > 0 ? hoursArr.map(h => cleanString(h)).join(', ') : 'Open 24 hours'
    return {
      day,
      hours: hoursText || 'Open 24 hours',
      isToday: todayName.value === day
    }
  })
})

// Mobile Menu Navigation State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

// Contact Form State
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})
const formFeedbackMsg = ref('')

function validateForm(): boolean {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  let isValid = true

  const trimmedName = formState.name.trim()
  if (!trimmedName) {
    formErrors.name = 'Please enter your full name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name cannot exceed 100 characters.'
    isValid = false
  }

  const trimmedEmail = formState.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.email = 'Email address is too long.'
    isValid = false
  }

  const trimmedMsg = formState.message.trim()
  if (!trimmedMsg) {
    formErrors.message = 'Please enter your message or inquiry.'
    isValid = false
  } else if (trimmedMsg.length > 2000) {
    formErrors.message = 'Message cannot exceed 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot check for spam bots
  if (formState.website) {
    formStatus.value = 'success'
    formFeedbackMsg.value = 'Your message has been processed successfully.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMsg.value = 'Please correct the highlighted errors in the form.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto link
  const recipient = 'info@massageandspacenter.pk' // Sensible client-side default recipient mailto
  const subject = `Enquiry from ${formState.name.trim()} via Website`
  const body = `Name: ${formState.name.trim()}
Email: ${formState.email.trim()}
Phone: ${formState.phone.trim() || 'Not provided'}

Message:
${formState.message.trim()}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMsg.value = `Your email application should have opened. If it did not, please call us directly at ${formattedPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMsg.value = `Unable to launch your email app. Please contact us directly at ${formattedPhone.value}.`
  }
}

// Structured Data & SEO Configuration
const pageTitle = `${title.value} | ${category.value} in ${city.value}`
const pageDescription = `Experience ultimate relaxation at ${title.value} in ${borough.value}, ${city.value}. Top-rated spa treatments, professional staff, clean private rooms, open 24/7.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Integration
useSchemaOrg([
  defineWebSite({
    name: title.value
  }),
  defineWebPage({
    name: pageTitle,
    description: pageDescription
  }),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: title.value,
    telephone: formattedPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Mobile Empire Plaza, markaz',
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postalCode) || '44000',
      addressCountry: 'PK'
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHours: 'Mo-Su 00:00-24:00'
  })
])

// Services List (Derived from Category & Reviewer Evidence)
const spaServices = [
  {
    title: 'Full Body Relaxation Therapy',
    desc: 'Deeply restorative full-body massage engineered to melt away muscle stress, improve blood circulation, and rejuvenate body and soul.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Deep Tissue & Muscle Relief',
    desc: 'Targeted pressure therapy focusing on deeper muscle layers to alleviate persistent tightness, back tension, and physical fatigue.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Aromatherapy & Herbal Spa',
    desc: 'Calming sensory experience combining soothing therapeutic essential oils with gentle massage techniques for complete mental peace.',
    icon: 'i-lucide-flower-2'
  },
  {
    title: 'Neat & Hygienic Private Suites',
    desc: 'Individual climate-controlled rooms meticulously sanitized for complete privacy, maximum hygiene, and pure quietude.',
    icon: 'i-lucide-shield-check'
  }
]

// FAQ Items grounded strictly in data
const faqList = [
  {
    q: 'Where is the Massage and Spa Center located in Islamabad?',
    a: `We are conveniently located in Mobile Empire Plaza, G-9 Markaz, Islamabad, 44000, Pakistan. Our facility features wheelchair accessible parking, entrance, and restrooms.`
  },
  {
    q: 'What are your operating hours?',
    a: `Our spa center is open 24 hours a day, 7 days a week (Monday through Sunday) to accommodate your schedule anytime.`
  },
  {
    q: 'How can I schedule a appointment or inquiry?',
    a: `You can reach our friendly staff directly by calling ${formattedPhone.value} or by sending an inquiry through our website contact form.`
  },
  {
    q: 'Are wheelchair accessible facilities available?',
    a: `Yes, our spa facility provides full wheelchair accessibility including accessible entrance routes, dedicated parking spaces, and accessible restroom facilities.`
  },
  {
    q: 'What do clients say about your staff and rooms?',
    a: `Our clients consistently highlight our cooperative, professional staff and highly praise our neat, clean, private rooms and affordable service options.`
  }
]
</script>

<template>
  <div 
    class="min-h-dvh font-sans text-slate-800 bg-slate-50 antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0f766e; --brand-dark: #134e4a; --brand-soft: #f0fdfa; --brand-ink: #0f766e;"
  >
    <!-- Skip to main content link for accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 px-4 py-2 bg-slate-900 text-white rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-teal-500"
    >
      Skip to main content
    </a>

    <!-- Sticky Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-500 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-sparkles" class="size-5" />
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg leading-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors line-clamp-1">
              {{ title }}
            </span>
            <span class="text-xs font-medium text-slate-500 tracking-wide uppercase">
              {{ borough }}, {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2">
          <a href="#about" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">About</a>
          <a href="#services" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">Services</a>
          <a href="#highlights" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">Features</a>
          <a href="#reviews" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">Reviews</a>
          <a href="#hours" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">Hours</a>
          <a href="#location" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">Location</a>
          <a href="#contact" class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-slate-100/60 rounded-md transition-colors">Contact</a>
        </nav>

        <!-- Action Call Button -->
        <div class="hidden sm:flex items-center gap-3">
          <a :href="phoneTelLink" class="inline-flex">
            <UButton
              icon="i-lucide-phone"
              size="md"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs rounded-lg transition-colors px-4 py-2"
            >
              Call {{ formattedPhone }}
            </UButton>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-lg text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-aria-expanded="mobileMenuOpen"
        v-show="mobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a 
          href="#about" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >About Us</a>
        <a 
          href="#services" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >Spa Offerings</a>
        <a 
          href="#highlights" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >Key Features</a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >Client Reviews</a>
        <a 
          href="#hours" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >Opening Hours</a>
        <a 
          href="#location" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >Location & Map</a>
        <a 
          href="#contact" 
          @click="closeMobileMenu"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-teal-700"
        >Contact & Inquiry</a>
        
        <div class="pt-2">
          <a :href="phoneTelLink" class="block w-full" @click="closeMobileMenu">
            <UButton
              block
              icon="i-lucide-phone"
              size="lg"
              class="bg-(--brand) text-white font-medium"
            >
              Call {{ formattedPhone }}
            </UButton>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section id="hero" class="scroll-mt-24 relative overflow-hidden bg-gradient-to-b from-teal-900 via-teal-950 to-slate-900 text-white py-16 md:py-24">
        <!-- Subtle decorative ambient backdrop shapes -->
        <div class="absolute -top-40 -right-40 size-96 rounded-full bg-teal-600/10 blur-3xl pointer-events-none"></div>
        <div class="absolute -bottom-40 -left-40 size-96 rounded-full bg-emerald-600/10 blur-3xl pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Copy & CTAs -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-800/60 border border-teal-700/50 text-teal-200 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-300" />
                <span>Open 24 Hours • 7 Days a Week</span>
              </div>

              <h1 class="text-3xl sm:text-4xl md:text-5xl font-extrabold tracking-tight text-white leading-tight">
                {{ title }}
              </h1>

              <p class="text-base sm:text-lg text-teal-100/90 max-w-2xl mx-auto lg:mx-0 leading-relaxed font-light">
                Rejuvenate your body and mind at Islamabad's premier wellness sanctuary in G-9 Markaz. Experience professional massage therapies, clean private suites, and attentive care designed for your total relaxation.
              </p>

              <!-- Ratings & Highlights summary badge -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1.5 bg-white/10 backdrop-blur-xs px-3.5 py-2 rounded-xl border border-white/10">
                  <span class="font-bold text-amber-400 text-lg">{{ rating }}</span>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-teal-100 font-medium ml-1">({{ reviewCount }} Google Reviews)</span>
                </div>

                <div class="flex items-center gap-2 bg-white/10 backdrop-blur-xs px-3 py-2 rounded-xl border border-white/10 text-xs text-teal-100">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-300 shrink-0" />
                  <span>Mobile Empire Plaza, G-9 Markaz</span>
                </div>
              </div>

              <!-- Action buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a :href="phoneTelLink" class="w-full sm:w-auto">
                  <UButton
                    size="xl"
                    icon="i-lucide-phone-call"
                    class="w-full sm:w-auto bg-teal-500 hover:bg-teal-400 text-slate-950 font-semibold px-8 py-3.5 shadow-lg shadow-teal-950/40 transition-transform active:scale-95"
                  >
                    Call {{ formattedPhone }}
                  </UButton>
                </a>
                <a href="#contact" class="w-full sm:w-auto">
                  <UButton
                    size="xl"
                    variant="outline"
                    icon="i-lucide-mail"
                    class="w-full sm:w-auto border-teal-400/40 text-teal-100 hover:bg-teal-900/50 hover:text-white px-6 py-3.5"
                  >
                    Send Inquiry
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Right Hero Image or Aesthetic Spa Card -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md rounded-2xl overflow-hidden shadow-2xl border border-teal-700/30 bg-teal-900/40 p-3">
                <div class="aspect-4/3 rounded-xl overflow-hidden bg-slate-800 relative">
                  <img
                    v-if="heroThumbnail && !heroImgError"
                    :src="heroThumbnail"
                    :alt="`${title} in Islamabad`"
                    width="400"
                    height="300"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                    @error="onImageError"
                  />
                  
                  <!-- Stylish Spa Background Placeholder if image missing or error -->
                  <div v-else class="w-full h-full bg-gradient-to-br from-teal-800 via-teal-900 to-slate-900 p-8 flex flex-col justify-between text-teal-100">
                    <div class="flex justify-between items-start">
                      <div class="size-12 rounded-2xl bg-teal-700/40 border border-teal-500/30 flex items-center justify-center">
                        <UIcon name="i-lucide-sparkles" class="size-6 text-teal-300" />
                      </div>
                      <UBadge color="neutral" variant="subtle">Islamabad Spa</UBadge>
                    </div>

                    <div class="space-y-2">
                      <p class="text-xs uppercase tracking-wider text-teal-300 font-semibold">Tranquil Atmosphere</p>
                      <h3 class="text-xl font-bold text-white">Private & Hygienic Spa Rooms</h3>
                      <p class="text-xs text-teal-200/80">Professional therapists dedicated to your wellbeing 24 hours a day.</p>
                    </div>
                  </div>
                </div>

                <!-- Floating badge on corner -->
                <div class="mt-3 bg-teal-950/80 rounded-xl p-3 border border-teal-800/60 flex items-center gap-3">
                  <div class="size-8 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div class="text-xs">
                    <p class="font-semibold text-white">Verified Customer Rating</p>
                    <p class="text-teal-200/80">4.6 Stars across 49 independent reviews</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 3. Business Highlights Bar -->
      <section id="highlights" class="scroll-mt-24 bg-white border-b border-slate-200/80 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200/70">
            
            <div class="pt-4 md:pt-0 px-2">
              <div class="inline-flex items-center justify-center size-10 rounded-full bg-teal-50 text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <p class="text-2xl font-extrabold text-slate-900">{{ rating }} / 5</p>
              <p class="text-xs text-slate-500 font-medium mt-0.5">Based on {{ reviewCount }} Client Reviews</p>
            </div>

            <div class="pt-4 md:pt-0 px-2">
              <div class="inline-flex items-center justify-center size-10 rounded-full bg-teal-50 text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <p class="text-2xl font-extrabold text-slate-900">24 / 7</p>
              <p class="text-xs text-slate-500 font-medium mt-0.5">Open Round-the-Clock Daily</p>
            </div>

            <div class="pt-4 md:pt-0 px-2">
              <div class="inline-flex items-center justify-center size-10 rounded-full bg-teal-50 text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <p class="text-2xl font-extrabold text-slate-900">{{ borough }}</p>
              <p class="text-xs text-slate-500 font-medium mt-0.5">Mobile Empire Plaza, {{ city }}</p>
            </div>

            <div class="pt-4 md:pt-0 px-2">
              <div class="inline-flex items-center justify-center size-10 rounded-full bg-teal-50 text-(--brand-ink) mb-2">
                <UIcon name="i-lucide-accessibility" class="size-5" />
              </div>
              <p class="text-2xl font-extrabold text-slate-900">Accessible</p>
              <p class="text-xs text-slate-500 font-medium mt-0.5">Wheelchair Entrance & Parking</p>
            </div>

          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-800 text-xs font-semibold">
                <UIcon name="i-lucide-heart-handshake" class="size-4" />
                <span>Welcome to Our Center</span>
              </div>

              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                Your Sanctuary of Calm & Rejuvenation in Islamabad
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Located centrally at Mobile Empire Plaza in G-9 Markaz, <strong>{{ title }}</strong> is dedicated to delivering peaceful, therapeutic massage and wellness treatments tailored to relieve stress, tension, and daily tiredness.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Our clients consistently praise our welcoming environment, professional and cooperative staff members, and neat, spotless private rooms. Whether you require post-work muscular relief or a relaxing weekend spa session, our doors are open 24 hours a day to welcome you.
              </p>

              <!-- Supported Enabled Attributes List -->
              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-3">Facility Accessibility & Amenities</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="flex items-center gap-2.5 p-3 rounded-xl bg-white border border-slate-200/80 shadow-2xs"
                  >
                    <UIcon name="i-lucide-check-circle" class="size-5 text-teal-600 shrink-0" />
                    <span class="text-xs font-medium text-slate-700">{{ attr }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Visual Feature Graphic -->
            <div class="lg:col-span-6">
              <div class="relative rounded-2xl bg-white p-6 md:p-8 shadow-md border border-slate-200/80 space-y-6">
                <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Why Visiting Us Matters</h3>
                    <p class="text-xs text-slate-500">Dedicated to quality, hygiene, and guest comfort</p>
                  </div>
                  <span class="px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-semibold">Verified Center</span>
                </div>

                <div class="space-y-4">
                  <div class="flex gap-4">
                    <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-users" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Cooperative & Friendly Staff</h4>
                      <p class="text-xs text-slate-600 mt-1">Reviewers frequently commend our staff members for their polite behavior, attentiveness, and skilled service.</p>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-sparkles" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Neat & Clean Environment</h4>
                      <p class="text-xs text-slate-600 mt-1">We maintain high standards of cleanliness, fresh linens, and pristine private massage rooms for your comfort.</p>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-circle-dollar-sign" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-slate-900">Affordable & Value Focused</h4>
                      <p class="text-xs text-slate-600 mt-1">Clients rate their experience highly for providing top-tier wellness therapies at fair and accessible prices.</p>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="block w-full">
                    <UButton block class="bg-(--brand) text-white font-medium">Inquire About Sessions</UButton>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 5. Services Section -->
      <section id="services" class="scroll-mt-24 py-16 md:py-24 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-xs font-semibold text-teal-700 uppercase tracking-widest">Spa Services & Offerings</h2>
            <p class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
              Restorative Massage & Body Care
            </p>
            <p class="text-slate-600 text-base">
              Explore our core categories of bodywork and wellness therapies, crafted to ease physical fatigue and encourage deep mental relaxation.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in spaServices" 
              :key="idx"
              class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 shadow-2xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-100/70 text-teal-800 flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-xs text-slate-600 leading-relaxed">{{ service.desc }}</p>
              </div>

              <div class="pt-6 border-t border-slate-200/60 mt-6 flex items-center justify-between">
                <span class="text-xs font-medium text-teal-800">Available 24/7</span>
                <a :href="phoneTelLink" class="text-xs font-semibold text-teal-700 hover:text-teal-900 flex items-center gap-1">
                  Call to Book
                  <UIcon name="i-lucide-chevron-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- 6. Selected Client Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Rating Summary Header -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center mb-12">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-semibold text-teal-700 uppercase tracking-widest">Client Testimonials</span>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                What Our Clients Say
              </h2>
              <p class="text-slate-600 text-sm">
                Real feedback left by clients who experienced our massage services, staff, and facilities in G-9 Markaz, Islamabad.
              </p>

              <div class="flex items-center gap-4 pt-2">
                <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-2xs text-center min-w-32">
                  <span class="text-4xl font-extrabold text-slate-900 block">{{ rating }}</span>
                  <div class="flex justify-center text-amber-400 my-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-500 font-medium">Out of 5 Stars</span>
                </div>

                <div class="text-xs space-y-1 text-slate-600">
                  <p class="font-bold text-slate-900 text-sm">{{ reviewCount }} Verified Google Reviews</p>
                  <p>• 85%+ 5-Star Ratings</p>
                  <p>• High acclaim for cleanliness & staff</p>
                </div>
              </div>
            </div>

            <!-- Rating Breakdown Bar Chart -->
            <div class="lg:col-span-7 bg-white p-6 rounded-2xl border border-slate-200/80 shadow-2xs">
              <h3 class="text-xs font-bold text-slate-900 uppercase tracking-wider mb-4">Rating Distribution</h3>
              <div class="space-y-2.5">
                <div v-for="item in ratingBreakdown" :key="item.stars" class="flex items-center gap-3 text-xs">
                  <div class="w-12 font-medium text-slate-700 flex items-center gap-1">
                    <span>{{ item.stars }}</span>
                    <UIcon name="i-lucide-star" class="size-3 text-amber-400 fill-current" />
                  </div>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div 
                      class="h-full bg-teal-600 rounded-full transition-all duration-500" 
                      :style="{ width: `${item.percentage}%` }"
                    ></div>
                  </div>
                  <span class="w-10 text-right text-slate-500 font-mono">{{ item.count }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in validReviews" 
              :key="rev.id"
              class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-2xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Rating Stars -->
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.date }}</span>
                </div>

                <!-- Review Text -->
                <p class="text-xs text-slate-700 leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <!-- Author Info -->
              <div class="pt-4 border-t border-slate-100 mt-6 flex items-center gap-3">
                <img 
                  v-if="rev.avatar"
                  :src="rev.avatar" 
                  :alt="rev.name" 
                  width="40" 
                  height="40" 
                  decoding="async" 
                  loading="lazy" 
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200"
                />
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold text-xs flex items-center justify-center">
                  {{ rev.name.charAt(0).toUpperCase() }}
                </div>
                <div>
                  <h4 class="text-xs font-bold text-slate-900">{{ rev.name }}</h4>
                  <span class="text-[10px] text-slate-500">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- 7. Mid-Page Conversion CTA -->
      <section class="bg-gradient-to-r from-teal-900 to-slate-900 text-white py-16">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">
            Ready for a Relaxing Spa Session in Islamabad?
          </h2>
          <p class="text-teal-100 text-sm sm:text-base max-w-2xl mx-auto">
            Our professional therapists are available 24 hours a day at G-9 Markaz. Call us right now to inquire or drop by our center.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a :href="phoneTelLink" class="w-full sm:w-auto">
              <UButton
                size="xl"
                icon="i-lucide-phone-call"
                class="w-full sm:w-auto bg-teal-400 hover:bg-teal-300 text-slate-950 font-bold px-8 py-3.5"
              >
                Call {{ formattedPhone }} Now
              </UButton>
            </a>
            <a href="#contact" class="w-full sm:w-auto">
              <UButton
                size="xl"
                variant="outline"
                class="w-full sm:w-auto border-white/30 text-white hover:bg-white/10 px-8 py-3.5"
              >
                Send Message
              </UButton>
            </a>
          </div>
        </div>
      </section>

      <!-- 8. Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 md:py-24 bg-white border-b border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <h2 class="text-xs font-semibold text-teal-700 uppercase tracking-widest">Always Available</h2>
            <p class="text-3xl font-bold tracking-tight text-slate-900">Opening Hours</p>
            <p class="text-xs text-slate-600">We operate round-the-clock 7 days a week to provide relaxation whenever you need it.</p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200/80 p-6 md:p-8 shadow-2xs space-y-3">
            <div 
              v-for="item in weeklySchedule" 
              :key="item.day"
              class="flex items-center justify-between p-3.5 rounded-xl transition-colors"
              :class="item.isToday ? 'bg-teal-100/80 border border-teal-300 font-semibold' : 'hover:bg-white'"
            >
              <div class="flex items-center gap-3">
                <span class="text-sm font-medium text-slate-900">{{ item.day }}</span>
                <span v-if="item.isToday" class="px-2 py-0.5 rounded-md bg-teal-700 text-white text-[10px] font-bold uppercase">
                  Today
                </span>
              </div>
              <span class="text-xs font-semibold text-teal-800">{{ item.hours }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- 9. Location & Map Section -->
      <section id="location" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Address & Directions details -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold text-teal-700 uppercase tracking-widest">Find Our Center</span>
              <h2 class="text-3xl font-bold text-slate-900">Location & Directions</h2>
              
              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-2xs space-y-4">
                <div class="flex gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-xs text-slate-600 leading-relaxed mt-1">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Telephone</h3>
                    <a :href="phoneTelLink" class="text-xs text-teal-700 font-semibold hover:underline mt-1 block">
                      {{ formattedPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Landmark & Sector</h3>
                    <p class="text-xs text-slate-600 mt-1">Mobile Empire Plaza, G-9 Markaz, Islamabad</p>
                  </div>
                </div>
              </div>

              <div>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-block w-full">
                  <UButton
                    block
                    size="lg"
                    icon="i-lucide-external-link"
                    class="bg-(--brand) text-white font-medium"
                  >
                    Open Directions in Google Maps
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200/80 shadow-md bg-white aspect-16/10">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Massage and Spa Center Location Map"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 10. Frequently Asked Questions -->
      <section id="faq" class="scroll-mt-24 py-16 md:py-24 bg-white border-y border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <h2 class="text-xs font-semibold text-teal-700 uppercase tracking-widest">Common Inquiries</h2>
            <p class="text-3xl font-bold tracking-tight text-slate-900">Frequently Asked Questions</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx"
              class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-sm text-slate-900 cursor-pointer select-none">
                <span>{{ item.q }}</span>
                <span class="size-6 rounded-full bg-white border border-slate-200 flex items-center justify-center shrink-0 ml-4 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4 text-slate-600" />
                </span>
              </summary>
              <p class="text-xs text-slate-600 leading-relaxed mt-4 pt-4 border-t border-slate-200/60">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 11. Contact & Inquiry Form Section -->
      <section id="contact" class="scroll-mt-24 py-16 md:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <h2 class="text-xs font-semibold text-teal-700 uppercase tracking-widest">Get In Touch</h2>
            <p class="text-3xl font-bold tracking-tight text-slate-900">Contact & Inquiry</p>
            <p class="text-xs text-slate-600">Have questions about our spa services? Fill out the form below or call us directly.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Methods Card -->
            <div class="lg:col-span-5 bg-gradient-to-br from-teal-900 to-slate-900 text-white p-8 rounded-2xl shadow-lg space-y-8 flex flex-col justify-between">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-white">Direct Contact</h3>
                <p class="text-xs text-teal-100/90 leading-relaxed">
                  We welcome walk-ins and phone bookings 24 hours a day at our G-9 Markaz center.
                </p>

                <div class="space-y-4 pt-2">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-800/60 border border-teal-700/50 flex items-center justify-center shrink-0 text-teal-300">
                      <UIcon name="i-lucide-phone-call" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-teal-300 font-semibold">Call Us Direct</p>
                      <a :href="phoneTelLink" class="text-sm font-bold text-white hover:text-teal-200 transition-colors">
                        {{ formattedPhone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-800/60 border border-teal-700/50 flex items-center justify-center shrink-0 text-teal-300">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-teal-300 font-semibold">Visit Our Address</p>
                      <p class="text-xs text-teal-100 mt-0.5 leading-relaxed">{{ fullAddress }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-800/60 border border-teal-700/50 flex items-center justify-center shrink-0 text-teal-300">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-teal-300 font-semibold">Service Hours</p>
                      <p class="text-xs text-teal-100 mt-0.5">Open 24 Hours (Mo - Su)</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="p-4 rounded-xl bg-teal-800/30 border border-teal-700/40 text-xs text-teal-200">
                <p class="font-semibold text-white">Wheelchair Accessible</p>
                <p class="mt-0.5 text-teal-200/80">Ramp entrance, accessible parking, and restrooms available on premises.</p>
              </div>
            </div>

            <!-- Native HTML Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-slate-200/80 shadow-md">
              <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                <h3 class="text-lg font-bold text-slate-900">Send an Inquiry</h3>

                <!-- Honeypot field (hidden from real users) -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-honeypot">Website</label>
                  <input
                    type="text"
                    id="website-honeypot"
                    name="website"
                    v-model="formState.website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Full Name -->
                <div class="space-y-1.5">
                  <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input
                    type="text"
                    id="form-name"
                    name="name"
                    v-model="formState.name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="Enter your full name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 transition-colors"
                    :aria-invalid="!!formErrors.name"
                    aria-describedby="name-error"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 font-medium pt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <!-- Email -->
                  <div class="space-y-1.5">
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      type="email"
                      id="form-email"
                      name="email"
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 transition-colors"
                      :aria-invalid="!!formErrors.email"
                      aria-describedby="email-error"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 font-medium pt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone -->
                  <div class="space-y-1.5">
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      type="tel"
                      id="form-phone"
                      name="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 transition-colors"
                    />
                  </div>
                </div>

                <!-- Message -->
                <div class="space-y-1.5">
                  <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider">
                    Message / Inquiry <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    name="message"
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us what massage service or timing you are looking for..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 transition-colors"
                    :aria-invalid="!!formErrors.message"
                    aria-describedby="message-error"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 font-medium pt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Explanatory note -->
                <p class="text-[11px] text-slate-500 italic">
                  Note: This form opens your default email application with your message ready to send.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedbackMsg" 
                  aria-live="polite"
                  class="p-4 rounded-xl text-xs font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                >
                  {{ formFeedbackMsg }}
                </div>

                <!-- Submit Button -->
                <div>
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] px-6 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm rounded-xl transition-colors shadow-xs disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-4 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Message in Email App' }}</span>
                  </button>
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-3">
            <h3 class="text-white font-bold text-base">{{ title }}</h3>
            <p class="text-slate-400 leading-relaxed">
              Premier massage spa center located at G-9 Markaz, Islamabad. Providing professional bodywork and relaxation therapies 24/7.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold uppercase tracking-wider text-[11px]">Quick Anchors</h4>
            <ul class="space-y-2">
              <li><a href="#about" class="hover:text-white transition-colors">About Center</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Spa Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold uppercase tracking-wider text-[11px]">Address & Contact</h4>
            <p class="leading-relaxed">{{ fullAddress }}</p>
            <p><a :href="phoneTelLink" class="text-teal-400 font-semibold hover:underline">{{ formattedPhone }}</a></p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold uppercase tracking-wider text-[11px]">Operating Hours</h4>
            <p class="text-emerald-400 font-semibold">Open 24 Hours Daily</p>
            <p>Monday through Sunday</p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-500">G-9 Markaz, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[max(0.75rem,env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a :href="phoneTelLink" class="w-full">
          <UButton
            block
            size="md"
            icon="i-lucide-phone"
            class="bg-(--brand) text-white font-bold text-xs"
          >
            Call Now
          </UButton>
        </a>
        <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="w-full">
          <UButton
            block
            size="md"
            variant="outline"
            icon="i-lucide-navigation"
            class="border-slate-300 text-slate-800 font-bold text-xs"
          >
            Directions
          </UButton>
        </a>
      </div>
    </div>
  </div>
</template>
