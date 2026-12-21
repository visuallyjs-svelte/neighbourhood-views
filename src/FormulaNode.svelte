<script>
  import Formula from './Formula.svelte';
  let props = $props();
</script>

<div class="formula">
  <div class="title">{props.data.label}</div>
  <Formula formula={props.data.formula}></Formula>
</div>
