<script setup>
import { computed, reactive, ref } from 'vue'

const screen = ref('home')
const selectedTool = ref(null)
const laborSelection = ref(null)
const searchTerm = ref('')
const userName = ref('')

const tools = ref([
  {
    id: 1,
    name: 'Power Drill',
    owner: 'Sam',
    price: 5,
    deposit: 20,
    distance: '0.5 mi',
    desc: 'Good drill with battery.',
    img: 'https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=800&q=80'
  },
  {
    id: 2,
    name: 'Hammer',
    owner: 'Alex',
    price: 0,
    deposit: 0,
    distance: '0.2 mi',
    desc: 'Solid hammer.',
    img: 'https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&w=800&q=80'
  },
  {
    id: 3,
    name: 'Ladder',
    owner: 'Jamie',
    price: 10,
    deposit: 15,
    distance: '1.0 mi',
    desc: '8 ft ladder.',
    img: 'https://images.unsplash.com/photo-1507652313519-d4e9174996dd?auto=format&fit=crop&w=800&q=80'
  }
])

const messages = ref([
  { id: 1, from: 'Sam', text: 'You can pick it up at 4.' },
  { id: 2, from: 'Alex', text: 'Hammer is available.' }
])

const ownerRequests = ref([
  { id: 1, renter: 'Jordan', tool: 'Drill', dates: 'Feb 5–7', status: 'pending' }
])

const requestForm = reactive({ start: '', end: '', note: '' })
const newTool = reactive({ name: '', desc: '', price: '', deposit: '', image: '' })

const laborOptions = [
  { id: 1, type: 'Setup Only', price: 15 },
  { id: 2, type: 'Help Using the Tool', price: 25 },
  { id: 3, type: 'Full Assistance', price: 40 }
]

const messageCount = computed(() => messages.value.length)
const requestCount = computed(() => ownerRequests.value.length)

const welcomeName = computed(() => userName.value.trim() || 'Neighbor')

const filteredTools = computed(() => {
  if (!searchTerm.value.trim()) return tools.value
  return tools.value.filter((tool) =>
    tool.name.toLowerCase().includes(searchTerm.value.toLowerCase())
  )
})

const toolTotal = computed(() => {
  if (!selectedTool.value) return 0
  return (selectedTool.value.price || 0) + (selectedTool.value.deposit || 0)
})

const laborTotal = computed(() => {
  if (!laborSelection.value) return 0
  return (
    (laborSelection.value.tool.price || 0) +
    (laborSelection.value.tool.deposit || 0) +
    laborSelection.value.labor.price
  )
})

function navigate(next, payload = {})
{
  if (payload.tool) {
    selectedTool.value = payload.tool
  }

  if (next === 'laborRequest' && payload.labor && selectedTool.value) {
    laborSelection.value = { tool: selectedTool.value, labor: payload.labor }
  } else if (!['laborOptions', 'laborIntro'].includes(next)) {
    laborSelection.value = null
  }

  screen.value = next
}

function sendRequest()
{
  if (!selectedTool.value) return
  const note = requestForm.note.trim()
  messages.value.unshift({
    id: Date.now(),
    from: selectedTool.value.owner,
    text: `Request sent for ${selectedTool.value.name} (${requestForm.start} → ${requestForm.end}). ${note || 'Awaiting response.'}`
  })
  resetRequestForm()
  navigate('messages')
}

function resetRequestForm()
{
  requestForm.start = ''
  requestForm.end = ''
  requestForm.note = ''
}

function saveTool()
{
  if (!newTool.name.trim()) return
  tools.value.push({
    id: Date.now(),
    name: newTool.name,
    owner: 'You',
    price: Number(newTool.price) || 0,
    deposit: Number(newTool.deposit) || 0,
    distance: '0 mi',
    desc: newTool.desc || 'Owner provided tool.',
    img: newTool.image || ''
  })
  Object.assign(newTool, { name: '', desc: '', price: '', deposit: '', image: '' })
  navigate('profile')
}

function respondToOwnerRequest(request, status)
{
  request.status = status
}

function sendLaborRequest()
{
  if (!laborSelection.value) return
  messages.value.unshift({
    id: Date.now(),
    from: laborSelection.value.tool.owner,
    text: `Labor request: ${laborSelection.value.labor.type} for ${laborSelection.value.tool.name}.`
  })
  laborSelection.value = null
  navigate('messages')
}
</script>

<template>
  <div class="app-shell">
    <header class="app-header">
      <h1>Town and Tool</h1>
      <p>Borrow neighborhood tools, message owners, and add optional labor help.</p>
    </header>

    <section v-if="screen === 'home'" class="card stack home-panel">
      <h2>Welcome, {{ welcomeName }}</h2>
      <button class="btn" @click="navigate('search')">Search for Tools</button>
      <button class="btn" @click="navigate('messages')">
        Messages
        <span class="count-pill">{{ messageCount }}</span>
      </button>
      <button class="btn" @click="navigate('ownerRequests')">
        Incoming Requests
        <span class="count-pill">{{ requestCount }}</span>
      </button>
      <button class="btn" @click="navigate('profile')">My Profile</button>
      <button class="btn" @click="navigate('addTool')">Add a Tool</button>
    </section>

    <section v-else-if="screen === 'search'" class="stack">
      <div class="card stack">
        <input v-model="searchTerm" placeholder="Search for a tool..." class="input" />
        <div v-if="!filteredTools.length" class="empty">No tools match the search.</div>
        <article
          v-for="tool in filteredTools"
          :key="tool.id"
          class="card row clickable tool-card"
          @click="navigate('tool', { tool })"
        >
          <div v-if="tool.img" class="tool-thumb">
            <img :src="tool.img" :alt="`${tool.name} photo`" loading="lazy" />
          </div>
          <div class="tool-card-body">
            <p class="title">{{ tool.name }} — {{ tool.price ? `$${tool.price}/day` : 'Free' }}</p>
            <p class="muted">{{ tool.distance }} — Owner: {{ tool.owner }}</p>
          </div>
        </article>
        <button class="btn secondary" @click="navigate('home')">Back</button>
      </div>
    </section>

    <section v-else-if="screen === 'tool' && selectedTool" class="card stack">
      <h2>{{ selectedTool.name }}</h2>
      <div v-if="selectedTool.img" class="photo-wrapper">
        <img :src="selectedTool.img" :alt="`${selectedTool.name} photo`" class="tool-photo" loading="lazy" />
      </div>
      <div v-else class="photo-placeholder">Photo</div>
      <p>{{ selectedTool.desc }}</p>
      <p><strong>Price:</strong> {{ selectedTool.price ? `$${selectedTool.price}/day` : 'Free' }}</p>
      <p><strong>Deposit:</strong> {{ selectedTool.deposit ? `$${selectedTool.deposit}` : 'None' }}</p>
      <p><strong>Total (tool + deposit):</strong> ${{ toolTotal }}</p>
      <button class="btn" @click="navigate('request')">Request Tool</button>
      <button class="btn" @click="navigate('laborIntro')">Hire Labor</button>
      <button class="btn secondary" @click="navigate('search')">Back</button>
    </section>

    <section v-else-if="screen === 'request' && selectedTool" class="card stack">
      <h2>Request {{ selectedTool.name }}</h2>
      <input v-model="requestForm.start" placeholder="Start date" class="input" />
      <input v-model="requestForm.end" placeholder="End date" class="input" />
      <textarea v-model="requestForm.note" placeholder="Message to owner..." class="input"></textarea>
      <p><strong>Total:</strong> ${{ toolTotal }}</p>
      <button class="btn" @click="sendRequest">Send Request</button>
      <button class="btn secondary" @click="navigate('tool')">Back</button>
    </section>

    <section v-else-if="screen === 'messages'" class="card stack">
      <h2>Messages ({{ messageCount }})</h2>
      <article v-for="(msg, index) in messages" :key="msg.id" class="card">
        <p class="count-label">Message {{ index + 1 }} of {{ messageCount }}</p>
        <p><strong>{{ msg.from }}:</strong> {{ msg.text }}</p>
      </article>
      <button class="btn secondary" @click="navigate('home')">Back</button>
    </section>

    <section v-else-if="screen === 'ownerRequests'" class="card stack">
      <h2>Incoming Requests ({{ requestCount }})</h2>
      <article v-for="(request, index) in ownerRequests" :key="request.id" class="card stack">
        <p class="count-label">Request {{ index + 1 }} of {{ requestCount }}</p>
        <p><strong>{{ request.renter }}</strong> wants your {{ request.tool }}</p>
        <p>{{ request.dates }}</p>
        <p>Status: <span class="status" :class="request.status">{{ request.status }}</span></p>
        <div class="row gap">
          <button class="btn" @click="respondToOwnerRequest(request, 'accepted')">Accept</button>
          <button class="btn danger" @click="respondToOwnerRequest(request, 'rejected')">Reject</button>
        </div>
      </article>
      <button class="btn secondary" @click="navigate('home')">Back</button>
    </section>

    <section v-else-if="screen === 'profile'" class="card stack">
      <h2>My Profile</h2>
      <p><strong>Name:</strong> You</p>
      <p><strong>Location:</strong> 0.4 mi radius</p>
      <p><strong>Your Tools:</strong></p>
      <ul class="list">
        <li v-for="tool in tools" :key="tool.id">{{ tool.name }}</li>
      </ul>
      <button class="btn" @click="navigate('addTool')">Add Tool</button>
      <button class="btn secondary" @click="navigate('home')">Back</button>
    </section>

    <section v-else-if="screen === 'addTool'" class="card stack">
      <h2>Add a Tool</h2>
      <input v-model="newTool.name" placeholder="Tool name" class="input" />
      <textarea v-model="newTool.desc" placeholder="Description" class="input"></textarea>
      <input v-model="newTool.price" placeholder="Price per day (optional)" class="input" />
      <input v-model="newTool.deposit" placeholder="Deposit (optional)" class="input" />
      <input v-model="newTool.image" placeholder="Image URL (optional)" class="input" />
      <button class="btn" @click="saveTool">Save Tool</button>
      <button class="btn secondary" @click="navigate('home')">Back</button>
    </section>

    <section v-else-if="screen === 'laborIntro' && selectedTool" class="card stack">
      <h2>Hire Labor With This Tool</h2>
      <p>The tool owner can also help you use the tool. Choose if you want help.</p>
      <button class="btn" @click="navigate('laborOptions')">See Labor Options</button>
      <button class="btn secondary" @click="navigate('tool')">Back</button>
    </section>

    <section v-else-if="screen === 'laborOptions' && selectedTool" class="stack">
      <div class="card stack">
        <h2>Select Labor Option</h2>
        <article
          v-for="labor in laborOptions"
          :key="labor.id"
          class="card clickable"
          @click="navigate('laborRequest', { labor })"
        >
          <p class="title">{{ labor.type }}</p>
          <p class="muted">${{ labor.price }}</p>
        </article>
        <button class="btn secondary" @click="navigate('laborIntro')">Back</button>
      </div>
    </section>

    <section v-else-if="screen === 'laborRequest' && laborSelection" class="card stack">
      <h2>Confirm Labor + Tool</h2>
      <p><strong>Tool:</strong> {{ laborSelection.tool.name }}</p>
      <p><strong>Labor:</strong> {{ laborSelection.labor.type }}</p>
      <p><strong>Total:</strong> ${{ laborTotal }}</p>
      <button class="btn" @click="sendLaborRequest">Send Request</button>
      <button class="btn secondary" @click="navigate('laborOptions')">Back</button>
    </section>
  </div>
</template>

<style scoped>
:global(body) {
  font-family: 'Inter', 'Space Grotesk', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: linear-gradient(180deg, #fffdf3 0%, #fff9e3 55%, #f9f1d2 100%);
  min-height: 100vh;
  margin: 0;
  color: #373324;
}

.app-shell {
  max-width: 720px;
  margin: 0 auto;
  padding: 2.25rem 1.75rem 4rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.app-header {
  text-align: center;
}

.app-header h1 {
  margin: 0;
  font-size: 2.4rem;
  font-family: 'Fraunces', 'Inter', 'Space Grotesk', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: #004aad;
  letter-spacing: 0.04em;
}

.app-header p {
  margin-top: 0.5rem;
  color: rgba(55, 51, 36, 0.75);
}

.card {
  background: #ffffff;
  border-radius: 1.25rem;
  padding: 1.4rem;
  box-shadow: 0 16px 32px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(0, 74, 173, 0.08);
}

.stack {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card.stack {
  margin-left: auto;
  margin-right: auto;
  width: 100%;
}

.card.stack.home-panel {
  align-items: center;
  text-align: center;
}

.home-panel .btn {
  width: 100%;
}

.count-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-left: 0.5rem;
  min-width: 1.8rem;
  padding: 0.15rem 0.6rem;
  border-radius: 999px;
  background: #004aad;
  color: #fff9e3;
  font-size: 0.82rem;
  font-weight: 700;
}

.count-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: rgba(55, 51, 36, 0.55);
  margin-bottom: 0.4rem;
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.row.gap {
  gap: 0.5rem;
}

.clickable {
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
  border: 1px solid transparent;
}

.clickable:hover {
  transform: translateY(-3px);
  border-color: rgba(0, 74, 173, 0.35);
  box-shadow: 0 18px 34px rgba(0, 0, 0, 0.12);
}

.tool-card {
  align-items: center;
  gap: 1rem;
}

.tool-card-body {
  flex: 1;
}

.tool-thumb {
  width: 64px;
  height: 64px;
  border-radius: 0.9rem;
  overflow: hidden;
  box-shadow: 0 8px 18px rgba(0, 0, 0, 0.12);
}

.tool-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.btn {
  border: none;
  border-radius: 0.9rem;
  padding: 0.85rem 1.35rem;
  background: #004aad;
  color: #fff9e3;
  font-weight: 700;
  letter-spacing: 0.04em;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
  box-shadow: 0 12px 24px rgba(0, 74, 173, 0.28);
}

.btn:hover {
  transform: translateY(-2px);
  background: #003b8c;
  box-shadow: 0 16px 30px rgba(0, 59, 140, 0.35);
}

.btn.secondary {
  background: #fff9e3;
  color: #373324;
  border: 1px solid rgba(55, 51, 36, 0.2);
  box-shadow: none;
}

.btn.secondary:hover {
  background: #f5ecca;
}

.btn.danger {
  background: #c94f00;
  color: #fff9e3;
  box-shadow: 0 12px 24px rgba(201, 79, 0, 0.25);
}

.btn.danger:hover {
  background: #a83f00;
}

.input {
  width: 100%;
  border-radius: 0.85rem;
  border: 1px solid rgba(0, 74, 173, 0.25);
  padding: 0.85rem 1rem;
  font-size: 1rem;
  background: #ffffff;
  color: #373324;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.input:focus {
  outline: none;
  border-color: #004aad;
  box-shadow: 0 0 0 3px rgba(0, 74, 173, 0.2);
}

textarea.input {
  min-height: 96px;
  resize: vertical;
}

.title {
  font-weight: 600;
  color: #004aad;
}

.muted {
  font-size: 0.9rem;
  color: rgba(55, 51, 36, 0.65);
}

.list {
  margin: 0;
  padding-left: 1.25rem;
  color: #373324;
}

.photo-wrapper {
  border-radius: 1rem;
  overflow: hidden;
  box-shadow: 0 18px 36px rgba(0, 0, 0, 0.18);
}

.tool-photo {
  width: 100%;
  height: 220px;
  object-fit: cover;
  display: block;
}

.photo-placeholder {
  background: linear-gradient(135deg, #fff9e3, #004aad);
  height: 8rem;
  border-radius: 0.9rem;
  display: grid;
  place-items: center;
  color: #fff9e3;
  font-weight: 600;
}

.empty {
  padding: 1rem;
  text-align: center;
  color: rgba(55, 51, 36, 0.65);
}

.status {
  text-transform: capitalize;
  font-weight: 600;
}

.status.accepted {
  color: #004aad;
}

.status.rejected {
  color: #c94f00;
}
</style>
