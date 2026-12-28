<template>
  <main class="min-h-screen bg-primary-light dark:bg-primary-dark text-gray-900 dark:text-white">
    <TheHeader />
  <div class="pt-28 pb-16">
    <div class="container mx-auto px-4 max-w-5xl">
      <Breadcrumbs :crumbs="[{ label: 'Home', to: '/' }, { label: 'Blog' }]" />
      <h1 class="text-4xl font-bold text-black dark:text-white mb-2">Blog</h1>
      <p class="text-lg text-gray-700 dark:text-gray-400 mb-12">Notes on full-stack development, architecture, and tooling.</p>

      <div v-if="posts && posts.length" class="flex flex-col gap-6">
        <BlogPostCard v-for="post in posts" :key="post._path" :post="post" horizontal />
      </div>

      <p v-else class="text-gray-500 dark:text-gray-400">No posts yet.</p>

      <nav v-if="totalPages > 1" aria-label="Pagination" class="flex items-center justify-center gap-1 sm:gap-2 mt-12">
        <NuxtLink
          :to="page > 1 ? pageLink(page - 1) : undefined"
          aria-label="Previous page"
          :class="[navClass, page > 1 ? idleClass : disabledClass]"
        >
          &larr;<span class="hidden sm:inline">&nbsp;Prev</span>
        </NuxtLink>

        <template v-for="(item, index) in pageItems" :key="index">
          <span v-if="item === null" aria-hidden="true" :class="[cellClass, 'text-gray-500']">&hellip;</span>
          <NuxtLink
            v-else
            :to="pageLink(item)"
            :aria-label="`Page ${item}`"
            :aria-current="item === page ? 'page' : undefined"
            :class="[cellClass, 'border transition-colors', item === page ? 'border-orange-500 bg-orange-500/10 text-orange-500' : idleClass]"
          >
            {{ item }}
          </NuxtLink>
        </template>

        <NuxtLink
          :to="page < totalPages ? pageLink(page + 1) : undefined"
          aria-label="Next page"
          :class="[navClass, page < totalPages ? idleClass : disabledClass]"
        >
          <span class="hidden sm:inline">Next&nbsp;</span>&rarr;
        </NuxtLink>
      </nav>
    </div>
  </div>
  </main>
</template>

<script setup lang="ts">
import TheHeader from '~/components/TheHeader.vue'
import type { BlogPost } from '~/types/blog'

const POSTS_PER_PAGE = 10

const route = useRoute()
const page = computed(() => Math.max(1, Number(route.query.page) || 1))

const { data: allSlugs } = await useAsyncData('blog-posts-count', () =>
  queryContent('/blog').only(['_path']).find()
)

const totalPages = computed(() => Math.ceil((allSlugs.value?.length ?? 0) / POSTS_PER_PAGE))

// First, last and the pages around the current one; null marks a gap.
// Always 7 items once there are more than 7 pages, so the row doesn't jump.
const pageItems = computed<(number | null)[]>(() => {
  const total = totalPages.value
  const current = Math.min(page.value, total)
  const range = (from: number, to: number) => Array.from({ length: to - from + 1 }, (_, i) => from + i)

  if (total <= 7) return range(1, total)
  if (current <= 4) return [...range(1, 5), null, total]
  if (current >= total - 3) return [1, null, ...range(total - 4, total)]
  return [1, null, current - 1, current, current + 1, null, total]
})

const pageLink = (p: number) => ({ query: p === 1 ? {} : { page: p } })

const cellClass = 'w-8 h-9 sm:w-10 sm:h-10 shrink-0 flex items-center justify-center rounded-lg text-sm font-medium'
const navClass = 'w-8 h-9 sm:w-auto sm:h-10 sm:px-4 shrink-0 flex items-center justify-center whitespace-nowrap rounded-lg border text-sm font-medium transition-colors'
const idleClass = 'border-gray-300 dark:border-blue-900/40 hover:border-orange-500/50 dark:hover:border-orange-500/50 text-gray-700 dark:text-gray-300'
const disabledClass = 'pointer-events-none opacity-40 border-gray-200 dark:border-blue-900/20 text-gray-400 dark:text-gray-600'

const { data: posts } = await useAsyncData(
  () => `blog-posts-page-${page.value}`,
  () => queryContent('/blog')
    .sort({ date: -1 })
    .skip((page.value - 1) * POSTS_PER_PAGE)
    .limit(POSTS_PER_PAGE)
    .find() as unknown as Promise<BlogPost[]>,
  { watch: [page] }
)

useHead({
  title: computed(() => page.value > 1 ? `Blog - Page ${page.value} - Paweł Kucia` : 'Blog - Paweł Kucia'),
  meta: [
    { name: 'description', content: 'Notes on full-stack development, architecture, and tooling by Paweł Kucia.' }
  ]
})
</script>
