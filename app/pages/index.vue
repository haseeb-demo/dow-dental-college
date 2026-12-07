<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const mobileMenuOpen = ref(false)
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown) { return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '' }

const name = computed(() => b.value?.title || 'Dow Dental College')
const category = computed(() => b.value?.category || 'Dental College')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')

useHead({ htmlAttrs: { lang: 'en', class: 'scroll-smooth' } })
useSeoMeta({
  title: `${name.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care and education at ${name.value} in ${city.value}. Expert faculty, comprehensive dental services, and quality student training.`,
  ogTitle: `${name.value} | ${category.value}`,
  ogDescription: `Visit ${name.value} for quality dental treatment and education in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${name.value}`,
  twitterDescription: `Expert dental services at ${name.value} in ${city.value}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

function submitForm() {
  if (form.website) return
  const name = cleanString(form.name)
  const email = cleanString(form.email)
  const phone = cleanString(form.phone)
  const msg = cleanString(form.message)

  if (!name || !email || !msg) return

  const subject = `Enquiry from ${name} via the website`
  const body = `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'N/A'}\n\nMessage:\n${msg}`
  const mailto = `mailto:${encodeURIComponent(b.value?.emails?.[0] || 'info@dowdental.edu.pk')}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-stone-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <a href="#main" class="sr-only">Skip to content</a>
    
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="text-xl font-bold text-(--brand)">{{ name }}</div>
        <div class="hidden md:flex gap-6">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone || ''}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden" @click="mobileMenuOpen = true" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="relative mx-auto flex max-w-7xl flex-col items-center py-20 px-4 text-center">
        <h1 class="text-5xl font-extrabold tracking-tight md:text-7xl">{{ name }}</h1>
        <p class="mt-6 max-w-2xl text-xl text-stone-600">Excellence in dental education and clinical care in the heart of {{ city }}.</p>
        <div class="mt-10 flex gap-4">
          <UButton href="#contact" class="px-8 py-3 bg-(--brand) hover:bg-(--brand-dark)">Enquire Now</UButton>
          <UButton href="#location" variant="outline" class="px-8 py-3">Get Directions</UButton>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20 px-4">
        <div class="mx-auto max-w-4xl">
          <h2 class="text-3xl font-bold mb-8">About Us</h2>
          <p class="text-lg leading-relaxed text-stone-700">
            {{ name }} is a premier public sector dental college in {{ city }}, committed to the highest standards of dental education and patient care. 
            Our facility brings together expert faculty, dedicated healthcare professionals, and a collaborative learning environment.
          </p>
          <div class="mt-8 grid md:grid-cols-2 gap-4">
            <div v-for="opt in b?.about?.[0]?.options" :key="opt.name" class="flex items-center gap-2">
              <UIcon name="i-lucide-check" class="text-(--brand)" />
              <span>{{ opt.name }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4 mx-auto max-w-7xl">
        <div class="flex items-center justify-between mb-12">
          <h2 class="text-3xl font-bold">Selected Reviews</h2>
          <div class="text-center">
            <div class="text-4xl font-bold text-(--brand)">{{ b?.review_rating || 'N/A' }}</div>
            <div class="text-sm text-stone-500">{{ b?.review_count || 0 }} total reviews</div>
          </div>
        </div>
        <div class="grid md:grid-cols-3 gap-6">
          <div v-for="rev in b?.user_reviews?.slice(0, 6)" :key="rev.review_id" class="border p-6 rounded-2xl bg-white shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <div class="font-bold">{{ rev.Name }}</div>
                <div class="text-xs text-stone-500">{{ rev.When }}</div>
              </div>
            </div>
            <p class="text-stone-700 text-sm italic line-clamp-4">"{{ rev.Description }}"</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 mx-auto max-w-7xl">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> <span>{{ b?.complete_address?.street }}, {{ city }}</span></div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> <span>{{ b?.phone }}</span></div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="space-y-4 bg-stone-50 p-8 rounded-2xl border">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded"></textarea>
            </div>
            <input v-model="form.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
            <p class="text-xs text-stone-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="w-full justify-center bg-(--brand)">Send Email</UButton>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-10 text-center text-sm text-stone-500">
      &copy; {{ new Date().getFullYear() }} {{ name }}. All rights reserved.
    </footer>
  </div>
</template>

<style scoped>
.sticky { z-index: 100; }
</style>
