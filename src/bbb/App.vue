<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import {
  createUserWithEmailAndPassword, onAuthStateChanged, signInWithEmailAndPassword,
  signOut, updateProfile
} from 'firebase/auth'
import {
  addDoc, collection, doc, getDoc, getDocs, limit, onSnapshot, orderBy,
  query, serverTimestamp, setDoc, updateDoc, where
} from 'firebase/firestore'
import { auth, db, firebaseConfigured } from './firebase'
import {
  ArrowLeft, ArrowUp, Check, CheckCheck, CircleUserRound, LogOut, MessageCircle,
  Search, Send, Settings2, ShieldCheck, UserPlus, Users, X
} from 'lucide-vue-next'

const user = ref(null)
const authMode = ref('login')
// KONVO visual controls
const lampLit = ref(true)
const lampColor = ref('139, 92, 246')
const showPassword = ref(false)

const lampColors = [
  { name: 'Ultraviolet', rgb: '139, 92, 246' },
  { name: 'Aurora teal', rgb: '45, 212, 191' },
  { name: 'Coral sunset', rgb: '255, 111, 97' },
  { name: 'Google green', rgb: '52, 168, 83' }
  
]
function toggleLamp() {
  lampLit.value = !lampLit.value
}

function selectLampColor(color) {
  lampColor.value = color
}
const email = ref('')
const password = ref('')
const displayName = ref('')
const username = ref('')
const authError = ref('')
const busy = ref(false)
const contacts = ref([])
const selected = ref(null)
const messages = ref([])
const messageText = ref('')
const searchText = ref('')
const friendUsername = ref('')
const friendError = ref('')
const showAddFriend = ref(false)
const loadingMessages = ref(false)
let stopAuth, stopContacts, stopMessages

const initials = name => (name || '?').trim().split(/\s+/).slice(0, 2).map(x => x[0]).join('').toUpperCase()
const prettyTime = value => {
  if (!value?.toDate) return ''
  return value.toDate().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
}
const filteredContacts = computed(() => {
  const term = searchText.value.toLowerCase().trim()
  if (!term) return contacts.value
  return contacts.value.filter(c => `${c.displayName} ${c.username}`.toLowerCase().includes(term))
})

onMounted(() => {
  if (!firebaseConfigured) return
  stopAuth = onAuthStateChanged(auth, async current => {
    user.value = current
    if (current) {
      await ensureProfile(current)
      listenContacts()
    } else {
      stopContacts?.()
      stopMessages?.()
      contacts.value = []
      selected.value = null
    }
  })
})
onBeforeUnmount(() => { stopAuth?.(); stopContacts?.(); stopMessages?.() })

async function ensureProfile(current) {
  const userRef = doc(db, 'users', current.uid)
  const snap = await getDoc(userRef)
  if (!snap.exists()) {
    const safeUsername = (current.displayName || current.email?.split('@')[0] || 'member')
      .toLowerCase().replace(/[^a-z0-9_]/g, '').slice(0, 18) + current.uid.slice(0, 4)
    await setDoc(userRef, {
      uid: current.uid, displayName: current.displayName || 'New member',
      username: safeUsername, email: current.email || '', createdAt: serverTimestamp()
    })
  }
}
async function submitAuth() {
  authError.value = ''
  if (!firebaseConfigured) return
  busy.value = true
  try {
    if (authMode.value === 'signup') {
      if (password.value.length < 6) throw new Error('Use a password with at least 6 characters.')
      const cleanUsername = username.value.trim().toLowerCase().replace(/[^a-z0-9_]/g, '')
      if (cleanUsername.length < 3) throw new Error('Choose a username with at least 3 letters or numbers.')
      const result = await createUserWithEmailAndPassword(auth, email.value.trim(), password.value)
      await updateProfile(result.user, { displayName: displayName.value.trim() })
      await setDoc(doc(db, 'users', result.user.uid), {
        uid: result.user.uid, displayName: displayName.value.trim(),
        username: cleanUsername, email: email.value.trim(), createdAt: serverTimestamp()
      })
      user.value = result.user
    } else {
      await signInWithEmailAndPassword(auth, email.value.trim(), password.value)
    }
  } catch (error) {
    authError.value = error.code === 'auth/email-already-in-use' ? 'That email already has an account.'
      : error.code === 'auth/invalid-credential' ? 'Email or password is incorrect.'
      : error.code === 'auth/weak-password' ? 'Choose a stronger password.'
      : error.message || 'Something went wrong. Please try again.'
  } finally { busy.value = false }
}
function listenContacts() {
  stopContacts?.()
  const q = query(collection(db, 'users', user.value.uid, 'contacts'), orderBy('addedAt', 'desc'))
  stopContacts = onSnapshot(q, async snap => {
    const list = await Promise.all(snap.docs.map(async item => {
      const profile = await getDoc(doc(db, 'users', item.id))
      return profile.exists() ? { ...profile.data(), id: item.id } : null
    }))
    contacts.value = list.filter(Boolean)
    if (selected.value) {
      const fresh = contacts.value.find(c => c.id === selected.value.id)
      if (fresh) selected.value = fresh
    }
  })
}
async function addFriend() {
  friendError.value = ''
  const handle = friendUsername.value.trim().toLowerCase().replace(/^@/, '')
  if (!handle) return
  try {
    const q = query(collection(db, 'users'), where('username', '==', handle), limit(1))
    const result = await getDocs(q)
    if (result.empty) throw new Error('No account found with that username.')
    const friend = result.docs[0]
    if (friend.id === user.value.uid) throw new Error('You cannot add your own account.')
    await setDoc(doc(db, 'users', user.value.uid, 'contacts', friend.id), { addedAt: serverTimestamp() })
    friendUsername.value = ''
    showAddFriend.value = false
    openChat({ ...friend.data(), id: friend.id })
  } catch (e) { friendError.value = e.message || 'Could not add friend.' }
}
function openChat(contact) {
  selected.value = contact
  messages.value = []
  stopMessages?.()
  loadingMessages.value = true
  const chatId = [user.value.uid, contact.id].sort().join('_')
  const chatRef = doc(db, 'chats', chatId)
  setDoc(chatRef, { members: [user.value.uid, contact.id] }, { merge: true })
  const q = query(collection(db, 'chats', chatId, 'messages'), orderBy('createdAt', 'asc'))
  stopMessages = onSnapshot(q, snap => {
    messages.value = snap.docs.map(d => ({ id: d.id, ...d.data() }))
    loadingMessages.value = false
    nextTick(() => {
      const el = document.querySelector('.message-scroll')
      if (el) el.scrollTop = el.scrollHeight
    })
  })
}
async function sendMessage() {
  const body = messageText.value.trim()
  if (!body || !selected.value) return
  messageText.value = ''
  const chatId = [user.value.uid, selected.value.id].sort().join('_')
  try {
    await addDoc(collection(db, 'chats', chatId, 'messages'), {
      text: body, senderId: user.value.uid, createdAt: serverTimestamp()
    })
    await updateDoc(doc(db, 'chats', chatId), { lastMessage: body, updatedAt: serverTimestamp() })
  } catch (e) {
    messageText.value = body
    authError.value = 'Message could not be sent. Check your connection and Firestore rules.'
  }
}
async function logout() { await signOut(auth) }
</script>

<template>
  <main class="page">
    <div v-if="!firebaseConfigured" class="setup-card">
      <div class="brand-mark"><MessageCircle :size="25" /></div>
      <p class="eyebrow">YOUR SPACE TO CONNECT</p>
      <h1>One setup step<br /><span>before hello.</span></h1>
      <p class="muted">Connect this app to your Firebase project to enable real accounts and live messages.</p>
      <ol>
        <li>Create a Firebase project at <a href="https://console.firebase.google.com/" target="_blank" rel="noreferrer">console.firebase.google.com</a>.</li>
        <li>Enable <b>Authentication → Email/Password</b> and create a <b>Cloud Firestore</b> database.</li>
        <li>Copy your web app config into a new <code>.env</code> file using <code>.env.example</code>.</li>
        <li>Publish the Firestore rules from <code>firestore.rules</code> (included in this folder).</li>
        <li>Run <code>npm install</code>, then <code>npm run dev</code>.</li>
      </ol>
      <p class="notice"><ShieldCheck :size="17" /> The project includes authentication and database rules. Never publish your Firebase admin/service-account key in this app.</p>
    </div>

    <section v-else-if="!user" class="auth-screen" :style="{ '--lamp': lampColor }">
      <div class="stage">
    <div class="brand">
      <div class="brand-mark"><MessageCircle :size="22" /></div>
      <b>KONVO</b>
    </div>

    <div class="lamp-area">
      <div class="shade" :class="{ 'lamp-off': !lampLit }"></div>
      <button class="lamp-switch" @click="toggleLamp" aria-label="Toggle lamp">
        <span class="lamp-icon">✦</span>
      </button>
      <div class="beam"></div>
    </div>

    <div class="chat-preview">
      <div class="preview-message">Hey! How's your day going?</div>
      <div class="preview-message reply">Pretty good! What about yours?</div>
      <div class="preview-message">Ready for a new konvo?</div>
    </div>

    <div class="stage-copy">
      <p class="eyebrow">A SPACE TO CONNECT</p>
      <h1>Every good konvo starts with <span>a light on.</span></h1>
      <p class="muted">A little space for the conversations that matter.</p>
    </div>

    <div class="swatches">
      <button
        v-for="color in lampColors"
        :key="color.name"
        :style="{ '--swatch': `rgb(${color.rgb})` }"
        :class="{ active: lampColor === color.rgb }"
        :aria-label="color.name"
        @click="selectLampColor(color.rgb)"
      ></button>
    </div>
  </div>

  <div class="auth-area">
    <div class="auth-content">
      <div class="brand-mark mobile-brand"><MessageCircle :size="22" /></div>

      <p class="eyebrow">{{ authMode === 'login' ? 'WELCOME BACK' : 'JOIN THE CONVERSATION' }}</p>

      <h1>{{ authMode === 'login' ? 'Welcome back.' : 'Say hello.' }}</h1>

      <p class="muted">
        {{ authMode === 'login'
          ? 'Your conversations are waiting for you.'
          : 'Create your KONVO account and meet your people.' }}
      </p>

      <form @submit.prevent="submitAuth">
        <label v-if="authMode === 'signup'">
          Display name
          <input v-model="displayName" autocomplete="name" required placeholder="Your name" />
        </label>

        <label v-if="authMode === 'signup'">
          Username
          <input v-model="username" autocomplete="username" required placeholder="Choose a username" />
        </label>

        <label>
          Email address
          <input v-model="email" type="email" autocomplete="email" required placeholder="you@example.com" />
        </label>

        <label>
          Password
          <div class="password-field">
            <input
              v-model="password"
              :type="showPassword ? 'text' : 'password'"
              :autocomplete="authMode === 'login' ? 'current-password' : 'new-password'"
              minlength="6"
              required
              placeholder="At least 6 characters"
            />
            <button type="button" @click="showPassword = !showPassword">
              {{ showPassword ? 'Hide' : 'Show' }}
            </button>
          </div>
        </label>

        <p v-if="authError" class="error">{{ authError }}</p>

        <button class="cta" type="submit" :disabled="busy">
          {{ busy ? 'Please wait…' : authMode === 'login' ? 'Sign in' : 'Create account' }}
          <ArrowUp :size="18" />
        </button>
      </form>

      <p class="switch-auth">
        {{ authMode === 'login' ? 'New to KONVO?' : 'Already have an account?' }}
        <button @click="authMode = authMode === 'login' ? 'signup' : 'login'; authError = ''">
          {{ authMode === 'login' ? 'Create account' : 'Sign in' }}
        </button>
      </p>
    </div>
  </div>
    </section>

    <section v-else class="messenger">
      <aside class="sidebar" :class="{ 'mobile-hidden': selected }">
        <header class="side-header">
          <div class="brand-lockup"><div class="brand-mark small"><MessageCircle :size="19" /></div><b>traos<span>.</span></b></div>
          <button class="icon-btn" title="Sign out" @click="logout"><LogOut :size="18" /></button>
        </header>
        <div class="welcome"><p class="eyebrow">YOUR MESSAGES</p><h2>Hey, {{ user.displayName?.split(' ')[0] || 'there' }}.</h2><p class="muted">Good conversations start here.</p></div>
        <div class="search-wrap"><Search :size="17" /><input v-model="searchText" placeholder="Search friends" /></div>
        <div class="section-heading"><span>FRIENDS</span><button @click="showAddFriend = true"><UserPlus :size="16" /> Add friend</button></div>
        <div v-if="!filteredContacts.length" class="empty-friends"><Users :size="24" /><b>No friends yet</b><span>Add a friend using their username.</span></div>
        <button v-for="contact in filteredContacts" :key="contact.id" class="contact" :class="{ active: selected?.id === contact.id }" @click="openChat(contact)">
          <div class="avatar">{{ initials(contact.displayName) }}<i></i></div>
          <div class="contact-info"><b>{{ contact.displayName }}</b><span>@{{ contact.username }}</span></div>
          <span v-if="selected?.id === contact.id" class="active-dot"></span>
        </button>
        <footer class="profile-footer"><div class="avatar me">{{ initials(user.displayName) }}</div><div><b>{{ user.displayName }}</b><span>@{{ user.email }}</span></div><span class="online-dot"></span></footer>
      </aside>

      <section class="chat-panel" :class="{ 'mobile-hidden': !selected }">
        <template v-if="selected">
          <header class="chat-header">
            <button class="icon-btn back-btn" @click="selected = null; stopMessages?.()"><ArrowLeft :size="20" /></button>
            <div class="avatar">{{ initials(selected.displayName) }}</div>
            <div class="chat-person"><b>{{ selected.displayName }}</b><span>@{{ selected.username }}</span></div>
            <div class="secure-label"><ShieldCheck :size="15" /> Private chat</div>
          </header>
          <div class="message-scroll">
            <div class="date-divider"><span>YOUR CONVERSATION</span></div>
            <div v-if="loadingMessages" class="empty-chat">Loading messages…</div>
            <div v-else-if="!messages.length" class="empty-chat"><div class="empty-icon"><MessageCircle :size="23" /></div><b>Say hello 👋</b><span>Your conversation starts with one message.</span></div>
            <div v-for="message in messages" :key="message.id" class="message-row" :class="{ mine: message.senderId === user.uid }">
              <div class="bubble">
                <p>{{ message.text }}</p>
                <small>{{ prettyTime(message.createdAt) }} <CheckCheck v-if="message.senderId === user.uid" :size="13" /></small>
              </div>
            </div>
          </div>
          <form class="composer" @submit.prevent="sendMessage">
            <input v-model="messageText" placeholder="Write a message…" maxlength="3000" />
            <button class="send-btn" :disabled="!messageText.trim()" aria-label="Send message"><Send :size="18" /></button>
          </form>
        </template>
        <div v-else class="welcome-panel">
          <div class="welcome-art"><MessageCircle :size="42" /><span></span><span></span></div>
          <p class="eyebrow">A LITTLE CLOSER, EVERY DAY</p><h2>Good things happen<br />when we <span>connect.</span></h2>
          <p class="muted">Choose a friend and start a conversation.</p>
        </div>
      </section>

      <div v-if="showAddFriend" class="modal-backdrop" @click.self="showAddFriend = false">
        <div class="modal">
          <button class="modal-close" @click="showAddFriend = false"><X :size="19" /></button>
          <div class="brand-mark small"><UserPlus :size="19" /></div>
          <h2>Find your people.</h2><p class="muted">Enter your friend's exact username.</p>
          <form @submit.prevent="addFriend"><label>Friend's username<input v-model="friendUsername" placeholder="e.g. alex_01" required autofocus /></label><p v-if="friendError" class="error">{{ friendError }}</p><button class="primary full">Add friend <ArrowUp :size="17" /></button></form>
        </div>
      </div>
    </section>
  </main>
</template>
