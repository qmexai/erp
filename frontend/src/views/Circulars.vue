<template>
  <div class="circular-page">
    <header class="page-header">
      <div>
        <p class="eyebrow">Internal communications</p>
        <h1>Circulars</h1>
        <p>Official notices, quotations and client releases.</p>
      </div>
      <button v-if="canManage" class="primary-action" type="button" @click="openCreate">
        <span aria-hidden="true">+</span> New circular
      </button>
    </header>

    <div v-if="error" class="message error">{{ error }}</div>

    <section class="toolbar">
      <label class="search-field">
        <span>Search</span>
        <input v-model="search" type="search" placeholder="Title or reference number" />
      </label>
      <div class="count">{{ filteredCirculars.length }} circular{{ filteredCirculars.length === 1 ? '' : 's' }}</div>
    </section>

    <section class="circular-list" v-if="!loading">
      <article v-for="circular in filteredCirculars" :key="circular.id" class="circular-card">
        <div class="reference-mark">
          <span>{{ circular.reference_number }}</span>
        </div>
        <div class="circular-content">
          <div class="circular-heading">
            <div>
              <h2>{{ circular.title }}</h2>
              <p>{{ formatDate(circular.issue_date) }}</p>
            </div>
            <span class="status">Released</span>
          </div>
          <p v-if="circular.description" class="description">{{ circular.description }}</p>
          <div class="meta">
            <span>Issued by {{ circular.issued_by_name || 'Administration' }}</span>
          </div>
        </div>
        <div class="card-actions">
          <a :href="circular.drive_link" target="_blank" rel="noopener noreferrer" class="open-link">
            Open document
          </a>
          <button v-if="canManage" type="button" class="icon-action" @click="openEdit(circular)" title="Edit circular">
            Edit
          </button>
        </div>
      </article>

      <div v-if="!filteredCirculars.length" class="empty-state">
        <strong>No circulars found</strong>
        <span>{{ search ? 'Try a different search.' : 'New releases will appear here.' }}</span>
      </div>
    </section>

    <div v-if="loading" class="empty-state"><strong>Loading circulars...</strong></div>

    <div v-if="showModal" class="modal-backdrop" @click.self="closeModal">
      <section class="modal" role="dialog" aria-modal="true" aria-labelledby="circular-modal-title">
        <header class="modal-header">
          <div>
            <p class="eyebrow">{{ editing ? 'Update release' : 'Create release' }}</p>
            <h2 id="circular-modal-title">{{ editing ? 'Edit circular' : 'New circular' }}</h2>
          </div>
          <button type="button" class="close-button" @click="closeModal" aria-label="Close">×</button>
        </header>

        <form @submit.prevent="saveCircular" class="circular-form">
          <label class="wide">
            Circular title
            <input v-model.trim="form.title" type="text" required placeholder="e.g. Client quotation - Phase one" />
          </label>

          <label>
            Issue date
            <input v-model="form.issue_date" type="date" required />
          </label>

          <label>
            Reference number
            <input :value="editing ? editing.reference_number : 'Auto-generated on save'" disabled />
          </label>

          <label class="wide">
            Google Drive link
            <input v-model.trim="form.drive_link" type="url" required placeholder="https://drive.google.com/..." />
          </label>

          <label class="wide">
            Description <span class="optional">Optional</span>
            <textarea v-model.trim="form.description" rows="4" placeholder="Brief details about this circular"></textarea>
          </label>

          <div v-if="formError" class="message error wide">{{ formError }}</div>

          <footer class="modal-actions wide">
            <button type="button" class="secondary-action" @click="closeModal">Cancel</button>
            <button type="submit" class="primary-action" :disabled="saving">
              {{ saving ? 'Saving...' : editing ? 'Save changes' : 'Release circular' }}
            </button>
          </footer>
        </form>
      </section>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import apiClient from '../api'
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()
const circulars = ref([])
const search = ref('')
const loading = ref(true)
const saving = ref(false)
const error = ref('')
const formError = ref('')
const showModal = ref(false)
const editing = ref(null)
const form = ref({ title: '', issue_date: new Date().toISOString().slice(0, 10), drive_link: '', description: '' })

const canManage = computed(() => ['CEO', 'HR', 'Dept Head'].includes(auth.user?.role))
const filteredCirculars = computed(() => {
  const query = search.value.trim().toLowerCase()
  if (!query) return circulars.value
  return circulars.value.filter(item =>
    item.title?.toLowerCase().includes(query)
    || item.reference_number?.toLowerCase().includes(query)
  )
})

const fetchCirculars = async () => {
  loading.value = true
  error.value = ''
  try {
    const response = await apiClient.get('/circulars/')
    circulars.value = response.data.results || response.data
  } catch (caughtError) {
    error.value = caughtError.response?.data?.detail || 'Unable to load circulars.'
  } finally {
    loading.value = false
  }
}

const openCreate = () => {
  editing.value = null
  form.value = { title: '', issue_date: new Date().toISOString().slice(0, 10), drive_link: '', description: '' }
  formError.value = ''
  showModal.value = true
}

const openEdit = circular => {
  editing.value = circular
  form.value = {
    title: circular.title,
    issue_date: circular.issue_date,
    drive_link: circular.drive_link,
    description: circular.description || '',
  }
  formError.value = ''
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
  editing.value = null
}

const saveCircular = async () => {
  saving.value = true
  formError.value = ''
  try {
    if (editing.value) {
      await apiClient.patch(`/circulars/${editing.value.id}/`, form.value)
    } else {
      await apiClient.post('/circulars/', form.value)
    }
    closeModal()
    await fetchCirculars()
  } catch (caughtError) {
    const data = caughtError.response?.data
    formError.value = typeof data === 'object' ? Object.values(data).flat().join(' ') : 'Unable to save circular.'
  } finally {
    saving.value = false
  }
}

const formatDate = value => value
  ? new Date(`${value}T00:00:00`).toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' })
  : '—'

onMounted(fetchCirculars)
</script>

<style scoped>
.circular-page { color: var(--qx-text1); }
.page-header { display:flex; align-items:flex-end; justify-content:space-between; gap:18px; margin-bottom:24px; }
.page-header h1 { font-size:30px; line-height:1.1; margin:5px 0 7px; }
.page-header p:not(.eyebrow) { color:var(--qx-text3); }
.eyebrow { color:var(--qx-blue); font-size:10px; font-weight:800; text-transform:uppercase; letter-spacing:.14em; }
.primary-action,.secondary-action,.open-link,.icon-action { min-height:38px; display:inline-flex; align-items:center; justify-content:center; gap:7px; border-radius:9px; padding:0 14px; font-weight:700; text-decoration:none; }
.primary-action { background:var(--qx-blue); color:white; border:0; }
.secondary-action,.icon-action { background:var(--qx-bg2); color:var(--qx-text2); border:1px solid var(--qx-border2); }
.toolbar { display:flex; align-items:flex-end; justify-content:space-between; gap:16px; margin-bottom:14px; }
.search-field { display:grid; gap:7px; width:min(360px,100%); color:var(--qx-text3); font-size:11px; font-weight:700; text-transform:uppercase; }
.search-field input { height:40px; }
.count { color:var(--qx-text3); font-size:12px; }
.circular-list { display:grid; gap:10px; }
.circular-card { display:grid; grid-template-columns:150px minmax(0,1fr) auto; align-items:center; gap:16px; min-height:112px; padding:16px; background:var(--qx-bg1); border:1px solid var(--qx-border); border-radius:12px; }
.reference-mark { align-self:stretch; display:flex; align-items:center; padding-right:16px; border-right:1px solid var(--qx-border); color:var(--qx-blue); font-family:'JetBrains Mono',monospace; font-size:12px; font-weight:700; }
.circular-heading { display:flex; align-items:flex-start; justify-content:space-between; gap:12px; }
.circular-heading h2 { font-size:16px; }
.circular-heading p { margin-top:4px; color:var(--qx-text3); font-size:12px; }
.status { border-radius:999px; padding:5px 8px; background:var(--qx-green-d); color:#34d399; font-size:10px; font-weight:800; text-transform:uppercase; }
.description { margin-top:10px; color:var(--qx-text2); line-height:1.5; }
.meta { margin-top:8px; color:var(--qx-text3); font-size:11px; }
.card-actions { display:flex; align-items:center; gap:8px; }
.open-link { background:var(--qx-blue-d); color:var(--qx-blue); border:1px solid rgba(99,102,241,.22); }
.empty-state { display:grid; place-items:center; gap:6px; min-height:220px; border:1px dashed var(--qx-border2); border-radius:12px; color:var(--qx-text3); }
.empty-state strong { color:var(--qx-text1); }
.message { padding:11px 13px; border-radius:9px; margin-bottom:14px; }
.error { background:var(--qx-red-d); border:1px solid rgba(244,63,94,.25); color:#fda4af; }
.modal-backdrop { position:fixed; inset:0; z-index:100; display:grid; place-items:center; padding:20px; background:rgba(4,4,6,.72); backdrop-filter:blur(10px); }
.modal { width:min(680px,100%); max-height:calc(100vh - 40px); overflow:auto; background:var(--qx-bg1); border:1px solid var(--qx-border2); border-radius:16px; padding:22px; box-shadow:0 24px 64px rgba(0,0,0,.55); }
.modal-header { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:20px; }
.modal-header h2 { margin-top:4px; }
.close-button { width:32px; height:32px; border:1px solid var(--qx-border2); border-radius:8px; background:var(--qx-bg2); color:var(--qx-text2); font-size:20px; }
.circular-form { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px; }
.circular-form label { display:grid; gap:7px; color:var(--qx-text3); font-size:11px; font-weight:700; text-transform:uppercase; }
.circular-form input,.circular-form textarea { width:100%; resize:vertical; }
.circular-form input:disabled { opacity:.65; cursor:not-allowed; }
.wide { grid-column:1/-1; }
.optional { color:var(--qx-text3); font-size:9px; }
.modal-actions { display:flex; justify-content:flex-end; gap:9px; padding-top:16px; border-top:1px solid var(--qx-border); }
@media (max-width:800px) { .circular-card { grid-template-columns:1fr; } .reference-mark { min-height:36px; border-right:0; border-bottom:1px solid var(--qx-border); padding-right:0; padding-bottom:10px; } .card-actions { justify-content:flex-start; } }
@media (max-width:600px) { .page-header { align-items:flex-start; flex-direction:column; } .primary-action { width:100%; } .toolbar { align-items:stretch; flex-direction:column; } .search-field { width:100%; } .circular-form { grid-template-columns:1fr; } .wide { grid-column:auto; } }
</style>
