<script setup>
import { onMounted, ref } from 'vue'
import { API_BASE } from '@/config'

const DIAS_SEMANA = ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado', 'Domingo']
const TIPO_EXCEPCION_LABEL = { habitual: 'Horario habitual', especial: null, cerrado: 'Sin atención' }

const horarioResumen = ref([])
const horarioNota = ref('')
const excepciones = ref([])
const horariosLoading = ref(true)
const horariosError = ref('')

function horarioTexto(franjas) {
  if (!franjas || !franjas.length) return 'Sin atención'
  return franjas.map(f => `${f.desde} a ${f.hasta} h`).join(' / ')
}

// Agrupa días consecutivos con el mismo horario (ej. "Lunes a viernes") en
// vez de repetir la misma franja 5 veces, igual criterio que el backoffice.
function agruparHorarioSemanal(dias) {
  const grupos = []
  dias.forEach((d, i) => {
    const texto = horarioTexto(d.franjas)
    const anterior = grupos[grupos.length - 1]
    if (anterior && anterior.texto === texto) anterior.last = i
    else grupos.push({ first: i, last: i, texto })
  })
  return grupos.map(g => ({
    etiqueta: g.last !== g.first ? `${DIAS_SEMANA[g.first]} a ${DIAS_SEMANA[g.last]}` : DIAS_SEMANA[g.first],
    horario: g.texto,
  }))
}

function formatearFecha(fecha) {
  return new Date(`${fecha}T12:00:00`).toLocaleDateString('es-AR', { day: 'numeric', month: 'long' })
}

function formatearPeriodoExcepcion(e) {
  return e.fecha_hasta && e.fecha_hasta !== e.fecha
    ? `${formatearFecha(e.fecha)} al ${formatearFecha(e.fecha_hasta)}`
    : formatearFecha(e.fecha)
}

function textoExcepcion(e) {
  return e.tipo === 'especial' ? `${e.desde} a ${e.hasta} h` : TIPO_EXCEPCION_LABEL[e.tipo]
}

onMounted(async () => {
  try {
    const res = await fetch(`${API_BASE}/horarios-publico`)
    if (!res.ok) throw new Error('No se pudo cargar el horario')
    const data = await res.json()
    horarioResumen.value = agruparHorarioSemanal(data.horario_semanal || [])
    horarioNota.value = data.horario_nota || ''
    excepciones.value = data.excepciones || []
  } catch (err) {
    horariosError.value = 'No pudimos cargar el horario de atención en este momento.'
  } finally {
    horariosLoading.value = false
  }
})

const services = [
  {
    image: '/images/turnos-obras-sociales.png',
    label: 'Servicios / Pacientes',
    title: 'Turnos Online y Obras Sociales',
    text: 'Para su mejor atención puede solicitar el turno de forma online desde aquí. Consulte con todas las obras sociales que trabajamos.',
    reverse: false,
  },
  {
    image: '/images/extraccion-domicilio.png',
    label: 'Servicios / Comodidad',
    title: 'Extracción a domicilio y Resultados',
    text: 'Realizamos una gran cantidad de estudios a domicilio. Para su mejor atención puede solicitar el turno de forma online desde aquí y recibir sus resultados por email.',
    reverse: true,
  },
  {
    image: 'https://lh3.googleusercontent.com/aida-public/AB6AXuDq_3XZ55pskuWAsPJK4lJjIPycDhwYSksfzsC6s4A1EJyKJ4twYOK7rBZ1nOjsZpip_GbEeX2srImRotWH3jm1GjwMLeqyc2oXCZHbC5nDpLW0j5HhooAm0Bb_KO6UPknI3ri0EuBqoOTFv6HE8FBLYGdekjqFZoS0jGr2xsvkYN-YcdVFboJfws1d8wdv71Ckmq5RRnvUNE57okAjUaeCT-Y2xnIfNzfklwl6INSyzAJ4Y8TsHicJSBmNgyaqS-AIfO4',
    label: 'Servicios / Información',
    title: 'Preparaciones y Mis Estudios',
    text: 'Identifique su estudio y acceda a la información de preparación. Acceda al instante a todos sus estudios realizados en nuestro laboratorio.',
    reverse: false,
  },
]

</script>

<template>
  <div class="w-full">
    <section class="w-full max-w-6xl mx-auto px-6 md:px-12 pt-32 pb-16 mt-12">
      <div class="max-w-2xl mx-auto bg-white rounded-2xl shadow-lg border border-gray-100 p-8 md:p-10">
        <span class="text-brit-teal text-xs font-bold uppercase tracking-wider">Atención al público</span>
        <h2 class="font-title text-3xl/[1] md:text-[34px]/[1] font-semibold tracking-normal text-brit-teal mb-6 mt-4">Horarios de atención</h2>

        <div v-if="horariosLoading" class="text-gray-500 text-sm py-6">Cargando horarios...</div>
        <div v-else-if="horariosError" class="text-gray-500 text-sm py-6">{{ horariosError }}</div>
        <template v-else>
          <h3 class="text-xs font-bold text-gray-500 uppercase tracking-wider mb-1">Horario habitual</h3>
          <div class="divide-y divide-gray-100">
            <div v-for="(g, idx) in horarioResumen" :key="idx" class="flex justify-between items-center py-3">
              <span class="text-gray-700 text-sm md:text-base">{{ g.etiqueta }}</span>
              <span class="font-bold text-gray-800 text-sm md:text-base">{{ g.horario }}</span>
            </div>
          </div>
          <p v-if="horarioNota" class="text-gray-500 text-sm mt-2">{{ horarioNota }}</p>

          <div v-if="excepciones.length" class="mt-6 bg-brit-teal/5 border-l-4 border-brit-teal rounded-r-lg p-5">
            <h3 class="font-bold text-gray-800 text-sm uppercase tracking-wider mb-3">Próximas fechas especiales</h3>
            <div class="divide-y divide-brit-teal/10">
              <div v-for="e in excepciones" :key="e.id" class="flex justify-between items-start gap-4 py-2">
                <div>
                  <span class="font-bold text-gray-800 block text-sm md:text-base">{{ formatearPeriodoExcepcion(e) }}</span>
                  <span v-if="e.motivo" class="text-gray-500 text-xs">{{ e.motivo }}</span>
                </div>
                <span :class="['font-semibold text-sm whitespace-nowrap', e.tipo === 'cerrado' ? 'text-red-500' : 'text-brit-teal']">{{ textoExcepcion(e) }}</span>
              </div>
            </div>
          </div>
        </template>
      </div>
    </section>

    <section class="w-full max-w-6xl mx-auto px-6 md:px-12 py-16 space-y-24">
      <div v-for="service in services" :key="service.title" :class="['relative flex flex-col items-center', service.reverse ? 'md:flex-row-reverse' : 'md:flex-row']">
        <div class="w-full md:w-2/3 h-64 md:h-[400px] overflow-hidden shadow-lg bg-gray-100">
          <img :alt="service.title" class="w-full h-full object-cover" :src="service.image">
        </div>
        <div :class="['w-full md:w-1/2 bg-white p-8 md:p-12 shadow-xl md:absolute md:top-1/2 md:-translate-y-1/2 z-10 mt-[-40px] md:mt-0', service.reverse ? 'md:left-0' : 'md:right-0']">
          <span class="text-brit-teal text-xs font-bold uppercase tracking-wider mb-2 block">{{ service.label }}</span>
          <h3 class="text-2xl md:text-3xl font-bold text-gray-800 mb-4">{{ service.title }}</h3>
          <p class="text-gray-600 mb-6 leading-relaxed">{{ service.text }}</p>
        </div>
      </div>
    </section>

    <section class="w-full py-16"><div class="w-full h-[300px] md:h-[400px] lg:h-[500px] overflow-hidden"><img alt="Laboratorio Sanatorio Británico" class="w-full h-full object-cover" src="/lab_horizontal.png"></div></section>
  </div>
</template>
