<script>
  import { SurfaceComponent, SurfaceProvider } from '@visuallyjs/browser-ui-svelte';
  import { HierarchyLayout } from '@visuallyjs/browser-ui';
  import { parse } from './data-adapter';
  import rawData from './assets/dataset';
  import BaseNode from './BaseNode.svelte';
  import FormulaNode from './FormulaNode.svelte';
  import './neighbourhood-views.css';
  import renderOptions from './render-options';
  import Popup from './Popup.svelte';
  const initialData = parse(rawData);
  let focusNodeId = $state.raw(initialData.nodes[0].id);
  let diagramRef = $state.raw(null);
  // Mounted layouts retain their options when the popup data changes.
  let layoutRoot = $state.raw(initialData.nodes[0].id);
  let popupVisibility = $state.raw({
    successors: false,
    predecessors: false,
    neighbours: false,
    siblings: false,
  });
  const togglePopup = (id) => {
    popupVisibility = {
      ...popupVisibility,
      [id]: !popupVisibility[id],
    };
  };
  const setAllPopups = (hidden) => {
    popupVisibility = {
      successors: hidden,
      predecessors: hidden,
      neighbours: hidden,
      siblings: hidden,
    };
  };
  const handleNodeTap = (node) => {
    layoutRoot = node.id;
    focusNodeId = node.id;
    const diagram = diagramRef?.getSurface();
    if (diagram) {
      diagram.centerOn(node.id);
      diagram.model.setSelection(node.id);
    }
  };
  let mainView = $derived.by(() => ({
    nodeTypes: {
      base: {
        component: BaseNode,
        events: {
          tap: (p) => {
            handleNodeTap(p.obj);
          },
        },
      },
      formula: {
        component: FormulaNode,
        events: {
          tap: (p) => {
            handleNodeTap(p.obj);
          },
        },
      },
    },
  }));

  // Successors: Focus node + all children (and edges between them)
  let successorsData = $derived.by(() => {
    if (!focusNodeId)
      return {
        nodes: [],
        edges: [],
      };
    const focusNode = initialData.nodes.find((n) => n.id === focusNodeId);
    const nodes = [focusNode];
    const edges = [];
    const stack = [focusNodeId];
    const visited = new Set([focusNodeId]);
    while (stack.length > 0) {
      const currId = stack.pop();
      const childEdges = initialData.edges.filter((e) => e.source === currId);
      childEdges.forEach((e) => {
        edges.push(e);
        if (!visited.has(e.target)) {
          visited.add(e.target);
          const targetNode = initialData.nodes.find((n) => n.id === e.target);
          if (targetNode) {
            nodes.push(targetNode);
            stack.push(e.target);
          }
        }
      });
    }
    return {
      nodes,
      edges,
    };
  });

  // Predecessors: Focus node + parent (and edge between them)

  // Predecessors: Focus node + parent (and edge between them)
  let predecessorsData = $derived.by(() => {
    if (!focusNodeId)
      return {
        nodes: [],
        edges: [],
      };
    const focusNode = initialData.nodes.find((n) => n.id === focusNodeId);
    const nodes = [focusNode];
    const edges = initialData.edges.filter((e) => e.target === focusNodeId);
    edges.forEach((e) => {
      const sourceNode = initialData.nodes.find((n) => n.id === e.source);
      if (sourceNode) nodes.push(sourceNode);
    });
    return {
      nodes,
      edges,
    };
  });

  // Siblings: Focus node + parent + all siblings

  // Siblings: Focus node + parent + all siblings
  let siblingsData = $derived.by(() => {
    if (!focusNodeId)
      return {
        nodes: [],
        edges: [],
      };
    const focusNode = initialData.nodes.find((n) => n.id === focusNodeId);
    const parentEdge = initialData.edges.find((e) => e.target === focusNodeId);
    if (!parentEdge)
      return {
        nodes: [focusNode],
        edges: [],
      };
    const parentNode = initialData.nodes.find((n) => n.id === parentEdge.source);
    const siblingEdges = initialData.edges.filter((e) => e.source === parentEdge.source);
    const nodes = [parentNode];
    const edges = [];
    siblingEdges.forEach((e) => {
      edges.push(e);
      const targetNode = initialData.nodes.find((n) => n.id === e.target);
      if (targetNode) nodes.push(targetNode);
    });
    return {
      nodes,
      edges,
    };
  });

  // Neighbours: Focus node + all immediate neighbours (parents and children)

  // Neighbours: Focus node + all immediate neighbours (parents and children)
  let neighboursData = $derived.by(() => {
    if (!focusNodeId)
      return {
        nodes: [],
        edges: [],
      };
    const focusNode = initialData.nodes.find((n) => n.id === focusNodeId);
    const nodes = [focusNode];
    const edges = initialData.edges.filter((e) => e.source === focusNodeId || e.target === focusNodeId);
    edges.forEach((e) => {
      const otherId = e.source === focusNodeId ? e.target : e.source;
      const otherNode = initialData.nodes.find((n) => n.id === otherId);
      if (otherNode) nodes.push(otherNode);
    });
    return {
      nodes,
      edges,
    };
  });
  let successorsLayout = $derived.by(() => ({
    type: HierarchyLayout.type,
    options: {
      getRootNode: () => layoutRoot,
    },
  }));
  let predecessorsLayout = $derived.by(() => ({
    type: HierarchyLayout.type,
    options: {
      invert: true,
      getRootNode: () => layoutRoot,
    },
  }));
</script>

<SurfaceProvider>
  <div class="vjs-nv-main">
    <div class="vjs-nv-taskbar">
      <div class="vjs-nv-taskbar-links">
        <button class={!popupVisibility.successors ? 'active' : ''} onclick={() => togglePopup('successors')}>
          Successors
        </button>
        <button
          class={!popupVisibility.predecessors ? 'active' : ''}
          onclick={() => togglePopup('predecessors')}
        >
          Predecessors
        </button>
        <button class={!popupVisibility.neighbours ? 'active' : ''} onclick={() => togglePopup('neighbours')}>
          Neighbours
        </button>
        <button class={!popupVisibility.siblings ? 'active' : ''} onclick={() => togglePopup('siblings')}>
          Siblings
        </button>
      </div>
      <div class="vjs-nv-taskbar-actions">
        <button onclick={() => setAllPopups(false)}>Show All</button>
        <button onclick={() => setAllPopups(true)}>Hide All</button>
      </div>
    </div>
    <SurfaceComponent
      bind:this={diagramRef}
      data={initialData}
      options={{
        ...renderOptions,
        vertices: {
          ...renderOptions.vertices,
          ...mainView,
        },
      }}
    ></SurfaceComponent><Popup
      id="successors"
      title="Successors"
      data={successorsData}
      layout={successorsLayout}
      onNodeTap={handleNodeTap}
      hidden={popupVisibility.successors}
      onToggle={() => togglePopup('successors')}
    ></Popup><Popup
      id="predecessors"
      title="Predecessors"
      data={predecessorsData}
      layout={predecessorsLayout}
      onNodeTap={handleNodeTap}
      hidden={popupVisibility.predecessors}
      onToggle={() => togglePopup('predecessors')}
    ></Popup><Popup
      id="neighbours"
      title="Neighbours"
      data={neighboursData}
      onNodeTap={handleNodeTap}
      hidden={popupVisibility.neighbours}
      onToggle={() => togglePopup('neighbours')}
    ></Popup><Popup
      id="siblings"
      title="Siblings"
      data={siblingsData}
      onNodeTap={handleNodeTap}
      hidden={popupVisibility.siblings}
      onToggle={() => togglePopup('siblings')}
    ></Popup>
  </div>
</SurfaceProvider>
