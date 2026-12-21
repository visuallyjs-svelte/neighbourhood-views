<script>
  let props = $props();
  let parts = $derived((props.formula || '').match(/([A-Z]+)|([0-9]+)|-/g) || []);
</script>

<div class="formula-value">
  {#each parts as c, i}{@const val = parseInt(c)}{#if isNaN(val)}<span data-c={c}>{c}</span>{:else}<sub>
        {c}
      </sub>{/if}{/each}
</div>
