<template>
  <q-page padding>
    <div class="row items-center q-mb-md">
      <div class="text-h6">Firmware (OTA)</div>
      <q-space />
      <q-btn color="primary" icon="refresh" label="Обнови" :loading="loading" @click="load" />
    </div>

    <div class="text-caption text-grey-6 q-mb-md">
      ESP32 и ESP8266 имат <strong>отделни</strong> .bin файловеве — не са взаимозаменяеми.
      Качвай правилния образ за чипа. Устройствата дърпат своя слот при OTA.
    </div>

    <div class="row q-col-gutter-md">
      <div v-for="chip in chips" :key="chip" class="col-12 col-md-6">
        <q-card flat bordered>
          <q-card-section>
            <div class="text-subtitle1 q-mb-sm">
              {{ chipLabel(chip) }}
              <q-badge class="q-ml-sm" :color="chip === 'esp32' ? 'primary' : 'deep-orange'" :label="chip" />
            </div>
            <div v-if="byChip[chip]" class="q-gutter-xs">
              <div>
                Версия: <strong>{{ byChip[chip].version }}</strong>
              </div>
              <div class="text-caption text-grey-6">
                {{ formatBytes(byChip[chip].size) }} · SHA256 {{ shortSha(byChip[chip].sha256) }} ·
                {{ formatTime(byChip[chip].uploadedAt) }}
              </div>
              <div class="text-caption text-grey-6">файл: {{ byChip[chip].originalName }}</div>
            </div>
            <div v-else class="text-grey-6">Няма качен .bin за {{ chip }}.</div>
          </q-card-section>
          <q-card-actions align="left" class="q-gutter-sm">
            <q-btn
              v-if="byChip[chip]"
              color="positive"
              outline
              dense
              label="OTA остарели"
              :loading="queuingChip === chip"
              @click="queueOutdated(chip)"
            />
            <q-btn
              v-if="byChip[chip]"
              color="negative"
              flat
              dense
              label="Изтрий"
              @click="removeFirmware(chip)"
            />
          </q-card-actions>
        </q-card>
      </div>
    </div>

    <q-card flat bordered class="q-mt-md">
      <q-card-section>
        <div class="text-subtitle1 q-mb-sm">Качване на нов .bin</div>
        <div class="text-caption text-grey-6 q-mb-md">
          PlatformIO: ESP32 → <code>esp32dev_keep/firmware.bin</code> · версия напр.
          <code>1.2.31</code>. ESP8266 → <code>nodemcuv2/firmware.bin</code> ·
          <code>1.2.31-8266</code>.
          Ако качването даде 413 — в nginx: <code>client_max_body_size 8m;</code>
        </div>
        <q-select
          v-model="uploadChip"
          :options="chipOptions"
          label="Чип"
          filled
          dense
          emit-value
          map-options
          class="q-mb-sm"
          style="max-width: 280px"
        />
        <q-input
          v-model="version"
          label="Версия"
          :hint="uploadChip === 'esp8266' ? 'напр. 1.2.31-8266' : 'напр. 1.2.31'"
          filled
          dense
          class="q-mb-sm"
          style="max-width: 280px"
        />
        <q-file
          v-model="file"
          label="firmware.bin"
          filled
          dense
          accept=".bin,application/octet-stream"
          style="max-width: 420px"
          class="q-mb-md"
        />
        <q-btn
          color="primary"
          label="Качи"
          :loading="uploading"
          :disable="!file || !version.trim()"
          @click="upload"
        />
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import { useQuasar } from 'quasar'
import { api } from 'boot/axios'
import { useAuthStore } from 'stores/auth'

const $q = useQuasar()
const auth = useAuthStore()
auth.hydrate()

const loading = ref(false)
const uploading = ref(false)
const queuingChip = ref(null)
const byChip = ref({ esp32: null, esp8266: null })
const chips = ['esp32', 'esp8266']
const uploadChip = ref('esp32')
const file = ref(null)
const version = ref('')

const chipOptions = [
  { label: 'ESP32 (production PCB)', value: 'esp32' },
  { label: 'ESP8266 (NodeMCU)', value: 'esp8266' }
]

function chipLabel(chip) {
  return chip === 'esp8266' ? 'ESP8266' : 'ESP32'
}

function formatBytes(n) {
  const b = Number(n) || 0
  if (b < 1024) return `${b} B`
  return `${(b / 1024).toFixed(1)} KB`
}
function shortSha(s) {
  if (!s) return '—'
  return `${s.slice(0, 12)}…`
}
function formatTime(ts) {
  return ts ? new Date(ts).toLocaleString() : '—'
}

watch(uploadChip, (c) => {
  const cur = byChip.value[c]?.version
  if (cur) version.value = cur
  else if (c === 'esp8266' && version.value && !version.value.includes('8266')) {
    version.value = `${version.value}-8266`
  }
})

async function load() {
  loading.value = true
  try {
    const { data } = await api.get('/api/admin/firmware', { headers: auth.headers })
    byChip.value = {
      esp32: data.firmwareByChip?.esp32 || null,
      esp8266: data.firmwareByChip?.esp8266 || null
    }
    if (!version.value) {
      version.value = byChip.value[uploadChip.value]?.version || ''
    }
  } catch {
    $q.notify({ type: 'negative', message: 'Грешка при зареждане' })
  } finally {
    loading.value = false
  }
}

async function upload() {
  if (!file.value || !version.value.trim()) return
  uploading.value = true
  try {
    const fd = new FormData()
    fd.append('file', file.value)
    fd.append('version', version.value.trim())
    fd.append('chip', uploadChip.value)
    const { data } = await api.post('/api/admin/firmware', fd, {
      headers: auth.headers
    })
    byChip.value = {
      esp32: data.firmwareByChip?.esp32 || null,
      esp8266: data.firmwareByChip?.esp8266 || null
    }
    file.value = null
    $q.notify({
      type: 'positive',
      message: `Качено ${data.firmware.version} (${data.firmware.chip})`
    })
  } catch (e) {
    const status = e?.response?.status
    const err = e?.response?.data?.error
    let message = 'Качването неуспешно'
    if (status === 413) {
      message =
        'Файлът е твърде голям (413). В nginx сложи: client_max_body_size 8m; и reload.'
    } else if (err === 'only_bin') {
      message = 'Само .bin файлове'
    } else if (err === 'too_large') {
      message = 'Файлът надвишава 4 MB лимита на API'
    }
    $q.notify({ type: 'negative', message })
  } finally {
    uploading.value = false
  }
}

function removeFirmware(chip) {
  $q.dialog({
    title: `Изтрий ${chipLabel(chip)} firmware`,
    message: 'Премахва образа за този чип и отменя чакащи OTA за неговите устройства.',
    cancel: true,
    ok: { label: 'Изтрий', color: 'negative' }
  }).onOk(async () => {
    try {
      const { data } = await api.delete('/api/admin/firmware', {
        headers: auth.headers,
        params: { chip }
      })
      byChip.value = {
        esp32: data.firmwareByChip?.esp32 || null,
        esp8266: data.firmwareByChip?.esp8266 || null
      }
      $q.notify({ type: 'positive', message: 'Изтрито' })
    } catch {
      $q.notify({ type: 'negative', message: 'Неуспешно' })
    }
  })
}

function queueOutdated(chip) {
  const ver = byChip.value[chip]?.version
  $q.dialog({
    title: `OTA остарели · ${chipLabel(chip)}`,
    message: `Пускане на OTA → ${ver} само за устройства ${chip}?`,
    cancel: true,
    ok: { label: 'Пусни', color: 'positive' }
  }).onOk(async () => {
    queuingChip.value = chip
    try {
      const { data } = await api.post(
        '/api/admin/devices/ota-outdated',
        { chip },
        { headers: auth.headers }
      )
      $q.notify({
        type: 'positive',
        message: `Опашка: ${data.queued} × ${data.chip} → ${data.targetVersion}`
      })
    } catch (e) {
      const err = e?.response?.data?.error
      $q.notify({
        type: 'negative',
        message: err === 'no_firmware' ? `Няма .bin за ${chip}` : 'Неуспешно'
      })
    } finally {
      queuingChip.value = null
    }
  })
}

onMounted(load)
</script>
