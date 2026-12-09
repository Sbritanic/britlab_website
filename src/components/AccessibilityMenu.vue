<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'

// Menú de accesibilidad flotante. Las preferencias se guardan en localStorage y
// se aplican como clases sobre <html>. Los estilos alcanzan a todos los hijos
// directos de <body> (header, menú móvil, portada/chatbot, #app y footer, que
// viven en index.html), salvo los elementos del propio menú, marcados con
// .a11y-ui y teletransportados a <body> para no quedar afectados.

const STORAGE_KEY = 'britlab-a11y'
const FONT_MIN = 80
const FONT_MAX = 160
const FONT_STEP = 10

// Opciones con varios estados: cada clic avanza al siguiente y, después del
// último, vuelve a "desactivado".
const CYCLES = {
  contrast: [
    { value: 'invert', label: 'Invertir colores' },
    { value: 'dark', label: 'Contraste oscuro' },
    { value: 'light', label: 'Contraste de luz' },
  ],
  saturation: [
    { value: 'low', label: 'Baja saturación' },
    { value: 'high', label: 'Alta saturación' },
    { value: 'none', label: 'Desaturar' },
  ],
  cursor: [
    { value: 'big', label: 'Cursor grande' },
    { value: 'mask', label: 'Máscara de lectura' },
  ],
}

const defaults = () => ({
  fontSize: 100,
  contrast: null,
  saturation: null,
  cursor: null,
  highlightLinks: false,
  hideImages: false,
  readableFont: false,
})

const settings = reactive(defaults())
const open = ref(false)
const panelRef = ref(null)
const toggleRef = ref(null)
const mouseY = ref(window.innerHeight / 2)

const MASK_HEIGHT = 120

function load() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}')
    const clean = defaults()
    for (const key of Object.keys(clean)) {
      if (!(key in saved)) continue
      if (CYCLES[key] && !CYCLES[key].some((s) => s.value === saved[key])) continue
      clean[key] = saved[key]
    }
    Object.assign(settings, clean)
  } catch {
    Object.assign(settings, defaults())
  }
}

function apply() {
  const root = document.documentElement
  root.style.fontSize = settings.fontSize === 100 ? '' : `${settings.fontSize}%`
  root.classList.toggle('a11y-contrast-invert', settings.contrast === 'invert')
  root.classList.toggle('a11y-contrast-dark', settings.contrast === 'dark')
  root.classList.toggle('a11y-contrast-light', settings.contrast === 'light')
  root.classList.toggle('a11y-highlight-links', settings.highlightLinks)
  root.classList.toggle('a11y-hide-images', settings.hideImages)
  root.classList.toggle('a11y-readable-font', settings.readableFont)
  root.classList.toggle('a11y-big-cursor', settings.cursor === 'big')

  // El filtro se aplica a cada hijo directo de <body> (no a <body> mismo) para
  // no afectar al menú; los hijos que son position: fixed (header, menú móvil)
  // siguen funcionando porque el filtro está sobre ellos y no sobre un ancestro.
  const filters = []
  if (settings.saturation === 'low') filters.push('saturate(50%)')
  if (settings.saturation === 'high') filters.push('saturate(200%)')
  if (settings.saturation === 'none') filters.push('grayscale(100%)')
  if (settings.contrast === 'invert') filters.push('invert(100%) hue-rotate(180deg)')
  root.classList.toggle('a11y-filtered', filters.length > 0)
  root.style.setProperty('--a11y-filter', filters.join(' ') || 'none')

  const isDefault = JSON.stringify(settings) === JSON.stringify(defaults())
  if (isDefault) localStorage.removeItem(STORAGE_KEY)
  else localStorage.setItem(STORAGE_KEY, JSON.stringify(settings))
}

function cycle(key) {
  const states = CYCLES[key]
  const idx = states.findIndex((s) => s.value === settings[key])
  settings[key] = idx === states.length - 1 ? null : states[idx + 1].value
}

function cycleInfo(key) {
  const states = CYCLES[key]
  const idx = states.findIndex((s) => s.value === settings[key])
  return { states, idx, current: idx >= 0 ? states[idx].label : null }
}

const options = computed(() => [
  {
    key: 'inc', label: 'Aumentar texto', icon: 'text_increase',
    action: () => (settings.fontSize = Math.min(FONT_MAX, settings.fontSize + FONT_STEP)),
    active: settings.fontSize > 100, disabled: settings.fontSize >= FONT_MAX,
    badge: `${settings.fontSize}%`,
  },
  {
    key: 'dec', label: 'Disminuir texto', icon: 'text_decrease',
    action: () => (settings.fontSize = Math.max(FONT_MIN, settings.fontSize - FONT_STEP)),
    active: settings.fontSize < 100, disabled: settings.fontSize <= FONT_MIN,
  },
  { key: 'contrast', label: 'Contraste', icon: 'contrast', cycle: cycleInfo('contrast') },
  { key: 'saturation', label: 'Saturación', icon: 'palette', cycle: cycleInfo('saturation') },
  { key: 'cursor', label: 'Cursor', icon: 'arrow_selector_tool', cycle: cycleInfo('cursor') },
  {
    key: 'links', label: 'Resaltar enlaces', icon: 'link',
    action: () => (settings.highlightLinks = !settings.highlightLinks), active: settings.highlightLinks,
  },
  {
    key: 'images', label: 'Ocultar imágenes', icon: 'hide_image',
    action: () => (settings.hideImages = !settings.hideImages), active: settings.hideImages,
  },
  {
    key: 'font', label: 'Fuente legible', icon: 'font_download',
    action: () => (settings.readableFont = !settings.readableFont), active: settings.readableFont,
  },
].map((opt) => (opt.cycle
  ? { ...opt, action: () => cycle(opt.key), active: opt.cycle.idx >= 0 }
  : opt)))

function reset() {
  Object.assign(settings, defaults())
}

function toggle() {
  open.value = !open.value
}
function close(returnFocus = false) {
  open.value = false
  if (returnFocus) toggleRef.value?.focus()
}
function onKeydown(e) {
  if (e.key === 'Escape' && open.value) close(true)
}
function onClickOutside(e) {
  if (!open.value) return
  if (panelRef.value?.contains(e.target) || toggleRef.value?.contains(e.target)) return
  close()
}
function onMouseMove(e) {
  mouseY.value = e.clientY
}

const maskTop = computed(() => `${Math.max(0, mouseY.value - MASK_HEIGHT / 2)}px`)
const maskBottom = computed(() => `${Math.max(0, mouseY.value + MASK_HEIGHT / 2)}px`)

watch(settings, apply, { deep: true })

onMounted(() => {
  load()
  apply()
  document.addEventListener('keydown', onKeydown)
  document.addEventListener('mousedown', onClickOutside)
  document.addEventListener('mousemove', onMouseMove, { passive: true })
})
onBeforeUnmount(() => {
  document.removeEventListener('keydown', onKeydown)
  document.removeEventListener('mousedown', onClickOutside)
  document.removeEventListener('mousemove', onMouseMove)
})
</script>

<template>
  <Teleport to="body">
    <!-- Máscara de lectura: oscurece todo menos una franja que sigue al mouse -->
    <div v-if="settings.cursor === 'mask'" class="a11y-ui a11y-reading-mask" aria-hidden="true">
      <div class="a11y-reading-mask__shade" :style="{ top: 0, height: maskTop }"></div>
      <div class="a11y-reading-mask__shade" :style="{ top: maskBottom, bottom: 0 }"></div>
    </div>

    <div class="a11y-ui a11y-widget fixed right-0 top-1/3 z-[10001] flex flex-row-reverse items-start font-sans">
      <button
        ref="toggleRef"
        type="button"
        class="flex h-12 w-12 items-center justify-center rounded-l-xl bg-brit-teal text-white shadow-lg transition-colors hover:bg-brit-teal-dark focus:outline-none focus-visible:ring-4 focus-visible:ring-brit-teal/40"
        :aria-expanded="open"
        aria-controls="a11y-panel"
        aria-label="Abrir barra de herramientas de accesibilidad"
        title="Accesibilidad"
        @click="toggle"
      >
        <span class="material-symbols-outlined text-[28px]" aria-hidden="true">accessibility_new</span>
      </button>

      <Transition
        enter-from-class="translate-x-4 opacity-0"
        enter-active-class="transition duration-200 ease-out"
        leave-to-class="translate-x-4 opacity-0"
        leave-active-class="transition duration-150 ease-in"
      >
        <nav
          v-show="open"
          id="a11y-panel"
          ref="panelRef"
          class="mr-2 max-h-[80vh] w-72 overflow-y-auto rounded-xl border border-slate-200 bg-white text-slate-700 shadow-2xl"
          aria-labelledby="a11y-title"
        >
          <div class="flex items-center justify-between bg-brit-teal px-4 py-3 text-white">
            <h2 id="a11y-title" class="text-sm font-bold uppercase tracking-wide">Herramientas de accesibilidad</h2>
            <button
              type="button"
              class="flex h-7 w-7 items-center justify-center rounded-full hover:bg-white/20 focus:outline-none focus-visible:ring-2 focus-visible:ring-white"
              aria-label="Cerrar barra de accesibilidad"
              @click="close(true)"
            >
              <span class="material-symbols-outlined text-[20px]" aria-hidden="true">close</span>
            </button>
          </div>

          <ul class="py-1">
            <li v-for="opt in options" :key="opt.key">
              <button
                type="button"
                class="flex w-full items-center gap-3 px-4 py-2.5 text-left text-sm font-medium transition-colors hover:bg-brit-teal/10 hover:text-brit-teal-dark focus:outline-none focus-visible:bg-brit-teal/10 disabled:cursor-not-allowed disabled:opacity-40"
                :class="opt.active ? 'bg-brit-teal/10 text-brit-teal-dark' : ''"
                :aria-pressed="opt.cycle ? undefined : opt.active"
                :aria-label="opt.cycle ? `${opt.label}: ${opt.cycle.current || 'desactivado'}. Clic para cambiar` : undefined"
                :disabled="opt.disabled"
                @click="opt.action"
              >
                <span class="material-symbols-outlined text-[22px]" aria-hidden="true">{{ opt.icon }}</span>
                <span class="flex flex-col">
                  <span>{{ opt.label }}</span>
                  <span v-if="opt.cycle" class="text-xs font-normal" :class="opt.active ? 'text-brit-teal-dark' : 'text-slate-400'">
                    {{ opt.cycle.current || 'Desactivado' }}
                  </span>
                </span>
                <span v-if="opt.badge" class="ml-auto text-xs text-slate-400">{{ opt.badge }}</span>
                <span v-if="opt.cycle" class="ml-auto flex gap-1" aria-hidden="true">
                  <span
                    v-for="(s, i) in opt.cycle.states"
                    :key="s.value"
                    class="h-1.5 w-4 rounded-full"
                    :class="i === opt.cycle.idx ? 'bg-brit-teal' : 'bg-slate-200'"
                  ></span>
                </span>
              </button>
            </li>
            <li class="mt-1 border-t border-slate-100">
              <button
                type="button"
                class="flex w-full items-center gap-3 px-4 py-2.5 text-left text-sm font-semibold text-slate-500 transition-colors hover:bg-slate-50 hover:text-brit-teal-dark focus:outline-none focus-visible:bg-slate-50"
                @click="reset"
              >
                <span class="material-symbols-outlined text-[22px]" aria-hidden="true">restart_alt</span>
                Restablecer
              </button>
            </li>
          </ul>
        </nav>
      </Transition>
    </div>
  </Teleport>
</template>

<style>
/* Estilos globales (sin scoped) porque afectan a todo el sitio. */

/* Fuente legible */
html.a11y-readable-font body > :not(.a11y-ui),
html.a11y-readable-font body > :not(.a11y-ui) *:not(.material-symbols-outlined) {
  font-family: Arial, Helvetica, sans-serif !important;
  letter-spacing: 0.02em;
}

/* Resaltar enlaces: todo elemento que lleve a otra URL (incluidas las de este
   mismo sitio, mailto: y tel:) queda con fondo negro y texto amarillo. */
html.a11y-highlight-links body > :not(.a11y-ui) a[href],
html.a11y-highlight-links body > :not(.a11y-ui) area[href],
html.a11y-highlight-links body > :not(.a11y-ui) [role='link'] {
  background-color: #000 !important;
  background-image: none !important;
  color: #ff0 !important;
  outline: 2px solid #ff0 !important;
  outline-offset: 1px;
  text-decoration: underline !important;
}
html.a11y-highlight-links body > :not(.a11y-ui) a[href] *,
html.a11y-highlight-links body > :not(.a11y-ui) [role='link'] * {
  background-color: transparent !important;
  color: #ff0 !important;
}

/* Ocultar imágenes: <img> (incluye logos), <picture>, <video> y fondos con
   imagen (foto de portada). Se usa visibility para no romper el diseño. Los
   íconos (Material Symbols y los <svg> inline de botones, como el de enviar del
   chatbot) siguen visibles para que los botones no queden vacíos. */
html.a11y-hide-images body > :not(.a11y-ui) img,
html.a11y-hide-images body > :not(.a11y-ui) picture,
html.a11y-hide-images body > :not(.a11y-ui) video,
html.a11y-hide-images body > :not(.a11y-ui) [role='img'] {
  visibility: hidden !important;
}
html.a11y-hide-images body > :not(.a11y-ui),
html.a11y-hide-images body > :not(.a11y-ui) * {
  background-image: none !important;
}

/* Filtros de color (saturación / invertir), calculados en JS */
html.a11y-filtered body > :not(.a11y-ui) {
  filter: var(--a11y-filter) !important;
}

/* Placeholders de inputs (ej. buscador del chatbot) en los modos de contraste */
html.a11y-contrast-dark body > :not(.a11y-ui) ::placeholder {
  color: #ccc !important;
  opacity: 1 !important;
}
html.a11y-contrast-light body > :not(.a11y-ui) ::placeholder {
  color: #333 !important;
  opacity: 1 !important;
}

/* Contraste: invertir colores (el filtro va sobre cada hijo de body; acá se
   revierte en imágenes y videos para que mantengan sus colores reales). */
html.a11y-contrast-invert body > :not(.a11y-ui) img,
html.a11y-contrast-invert body > :not(.a11y-ui) video,
html.a11y-contrast-invert body > :not(.a11y-ui) iframe,
html.a11y-contrast-invert body > :not(.a11y-ui) picture {
  filter: invert(100%) hue-rotate(180deg);
}

/* Contraste oscuro: fondo negro, texto blanco, enlaces amarillos */
html.a11y-contrast-dark,
html.a11y-contrast-dark body,
html.a11y-contrast-dark body > :not(.a11y-ui),
html.a11y-contrast-dark body > :not(.a11y-ui) * {
  background-color: #000 !important;
  background-image: none !important;
  color: #fff !important;
  border-color: #fff !important;
  box-shadow: none !important;
  text-shadow: none !important;
}
html.a11y-contrast-dark body > :not(.a11y-ui) a,
html.a11y-contrast-dark body > :not(.a11y-ui) a * {
  color: #ff0 !important;
}
html.a11y-contrast-dark body > :not(.a11y-ui) button,
html.a11y-contrast-dark body > :not(.a11y-ui) input,
html.a11y-contrast-dark body > :not(.a11y-ui) select,
html.a11y-contrast-dark body > :not(.a11y-ui) textarea {
  border: 1px solid #fff !important;
}

/* Contraste de luz: fondo blanco, texto negro, enlaces azul oscuro */
html.a11y-contrast-light,
html.a11y-contrast-light body,
html.a11y-contrast-light body > :not(.a11y-ui),
html.a11y-contrast-light body > :not(.a11y-ui) * {
  background-color: #fff !important;
  background-image: none !important;
  color: #000 !important;
  border-color: #000 !important;
  box-shadow: none !important;
  text-shadow: none !important;
}
html.a11y-contrast-light body > :not(.a11y-ui) a,
html.a11y-contrast-light body > :not(.a11y-ui) a * {
  color: #0000b3 !important;
}

/* Cursor grande (128px, el máximo que aceptan los navegadores) */
html.a11y-big-cursor,
html.a11y-big-cursor * {
  cursor: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='128' height='128' viewBox='0 0 32 32'%3E%3Cpath d='M4 2 L4 26 L10 20 L14 30 L18 28 L14 18 L22 18 Z' fill='%23000' stroke='%23fff' stroke-width='1.5' stroke-linejoin='round'/%3E%3C/svg%3E") 16 8, auto !important;
}
html.a11y-big-cursor a[href],
html.a11y-big-cursor a[href] *,
html.a11y-big-cursor button,
html.a11y-big-cursor button *,
html.a11y-big-cursor [role='button'],
html.a11y-big-cursor label,
html.a11y-big-cursor select {
  cursor: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='128' height='128' viewBox='0 0 32 32'%3E%3Cpath d='M11 3 C12.5 3 13 4 13 5 L13 14 L14 14 L14 12 C14 10.5 16.5 10.5 16.5 12 L16.5 14 L17.5 14 L17.5 12.8 C17.5 11.3 20 11.3 20 12.8 L20 14.5 L21 14.5 L21 13.8 C21 12.3 23.5 12.3 23.5 13.8 L23.5 21 C23.5 26 21 29 17 29 L14.5 29 C12 29 10.5 27.5 9 25.5 L5 19.5 C4 18 5.8 16.3 7.2 17.5 L9 19.5 L9 5 C9 4 9.5 3 11 3 Z' fill='%23000' stroke='%23fff' stroke-width='1.3' stroke-linejoin='round'/%3E%3C/svg%3E") 44 12, pointer !important;
}

/* Máscara de lectura */
.a11y-reading-mask {
  position: fixed;
  inset: 0;
  z-index: 10000;
  pointer-events: none;
}
.a11y-reading-mask__shade {
  position: absolute;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.6);
}
</style>
