<template>
  <q-page padding>
    <div class="row items-center q-mb-md q-col-gutter-sm">
      <div class="col-grow text-h6">Устройства</div>
      <div class="col-auto text-caption text-grey-6 gt-xs">автоматично на всеки 15 s</div>
      <div class="col-auto">
        <q-btn color="primary" icon="refresh" label="Обнови" :loading="loading" @click="() => load()" />
      </div>
    </div>

    <q-table
      flat
      bordered
      row-key="id"
      :rows="devices"
      :columns="columns"
      :loading="loading"
      no-data-label="Няма регистрирани модули"
    >
      <template #body-cell-priceCents="props">
        <q-td :props="props">{{ euro(props.row.priceCents) }}</q-td>
      </template>
      <template #body-cell-pulseCents="props">
        <q-td :props="props">{{ euro(props.row.pulseCents) }}</q-td>
      </template>
      <template #body-cell-lastCredit="props">
        <q-td :props="props">
          <q-badge
            v-if="props.row.lastCredit > 0"
            color="warning"
            text-color="dark"
            :label="euro(props.row.lastCredit)"
          >
            <q-tooltip>Натрупан кредит на модула (остатък)</q-tooltip>
          </q-badge>
          <span v-else class="text-grey-6">—</span>
        </q-td>
      </template>
      <template #body-cell-cashCents="props">
        <q-td :props="props">
          <q-badge
            v-if="props.row.cashCents > 0"
            color="orange"
            :label="euro(props.row.cashCents)"
          >
            <q-tooltip>Натрупано до инкасо</q-tooltip>
          </q-badge>
          <span v-else class="text-grey-6">—</span>
        </q-td>
      </template>
      <template #body-cell-passageCount="props">
        <q-td :props="props">{{ props.row.passageCount ?? 0 }}</q-td>
      </template>
      <template #body-cell-clientName="props">
        <q-td :props="props">{{ props.row.clientName || '—' }}</q-td>
      </template>
      <template #body-cell-lastSeen="props">
        <q-td :props="props">{{ formatTime(props.row.lastSeen) }}</q-td>
      </template>
      <template #body-cell-lastFw="props">
        <q-td :props="props">
          <q-badge
            :color="fwBadgeColor(props.row.lastFw)"
            :label="props.row.lastFw || '—'"
          >
            <q-tooltip>
              {{ fwTooltip(props.row.lastFw) }}
            </q-tooltip>
          </q-badge>
          <q-badge
            v-if="props.row.otaRequested"
            class="q-ml-xs"
            color="info"
            :label="`OTA→${props.row.otaTargetVersion || '?'}`"
          >
            <q-tooltip>
              Заявено обновяване. Трябва FW ≥ 1.2.0, sync ON, idle, качен .bin на сървъра.
              Ако модулът е 1.1.x — само USB flash, OTA няма.
            </q-tooltip>
          </q-badge>
        </q-td>
      </template>
      <template #body-cell-actions="props">
        <q-td :props="props" class="q-gutter-xs">
          <q-btn dense flat color="primary" label="Настройки" @click="openSettings(props.row)" />
          <q-btn
            v-if="canOpen"
            dense
            flat
            color="positive"
            label="Отвори"
            @click="openDevice(props.row)"
          />
          <q-btn
            v-if="canClearCredit && props.row.lastCredit > 0"
            dense
            flat
            color="warning"
            :label="`Изчисти ${euro(props.row.lastCredit)}`"
            @click="clearCredit(props.row)"
          />
          <q-btn
            v-if="canCashout && props.row.cashCents > 0"
            dense
            flat
            color="orange"
            :label="`Инкасо ${euro(props.row.cashCents)}`"
            @click="cashout(props.row)"
          />
          <q-btn
            v-if="auth.isAdmin"
            dense
            flat
            color="info"
            label="Обнови FW"
            :disable="!canOta(props.row)"
            @click="otaDevice(props.row)"
          >
            <q-tooltip>
              {{
                canOta(props.row)
                  ? `OTA → ${latestFw || '?'}`
                  : 'Качи firmware от меню Firmware или устройството вече е на тази версия'
              }}
            </q-tooltip>
          </q-btn>
          <q-btn
            v-if="canRestart"
            dense
            flat
            color="negative"
            label="Рестарт"
            @click="restartDevice(props.row)"
          />
        </q-td>
      </template>
    </q-table>

    <q-dialog v-model="dlg" persistent :maximized="$q.screen.lt.sm">
      <q-card class="settings-card">
        <q-card-section>
          <div class="text-h6 ellipsis">Настройки · {{ form.id }}</div>
          <div class="text-caption text-grey-6">
            FW {{ form.lastFw || '—' }}
            <span v-if="latestFw">· очаквана {{ latestFw }}</span>
            · промените се дърпат на ~2 мин
          </div>
          <div v-if="auth.isAdmin && form.token" class="text-caption q-mt-xs token-line">
            Device token: <code>{{ form.token }}</code>
          </div>
        </q-card-section>
        <q-card-section class="q-gutter-sm settings-body">
          <q-input
            v-model="form.name"
            label="Име на устройството"
            hint="напр. Вход А / Паркинг 1 — за лесно разпознаване"
            filled
            dense
            :disable="!fieldOk('name')"
          />

          <q-select
            v-if="auth.isAdmin"
            v-model="form.clientId"
            :options="clientOptions"
            label="Клиент"
            filled
            dense
            emit-value
            map-options
            clearable
          />

          <q-input
            v-if="auth.isAdmin"
            v-model="form.lcdLine2"
            label="LCD ред 2 — реклама"
            hint="В покой на дисплея. Над 16 символа = бягащ текст. Празно = FW версия. Макс. 64."
            filled
            dense
            maxlength="64"
            counter
            :disable="!fieldOk('lcdLine2')"
          />

          <div class="row q-col-gutter-sm">
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.priceCents"
                type="number"
                label="Цена (центове)"
                hint="100 = 1.00 €"
                filled
                dense
                :disable="!fieldOk('priceCents')"
              />
            </div>
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.pulseCents"
                type="number"
                label="1 импулс (центове)"
                hint="10 = 0.10 €"
                filled
                dense
                :disable="!fieldOk('pulseCents')"
              />
            </div>
          </div>

          <q-select
            v-model="form.overpayMode"
            :options="overpayOptions"
            label="Надвнесени пари"
            filled
            dense
            emit-value
            map-options
            :disable="!fieldOk('overpayMode')"
          />

          <div class="row q-col-gutter-sm">
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.relayMs"
                type="number"
                label="Реле ON (ms)"
                filled
                dense
                :disable="!fieldOk('relayMs')"
              />
            </div>
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.coinDebounceMs"
                type="number"
                min="15"
                max="200"
                label="Монета debounce (ms)"
                hint="мин. между импулси · 20–25 (не 80 — губи multi-pulse монети)"
                filled
                dense
                :disable="!fieldOk('coinDebounceMs')"
              />
            </div>
          </div>

          <q-input
            v-model.number="form.coinTrainGapMs"
            type="number"
            min="400"
            max="2000"
            label="Край на монета / пауза (ms)"
            hint="тишина след последния импулс = 1 монета (5×10¢ → 0.50) · мин. 400–500 (не 300!)"
            filled
            dense
            :disable="!fieldOk('coinTrainGapMs')"
          />

          <div class="row q-col-gutter-sm">
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.unlockDelayMs"
                type="number"
                label="Забавяне преди отключване (ms)"
                filled
                dense
                :disable="!fieldOk('unlockDelayMs')"
              />
            </div>
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.nextUnlockDelayMs"
                type="number"
                label="Пауза преди следващо (ms)"
                filled
                dense
                :disable="!fieldOk('nextUnlockDelayMs')"
              />
            </div>
          </div>

          <q-select
            v-model="form.sensorType"
            :options="sensorOptions"
            label="Датчик преминаване"
            filled
            dense
            emit-value
            map-options
            :disable="!fieldOk('sensorType')"
          />

          <div class="row q-col-gutter-sm">
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.passageMinMs"
                type="number"
                label="Датчик мин. активен (ms)"
                filled
                dense
                :disable="!fieldOk('passageMinMs')"
              />
            </div>
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.passageDebounceMs"
                type="number"
                label="Датчик debounce (ms)"
                filled
                dense
                :disable="!fieldOk('passageDebounceMs')"
              />
            </div>
          </div>

          <div class="row q-col-gutter-sm">
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.passageIgnoreMs"
                type="number"
                label="Игнор след отключване (ms)"
                filled
                dense
                :disable="!fieldOk('passageIgnoreMs')"
              />
            </div>
            <div class="col-12 col-sm-6">
              <q-input
                v-model.number="form.passageTimeoutSec"
                type="number"
                min="0"
                max="600"
                label="Изчакване за преминаване (сек)"
                hint="след отключване · ако никой не мине — пуска следваща монета · 0 = безкрайно (забива!)"
                filled
                dense
                :disable="!fieldOk('passageTimeoutMs')"
              />
            </div>
          </div>

          <q-input
            v-model.number="form.creditClearMin"
            type="number"
            label="Нулиране на кредит (минути)"
            hint="0 = изключено · неизползван кредит се чисти след N мин"
            filled
            dense
            :disable="!fieldOk('creditClearMin')"
          />
        </q-card-section>
        <q-card-actions align="right" class="q-pa-md">
          <q-btn flat label="Отказ" v-close-popup />
          <q-btn color="primary" label="Запази" :loading="saving" @click="save" />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </q-page>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, inject } from 'vue'
import { useQuasar } from 'quasar'
import { api } from 'boot/axios'
import { useAuthStore } from 'stores/auth'

const REFRESH_MS = 15000

const $q = useQuasar()
const auth = useAuthStore()
auth.hydrate()
const latestFw = inject('latestFw', ref(''))

const loading = ref(false)
let refreshTimer = null
const saving = ref(false)
const devices = ref([])
const clients = ref([])
const dlg = ref(false)
const form = ref({})
const allowedFields = ref([])

const overpayOptions = [
  { label: 'Кредит за следващ', value: 0 },
  { label: 'Множество входове', value: 1 },
  { label: 'Изчистване', value: 2 }
]
const sensorOptions = [
  { label: 'NO (контакт)', value: 0 },
  { label: 'NC (контакт)', value: 1 },
  { label: 'Изключен (само таймер)', value: 2 }
]

const columns = computed(() => {
  const cols = [
    { name: 'id', label: 'ID', field: 'id', align: 'left' },
    { name: 'name', label: 'Име', field: 'name', align: 'left' }
  ]
  if (auth.isAdmin) {
    cols.push({ name: 'clientName', label: 'Клиент', field: 'clientName', align: 'left' })
  }
  cols.push(
    { name: 'lastFw', label: 'FW', field: 'lastFw', align: 'left' },
    { name: 'lastCredit', label: 'Кредит', field: 'lastCredit', align: 'right' },
    { name: 'cashCents', label: 'Натрупано', field: 'cashCents', align: 'right' },
    { name: 'priceCents', label: 'Цена', field: 'priceCents', align: 'right' },
    { name: 'pulseCents', label: '1 импулс', field: 'pulseCents', align: 'right' },
    { name: 'passageCount', label: 'Преминавания', field: 'passageCount', align: 'right' },
    { name: 'lastSeen', label: 'Последно', field: 'lastSeen', align: 'left' },
    { name: 'actions', label: '', field: 'actions', align: 'right' }
  )
  return cols
})

const canCashout = computed(() => auth.isAdmin || auth.can('canCashout'))
const canRestart = computed(() => auth.isAdmin || auth.can('canRestart'))
const canOpen = computed(() => auth.isAdmin || auth.can('canOpen'))
const canClearCredit = computed(() => auth.isAdmin || auth.can('canClearCredit'))
const hasFirmware = ref(false)

function canOta(row) {
  if (!auth.isAdmin || !hasFirmware.value || !latestFw?.value) return false
  return String(row.lastFw || '') !== String(latestFw.value)
}

const clientOptions = computed(() =>
  clients.value.map((c) => ({ label: `${c.name || c.username} (${c.username})`, value: c.id }))
)

function euro(cents) {
  return `${((Number(cents) || 0) / 100).toFixed(2)} €`
}
function formatTime(ts) {
  return ts ? new Date(ts).toLocaleString() : '—'
}
function fwIsCurrent(fw) {
  const expected = latestFw?.value || ''
  return !!(fw && expected && String(fw) === String(expected))
}
function fwBadgeColor(fw) {
  if (!fw) return 'grey'
  if (!latestFw?.value) return 'blue-grey'
  return fwIsCurrent(fw) ? 'positive' : 'warning'
}
function fwTooltip(fw) {
  const expected = latestFw?.value || '?'
  if (!fw) return `Няма данни · очаквана ${expected}`
  if (fwIsCurrent(fw)) return `Обновено (очаквана ${expected})`
  return `Стара версия — очаквана ${expected}`
}
function fieldOk(key) {
  if (auth.isAdmin) return true
  return allowedFields.value.includes(key)
}

async function load({ quiet = false } = {}) {
  if (!quiet) loading.value = true
  try {
    const { data } = await api.get('/api/admin/devices', { headers: auth.headers })
    devices.value = data.devices || []
    if (data.permissions) auth.permissions = data.permissions
    if (auth.isAdmin) {
      if (!quiet) {
        const c = await api.get('/api/admin/clients', { headers: auth.headers })
        clients.value = c.data.clients || []
      }
      try {
        const fw = await api.get('/api/admin/firmware', { headers: auth.headers })
        hasFirmware.value = !!fw.data.firmware?.version
        if (fw.data.firmware?.version && latestFw) {
          latestFw.value = fw.data.firmware.version
        }
      } catch {
        hasFirmware.value = false
      }
    }
  } catch {
    if (!quiet) $q.notify({ type: 'negative', message: 'Грешка при зареждане' })
  } finally {
    if (!quiet) loading.value = false
  }
}

async function openSettings(row) {
  try {
    const { data } = await api.get(`/api/admin/devices/${row.id}`, { headers: auth.headers })
    const d = data.device
    allowedFields.value = data.allowedFields || []
    form.value = {
      id: d.id,
      token: d.token || '',
      lastFw: d.lastFw || '',
      name: d.name || '',
      clientId: d.clientId,
      priceCents: d.priceCents,
      pulseCents: d.pulseCents,
      overpayMode: d.overpayMode,
      relayMs: d.relayMs,
      unlockDelayMs: d.unlockDelayMs,
      nextUnlockDelayMs: d.nextUnlockDelayMs,
      passageMinMs: d.passageMinMs,
      passageDebounceMs: d.passageDebounceMs,
      passageIgnoreMs: d.passageIgnoreMs,
      passageTimeoutSec: Math.round((d.passageTimeoutMs ?? 0) / 1000),
      coinDebounceMs: d.coinDebounceMs,
      coinTrainGapMs: d.coinTrainGapMs ?? 500,
      sensorType: d.sensorType,
      creditClearMin: d.creditClearMin ?? 0,
      lcdLine2: d.lcdLine2 || ''
    }
    dlg.value = true
  } catch {
    $q.notify({ type: 'negative', message: 'Не мога да отворя настройките' })
  }
}

async function save() {
  saving.value = true
  try {
    const body = { ...form.value }
    const sec = Number(body.passageTimeoutSec)
    body.passageTimeoutMs = Number.isFinite(sec)
      ? Math.max(0, Math.min(600, Math.round(sec))) * 1000
      : 0
    delete body.passageTimeoutSec
    delete body.id
    delete body.token
    delete body.lastFw
    if (!auth.isAdmin) delete body.clientId
    await api.patch(`/api/admin/devices/${form.value.id}`, body, { headers: auth.headers })
    $q.notify({ type: 'positive', message: 'Запазено — модулът ще ги вземе при следващ config pull' })
    dlg.value = false
    load()
  } catch (e) {
    const msg = e?.response?.data?.error === 'pulse_min' ? 'Импулс ≥ 1 цент' : 'Неуспешен запис'
    $q.notify({ type: 'negative', message: msg })
  } finally {
    saving.value = false
  }
}

async function cashout(row) {
  $q.dialog({
    title: 'Инкасо',
    message: `Нулиране на натрупаната сума за „${row.name || row.id}“?\nТекущо: ${euro(row.cashCents)}`,
    cancel: true,
    persistent: true,
    ok: { label: 'Инкасо', color: 'orange' }
  }).onOk(async () => {
    try {
      const { data } = await api.post(
        `/api/admin/devices/${row.id}/cashout`,
        {},
        { headers: auth.headers }
      )
      $q.notify({
        type: 'positive',
        message: `Инкасирано ${euro(data.cashoutCents)}`
      })
      load()
    } catch {
      $q.notify({ type: 'negative', message: 'Инкасо неуспешно' })
    }
  })
}

async function otaDevice(row) {
  $q.dialog({
    title: 'Обнови FW',
    message: `OTA на „${row.name || row.id}“ → ${latestFw?.value || '?'}?\nМодулът трябва да е idle; download при следващ heartbeat (~30 s).`,
    cancel: true,
    persistent: true,
    ok: { label: 'Обнови FW', color: 'info' }
  }).onOk(async () => {
    try {
      const { data } = await api.post(
        `/api/admin/devices/${row.id}/ota`,
        {},
        { headers: auth.headers }
      )
      $q.notify({
        type: 'positive',
        message: `OTA заявено → ${data.targetVersion}`
      })
      load({ quiet: true })
    } catch (e) {
      const err = e?.response?.data?.error
      $q.notify({
        type: 'negative',
        message: err === 'no_firmware' ? 'Няма качен firmware' : 'Неуспешна заявка'
      })
    }
  })
}

async function openDevice(row) {
  $q.dialog({
    title: 'Отвори',
    message: `Отключване на „${row.name || row.id}“?\nМодулът отключва при следващ heartbeat (до ~30 s). Устройството трябва да е online.`,
    cancel: true,
    persistent: true,
    ok: { label: 'Отвори', color: 'positive' }
  }).onOk(async () => {
    try {
      await api.post(`/api/admin/devices/${row.id}/unlock`, {}, { headers: auth.headers })
      $q.notify({
        type: 'positive',
        message: 'Отключването е заявено — изчакай до ~30 s (модулът трябва да е online)'
      })
    } catch {
      $q.notify({ type: 'negative', message: 'Неуспешна заявка' })
    }
  })
}

async function clearCredit(row) {
  $q.dialog({
    title: 'Изчисти кредит',
    message: `Нулиране на кредита на „${row.name || row.id}“?\nТекущо: ${euro(row.lastCredit)}\nМодулът ще изчисти при следващ heartbeat (~30 s).`,
    cancel: true,
    persistent: true,
    ok: { label: 'Изчисти', color: 'warning' }
  }).onOk(async () => {
    try {
      await api.post(`/api/admin/devices/${row.id}/clear-credit`, {}, { headers: auth.headers })
      $q.notify({ type: 'positive', message: 'Изчистването е заявено — изчакай ~30 s' })
    } catch {
      $q.notify({ type: 'negative', message: 'Неуспешна заявка' })
    }
  })
}

async function restartDevice(row) {
  $q.dialog({
    title: 'Рестарт',
    message: `Рестарт на „${row.name || row.id}“?\nМодулът ще рестартира при следващ heartbeat (~30 s), ако sync е включен.`,
    cancel: true,
    persistent: true,
    ok: { label: 'Рестарт', color: 'negative' }
  }).onOk(async () => {
    try {
      await api.post(`/api/admin/devices/${row.id}/restart`, {}, { headers: auth.headers })
      $q.notify({ type: 'positive', message: 'Рестартът е заявен — изчакай ~30 s' })
    } catch {
      $q.notify({ type: 'negative', message: 'Неуспешна заявка' })
    }
  })
}

onMounted(() => {
  load()
  refreshTimer = setInterval(() => {
    if (!dlg.value) load({ quiet: true })
  }, REFRESH_MS)
})

onUnmounted(() => {
  if (refreshTimer) {
    clearInterval(refreshTimer)
    refreshTimer = null
  }
})
</script>

<style scoped>
.settings-card {
  width: min(560px, 100%);
  max-width: 100vw;
}
.settings-body {
  max-height: min(70vh, calc(100dvh - 180px));
  overflow: auto;
}
.token-line code {
  word-break: break-all;
}
@media (max-width: 599px) {
  .settings-card {
    width: 100%;
    max-width: 100%;
    min-height: 100%;
    display: flex;
    flex-direction: column;
  }
  .settings-body {
    flex: 1 1 auto;
    max-height: none;
  }
}
</style>
