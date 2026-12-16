
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

// SEO & Metadata
useSeoMeta({
  title: `${b.value?.title || 'RAEES LAW ACADEMY'} | Education center in Lahore`,
  description: 'Premier legal education and exam preparation center in Garden Town, Lahore. Expert mentorship and supportive learning environment for law aspirants.',
  ogTitle: `${b.value?.title || 'RAEES LAW ACADEMY'} | Education center in Lahore`,
  ogDescription: 'Expert legal education and exam preparation in Lahore. Join Raees Law Academy for professional guidance and a supportive learning environment.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'RAEES LAW ACADEMY'}`,
  twitterDescription: 'Professional legal exam preparation and education in Lahore.'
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Utility Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => cleanString(b.value?.title) || 'RAEES LAW ACADEMY')
const addressStr = computed(() => b.value?.address || 'Awami Complex, 14 New, Usman Block Garden Town, Lahore, 54000, Pakistan')

// Mobile Menu State
const isMobileMenuOpen = ref(false)

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@raeeslawacademy.example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-sm border-b border-slate-200">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 flex h-20 items-center justify-between">
        <div class="text-xl font-bold tracking-tight text-(--brand)">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <UButton to="#contact" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Get Guidance</UButton>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <!-- Mobile Menu -->
      <div v-if="isMobileMenuOpen" class="md:hidden border-t p-4 bg-white flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative py-20 lg:py-32 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <h1 class="text-4xl lg:text-6xl font-bold tracking-tight text-slate-900 mb-6">
              Empowering Law Aspirants in <span class="text-(--brand)">Lahore</span>
            </h1>
            <p class="text-lg text-slate-600 mb-8">
              At Raees Law Academy, we provide elite exam preparation and legal education designed to help you succeed in your career. Join our community of dedicated law students today.
            </p>
            <div class="flex gap-4">
              <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Start Preparation</UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12">Excellence in Legal Education</h2>
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="prose prose-slate max-w-none">
              <p>Raees Law Academy, located in the heart of Lahore, is a premier education center dedicated to providing top-tier legal guidance. We specialize in comprehensive preparation for law exams, ensuring every student masters complex concepts with ease.</p>
              <p>Our teaching philosophy centers on patience, dedication, and interactive learning. Rather than relying on rote memorization, our faculty utilizes structured, step-by-step methodologies to explain intricate legal principles, fostering a disciplined and motivated learning environment.</p>
            </div>
            <div class="rounded-2xl overflow-hidden shadow-xl bg-slate-100 aspect-video flex items-center justify-center text-slate-400">
               <img src="https://images.unsplash.com/photo-1524178232363-1fb2b075b655?q=80&w=1200&auto=format&fit=crop" alt="Law education" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b?.user_reviews?.slice(0, 3)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" class="size-10" />
                <div>
                  <div class="font-semibold">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-sm text-slate-600 line-clamp-4">{{ review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
              <p class="text-slate-600 mb-8">Have questions about our law prep courses? Reach out to us. We are here to guide you on your journey.</p>
              
              <div class="space-y-4">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="text-(--brand)" />
                  <span>{{ b?.phone }}</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                  <span>{{ addressStr }}</span>
                </div>
              </div>
            </div>

            <form @submit.prevent="submitForm" class="bg-slate-50 p-8 rounded-xl shadow-sm">
              <div class="space-y-4">
                <div>
                  <label class="block text-sm font-medium mb-1">Name</label>
                  <input v-model="form.name" required class="w-full p-2 border border-slate-300 rounded-md" />
                </div>
                <div>
                  <label class="block text-sm font-medium mb-1">Email</label>
                  <input v-model="form.email" type="email" required class="w-full p-2 border border-slate-300 rounded-md" />
                </div>
                <div>
                  <label class="block text-sm font-medium mb-1">Message</label>
                  <textarea v-model="form.message" required class="w-full p-2 border border-slate-300 rounded-md h-32"></textarea>
                </div>
                <input type="text" name="website" class="hidden" tabindex="-1" aria-hidden="true" />
                <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md hover:bg-(--brand-dark)">Send Enquiry</button>
                <p v-if="formStatus === 'success'" class="text-sm text-green-600 mt-2">Your email app should have opened. If it did not, contact us directly.</p>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-slate-400 py-12">
      <div class="mx-auto max-w-7xl px-4 text-center">
        <p class="font-bold text-white mb-2">{{ businessName }}</p>
        <p class="text-sm">Premier legal education and exam preparation center in Lahore, Pakistan. Dedicated to student success.</p>
        <p class="text-xs mt-8">&copy; {{ currentYear }} {{ businessName }}. All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t p-2 flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 flex justify-center py-2 bg-(--brand) text-white rounded-md">Call</a>
      <a href="#contact" class="flex-1 flex justify-center py-2 bg-slate-200 text-slate-900 rounded-md">Enquire</a>
    </div>
  </div>
</template>

<style>
.prose { max-width: 65ch; }
</style>
