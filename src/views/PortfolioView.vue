<script setup>
import { computed, onMounted, ref } from 'vue'

const repositories = ref([])
const loading = ref(true)
const error = ref('')
const search = ref('')
const language = ref('All')
const sortBy = ref('updated')

async function fetchRepositories() {
  loading.value = true
  error.value = ''
  try {
    const response = await fetch('https://api.github.com/users/jaleighbemis/repos?sort=updated&per_page=100')
    if (!response.ok) throw new Error('Unable to load repositories')
    const data = await response.json()
    if (!Array.isArray(data)) throw new Error('Unexpected GitHub response')
    repositories.value = data.filter(repo => !repo.fork)
  } catch {
    error.value = 'Sorry, my projects could not be loaded right now. Please try again.'
  } finally {
    loading.value = false
  }
}

const languages = computed(() => ['All', ...new Set(repositories.value.map(repo => repo.language).filter(Boolean))].sort((a, b) => a === 'All' ? -1 : b === 'All' ? 1 : a.localeCompare(b)))
const filteredRepositories = computed(() => {
  const term = search.value.trim().toLowerCase()
  const matches = repositories.value.filter(repo =>
    (language.value === 'All' || repo.language === language.value) &&
    (!term || `${repo.name} ${repo.description || ''} ${repo.language || ''}`.toLowerCase().includes(term))
  )
  return [...matches].sort((a, b) => sortBy.value === 'name'
    ? a.name.localeCompare(b.name)
    : new Date(b.updated_at) - new Date(a.updated_at))
})
const isAiProjectListed = computed(() => repositories.value.some(repo => /palia|mining.scor/i.test(`${repo.name} ${repo.description || ''}`)))
function formatDate(date) {
  if (!date) return 'Not available'
  return new Date(date).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
}
onMounted(fetchRepositories)
</script>

<template>
  <div>
    <section class="section-wrap page-intro portfolio-intro"><p class="eyebrow">SELECTED WORK / GITHUB</p><h1>What I've been <span class="heading-accent">building.</span></h1><p class="page-lead">A live look at my public GitHub projects, from coursework to things I've explored on my own. Use the filters to find something interesting.</p></section>
    <section class="section-wrap projects-area" aria-label="GitHub projects">
      <div v-if="loading" class="state-panel" role="status">Loading projects from GitHub…</div>
      <div v-else-if="error" class="state-panel" role="alert"><p>{{ error }}</p><button type="button" class="button button-secondary" @click="fetchRepositories">Try again</button></div>
      <div v-else-if="repositories.length === 0" class="state-panel">No public repositories to display yet.</div>
      <template v-else>
        <div class="project-toolbar"><div class="project-count"><span class="eyebrow">PUBLIC REPOSITORIES</span><strong>{{ filteredRepositories.length }} <span>/ {{ repositories.length }}</span></strong></div>
          <div class="project-controls"><label class="search-field"><span class="sr-only">Search repositories</span><input v-model="search" type="search" placeholder="Search projects…" /></label><label><span class="sr-only">Filter by language</span><select v-model="language"><option v-for="item in languages" :key="item" :value="item">{{ item === 'All' ? 'All languages' : item }}</option></select></label><label><span class="sr-only">Sort projects</span><select v-model="sortBy"><option value="updated">Recently updated</option><option value="name">Name A–Z</option></select></label></div>
        </div>
        <div v-if="filteredRepositories.length === 0" class="state-panel">No projects match those filters. Try another search or language.</div>
        <div v-else class="repo-grid"><article v-for="(repo, index) in filteredRepositories" :key="repo.id" class="repo-card"><div class="repo-topline"><span class="repo-number">{{ String(index + 1).padStart(2, '0') }} / PROJECT</span><span v-if="repo.language" class="language-pill">{{ repo.language }}</span></div><h2><a :href="repo.html_url" target="_blank" rel="noopener noreferrer">{{ repo.name }} <span aria-hidden="true">↗</span></a></h2><p class="repo-description">{{ repo.description || 'A project shared on my public GitHub profile.' }}</p><div class="repo-bottom"><span>Updated {{ formatDate(repo.updated_at) }}</span><a :href="repo.html_url" target="_blank" rel="noopener noreferrer" :aria-label="`View ${repo.name} on GitHub`">View code <span aria-hidden="true">→</span></a></div></article></div>
        <p class="project-footnote">Projects are fetched live from GitHub. The AI-assisted course project should appear here once its repository is public and listed on this account.<span v-if="isAiProjectListed"> A Palia/mining project was found in the results.</span></p>
      </template>
    </section>
  </div>
</template>