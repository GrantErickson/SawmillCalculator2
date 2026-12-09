<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/"></ion-back-button>
        </ion-buttons>
        <ion-title>Log Volume (US)</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content>
      <ion-list>
        <ion-item>
          <ion-select label="Measure:" :value="measureMode" @ionChange="measureMode = $event.detail.value">
            <ion-select-option value="diameter">Diameter</ion-select-option>
            <ion-select-option value="circumference">Circumference</ion-select-option>
            <ion-select-option value="standing">Standing tree girth</ion-select-option>
          </ion-select>
        </ion-item>
        <ion-item v-if="measureMode === 'diameter'" lines="none">
          <ion-range label="Diameter in inches:" label-placement="stacked" :min="1" :max="40" :step="1"
            :value="diameter" :pin="true" :pin-formatter="(v: number) => v + '&quot;'"
            @ionInput="updateDiameter($event.detail.value)">
            <ion-input slot="end" type="number" class="range-value-input" :value="String(diameter)"
              @ionFocus="selectOnFocus" @ionInput="updateDiameter($event.detail.value)"></ion-input>
          </ion-range>
        </ion-item>
        <ion-item v-else>
          <ion-input label="Circumference in inches:" label-placement="stacked" type="number" inputmode="decimal"
            min="3" max="380" :value="String(circumference)"
            @ionInput="updateCircumference($event.detail.value)"></ion-input>
          <ion-note slot="end">{{ effectiveDiameter.toFixed(1) }}" diameter</ion-note>
        </ion-item>
        <ion-item v-if="measureMode === 'standing'">
          <ion-label class="ion-text-wrap">
            Estimated maximum board width
            <p>The diameter of a circle with this girth. No bark or taper is removed.</p>
          </ion-label>
          <ion-note slot="end">{{ effectiveDiameter.toFixed(1) }}"</ion-note>
        </ion-item>
        <ion-item lines="none">
          <ion-range label="Length in feet:" label-placement="stacked" :min="1" :max="40" :step="1" :value="length"
            :pin="true" :pin-formatter="(v: number) => v + '\''" @ionInput="updateLength($event.detail.value)">
            <ion-input slot="end" type="number" class="range-value-input" :value="String(length)"
              @ionFocus="selectOnFocus" @ionInput="updateLength($event.detail.value)"></ion-input>
          </ion-range>
        </ion-item>
        <ion-item lines="none">
          <ion-range label="Quantity:" label-placement="stacked" :min="1" :max="100" :step="1" :value="quantity"
            :pin="true" @ionInput="updateQuantity($event.detail.value)">
            <ion-input slot="end" type="number" class="range-value-input" :value="String(quantity)"
              @ionFocus="selectOnFocus" @ionInput="updateQuantity($event.detail.value)"></ion-input>
          </ion-range>
        </ion-item>
        <ion-item>
          <ion-select label="Species:" :key="speciesSelectKey" :value="species" placeholder="Select species"
            @ionChange="updateSpecies($event.detail.value)">
            <ion-select-option value="">None</ion-select-option>
            <ion-select-option v-for="s in woodSpeciesList" :key="s" :value="s">{{ s }}</ion-select-option>
            <ion-select-option :value="ADD_NEW_VALUE">Add New...</ion-select-option>
          </ion-select>
        </ion-item>
      </ion-list>

      <!-- Calculations -->
      <ion-list inset>
        <ion-list-header>
          <ion-label>Calculations</ion-label>
        </ion-list-header>
        <ion-item>
          <ion-label>Doyle</ion-label>
          <ion-note slot="end">{{ formatBft(doyle) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label>Scribner</ion-label>
          <ion-note slot="end">{{ formatBft(scribner) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label>International</ion-label>
          <ion-note slot="end">{{ formatBft(international) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label>ROY</ion-label>
          <ion-note slot="end">{{ formatBft(roy) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label class="ion-text-wrap">
            Green / wet weight
            <p>{{ currentWeightNote }}</p>
          </ion-label>
          <ion-note slot="end">{{ currentWeightText }}</ion-note>
        </ion-item>
      </ion-list>

      <div class="ion-padding">
        <ion-button expand="block" @click="addItem">
          <ion-icon :icon="addOutline" slot="start"></ion-icon>
          Add to List ({{ items.length }})
        </ion-button>
      </div>

      <!-- Volume List -->
      <h3 class="ion-padding-horizontal" style="margin-bottom: 0">
        Volume List
      </h3>
      <ion-list inset>
        <ion-item v-for="(item, idx) in items" :key="idx">
          <ion-label>
            <h2>
              <strong>{{ idx + 1 }}.</strong>
              D:{{ formatBft(item.doyle) }} S:{{
                formatBft(item.scribner)
              }}
              I:{{ formatBft(item.international) }} R:{{ formatBft(item.roy) }}
            </h2>
            <p>
              Diameter: {{ item.diameter }}" &nbsp; Length: {{ item.length }}'
              &nbsp; Qty: {{ item.quantity }}
              <span v-if="item.species"> &nbsp; {{ item.species }}</span>
            </p>
          </ion-label>
          <ion-button slot="end" fill="clear" color="danger" @click="deleteItem(idx)">
            <ion-icon :icon="trashOutline" slot="icon-only"></ion-icon>
          </ion-button>
        </ion-item>
      </ion-list>

      <!-- Totals -->
      <ion-list inset>
        <ion-list-header>
          <ion-label>Totals</ion-label>
        </ion-list-header>
        <ion-item>
          <ion-label>Doyle</ion-label>
          <ion-note slot="end">{{ formatBft(grandTotalDoyle) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label>Scribner</ion-label>
          <ion-note slot="end">{{ formatBft(grandTotalScribner) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label>International</ion-label>
          <ion-note slot="end">{{ formatBft(grandTotalInternational) }} bft</ion-note>
        </ion-item>
        <ion-item>
          <ion-label>ROY</ion-label>
          <ion-note slot="end">{{ formatBft(grandTotalRoy) }} bft</ion-note>
        </ion-item>
      </ion-list>

      <div class="ion-padding">
        <ion-button expand="block" @click="onSendEmail">
          <ion-icon :icon="mailOutline" slot="start"></ion-icon>
          Send Email
        </ion-button>
        <ion-button expand="block" color="danger" @click="clearItems">
          <ion-icon :icon="trashOutline" slot="start"></ion-icon>
          Clear List
        </ion-button>
      </div>

      <div class="ion-text-center ion-padding">
        <ion-text color="medium">
          <small>&copy; 2014 MicaPeak Solutions</small>
        </ion-text>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, computed, watch } from "vue";
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButtons,
  IonBackButton,
  IonList,
  IonListHeader,
  IonItem,
  IonLabel,
  IonRange,
  IonInput,
  IonButton,
  IonIcon,
  IonNote,
  IonText,
  IonSelect,
  IonSelectOption,
  alertController,
} from "@ionic/vue";
import { addOutline, trashOutline, mailOutline } from "ionicons/icons";
import { formatBft } from "../utils/formatting";
import { sendEmail, pdfStyles } from "../utils/email";
import { logEvent } from "../utils/analytics";
import { woodSpeciesList, addSpecies } from "../stores/settings";
import {
  greenWeightFor,
  logWeightLb,
  transportNote,
} from "../utils/woodWeight";

const length = ref(Number(localStorage.getItem("VolumeLength")) || 16);
const diameter = ref(Number(localStorage.getItem("VolumeDiameter")) || 12);
const measureMode = ref(localStorage.getItem("VolumeMeasure") || "diameter");
const circumference = ref(Number(localStorage.getItem("VolumeCircumference")) || 36);
const quantity = ref(Number(localStorage.getItem("VolumeQuantity")) || 1);
const species = ref(localStorage.getItem("VolumeSpecies") || "");
const speciesSelectKey = ref(0);

const ADD_NEW_VALUE = "__add_new__";

async function updateSpecies(v: any) {
  if (v === ADD_NEW_VALUE) {
    const alert = await alertController.create({
      header: "Add New Species",
      inputs: [
        { name: "speciesName", type: "text", placeholder: "Species name" },
      ],
      buttons: [
        { text: "Cancel", role: "cancel" },
        {
          text: "Add",
          handler: (data) => {
            const name = data.speciesName?.trim();
            if (name) {
              addSpecies(name);
              species.value = name;
            }
          },
        },
      ],
    });
    await alert.present();
    await alert.onDidDismiss();
    // Ionic 9 does not re-emit ionChange when the same option is confirmed again.
    speciesSelectKey.value += 1;
    return;
  }
  species.value = v || "";
}

function updateLength(v: any) {
  length.value = clamp(Number(v), 1, 40);
}
function updateDiameter(v: any) {
  diameter.value = clamp(Number(v), 1, 40);
}
function updateCircumference(v: any) {
  circumference.value = clamp(Number(v), 3, 380);
}
function roundDiameter(value: number): number {
  return Math.round(value * 10) / 10;
}
const effectiveDiameter = computed(() => {
  if (measureMode.value === "diameter") return diameter.value;
  return clamp(circumference.value / Math.PI, 1, 120);
});
function updateQuantity(v: any) {
  quantity.value = clamp(Number(v), 1, 100);
}

function clamp(value: number, min: number, max: number): number {
  if (isNaN(value)) return min;
  return Math.min(Math.max(value, min), max);
}

function selectOnFocus(event: any) {
  const input = event.target?.querySelector("input");
  if (input) input.select();
}

watch(length, (v) => localStorage.setItem("VolumeLength", String(v)));
watch(diameter, (v) => localStorage.setItem("VolumeDiameter", String(v)));
watch(measureMode, (v) => localStorage.setItem("VolumeMeasure", v));
watch(circumference, (v) => localStorage.setItem("VolumeCircumference", String(v)));
watch(quantity, (v) => localStorage.setItem("VolumeQuantity", String(v)));
watch(species, (v) => localStorage.setItem("VolumeSpecies", v));

const doyle = computed(() => {
  var l = Number(length.value),
    d = Number(effectiveDiameter.value),
    q = Number(quantity.value);
  return Math.round((d - 4) * (d - 4) * (l / 16) * q);
});

const scribner = computed(() => {
  var l = Number(length.value),
    d = Number(effectiveDiameter.value),
    q = Number(quantity.value);
  return Math.round((((0.79 * d * d - 2 * d - 4) * l) / 16) * q);
});

const international = computed(() => {
  var l = Number(length.value),
    d = Number(effectiveDiameter.value),
    q = Number(quantity.value);
  var value =
    0.04976191 * l * d * d +
    0.006220239 * l * l * d -
    0.1854762 * l * d +
    0.0002591767 * l * l * l -
    0.01159226 * l * l +
    0.04222222 * l;
  return Math.round(value * q);
});

const roy = computed(() => {
  var l = Number(length.value),
    d = Number(effectiveDiameter.value),
    q = Number(quantity.value);
  return Math.round((((d - 1) * (d - 1) * 0.5 * l) / 10) * q);
});

const currentWeightNote = computed(() => {
  if (!species.value) return "Select a species. Cylinder estimate from the entered diameter.";
  const note = transportNote(species.value);
  if (!note) return `No published green weight for ${species.value}`;
  return `${note}. Cylinder estimate from the entered diameter.`;
});
const currentWeightText = computed(() => {
  const row = greenWeightFor(species.value);
  if (!row) return "";
  return `${Math.round(
    logWeightLb(diameter.value, length.value, quantity.value, row.greenLbPerCubicFoot),
  )} lb`;
});

interface VolumeItemData {
  diameter: number;
  length: number;
  quantity: number;
  doyle: number;
  scribner: number;
  international: number;
  roy: number;
  species: string;
}

const items = ref<VolumeItemData[]>(
  JSON.parse(localStorage.getItem("VolumeItems") || "[]"),
);

watch(
  items,
  (v) => {
    localStorage.setItem("VolumeItems", JSON.stringify(v));
  },
  { deep: true },
);

const grandTotalDoyle = computed(() =>
  items.value.reduce((sum, item) => sum + item.doyle, 0),
);
const grandTotalScribner = computed(() =>
  items.value.reduce((sum, item) => sum + item.scribner, 0),
);
const grandTotalInternational = computed(() =>
  items.value.reduce((sum, item) => sum + item.international, 0),
);
const grandTotalRoy = computed(() =>
  items.value.reduce((sum, item) => sum + item.roy, 0),
);

function addItem() {
  items.value.push({
    diameter: roundDiameter(effectiveDiameter.value),
    length: length.value,
    quantity: quantity.value,
    doyle: doyle.value,
    scribner: scribner.value,
    international: international.value,
    roy: roy.value,
    species: species.value,
  });
  logEvent("add_volume_item", { unit: "us" });
}

function deleteItem(index: number) {
  items.value.splice(index, 1);
}

function clearItems() {
  if (confirm("Do you really want to clear the list?")) {
    items.value = [];
  }
}

function onSendEmail() {
  logEvent("send_email", { type: "volume_list_us" });
  var subject = "Log Volume List";
  var text = pdfStyles + "<table>\n";
  text +=
    "<thead>\n<tr>" +
    '<th class="left">#</th>' +
    "<th>Quantity</th>" +
    "<th>Species</th>" +
    "<th>Diameter</th>" +
    "<th>Length</th>" +
    "<th>Doyle</th>" +
    "<th>Scribner</th>" +
    "<th>Int'l</th>" +
    "<th>ROY</th>" +
    "</tr>\n</thead>\n";

  text += "<tbody>\n";
  var totalDoyle = 0,
    totalScribner = 0,
    totalInternational = 0,
    totalRoy = 0;
  items.value.forEach((item, idx) => {
    text +=
      "<tr>" +
      '<td class="left">' +
      (idx + 1) +
      "</td>" +
      "<td>" +
      item.quantity +
      "</td>" +
      "<td>" +
      (item.species || "") +
      "</td>" +
      "<td>" +
      item.diameter +
      '"</td>' +
      "<td>" +
      item.length +
      "'</td>" +
      "<td>" +
      formatBft(item.doyle) +
      "</td>" +
      "<td>" +
      formatBft(item.scribner) +
      "</td>" +
      "<td>" +
      formatBft(item.international) +
      "</td>" +
      "<td>" +
      formatBft(item.roy) +
      "</td>" +
      "</tr>\n";
    totalDoyle += item.doyle;
    totalScribner += item.scribner;
    totalInternational += item.international;
    totalRoy += item.roy;
  });
  text += "</tbody>\n";

  text +=
    "<tfoot>\n<tr>" +
    "<th></th><th></th><th></th><th></th><th></th>" +
    "<th>" +
    formatBft(totalDoyle) +
    "</th>" +
    "<th>" +
    formatBft(totalScribner) +
    "</th>" +
    "<th>" +
    formatBft(totalInternational) +
    "</th>" +
    "<th>" +
    formatBft(totalRoy) +
    "</th>" +
    "</tr></tfoot>\n";
  text += "</table>\n";

  sendEmail(subject, text, "LogVolume.pdf");
}
</script>

<style scoped>
.range-value-input {
  max-width: 70px;
  text-align: right;
  border: 1px solid var(--ion-color-medium);
  border-radius: 6px;
  padding: 4px 8px;
  --padding-start: 8px;
  --padding-end: 8px;
}

ion-range {
  --label-font-size: 1.3rem;
  padding-inline-start: 18px;
  font-size: 1.3rem;
}

ion-range::part(label) {
  margin-bottom: -8px;
  margin-inline-start: -18px;
  font-size: 1.5rem;
}
</style>
