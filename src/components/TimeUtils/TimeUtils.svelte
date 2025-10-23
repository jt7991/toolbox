<script lang="ts">
  import dayjs, { type ManipulateType } from "dayjs";
  import dayjsTimezone from "dayjs/plugin/timezone";
  import dayjsUTC from "dayjs/plugin/utc";
  import dayjsAdvancedFormat from "dayjs/plugin/advancedFormat";
  import { unique } from "radash";
  import TimezoneDate from "./TimezoneDate.svelte";
  dayjs.extend(dayjsUTC);
  dayjs.extend(dayjsTimezone);
  dayjs.extend(dayjsAdvancedFormat);

  let dateMs = $state(dayjs().valueOf());
  let timezone = $state(dayjs.tz.guess());
  let datetimeDate = $derived(
    dayjs.tz(dateMs, timezone).format("YYYY-MM-DDTHH:mm"),
  );
  const timezones = unique([
    dayjs.tz.guess(),
    "Etc/GMT+12",
    "Pacific/Pago_Pago",
    "Pacific/Honolulu",
    "America/Anchorage",
    "America/Los_Angeles",
    "America/Denver",
    "America/Chicago",
    "America/New_York",
    "America/Halifax",
    "America/Sao_Paulo",
    "Atlantic/South_Georgia",
    "Atlantic/Azores",
    "Europe/London",
    "Europe/Paris",
    "Europe/Athens",
    "Europe/Moscow",
    "Asia/Dubai",
    "Asia/Tashkent",
    "Asia/Almaty",
    "Asia/Bangkok",
    "Asia/Shanghai",
    "Asia/Tokyo",
    "Australia/Sydney",
    "Pacific/Guadalcanal",
    "Pacific/Auckland",
  ]);

  let selectedTimezones = $state(
    unique([
      "America/Los_Angeles",
      "America/Denver",
      "America/Chicago",
      "America/New_York",
      dayjs.tz.guess(),
    ]),
  );

  let addAmount = $state(1);
  let addUnit = $state<ManipulateType>("days");

  function addTime() {
    dateMs = dayjs(dateMs).add(addAmount, addUnit).valueOf();
  }

  function subtractTime() {
    dateMs = dayjs(dateMs).subtract(addAmount, addUnit).valueOf();
  }
</script>

<div class="card bg-base-200/50 shadow">
  <div class="card-body">
    <h2 class="card-title">Time Converter</h2>
    <p class="text-sm text-base-content/60 -mt-2 mb-2">
      All fields are synchronized. Change one to update the others.
    </p>
    <div
      class="grid grid-cols-1 lg:grid-cols-[1fr_auto_1.5fr] gap-4 items-center"
    >
      <label class="">
        <div class="label">
          <span class="label-text">Unix Milliseconds</span>
        </div>
        <input type="number" bind:value={dateMs} class="input w-full" />
      </label>

      <div class="divider lg:divider-horizontal"></div>

      <div class="flex sm:flex-row flex-col gap-2">
        <label class="w-full flex flex-col gap-1">
          <span class="label">Datetime</span>
          <input
            type="datetime-local"
            class="input w-full"
            bind:value={datetimeDate}
            oninput={(e) => {
              dateMs = dayjs.tz(e.currentTarget.value, timezone).valueOf();
            }}
          />
        </label>
        <label class="w-full gap-1 flex flex-col">
          <span class="label">Timezone</span>
          <select bind:value={timezone} class="select select-bordered">
            {#each timezones as tz}
              <option value={tz}>{tz}</option>
            {/each}
          </select>
        </label>
      </div>

      <div class="flex flex-col gap-2">
        <h3 class="card-title">Add/Subtract Time</h3>
        <div class="flex gap-2 items-center">
          <input type="number" bind:value={addAmount} class="input" />
          <select bind:value={addUnit} class="select">
            <option value="days">Days</option>
            <option value="weeks">Weeks</option>
            <option value="months">Months</option>
            <option value="years">Years</option>
            <option value="hours">Hours</option>
            <option value="minutes">Minutes</option>
          </select>
          <button class="btn btn-primary" onclick={addTime}>+</button>
          <button class="btn btn-secondary" onclick={subtractTime}>-</button>
        </div>
      </div>
      <div></div>
      <div>
        <div
          class="flex w-full justify-between align-middle text-center items-center"
        >
          <h3 class="text-xl text-center self-center card-title">
            Timezone Conversions
          </h3>
          <details class="dropdown dropdown-end">
            <summary class="btn m-1 bg-base-100">
              Choose Timezones

              <svg
                xmlns="http://www.w3.org/2000/svg"
                xmlns:xlink="http://www.w3.org/1999/xlink"
                version="1.1"
                id="Capa_1"
                width="7px"
                height="7px"
                viewBox="0 0 96.154 96.154"
                xml:space="preserve"
                class="fill-base-content"
              >
                <g>
                  <path
                    d="M0.561,20.971l45.951,57.605c0.76,0.951,2.367,0.951,3.127,0l45.956-57.609c0.547-0.689,0.709-1.716,0.414-2.61   c-0.061-0.187-0.129-0.33-0.186-0.437c-0.351-0.65-1.025-1.056-1.765-1.056H2.093c-0.736,0-1.414,0.405-1.762,1.056   c-0.059,0.109-0.127,0.253-0.184,0.426C-0.15,19.251,0.011,20.28,0.561,20.971z"
                  />
                </g>
              </svg>
            </summary>
            <div
              class="bg-base-100 dropdown-content h-96 overflow-auto flex flex-col pl-2 pt-2 pb-2 rounded-box"
            >
              {#each timezones as tz}
                <label class="label py-2 px-4 hover:bg-base-200 rounded-field">
                  <input
                    class="checkbox checkbox-sm"
                    type="checkbox"
                    aria-label={tz}
                    value={tz}
                    bind:group={selectedTimezones}
                  />
                  <span class="label text-base-content">{tz}</span>
                </label>
              {/each}
            </div>
          </details>
        </div>
        <div
          class="grid grid-cols-[auto_1fr] items-center gap-y-2 gap-x-2 text-sm"
        >
          {#each selectedTimezones as tz}
            <span class="font-mono">{tz}</span>
            <span class="font-mono">
              {dayjs.tz(dateMs, tz).format("MM/DD/YYYY hh:mm:ss A z")}
            </span>
          {/each}
        </div>
      </div>
    </div>
  </div>
</div>
