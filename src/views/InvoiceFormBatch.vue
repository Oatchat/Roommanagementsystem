<script setup>
import { ref, computed, watch, onMounted } from 'vue';
import { PlusCircle, Zap, Droplets, Globe, ReceiptText, CheckCircle2, AlertCircle, Loader2, Save, Eraser, TableProperties, FileEdit } from 'lucide-vue-next';

const props = defineProps({
  tenants: { type: Array, required: true },
  invoices: { type: Array, required: true },
  ownerSettings: { type: Object, required: true },
  isProcessing: { type: Boolean, default: false },
  saveInvoice: { type: Function, required: true },
});

const emit = defineEmits(['switch-mode', 'toast']);

const thaiMonths = [
  'มกราคม', 'กุมภาพันธ์', 'มีนาคม', 'เมษายน', 'พฤษภาคม', 'มิถุนายน',
  'กรกฎาคม', 'สิงหาคม', 'กันยายน', 'ตุลาคม', 'พฤศจิกายน', 'ธันวาคม'
];

const month = ref(thaiMonths[new Date().getMonth()]);
const year = ref(new Date().getFullYear().toString());

const DRAFT_KEY_PREFIX = 'invoice-batch-draft-v1';
const draftKey = computed(() => `${DRAFT_KEY_PREFIX}:${month.value}-${year.value}`);

const rowInputs = ref({});
const rowStatus = ref({});

const activeTenants = computed(() =>
  [...props.tenants.filter(t => t.active)].sort((a, b) =>
    String(a.roomNumber).localeCompare(String(b.roomNumber), 'th', { numeric: true })
  )
);

const existingInvoiceSet = computed(() => {
  const s = new Set();
  for (const inv of props.invoices) {
    if (inv.month === month.value && String(inv.year) === String(year.value) && inv.tenantId) {
      s.add(inv.tenantId);
    }
  }
  return s;
});

function initRowInput(tenant) {
  return {
    electricityPrev: Number(tenant.electricityPrev) || 0,
    electricityCurrent: Number(tenant.electricityPrev) || 0,
    internet: Number(props.ownerSettings.defaultInternet) || 0,
    additionalFees: (props.ownerSettings.additionalFees || []).map(f => ({ ...f })),
  };
}

function ensureRowsForTenants() {
  for (const t of activeTenants.value) {
    if (!rowInputs.value[t.id]) {
      rowInputs.value[t.id] = initRowInput(t);
    } else {
      rowInputs.value[t.id].electricityPrev = Number(t.electricityPrev) || 0;
    }
    if (!rowStatus.value[t.id]) rowStatus.value[t.id] = { state: 'idle', error: '' };
  }
}

function loadDraft() {
  try {
    const raw = localStorage.getItem(draftKey.value);
    if (!raw) {
      rowInputs.value = {};
      ensureRowsForTenants();
      return;
    }
    const parsed = JSON.parse(raw);
    const next = {};
    for (const t of activeTenants.value) {
      const base = initRowInput(t);
      const saved = parsed[t.id];
      if (saved) {
        next[t.id] = {
          electricityPrev: Number(t.electricityPrev) || 0,
          electricityCurrent: Number(saved.electricityCurrent ?? base.electricityCurrent),
          internet: Number(saved.internet ?? base.internet),
          additionalFees: Array.isArray(saved.additionalFees) && saved.additionalFees.length
            ? saved.additionalFees.map(f => ({ ...f }))
            : base.additionalFees,
        };
      } else {
        next[t.id] = base;
      }
    }
    rowInputs.value = next;
    for (const t of activeTenants.value) {
      if (!rowStatus.value[t.id]) rowStatus.value[t.id] = { state: 'idle', error: '' };
    }
  } catch (e) {
    console.warn('load draft failed', e);
    rowInputs.value = {};
    ensureRowsForTenants();
  }
}

let draftTimer = null;
function saveDraftDebounced() {
  if (draftTimer) clearTimeout(draftTimer);
  draftTimer = setTimeout(() => {
    try {
      const payload = {};
      for (const [id, v] of Object.entries(rowInputs.value)) {
        payload[id] = {
          electricityCurrent: v.electricityCurrent,
          internet: v.internet,
          additionalFees: v.additionalFees,
        };
      }
      localStorage.setItem(draftKey.value, JSON.stringify(payload));
    } catch (e) {
      console.warn('save draft failed', e);
    }
  }, 400);
}

function clearDraft() {
  if (!confirm('ล้างข้อมูลที่กรอกค้างไว้ของเดือนนี้? (บิลที่ออกไปแล้วไม่หาย)')) return;
  localStorage.removeItem(draftKey.value);
  rowInputs.value = {};
  for (const t of activeTenants.value) {
    rowInputs.value[t.id] = initRowInput(t);
    rowStatus.value[t.id] = { state: 'idle', error: '' };
  }
  emit('toast', 'ล้างร่างเรียบร้อย');
}

function useLastMonthMeter() {
  for (const t of activeTenants.value) {
    const r = rowInputs.value[t.id];
    if (!r) continue;
    if (existingInvoiceSet.value.has(t.id)) continue;
    r.electricityCurrent = r.electricityPrev;
  }
  saveDraftDebounced();
}

onMounted(() => {
  ensureRowsForTenants();
  loadDraft();
});

watch([month, year], () => {
  rowStatus.value = {};
  loadDraft();
});

watch(() => props.tenants, () => {
  ensureRowsForTenants();
  saveDraftDebounced();
}, { deep: true });

watch(rowInputs, () => {
  saveDraftDebounced();
}, { deep: true });

function electricityUnitsFor(r) {
  const cur = Number(r.electricityCurrent) || 0;
  const prev = Number(r.electricityPrev) || 0;
  if (cur >= prev) return cur - prev;
  return parseFloat(((10000 - prev) + cur).toFixed(2));
}

function waterTotalFor(tenant) {
  return Number(tenant.waterTenants || 0) * Number(props.ownerSettings.defaultWaterRate || 0);
}

function additionalFeesTotalFor(r) {
  return (r.additionalFees || []).reduce((s, f) => s + (Number(f.amount) || 0), 0);
}

function grandTotalFor(tenant, r) {
  const elec = electricityUnitsFor(r) * Number(props.ownerSettings.defaultElectricityRate || 0);
  return Number(tenant.roomRent || 0) + elec + waterTotalFor(tenant) + Number(r.internet || 0) + additionalFeesTotalFor(r);
}

const summary = computed(() => {
  let ready = 0, incomplete = 0, already = 0, error = 0, saved = 0;
  for (const t of activeTenants.value) {
    const st = rowStatus.value[t.id]?.state;
    if (st === 'saved') { saved++; continue; }
    if (st === 'error') { error++; continue; }
    if (existingInvoiceSet.value.has(t.id)) { already++; continue; }
    const r = rowInputs.value[t.id];
    if (!r) { incomplete++; continue; }
    const cur = Number(r.electricityCurrent);
    if (!Number.isFinite(cur) || cur < 0) { incomplete++; continue; }
    if (cur === 0 && r.electricityPrev > 0) { incomplete++; continue; }
    ready++;
  }
  return { ready, incomplete, already, error, saved };
});

const showConfirm = ref(false);
const bulkRunning = ref(false);

function rowIsBillable(t) {
  if (existingInvoiceSet.value.has(t.id)) return false;
  const st = rowStatus.value[t.id]?.state;
  if (st === 'saved') return false;
  const r = rowInputs.value[t.id];
  if (!r) return false;
  const cur = Number(r.electricityCurrent);
  if (!Number.isFinite(cur) || cur < 0) return false;
  if (cur === 0 && r.electricityPrev > 0) return false;
  return true;
}

function buildInvoicePayload(tenant, r) {
  const elecUnits = electricityUnitsFor(r);
  const elecRate = Number(props.ownerSettings.defaultElectricityRate || 0);
  const waterRate = Number(props.ownerSettings.defaultWaterRate || 0);
  return {
    ...props.ownerSettings,
    ...tenant,
    tenantId: tenant.id,
    month: month.value,
    year: year.value,
    electricityPrev: r.electricityPrev,
    electricityCurrent: r.electricityCurrent,
    electricityUnits: elecUnits,
    electricityTotal: elecUnits * elecRate,
    waterTotal: waterTotalFor(tenant),
    grandTotal: grandTotalFor(tenant, r),
    internet: r.internet,
    additionalFees: r.additionalFees,
    electricityRate: elecRate,
    waterRate: waterRate,
    createdAt: Date.now(),
    tenantName: tenant.name,
    id: Date.now().toString() + '-' + tenant.id,
  };
}

async function runBulkSave() {
  showConfirm.value = false;
  bulkRunning.value = true;

  const targets = activeTenants.value.filter(rowIsBillable);
  let successCount = 0;
  let failCount = 0;

  for (const t of targets) {
    rowStatus.value[t.id] = { state: 'saving', error: '' };
    const r = rowInputs.value[t.id];
    try {
      const payload = buildInvoicePayload(t, r);
      await props.saveInvoice(payload, t.id, r.electricityCurrent);
      rowStatus.value[t.id] = { state: 'saved', error: '' };
      successCount++;
      try {
        const raw = localStorage.getItem(draftKey.value);
        if (raw) {
          const parsed = JSON.parse(raw);
          delete parsed[t.id];
          localStorage.setItem(draftKey.value, JSON.stringify(parsed));
        }
      } catch (_) {}
    } catch (e) {
      console.error('bulk save failed for', t.roomNumber, e);
      rowStatus.value[t.id] = { state: 'error', error: e?.message || 'เกิดข้อผิดพลาด' };
      failCount++;
    }
  }

  bulkRunning.value = false;
  emit('toast', `ออกบิลสำเร็จ ${successCount} ห้อง${failCount ? ` · ล้มเหลว ${failCount} ห้อง` : ''}`);
}

function retryRow(tenant) {
  rowStatus.value[tenant.id] = { state: 'idle', error: '' };
}

function statusBadge(tenant) {
  const st = rowStatus.value[tenant.id]?.state;
  if (st === 'saved') return { label: 'สำเร็จ', class: 'bg-green-100 text-green-700' };
  if (st === 'saving') return { label: 'กำลังบันทึก', class: 'bg-blue-100 text-blue-700' };
  if (st === 'error') return { label: 'ล้มเหลว', class: 'bg-red-100 text-red-700' };
  if (existingInvoiceSet.value.has(tenant.id)) return { label: 'ออกแล้ว', class: 'bg-slate-200 text-slate-600' };
  if (!rowIsBillable(tenant)) return { label: 'กรอกไม่ครบ', class: 'bg-amber-50 text-amber-700' };
  return { label: 'พร้อมออก', class: 'bg-green-50 text-green-700' };
}

function rowDisabled(tenant) {
  if (existingInvoiceSet.value.has(tenant.id)) return true;
  const st = rowStatus.value[tenant.id]?.state;
  if (st === 'saving' || st === 'saved') return true;
  if (bulkRunning.value) return true;
  return false;
}
</script>

<template>
  <div class="max-w-7xl mx-auto animate-in fade-in slide-in-from-bottom-4 duration-700 space-y-6">

    <div class="bg-white p-6 md:p-8 rounded-[32px] shadow-sm border border-slate-100">
      <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
        <h2 class="text-2xl md:text-3xl font-black flex items-center gap-3 text-green-700">
          <TableProperties class="w-7 h-7" />
          ออกบิลหลายห้อง (โหมดตาราง)
        </h2>
        <button
          @click="emit('switch-mode', 'single')"
          class="flex items-center gap-2 bg-slate-50 hover:bg-slate-100 text-slate-700 px-4 py-2 rounded-xl font-bold text-xs transition-all"
        >
          <FileEdit class="w-4 h-4" />
          สลับไปโหมดเดี่ยว
        </button>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6">
        <div class="space-y-2">
          <label class="text-[10px] font-black text-slate-400 uppercase tracking-widest px-1">รอบบิลเดือน</label>
          <select v-model="month" class="w-full bg-slate-50 border-0 rounded-2xl p-4 font-bold focus:ring-4 focus:ring-green-500/10 transition-all">
            <option v-for="m in thaiMonths" :key="m">{{ m }}</option>
          </select>
        </div>
        <div class="space-y-2">
          <label class="text-[10px] font-black text-slate-400 uppercase tracking-widest px-1">ปี</label>
          <input type="number" v-model="year" class="w-full bg-slate-50 border-0 rounded-2xl p-4 font-bold focus:ring-4 focus:ring-green-500/10 transition-all" />
        </div>
        <div class="flex items-end gap-2">
          <button
            @click="useLastMonthMeter"
            class="flex-1 flex items-center justify-center gap-2 bg-amber-50 hover:bg-amber-100 text-amber-800 px-4 py-4 rounded-2xl font-bold text-xs transition-all"
          >
            <Zap class="w-4 h-4" />
            ใช้ค่ามิเตอร์เดือนก่อน
          </button>
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 mb-4">
        <div class="bg-green-50 rounded-2xl p-3 text-center">
          <div class="text-2xl font-black text-green-700">{{ summary.ready }}</div>
          <div class="text-[10px] font-bold text-green-700/70 uppercase tracking-widest">พร้อมออก</div>
        </div>
        <div class="bg-amber-50 rounded-2xl p-3 text-center">
          <div class="text-2xl font-black text-amber-700">{{ summary.incomplete }}</div>
          <div class="text-[10px] font-bold text-amber-700/70 uppercase tracking-widest">กรอกไม่ครบ</div>
        </div>
        <div class="bg-slate-100 rounded-2xl p-3 text-center">
          <div class="text-2xl font-black text-slate-600">{{ summary.already }}</div>
          <div class="text-[10px] font-bold text-slate-500 uppercase tracking-widest">ออกแล้ว</div>
        </div>
        <div class="bg-blue-50 rounded-2xl p-3 text-center">
          <div class="text-2xl font-black text-blue-700">{{ summary.saved }}</div>
          <div class="text-[10px] font-bold text-blue-700/70 uppercase tracking-widest">บันทึกแล้ว</div>
        </div>
        <div class="bg-red-50 rounded-2xl p-3 text-center">
          <div class="text-2xl font-black text-red-700">{{ summary.error }}</div>
          <div class="text-[10px] font-bold text-red-700/70 uppercase tracking-widest">ล้มเหลว</div>
        </div>
      </div>

      <div class="overflow-x-auto -mx-2 px-2">
        <table class="w-full text-sm min-w-[920px]">
          <thead>
            <tr class="text-[10px] font-black text-slate-400 uppercase tracking-widest">
              <th class="text-left p-3">ห้อง / ผู้เช่า</th>
              <th class="text-right p-3">ค่าห้อง</th>
              <th class="text-right p-3">มิเตอร์ครั้งก่อน</th>
              <th class="text-center p-3">มิเตอร์ครั้งนี้</th>
              <th class="text-right p-3">หน่วย</th>
              <th class="text-right p-3">ค่าไฟ</th>
              <th class="text-right p-3">ค่าน้ำ</th>
              <th class="text-center p-3">เน็ต</th>
              <th class="text-right p-3">รวม</th>
              <th class="text-center p-3">สถานะ</th>
            </tr>
          </thead>
          <tbody>
            <template v-for="t in activeTenants" :key="t.id">
              <tr
                v-if="rowInputs[t.id]"
                :class="[
                  'border-t border-slate-100 transition-colors',
                  rowDisabled(t) ? 'bg-slate-50/50 opacity-70' : 'hover:bg-green-50/30',
                ]"
              >
                <td class="p-3">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-green-700 text-white font-black text-sm flex items-center justify-center shrink-0">
                      {{ t.roomNumber }}
                    </div>
                    <div class="min-w-0">
                      <div class="font-black text-slate-800 truncate">{{ t.name }}</div>
                      <div class="text-[10px] text-slate-400 font-bold">{{ t.waterTenants }} คน</div>
                    </div>
                  </div>
                </td>
                <td class="p-3 text-right font-bold text-slate-700">
                  {{ Number(t.roomRent).toLocaleString() }}
                </td>
                <td class="p-3 text-right font-bold text-amber-700">
                  {{ Number(rowInputs[t.id].electricityPrev).toLocaleString() }}
                </td>
                <td class="p-3">
                  <input
                    type="number"
                    v-model.number="rowInputs[t.id].electricityCurrent"
                    :disabled="rowDisabled(t)"
                    class="w-28 bg-white border-2 border-amber-200 rounded-xl p-2 text-center font-black text-amber-900 focus:border-amber-400 focus:ring-0 disabled:bg-slate-100 disabled:border-slate-200 disabled:text-slate-400"
                  />
                </td>
                <td class="p-3 text-right font-black text-amber-800">
                  {{ electricityUnitsFor(rowInputs[t.id]) }}
                </td>
                <td class="p-3 text-right font-bold text-amber-700">
                  {{ (electricityUnitsFor(rowInputs[t.id]) * Number(ownerSettings.defaultElectricityRate || 0)).toLocaleString() }}
                </td>
                <td class="p-3 text-right font-bold text-blue-700">
                  {{ waterTotalFor(t).toLocaleString() }}
                </td>
                <td class="p-3">
                  <input
                    type="number"
                    v-model.number="rowInputs[t.id].internet"
                    :disabled="rowDisabled(t)"
                    class="w-24 bg-white border-2 border-indigo-200 rounded-xl p-2 text-center font-bold text-indigo-900 focus:border-indigo-400 focus:ring-0 disabled:bg-slate-100 disabled:border-slate-200 disabled:text-slate-400"
                  />
                </td>
                <td class="p-3 text-right font-black text-green-800">
                  {{ grandTotalFor(t, rowInputs[t.id]).toLocaleString() }}
                </td>
                <td class="p-3 text-center">
                  <span :class="['inline-flex items-center gap-1 px-2 py-1 rounded-full text-[10px] font-black uppercase tracking-widest', statusBadge(t).class]">
                    <Loader2 v-if="rowStatus[t.id]?.state === 'saving'" class="w-3 h-3 animate-spin" />
                    <CheckCircle2 v-else-if="rowStatus[t.id]?.state === 'saved'" class="w-3 h-3" />
                    <AlertCircle v-else-if="rowStatus[t.id]?.state === 'error'" class="w-3 h-3" />
                    {{ statusBadge(t).label }}
                  </span>
                  <button
                    v-if="rowStatus[t.id]?.state === 'error'"
                    @click="retryRow(t)"
                    class="block mx-auto mt-1 text-[10px] font-bold text-red-600 hover:underline"
                    :title="rowStatus[t.id].error"
                  >
                    ลองใหม่
                  </button>
                </td>
              </tr>
            </template>
            <tr v-if="activeTenants.length === 0">
              <td colspan="10" class="p-10 text-center text-slate-300 font-black uppercase tracking-widest text-sm">
                ไม่มีผู้เช่าในระบบ
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-4 mt-6 pt-6 border-t border-slate-100">
        <div class="flex items-center gap-2 text-xs text-slate-500 font-bold">
          <Save class="w-3.5 h-3.5" />
          ร่างบันทึกอัตโนมัติ · ค่าใช้จ่ายอื่นๆ ใช้ค่าตั้งต้นจาก "ตั้งค่า"
        </div>
        <div class="flex items-center gap-3">
          <button
            @click="clearDraft"
            :disabled="bulkRunning"
            class="flex items-center gap-2 bg-slate-50 hover:bg-slate-100 text-slate-600 px-4 py-3 rounded-xl font-bold text-xs transition-all disabled:opacity-50"
          >
            <Eraser class="w-4 h-4" />
            ล้างร่าง
          </button>
          <button
            @click="showConfirm = true"
            :disabled="summary.ready === 0 || bulkRunning || isProcessing"
            class="flex items-center gap-2 bg-green-700 hover:bg-green-800 text-white px-6 py-3 rounded-2xl font-black text-sm shadow-xl shadow-green-200 transition-all hover:scale-105 active:scale-95 disabled:opacity-40 disabled:scale-100 disabled:cursor-not-allowed"
          >
            <ReceiptText class="w-4 h-4" />
            ออกบิลทั้งหมด ({{ summary.ready }})
          </button>
        </div>
      </div>
    </div>

    <Teleport to="body">
      <div
        v-if="showConfirm"
        class="fixed inset-0 bg-black/40 backdrop-blur-sm z-50 flex items-center justify-center p-4"
        @click.self="showConfirm = false"
      >
        <div class="bg-white rounded-[32px] shadow-2xl max-w-md w-full p-8 animate-in fade-in zoom-in duration-200">
          <h3 class="text-xl font-black text-slate-800 mb-2 flex items-center gap-2">
            <ReceiptText class="w-5 h-5 text-green-700" />
            ยืนยันการออกบิล
          </h3>
          <p class="text-sm text-slate-600 mb-6">
            จะออกบิลทั้งหมด <span class="font-black text-green-700">{{ summary.ready }} ห้อง</span>
            สำหรับรอบ <span class="font-black">{{ month }} {{ year }}</span>
            <br />
            <span class="text-xs text-slate-400">บิลเดิมที่ออกแล้วจะไม่ถูกทับ</span>
          </p>
          <div class="flex gap-3">
            <button
              @click="showConfirm = false"
              class="flex-1 bg-slate-100 hover:bg-slate-200 text-slate-700 py-3 rounded-2xl font-bold text-sm transition-all"
            >
              ยกเลิก
            </button>
            <button
              @click="runBulkSave"
              class="flex-1 bg-green-700 hover:bg-green-800 text-white py-3 rounded-2xl font-black text-sm transition-all"
            >
              ยืนยัน
            </button>
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>
