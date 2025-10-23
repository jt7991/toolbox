<script setup>
import { ref, computed, watch } from "vue";
import { unique } from "radash";
import Papa from "papaparse";

const inputData = ref('[{"foo": "bar"}]');
const filename = ref("converted-data");
const delimiter = ref(",");
const mode = ref("json-to-csv");
const editedHeaders = ref({});
const editingKey = ref(null);
const parsedCsv = ref([]);
let parsedJson = computed(() => {
  if (mode.value !== "json-to-csv") return { error: null, parsed: [] };
  try {
    const parsed = JSON.parse(inputData.value);
    return { error: null, parsed };
  } catch (e) {
    return { error: e, parsed: [] };
  }
});

const handleFileUpload = (event) => {
  const file = event.target.files[0];
  if (file) {
    const reader = new FileReader();
    reader.onload = (e) => {
      inputData.value = e.target.result;
    };
    reader.readAsText(file);
  }
};

const currentData = computed(() =>
  mode.value === "json-to-csv" ? parsedJson.value.parsed : parsedCsv.value,
);

const keys = computed(() =>
  Array.isArray(currentData.value)
    ? unique(currentData.value?.flatMap((item) => Object.keys(item)) || [])
    : [],
);

watch(
  [keys, mode],
  () => {
    if (mode.value !== "json-to-csv") return;
    const newEdited = {};
    keys.value.forEach((key) => {
      newEdited[key] = editedHeaders.value[key] || key;
    });
    editedHeaders.value = newEdited;
  },
  { immediate: true },
);

watch([inputData, mode], () => {
  if (mode.value === "csv-to-json") {
    const result = Papa.parse(inputData.value, {
      header: true,
      skipEmptyLines: true,
    });
    parsedCsv.value = result.data;
  }
});

const startEditing = (key) => {
  editingKey.value = key;
  if (!editedHeaders.value[key]) {
    editedHeaders.value[key] = key;
  }
};

const stopEditing = () => {
  editingKey.value = null;
};

const parseAndDownload = () => {
  let content, mimeType, extension;
  if (mode.value === "json-to-csv") {
    if (!parsedJson.value.parsed) return;
    content = Papa.unparse(parsedJson.value.parsed, {
      fields: Object.values(editedHeaders.value),
      delimiter: delimiter.value,
    });
    mimeType = "text/csv;charset=utf-8";
    extension = ".csv";
  } else {
    content = JSON.stringify(parsedCsv.value, null, 2);
    mimeType = "application/json;charset=utf-8";
    extension = ".json";
  }
  var element = document.createElement("a");
  element.setAttribute(
    "href",
    `data:${mimeType},` + encodeURIComponent(content),
  );
  element.setAttribute("download", filename.value + extension);

  element.style.display = "none";
  document.body.appendChild(element);

  element.click();

  document.body.removeChild(element);
  console.log(content);
};
</script>

<template>
  <div class="space-y-4">
    <div class="flex items-center justify-between">
      <div class="flex gap-2">
        <button
          @click="mode = 'json-to-csv'"
          :class="[
            'btn',
            mode === 'json-to-csv' ? 'btn-secondary' : 'btn-outline',
          ]"
        >
          JSON to CSV
        </button>
        <button
          @click="mode = 'csv-to-json'"
          :class="[
            'btn',
            mode === 'csv-to-json' ? 'btn-secondary' : 'btn-outline',
          ]"
        >
          CSV to JSON
        </button>
      </div>
    </div>
    <div class="flex flex-col gap-2">
      <div class="flex w-full justify-between">
        <label class="text-lg font-bold">
          {{ mode === "json-to-csv" ? "JSON Input" : "CSV Input" }}
        </label>
        <input
          type="file"
          @change="handleFileUpload"
          accept=".json,.csv,.txt"
          class="file-input file-input-bordered file-input-sm"
        />
      </div>
      <textarea
        v-model="inputData"
        class="textarea h-64 w-full"
        :placeholder="
          mode === 'json-to-csv'
            ? 'Paste your JSON data here...'
            : 'Paste your CSV data here...'
        "
      ></textarea>
    </div>
  </div>
  <div
    class="rounded-box border-base-content/5 bg-base-100 overflow-x-auto border"
  >
    <p v-if="mode === 'json-to-csv' && parsedJson.error" class="text-error">
      {{ parsedJson.error }}
    </p>
    <table v-if="currentData.length > 0" class="table max-h-1/3">
      <thead>
        <tr>
          <th v-for="key in keys" :key="key">
            <div class="flex items-center gap-2">
              <span v-if="editingKey !== key">{{
                mode === "json-to-csv" ? editedHeaders[key] || key : key
              }}</span>
              <input
                v-if="editingKey === key && mode === 'json-to-csv'"
                v-model="editedHeaders[key]"
                @blur="stopEditing"
                @keyup.enter="stopEditing"
                class="input input-xs"
              />
              <button
                v-if="mode === 'json-to-csv'"
                @click="startEditing(key)"
                class="btn btn-xs btn-ghost"
              >
                <svg
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path
                    d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"
                  ></path>
                  <path
                    d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"
                  ></path>
                </svg>
              </button>
            </div>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="row in currentData" :key="JSON.stringify(row)">
          <td v-for="key in keys" :key="key">
            {{ row[key] }}
          </td>
        </tr>
      </tbody>
    </table>
    <template v-if="mode === 'csv-to-json' && currentData.length > 0">
      <fieldset class="fieldset">
        <legend class="fieldset-legend text-lg">JSON Output</legend>
        <textarea
          :value="JSON.stringify(currentData, null, 2)"
          class="textarea h-64 w-full"
          readonly
        ></textarea>
      </fieldset>
    </template>
  </div>
  <div class="flex flex-row gap-8" v-if="mode === 'json-to-csv'">
    <fieldset class="fieldset">
      <legend class="fieldset-legend">Filename</legend>
      <input v-model="filename" class="input w-full" />
    </fieldset>
    <fieldset class="fieldset">
      <legend class="fieldset-legend">Delimiter</legend>
      <select v-model="delimiter" class="select w-fit">
        <option value=",">Comma: ,</option>
        <option value="\t">TAB</option>
        <option value="|">Pipe: |</option>
      </select>
    </fieldset>
  </div>
  <div class="flex flex-row gap-8" v-else>
    <fieldset class="fieldset">
      <legend class="fieldset-legend">Filename</legend>
      <input v-model="filename" class="input w-full" />
    </fieldset>
  </div>
  <div class="flex justify-center">
    <button
      class="btn btn-primary"
      @click="parseAndDownload"
      :class="{ disabled: mode === 'json-to-csv' && Boolean(parsedJson.error) }"
      :disabled="mode === 'json-to-csv' && Boolean(parsedJson.error)"
    >
      Download
    </button>
  </div>
</template>
