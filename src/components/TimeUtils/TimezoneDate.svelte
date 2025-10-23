<script lang="ts">
  import dayjs from "dayjs";

  let { timezone, dateMs }: { timezone: string; dateMs: number } = $props();
</script>

<span class="font-mono">{timezone}</span>
<span class="font-mono">
  {dayjs.tz(dateMs, timezone).format("MM/DD/YYYY hh:mm:ss A")}
</span>
