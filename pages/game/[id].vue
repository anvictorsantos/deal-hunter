<template>
  <div v-if="game">
    <section class="grid grid-cols-1 items-center gap-6 py-12 md:grid-cols-[280px,1fr] md:gap-12 md:py-20">
      <div class="relative aspect-[3/4] w-full max-w-[280px] overflow-hidden rounded-lg bg-surface-card shadow-[0_16px_40px_rgba(0,0,0,0.18)]">
        <div class="absolute inset-0 flex items-center justify-center p-4 text-center font-display text-lg text-mute">
          {{ game.name }}
        </div>
        <img v-if="game.coverImage" :src="game.coverImage" :alt="game.name" class="relative h-full w-full object-cover" @error="hideBrokenImage" />
      </div>
      <div>
        <h1 class="font-display text-4xl font-light leading-tight tracking-tight md:text-5xl">{{ game.name }}</h1>
        <p class="mt-2 text-lg text-body">{{ game.platformName }}</p>
        <div class="mt-8 flex items-center gap-4">
          <button
            @click="toggle"
            class="h-12 rounded-full px-7 text-lg font-semibold tracking-wide transition-colors"
            :class="inWishlist ? 'bg-surface-card text-ink' : 'bg-primary text-white hover:bg-primary-pressed'"
          >
            {{ inWishlist ? 'In watchlist' : 'Add to watchlist' }}
          </button>
        </div>
      </div>
    </section>

    <section class="pb-16 sm:pb-24">
      <div v-if="best" class="mb-10 grid grid-cols-1 gap-6 lg:grid-cols-[1.6fr_1fr]">
        <a
          :href="best.url"
          target="_blank"
          rel="noopener"
          class="flex items-center gap-5 rounded-[10px] border border-hairline p-6 transition-colors hover:border-primary"
        >
          <div class="h-32 w-24 shrink-0 overflow-hidden rounded bg-surface-card">
            <img v-if="best.imageUrl" :src="best.imageUrl" :alt="best.title" class="h-full w-full object-cover" @error="hideBrokenImage" />
          </div>
          <div class="min-w-0 flex-1">
            <p class="text-xs text-mute">Best price · {{ best.condition || 'used' }} · {{ marketplaceLabel(best.marketplace) }}</p>
            <p class="mt-1 font-medium leading-snug">{{ best.title }}</p>
            <p class="mt-1 text-sm text-mute">{{ bestSellerLine(best) }}</p>
          </div>
          <div class="shrink-0 text-right text-3xl font-medium text-commerce tabular-nums">{{ Number(best.price).toFixed(2) }} {{ best.currency }}</div>
        </a>
        <div class="rounded-[10px] border border-hairline px-5 py-2">
          <p class="pt-3 text-xs text-mute">Also available</p>
          <div class="divide-y divide-hairline">
            <a
              v-for="r in retailerLinks"
              :key="r.name"
              :href="r.url"
              target="_blank"
              rel="noopener"
              class="group flex items-center justify-between py-3.5"
            >
              <div>
                <div class="text-sm">{{ r.name }}</div>
                <div class="text-xs text-mute">{{ r.detail }}</div>
              </div>
              <span class="text-sm text-mute transition-colors group-hover:text-primary">Open ↗</span>
            </a>
          </div>
        </div>
      </div>

      <div class="mb-2 flex items-baseline justify-between gap-4">
        <h2 class="font-display text-3xl font-light">OLX listings</h2>
        <div class="flex items-center gap-3">
          <span class="text-sm text-mute">Cheapest first</span>
          <button
            @click="toggleNearby"
            :disabled="nearPending"
            :aria-pressed="nearActive"
            class="h-8 rounded-full border border-hairline px-4 text-sm transition-colors disabled:opacity-50"
            :class="nearActive ? 'bg-primary text-white' : 'text-body hover:text-primary'"
          >
            {{ nearPending ? 'Locating…' : nearActive && listingsPending ? 'Updating…' : 'Near me' }}
          </button>
        </div>
      </div>
      <p v-if="nearError" class="mb-2 text-sm text-mute">{{ nearError }}</p>
      <div v-if="polling" class="py-5 text-sm text-mute">Checking OLX for listings…</div>
      <div v-else-if="listingsPending && !listings?.length" class="py-5 text-sm text-mute">Loading listings</div>
      <div v-else-if="!listings?.length" class="py-5 text-sm text-mute">
        {{ nearActive ? 'No listings near you yet. Try without Near me.' : 'No listings matched for this Game yet. Try after cron or check the OLX link.' }}
      </div>
      <div v-else class="divide-y divide-hairline">
        <div v-for="(l, i) in listings" :key="l.id" class="flex items-center gap-4 py-5">
          <div class="w-10 shrink-0 font-display text-3xl font-light" :class="i === 0 ? 'text-primary' : 'text-ash'">{{ i + 1 }}</div>
          <div class="h-12 w-12 shrink-0 overflow-hidden rounded bg-surface-card">
            <img v-if="l.imageUrl" :src="l.imageUrl" :alt="l.title" class="h-12 w-12 object-cover" @error="hideBrokenImage" />
          </div>
          <div class="min-w-0 flex-1">
            <a :href="l.url" target="_blank" class="font-medium hover:text-primary">{{ l.title }}</a>
            <div class="mt-0.5 text-sm text-mute">
              {{ l.location }}
              <span class="ml-2 inline-block rounded-full bg-surface-card px-2.5 py-0.5 text-xs font-medium text-mute">{{ l.condition || '—' }}</span>
              <span
                v-if="l.seller"
                :title="sellerTooltip(l.seller)"
                class="ml-1 inline-block rounded-full px-2.5 py-0.5 text-xs font-medium"
                :class="l.seller.trustScore >= 70 ? 'bg-surface-card text-commerce' : 'bg-surface-card text-mute'"
              >{{ trustLabel(l.seller.trustScore) }}</span>
            </div>
          </div>
          <div class="text-right">
            <div class="text-2xl font-medium text-commerce tabular-nums">{{ Number(l.price).toFixed(2) }} {{ l.currency }}</div>
            <div class="mt-0.5 text-sm text-mute">{{ marketplaceLabel(l.marketplace) }}</div>
          </div>
        </div>
      </div>
      <p v-if="listings?.length" class="mt-6 text-sm text-mute">Listings fetch live on first visit, then hourly for watched titles. Prices link to the seller on OLX.pt.</p>
    </section>
  </div>
</template>

<script setup lang="ts">
const hideBrokenImage = useImgFallback()
const route = useRoute()
const id = route.params.id as string
const { data: game } = await useFetch(`/api/games/${id}`)
if (!game.value) throw createError({ statusCode: 404, statusMessage: 'Game not found' })
const MARKETPLACE_LABELS: Record<string, string> = {
  olx_pt: 'OLX.pt',
  cex_pt: 'CeX',
  worten_pt: 'Worten',
  fnac_pt: 'Fnac',
  cashconverters_pt: 'CashConverters',
}
const marketplaceLabel = (id: string) => MARKETPLACE_LABELS[id] ?? id
const searchTerm = computed(() => `${game.value?.name ?? ''} ${game.value?.platformName ?? ''}`.replace(/\s*\(\d{4}\)\s*/g, ' ').trim())
const retailerLinks = computed(() => {
  const q = encodeURIComponent(searchTerm.value)
  if (!searchTerm.value) return []
  return [
    { name: 'Worten', detail: 'New games', url: `https://www.worten.pt/search?query=${q}` },
    { name: 'Fnac', detail: 'New games', url: `https://www.fnac.pt/SearchResult/ResultList.aspx?Search=${q}` },
    { name: 'CeX', detail: 'Used games', url: `https://pt.webuy.com/search/?stext=${q}` },
    { name: 'CashConverters', detail: 'Used games', url: `https://www.cashconverters.pt/pt/pt/search/?q=${q}` },
  ]
})

const coords = ref<{ lat: number; lon: number } | null>(null)
const nearPending = ref(false)
const nearError = ref<string | null>(null)
const nearActive = computed(() => coords.value !== null)

const { data: listings, pending: listingsPending, refresh } = await useAsyncData(
  `listings-${id}`,
  () => $fetch<any[]>(`/api/games/${id}/listings${coords.value ? `?lat=${coords.value.lat}&lon=${coords.value.lon}` : ''}`),
  { watch: [coords] }
)

const polling = ref(false)
if (import.meta.client) {
  onMounted(async () => {
    if (listings.value?.length) return
    polling.value = true
    for (let i = 0; i < 5 && !listings.value?.length; i++) {
      await new Promise(r => setTimeout(r, 3000))
      await refresh()
    }
    polling.value = false
  })
}

function toggleNearby() {
  if (coords.value) {
    coords.value = null
    nearError.value = null
    return
  }
  if (!import.meta.client || !navigator.geolocation) {
    nearError.value = 'Location is not available in this browser'
    return
  }
  nearPending.value = true
  navigator.geolocation.getCurrentPosition(
    pos => {
      nearPending.value = false
      nearError.value = null
      coords.value = { lat: pos.coords.latitude, lon: pos.coords.longitude }
    },
    err => {
      nearPending.value = false
      nearError.value = err.code === err.PERMISSION_DENIED ? 'Location permission denied' : 'Could not get your location'
    },
    { enableHighAccuracy: false, timeout: 10000, maximumAge: 300000 }
  )
}

const best = computed(() => listings.value?.[0] ?? null)
const bestSellerLine = (l: any) => [l.seller?.name, l.location, l.seller ? trustLabel(l.seller.trustScore) : null].filter(Boolean).join(' · ')

const { isWishlisted, toggle: toggleStore } = useWishlist()

const trustLabel = (score: number) => score >= 70 ? 'Trusted seller' : score >= 40 ? 'Check seller' : 'New seller'
const sellerTooltip = (seller: any) => [
  seller.name,
  seller.adsCount != null ? `${seller.adsCount} ads` : 'ad count unknown',
  seller.rating != null ? `${seller.rating}/5` : 'no rating',
  seller.memberSince ? `member since ${new Date(seller.memberSince).getFullYear()}` : 'member date unknown',
].join(' · ')
const inWishlist = computed(() => isWishlisted(id))
function toggle() { toggleStore(id) }
</script>
