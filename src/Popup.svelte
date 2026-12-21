<script>
  import BaseNode from './BaseNode.svelte';
  import FormulaNode from './FormulaNode.svelte';
  import renderOptions from './render-options';
  import { SurfaceComponent } from '@visuallyjs/browser-ui-svelte';
  let props = $props();
  let popupRenderOptions = $derived.by(() => ({
    ...renderOptions,
    layout: props.layout || renderOptions.layout,
    autoFit: true,
    pan: {
      enabled: false,
    },
    zoom: {
      enabled: false,
    },
  }));
  let popupView = $derived.by(() => ({
    nodeTypes: {
      base: {
        component: BaseNode,
        events: {
          tap: (p) => props.onNodeTap(p.obj),
        },
      },
      formula: {
        component: FormulaNode,
        events: {
          tap: (p) => props.onNodeTap(p.obj),
        },
      },
    },
  }));
</script>

<div id={props.id} class="popup" data-hidden={props.hidden}>
  <div class="title" onclick={props.onToggle}>
    {props.title}
    <div class="toggle-btn">
      {#if props.hidden}{'+'}{:else}{'_'}{/if}
    </div>
  </div>
  {#if !props.hidden}<div class="content">
      <SurfaceComponent
        data={props.data}
        options={{
          ...popupRenderOptions,
          vertices: {
            ...popupRenderOptions.vertices,
            ...popupView,
          },
        }}
      ></SurfaceComponent>
    </div>{/if}
</div>
