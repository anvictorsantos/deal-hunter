<template>
  <div>
    <section class="grid grid-cols-1 items-center gap-8 py-12 sm:py-20 md:grid-cols-5 md:gap-16 lg:py-24">
      <div class="md:col-span-2">
        <h1 class="font-display text-4xl font-light leading-tight tracking-tight sm:text-5xl">Game deals, tracked hourly across OLX.pt</h1>
        <p class="mt-4 max-w-md text-lg leading-normal text-body">Search the RAWG catalog and watch the games you care about. Listings from Portuguese marketplaces, cheapest first — refreshed for watched titles every hour.</p>
        <a href="#search" class="mt-8 inline-flex h-12 items-center rounded-full bg-primary px-7 text-lg font-semibold tracking-wide text-white transition-colors hover:bg-primary-pressed">Search catalog</a>
      </div>
      <div class="grid grid-cols-2 gap-4 md:col-span-3">
        <NuxtLink v-for="g in fanGames" :key="g.id" :to="`/game/${g.id}`" class="group">
          <div class="relative aspect-[3/4] overflow-hidden rounded-lg bg-surface-card">
            <img v-if="g.coverImage" :src="g.coverImage" :alt="g.name" class="absolute inset-0 h-full w-full object-cover transition-opacity group-hover:opacity-90" @error="hideBrokenImage" />
            <span class="absolute bottom-0 left-0 p-4 font-display text-xl font-light leading-tight text-white drop-shadow-[0_1px_2px_rgba(0,0,0,0.6)]">{{ g.name }}</span>
          </div>
        </NuxtLink>
      </div>
    </section>

    <section id="search" class="flex flex-col gap-3 border-t border-hairline py-8 sm:flex-row sm:items-center">
      <label for="search-games" class="sr-only">Search games</label>
      <input id="search-games" v-model="q" @keyup.enter="search" placeholder="Search games" class="h-12 w-full max-w-[560px] rounded border border-ash px-4 text-base focus:border-2 focus:border-primary focus:outline-none" />
      <label for="platform-filter" class="sr-only">Platform</label>
      <select id="platform-filter" v-model="platformSlug" class="h-12 rounded border border-ash px-3 text-base">
        <option value="">All platforms</option>
        <optgroup v-for="group in platformGroups" :key="group.name" :label="group.name">
          <option v-for="p in group.platforms" :key="p.slug" :value="p.slug">{{ p.name }}</option>
        </optgroup>
      </select>
      <button @click="search" :disabled="pending" class="h-12 rounded-full bg-primary px-7 text-lg font-semibold tracking-wide text-white transition-colors hover:bg-primary-pressed disabled:opacity-50">Search</button>
    </section>

    <section v-if="searched" class="full-bleed mt-8 bg-surface-card py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-8">
        <div class="mb-6 flex items-baseline justify-between">
          <h2 class="font-display text-3xl font-light">{{ q ? `Results — ${q}` : 'Results' }}</h2>
          <span v-if="groupedGames.length" class="text-sm text-mute tabular-nums">{{ groupedGames.length }} titles{{ platformName ? ` · ${platformName}` : '' }}</span>
        </div>
        <div v-if="pending" class="text-sm text-mute">Searching</div>
        <div v-else-if="games?.length === 0" class="text-sm text-mute">No games found.</div>
        <div v-else class="grid grid-cols-2 gap-6 sm:grid-cols-3 lg:grid-cols-4">
          <div v-for="group in groupedGames" :key="group.name" class="overflow-hidden rounded-lg bg-white transition-shadow hover:shadow-[0_4px_12px_rgba(0,0,0,0.16)]">
            <NuxtLink :to="`/game/${group.games[0].id}`">
              <div v-if="group.games[0].coverImage" class="aspect-[3/4] w-full overflow-hidden">
                <img :src="group.games[0].coverImage" :alt="group.name" class="h-full w-full object-cover" @error="hideBrokenImage" />
              </div>
            </NuxtLink>
            <div class="p-4">
              <NuxtLink :to="`/game/${group.games[0].id}`" class="line-clamp-2 text-base font-medium hover:text-primary">{{ group.name }}</NuxtLink>
              <div class="mt-1 flex flex-wrap gap-x-3 gap-y-1 text-sm text-mute">
                <NuxtLink v-for="g in group.games" :key="g.id" :to="`/game/${g.id}`" class="hover:text-primary">{{ g.platformName }}</NuxtLink>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section v-if="wishlistGames.length" class="py-16">
      <div class="mb-2 flex items-baseline justify-between">
        <h2 class="font-display text-3xl font-light">Watchlist</h2>
        <span class="text-sm text-mute tabular-nums">{{ wishlistGames.length }} titles · stored locally</span>
      </div>
      <div class="divide-y divide-hairline">
        <div v-for="g in wishlistGames" :key="g.id" class="flex items-center gap-4 py-4">
          <div class="h-16 w-12 shrink-0 overflow-hidden rounded bg-surface-card">
            <img v-if="g.coverImage" :src="g.coverImage" :alt="g.name" class="h-16 w-12 object-cover" @error="hideBrokenImage" />
          </div>
          <div class="min-w-0 flex-1">
            <NuxtLink :to="`/game/${g.id}`" class="text-base font-medium hover:text-primary">{{ g.name }}</NuxtLink>
            <div class="mt-0.5 text-sm text-mute">{{ g.platformName }}</div>
          </div>
          <button @click="removeWishlistGame(g.id)" class="shrink-0 text-sm font-medium text-mute transition-colors hover:text-ink">Remove</button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const hideBrokenImage = useImgFallback()
const q = ref('')
const platformSlug = ref('')
const searched = ref(false)
const { data: platforms } = await useFetch('/api/platforms')
const pending = ref(false)
const games = ref<any[]>([])
const fanGames = ref<any[]>([])
const { games: wishlistGames, remove: removeWishlistGame } = useWishlistGames()

const groupedGames = computed(() => {
  const map = new Map<string, any[]>()
  for (const g of games.value) {
    const list = map.get(g.name)
    if (list) list.push(g); else map.set(g.name, [g])
  }
  return [...map].map(([name, list]) => ({ name, games: list }))
})
const platformName = computed(() =>
  platforms.value?.find(p => p.slug === platformSlug.value)?.name ?? ''
)

const platformGroups = computed(() => {
  const groups = new Map<string, any[]>()
  for (const p of platforms.value ?? []) {
    if (!groups.has(p.brandName)) groups.set(p.brandName, [])
    groups.get(p.brandName)!.push(p)
  }
  return [...groups].map(([name, list]) => ({ name, platforms: list }))
})

let searching = false
async function search() {
  if (searching) return
  searching = true
  searched.value = true
  pending.value = true
  try {
    games.value = await $fetch('/api/games', { query: { q: q.value, platform: platformSlug.value } })
  } finally { pending.value = false; searching = false }
}

// hero fan: first catalog hits, fetched once so the hero stays stable across searches
onMounted(async () => {
  try { fanGames.value = (await $fetch<any[]>('/api/games', { query: {} })).slice(0, 4) } catch {}
})
</script>

<style scoped>
/* full-bleed band inside the centered main container */
.full-bleed {
  width: 100vw;
  margin-left: calc(50% - 50vw);
}
</style>
