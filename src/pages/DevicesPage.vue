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
      <template #body-cell-chip="props">
        <q-td :props="props">
          <q-badge
            v-if="deviceChip(props.row)"
            :color="deviceChip(props.row) === 'esp8266' ? 'deep-orange' : 'primary'"
            :label="deviceChip(props.row)"
          />
          <span v-else class="text-grey-6">—</span>
        </q-td>
      </template>
      <template #body-cell-lastFw="props">
        <q-td :props="props">
          <q-badge
            :color="fwBadgeColor(props.row)"
            :label="props.row.lastFw || '—'"
          >
            <q-tooltip>
              {{ fwTooltip(props.row) }}
            </q-tooltip>
          </q-badge>
          <q-badge
            v-if="props.row.otaRequested"
            class="q-ml-xs"
            color="info"
            :label="`OTA→${props.row.otaTargetVersion || '?'}`"
          >
            <q-tooltip>
              Заявено обновяване. Трябва sync ON, idle, качен .bin за същия чип.
              ESP32 и ESP8266 .bin не са еднакви.
            </q-tooltip>
          </q-badge>
        </q-td>
      </template>
      <template #body-cell-actions="props">
        <q-td :props="props" class="q-gutter-xs">
          <q-btn dense flat color="primary" label="Настройки" @click="openSettings(props.row)" />
          <q-btn
            v-if="auth.isAdmin || auth.can('canViewStats')"
            dense
            flat
            color="secondary"
            label="Лог"
            @click="openLog(props.row)"
          />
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
                  ? `OTA → ${expectedFwFor(props.row)} (${deviceChip(props.row) || 'esp32'})`
                  : 'Качи .bin за този чип от Firmware или вече е актуално'
              }}
            </q-tooltip>
          </q-btn>
          <q-btn
            v-if="auth.isAdmin && !props.row.clientId"
            dense
            flat
            color="deep-orange"
            label="Замести"
            @click="openReplace(props.row)"
          >
            <q-tooltip>
              Замества изгоряло/старо устройство: прехвърля клиент, настройки, транзакции и инкаса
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
          <q-btn
            v-if="auth.isAdmin"
            dense
            flat
            color="grey-8"
            label="Изтрий"
            @click="deleteDevice(props.row)"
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
                min="10"
                max="200"
                label="Монета debounce (ms)"
                hint="като parking: 20 · FALLING · FW≥1.2.31"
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
                hint="след отключване · ако никой не мине — кредитът остава, без 2-ро отключване · 0 = безкрайно"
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

    <q-dialog v-model="replaceDlg" persistent>
      <q-card style="min-width: min(420px, 94vw)">
        <q-card-section>
          <div class="text-h6">Заместване на устройство</div>
          <div class="text-caption text-grey-6 q-mt-xs">
            Новото необвързано устройство
            <strong>{{ replaceNew?.name || replaceNew?.id }}</strong>
            ще приеме клиента, настройките, транзакциите и инкасата на старото.
            Старото се премахва от списъка.
          </div>
        </q-card-section>
        <q-card-section class="q-pt-none">
          <q-select
            v-model="replaceOldId"
            :options="replaceOldOptions"
            label="Кое устройство да се замести?"
            filled
            dense
            emit-value
            map-options
            use-input
            input-debounce="0"
            @filter="filterReplaceOptions"
          />
        </q-card-section>
        <q-card-actions align="right" class="q-pa-md">
          <q-btn flat label="Отказ" v-close-popup />
          <q-btn
            color="deep-orange"
            label="Замести"
            :loading="replaceSaving"
            :disable="!replaceOldId"
            @click="confirmReplace"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <q-dialog v-model="logDlg" :maximized="$q.screen.lt.sm" @hide="stopLogLive">
      <q-card class="settings-card" style="min-width: min(780px, 96vw)">
        <q-card-section class="row items-center q-col-gutter-sm">
          <div class="col">
            <div class="text-h6">Лог · {{ logDeviceName }}</div>
            <div class="text-caption text-grey-6">
              Жива хронология · обновява се на {{ LOG_LIVE_MS / 1000 }}s · FW ≥ 1.2.15 за пълни diag събития
            </div>
          </div>
          <q-toggle v-model="logLive" label="Live" color="positive" dense @update:model-value="onLogLive" />
          <q-btn flat round icon="refresh" :loading="logLoading" @click="() => loadLog()" />
          <q-btn flat round icon="close" v-close-popup />
        </q-card-section>
        <q-card-section v-if="logWarnings.length" class="q-pt-none">
          <q-banner
            v-for="(w, i) in logWarnings"
            :key="i"
            class="bg-negative text-white q-mb-sm"
            rounded
          >
            {{ w.message }}
          </q-banner>
        </q-card-section>
        <q-card-section v-if="logStory.length" class="q-pt-none">
          <q-banner class="bg-blue-1 text-dark" rounded dense>
            <div class="text-subtitle2 q-mb-xs">Какво се случи (пари)</div>
            <div v-for="(line, i) in logStory" :key="i" class="text-body2">{{ line }}</div>
          </q-banner>
        </q-card-section>
        <q-card-section class="q-pt-none settings-body">
          <div class="row items-center q-col-gutter-sm q-mb-sm">
            <div class="col-auto text-caption text-grey-6">
              Синьо = монета · зелено = отключване · лилаво = auto от остатък
            </div>
            <q-btn-toggle
              v-model="logFilter"
              class="col-auto"
              dense
              toggle-color="primary"
              :options="[
                { label: 'Пари', value: 'money' },
                { label: 'Всички', value: 'all' }
              ]"
            />
          </div>
          <q-markup-table flat bordered dense>
            <thead>
              <tr>
                <th class="text-left">#</th>
                <th class="text-left">Време</th>
                <th class="text-left">Събитие</th>
                <th class="text-right">Стойност</th>
                <th class="text-right">Кредит</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="e in logEventsFiltered" :key="e.id" :class="logRowClass(e)">
                <td class="text-grey-6">{{ e.id }}</td>
                <td>{{ formatTime(e.createdAt) }}</td>
                <td>
                  <div>{{ logLabel(e.type) }}</div>
                  <div class="text-caption text-grey-6">{{ logExplain(e) }}</div>
                </td>
                <td class="text-right">{{ logValue(e) }}</td>
                <td class="text-right">{{ euro(e.creditCents) }}</td>
              </tr>
              <tr v-if="!logEventsFiltered.length && !logLoading">
                <td colspan="5" class="text-grey-6">Няма събития още — пусни монета</td>
              </tr>
            </tbody>
          </q-markup-table>
        </q-card-section>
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
const LOG_LIVE_MS = 3000

const $q = useQuasar()
const auth = useAuthStore()
auth.hydrate()
const latestFw = inject('latestFw', ref(''))

const loading = ref(false)
let refreshTimer = null
let logLiveTimer = null
const saving = ref(false)
const devices = ref([])
const clients = ref([])
const dlg = ref(false)
const form = ref({})
const allowedFields = ref([])
const logDlg = ref(false)
const logLive = ref(true)
const logLoading = ref(false)
const logDeviceId = ref('')
const logDeviceName = ref('')
const logEvents = ref([])
const logWarnings = ref([])
const logFilter = ref('money')
const replaceDlg = ref(false)
const replaceSaving = ref(false)
const replaceNew = ref(null)
const replaceOldId = ref(null)
const replaceOldOptions = ref([])

const LOG_MONEY_TYPES = new Set([
  'coin', 'coin_pulses', 'coin_bounce', 'credit_now',
  'cr_after_coin', 'cr_before', 'cr_take', 'cr_left',
  'cr_queued',
  'unlock', 'unlock_auto', 'unlock_pre_cr',
  'passage', 'passage_auto', 'passage_timeout', 'credit_kept', 'force_unlock',
  'remote_unlock', 'credit_clear', 'cashout', 'boot', 'coin_drop',
  'unlock_blocked', 'unlock_blocked_cr'
])

const logEventsNewestFirst = computed(() => [...logEvents.value].reverse())

const logEventsFiltered = computed(() => {
  const list = logEventsNewestFirst.value
  if (logFilter.value === 'all') return list
  return list.filter((e) => LOG_MONEY_TYPES.has(e.type))
})

/** Human summary: how much inserted vs how many unlocks in this window */
const logStory = computed(() => {
  const ev = logEvents.value
  if (!ev.length) return []
  let coins = 0
  let coinN = 0
  let unlockN = 0
  let unlockAutoN = 0
  let paid = 0
  let passN = 0
  let tmoN = 0
  let kept = 0
  for (const e of ev) {
    const v = Number(e.value) || 0
    if (e.type === 'coin') {
      coins += v
      coinN++
    } else if (e.type === 'unlock') {
      unlockN++
      paid += v
    } else if (e.type === 'unlock_auto') {
      unlockAutoN++
      paid += v
    } else if (e.type === 'passage' || e.type === 'passage_auto') {
      passN++
    } else if (e.type === 'passage_timeout') {
      tmoN++
    } else if (e.type === 'credit_kept') {
      kept = v
    }
  }
  const lines = []
  if (coinN > 0) {
    lines.push(`Монети в прозореца: ${coinN} бр. → +${euro(coins)}`)
  } else {
    lines.push('Няма ред „Монета“ тук — парите са пуснати по-рано (остатъчен кредит) или скрол нагоре')
  }
  const totalUnlock = unlockN + unlockAutoN
  if (totalUnlock > 0) {
    const parts = []
    if (unlockN) parts.push(`${unlockN}× от монета/нов кредит`)
    if (unlockAutoN) parts.push(`${unlockAutoN}× auto от остатък след преминаване`)
    lines.push(`Отключвания: ${totalUnlock} (${parts.join(', ')}) · удържани ${euro(paid)}`)
  }
  if (passN || tmoN) {
    lines.push(`Преминавания ${passN} · таймаути ${tmoN}`)
  }
  if (kept > 0) {
    lines.push(`Остатък след timeout: ${euro(kept)} (чака следваща монета / следващо отключване)`)
  }
  return lines
})

const logTypeLabels = {
  coin: 'Монета пусната',
  coin_pulses: 'Импулси в монетата',
  coin_bounce: 'Отхвърлен bounce',
  credit_now: 'Кредит сега (баланс)',
  cr_after_coin: '① Баланс след монета',
  cr_before: '② Кредит ПРЕДИ удържане',
  cr_take: '③ Удържано (цена)',
  cr_left: '④ Остатък в кредита',
  cr_queued: '⑤ Още отключвания на опашка',
  train_gap: 'Пауза train (настройка)',
  coin_drop: 'Отхвърлени импулси (inhibit)',
  unlock: 'Отключване (реле)',
  unlock_auto: 'Следващо отключване (опашка)',
  unlock_pre_cr: 'Кредит преди unlock (стар)',
  unlock_blocked: 'Unlock БЛОКИРАН (dup)',
  unlock_blocked_cr: 'Кредит при блокиран unlock',
  unlock_wait_train: 'Чака край на монета',
  credit_kept: 'Кредит запазен (timeout)',
  passage_timeout: 'Таймаут датчик',
  passage: 'Преминаване',
  passage_auto: 'Авто преминаване',
  relay_on: 'Реле ON',
  force_unlock: 'Отвори ИЗПЪЛНЕНО на устройство',
  unlock_wait: 'Забавяне преди реле',
  unlock_wait_next: 'Пауза преди следващо',
  credit_clear: 'Изчистен кредит',
  credit_idle_clear: 'Авто нулиране кредит',
  cashout: 'Инкасо',
  remote_unlock: 'Отвори (заявка — чака устройство)',
  remote_clear_credit: 'Remote изчистване',
  ota_request: 'OTA заявка',
  ota_start: 'OTA старт',
  ota_fail: 'OTA грешка',
  restart_request: 'Рестарт заявка',
  device_replaced: 'Заместване на устройство',
  rebind_request: 'Rebind token',
  boot: 'РЕСТАРТ / BOOT',
  boot_pin: 'Coin GPIO (diag)'
}

const bootReasonNames = {
  0: 'UNKNOWN',
  1: 'POWERON (вкл. захранване)',
  2: 'EXT (външен reset)',
  3: 'SW (софтуерен restart)',
  4: 'PANIC (crash)',
  5: 'INT_WDT',
  6: 'TASK_WDT',
  7: 'WDT',
  8: 'DEEPSLEEP',
  9: 'BROWNOUT (спад на захранване!)',
  10: 'SDIO'
}

const overpayOptions = [
  { label: 'Опашка (1€ = 2 отваряния)', value: 0 },
  { label: 'Множество входове', value: 1 },
  { label: 'Само 1 отваряне (мини остатък)', value: 2 }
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
    { name: 'chip', label: 'Чип', field: 'chip', align: 'left' },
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
const firmwareByChip = ref({ esp32: null, esp8266: null })

function deviceChip(row) {
  if (row?.chip) return String(row.chip).toLowerCase()
  const fw = String(row?.lastFw || '').toLowerCase()
  if (fw.includes('8266')) return 'esp8266'
  if (row?.lastFw) return 'esp32'
  return null
}

function expectedFwFor(row) {
  const chip = deviceChip(row) || 'esp32'
  return firmwareByChip.value[chip]?.version || null
}

function canOta(row) {
  if (!auth.isAdmin) return false
  const expected = expectedFwFor(row)
  if (!expected) return false
  return String(row.lastFw || '') !== String(expected)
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
function fwIsCurrent(row) {
  const expected = expectedFwFor(row)
  return !!(row?.lastFw && expected && String(row.lastFw) === String(expected))
}
function fwBadgeColor(row) {
  if (!row?.lastFw) return 'grey'
  if (!expectedFwFor(row)) return 'blue-grey'
  return fwIsCurrent(row) ? 'positive' : 'warning'
}
function fwTooltip(row) {
  const expected = expectedFwFor(row) || '?'
  const chip = deviceChip(row) || 'esp32'
  if (!row?.lastFw) return `Няма данни · ${chip} очаквана ${expected}`
  if (fwIsCurrent(row)) return `Обновено (${chip} · ${expected})`
  return `Стара версия — ${chip} очаквана ${expected}`
}
function fieldOk(key) {
  if (auth.isAdmin) return true
  return allowedFields.value.includes(key)
}

function logLabel(t) {
  return logTypeLabels[t] || t
}

function logValue(e) {
  const v = Number(e.value) || 0
  if (e.type === 'boot') return bootReasonNames[v] || `code ${v}`
  if (e.type === 'boot_pin') return `GPIO${v}`
  if (e.type === 'coin' || e.type === 'unlock' || e.type === 'unlock_auto' ||
      e.type === 'unlock_pre_cr' || e.type === 'unlock_blocked_cr' ||
      e.type === 'unlock_wait_train' || e.type === 'credit_kept' || e.type === 'credit_now' ||
      e.type === 'cr_after_coin' || e.type === 'cr_before' || e.type === 'cr_take' ||
      e.type === 'cr_left') {
    return euro(v)
  }
  if (e.type === 'cr_queued') return `${v}× отвор`
  if (e.type === 'coin_bounce') return `${v}× bounce`
  if (e.type === 'coin_pulses' || e.type === 'coin_drop') return `${v} имп.`
  if (e.type === 'train_gap' || e.type === 'relay_on' || e.type === 'unlock_wait' ||
      e.type === 'unlock_wait_next' || e.type === 'unlock_blocked' || e.type === 'passage_timeout') {
    return `${v} ms`
  }
  return String(v)
}

function logExplain(e) {
  const v = Number(e.value) || 0
  const bal = euro(e.creditCents)
  if (e.type === 'coin_pulses') {
    if (v === 5) return 'OK: 5 имп. = 0.50 € (като parking)'
    if (v === 10) return 'OK: 10 имп. = 1.00 € — 2 отключвания при цена 0.50'
    if (v === 20) return 'OK: 20 имп. = 2.00 €'
    if (v === 40) return '40 имп. = 2× от 20 (2€) — качи FW≥1.2.29 (width gate)'
    if (v !== 1 && v !== 2 && v !== 5 && v !== 10 && v !== 20)
      return `${v} имп. — очаквани 1/2/5/10/20`
    return `${v} имп. × 0.10 €`
  }
  if (e.type === 'coin_bounce') {
    return `Отхвърлени ${v} (твърде къс/дълъг LOW или debounce)`
  }
  if (e.type === 'coin') return `Пуснати +${euro(v)}`
  if (e.type === 'cr_after_coin') return `Баланс след монета: ${euro(v)}`
  if (e.type === 'credit_now') return `Текущ баланс: ${euro(v)}`
  if (e.type === 'cr_before') return `Преди unlock: ${euro(v)}`
  if (e.type === 'cr_take') return `Удържани ${euro(v)} за това отваряне`
  if (e.type === 'cr_left') {
    return v === 0
      ? `Остатък ${euro(v)}`
      : `Остатък ${euro(v)} (към следваща монета)`
  }
  if (e.type === 'cr_queued') {
    return v === 1
      ? `Платено за 2 входа (напр. 1.00 €) — остава още 1 отваряне след това`
      : `Платено за ${v + 1} входа — още ${v} отваряния на опашка`
  }
  if (e.type === 'train_gap') return `Тишина ${v} ms преди да се затвори монетата`
  if (e.type === 'coin_drop') {
    return v > 0
      ? `${v} импулса след unlock (игнорирани)`
      : ''
  }
  if (e.type === 'unlock_pre_cr') return `Имало ${euro(v)} преди удържане (стар формат)`
  if (e.type === 'unlock') return `Реле ще се пусне · платени ${euro(v)}`
  if (e.type === 'unlock_auto') {
    return `Авто отключване −${euro(v)} (не е нова монета)`
  }
  if (e.type === 'unlock_blocked') return `Втори unlock СПРЯН — минаха само ${(v / 1000).toFixed(1)}s`
  if (e.type === 'unlock_blocked_cr') return `Имало е ${euro(v)} кредит, но unlock е блокиран`
  if (e.type === 'unlock_wait_train') return `Има достатъчен кредит (${euro(v)}), но още идват импулси`
  if (e.type === 'credit_kept') return `Timeout — никой не мина; ${euro(v)} остават в кредита (без безплатно 2-ро отключване)`
  if (e.type === 'passage_timeout') return `Никой не мина за ${v} ms`
  if (e.type === 'force_unlock') {
    return v === 1
      ? 'Админ Отвори → удържан чакащ кредит (без двойно)'
      : 'Админ Отвори → свободно реле'
  }
  if (e.type === 'relay_on') return `Реле пуснато за ${v} ms`
  if (e.type === 'passage' || e.type === 'passage_auto') {
    return `Преминаване OK · ако баланс ≥ цена → следва auto отключване`
  }
  if (e.type === 'remote_unlock') {
    return 'Заявка на сървъра — чака heartbeat. Реално отваряне = force_unlock + Реле ON'
  }
  if (e.type === 'force_unlock') return 'Устройството изпълни Отвори (реле)'
  if (e.type === 'boot') {
    if (v === 9) return 'ESP рестартира от слаб ток — LCD загасва = reboot'
    if (v === 3) return 'Софтуерен restart (OTA / remote / бутон)'
    if (v === 1) return 'Студен старт (захранване)'
    return bootReasonNames[v] || `Reset code ${v}`
  }
  if (e.type === 'boot_pin') return 'Пинът за монетника (трябва GPIO27)'
  if (e.type === 'ota_fail') {
    const v = Number(e.value) || 0
    if (v === 404) return 'HTTP 404 — няма .bin за този чип на сървъра (качи в слота ESP32/8266)'
    if (v === 401) return 'HTTP 401 — лош device token'
    if (v === 1) return 'TLS/Update.begin — няма място или лош образ'
    if (v === 2) return 'Грешка при запис в flash'
    if (v === 3) return 'Размерът не съвпада / 0 байта'
    if (v === 4) return 'Update.end неуспешен'
    if (v === 5) return 'Timeout — няма данни 60 s (слаб WiFi / ток)'
    if (v > 0) return `Код ${v}`
  }
  return e.type
}

function logRowClass(e) {
  if (e.type === 'boot' && Number(e.value) === 9) return 'bg-negative text-white'
  if (e.type === 'boot') return 'bg-purple-2'
  if (e.type === 'unlock_auto') return 'bg-purple-1'
  if (e.type === 'unlock' || e.type === 'force_unlock') return 'bg-green-1'
  if (e.type === 'unlock_blocked' || e.type === 'unlock_blocked_cr') return 'bg-orange-2'
  if (e.type === 'coin_drop' || e.type === 'unlock_wait_train') return 'bg-yellow-2'
  if (e.type === 'passage_timeout') return 'bg-red-1'
  if (e.type === 'cr_before' || e.type === 'cr_take' || e.type === 'cr_left') return 'bg-teal-1'
  if (e.type === 'coin' || e.type === 'coin_pulses' || e.type === 'credit_now' ||
      e.type === 'cr_after_coin') return 'bg-blue-1'
  return ''
}

function stopLogLive() {
  if (logLiveTimer) {
    clearInterval(logLiveTimer)
    logLiveTimer = null
  }
}

function startLogLive() {
  stopLogLive()
  if (!logLive.value || !logDlg.value) return
  logLiveTimer = setInterval(() => loadLog({ quiet: true }), LOG_LIVE_MS)
}

function onLogLive(on) {
  if (on) startLogLive()
  else stopLogLive()
}

async function openLog(row) {
  logDeviceId.value = row.id
  logDeviceName.value = `${row.name || row.id}`
  logLive.value = true
  logDlg.value = true
  await loadLog()
  startLogLive()
}

async function loadLog({ quiet = false } = {}) {
  if (!logDeviceId.value) return
  if (!quiet) logLoading.value = true
  try {
    const { data } = await api.get(`/api/admin/devices/${logDeviceId.value}/log`, {
      headers: auth.headers,
      params: { limit: 150 }
    })
    logEvents.value = data.events || []
    logWarnings.value = data.warnings || []
  } catch {
    if (!quiet) $q.notify({ type: 'negative', message: 'Не мога да заредя лога' })
  } finally {
    if (!quiet) logLoading.value = false
  }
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
        firmwareByChip.value = {
          esp32: fw.data.firmwareByChip?.esp32 || null,
          esp8266: fw.data.firmwareByChip?.esp8266 || null
        }
        if (latestFw) {
          latestFw.value =
            firmwareByChip.value.esp32?.version ||
            firmwareByChip.value.esp8266?.version ||
            ''
        }
      } catch {
        firmwareByChip.value = { esp32: null, esp8266: null }
      }
    }
  } catch {
    if (!quiet) $q.notify({ type: 'negative', message: 'Грешка при зареждане' })
  } finally {
    if (!quiet) loading.value = false
  }
}

function buildReplaceOptions(needle = '') {
  const q = String(needle || '').toLowerCase().trim()
  const newId = replaceNew.value?.id
  return devices.value
    .filter((d) => d.id !== newId)
    .filter((d) => {
      if (!q) return true
      const hay = `${d.name || ''} ${d.id} ${d.clientName || ''}`.toLowerCase()
      return hay.includes(q)
    })
    .map((d) => ({
      label: `${d.name || d.id}${d.clientName ? ` · ${d.clientName}` : ' · без клиент'} (${d.id})`,
      value: d.id
    }))
}

function filterReplaceOptions(val, update) {
  update(() => {
    replaceOldOptions.value = buildReplaceOptions(val)
  })
}

function openReplace(row) {
  replaceNew.value = row
  replaceOldId.value = null
  replaceOldOptions.value = buildReplaceOptions()
  replaceDlg.value = true
}

async function confirmReplace() {
  if (!replaceNew.value?.id || !replaceOldId.value) return
  const old = devices.value.find((d) => d.id === replaceOldId.value)
  const oldLabel = old?.name || replaceOldId.value
  $q.dialog({
    title: 'Потвърди замяна',
    message:
      `„${replaceNew.value.name || replaceNew.value.id}“ ще замести „${oldLabel}“.\n` +
      `Прехвърлят се: клиент, настройки, транзакции, инкаса и броячи.\n` +
      `Старото устройство се изтрива от списъка.`,
    cancel: true,
    persistent: true,
    ok: { label: 'Замести', color: 'deep-orange' }
  }).onOk(async () => {
    replaceSaving.value = true
    try {
      const { data } = await api.post(
        `/api/admin/devices/${replaceNew.value.id}/replace`,
        { oldDeviceId: replaceOldId.value },
        { headers: auth.headers }
      )
      $q.notify({
        type: 'positive',
        message: `Заместено · прехвърлени ${data.eventsMoved ?? 0} събития`
      })
      replaceDlg.value = false
      load()
    } catch (e) {
      const status = e?.response?.status
      const err = e?.response?.data?.error
      const map = {
        new_already_bound: 'Новото устройство вече е вързано към клиент',
        old_not_found: 'Старото устройство не е намерено',
        same_device: 'Избери различно устройство',
        replace_failed: 'Грешка при замяна'
      }
      let message = map[err] || 'Замяната неуспешна'
      if (status === 404 || (typeof e?.response?.data === 'string' && String(e.response.data).includes('Cannot POST'))) {
        message = 'API няма /replace — обнови и рестартирай сървъра (git pull)'
      }
      $q.notify({ type: 'negative', message })
    } finally {
      replaceSaving.value = false
    }
  })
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
  const chip = deviceChip(row) || 'esp32'
  const target = expectedFwFor(row) || '?'
  $q.dialog({
    title: 'Обнови FW',
    message:
      `OTA на „${row.name || row.id}“ (${chip}) → ${target}?\n` +
      `Модулът трябва да е idle; дърпа .bin за ${chip} при следващ heartbeat.`,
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
        message: `OTA заявено → ${data.targetVersion} (${data.chip || chip})`
      })
      load({ quiet: true })
    } catch (e) {
      const err = e?.response?.data?.error
      const chipErr = e?.response?.data?.chip
      $q.notify({
        type: 'negative',
        message:
          err === 'no_firmware'
            ? `Няма качен .bin за ${chipErr || chip}`
            : 'Неуспешна заявка'
      })
    }
  })
}

async function deleteDevice(row) {
  $q.dialog({
    title: 'Изтрий устройство',
    message:
      `Изтриване на „${row.name || row.id}“?\n` +
      `Премахват се и всички транзакции/инкаса в лога. Това не може да се отмени.`,
    cancel: true,
    persistent: true,
    ok: { label: 'Изтрий', color: 'negative' }
  }).onOk(async () => {
    try {
      const { data } = await api.delete(`/api/admin/devices/${row.id}`, {
        headers: auth.headers
      })
      $q.notify({
        type: 'positive',
        message: `Изтрито · ${data.eventsDeleted ?? 0} събития`
      })
      load()
    } catch {
      $q.notify({ type: 'negative', message: 'Изтриването неуспешно' })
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
  stopLogLive()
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
