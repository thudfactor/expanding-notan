<script lang="ts">
  import { onMount } from 'svelte';
  import CommitBar from './CommitBar.svelte';
  import { createNotanCanvas, type NotanCanvas } from '../paper/paperSetup';
  import { ARTBOARD_SIZE, squareRect } from '../geometry/artboard';
  import { getFitter, fitPreservingTopology } from '../geometry/fit';
  import { intersectsArtboard, mirrorPoints, polygonArea } from '../geometry/math';
  import {
    DEFAULT_CLOSURE_PX,
    closeRegion,
    closureOptionsFromScale,
    strokeCrossesItself,
    type RegionCandidate,
  } from '../geometry/tracing';
  import { DEFAULT_FIT_OPTIONS, type CutOp, type Edge, type FitOptions, type Pt } from '../geometry/types';
  import { addCut, getOps, getSeamVisible } from '../state/project.svelte';

  const STRATEGY = 'spline';

  // Artboard units per CSS pixel, so grab radii can be expressed in pixels.
  function unitsPerPx(): number {
    const zoom = notan?.view.zoom ?? 1;
    return zoom > 0 ? 1 / zoom : 1;
  }

  let host: HTMLDivElement | undefined;
  let canvas: HTMLCanvasElement | undefined;
  // `$state.raw` keeps Paper.js objects uninstrumented by Svelte's proxy.
  let notan = $state.raw<NotanCanvas | undefined>(undefined);
  let hint = $state('');
  let pending = $state<
    {
      candidates: RegionCandidate[];
      selected: number;
      snapPoints: Pt[];
      rawPoints: Pt[];
      fitOptions: FitOptions;
    } | undefined
  >(undefined);

  const EDGES = ['left', 'right', 'top', 'bottom'] as const;

  // Axes whose reflection would place the cut entirely off the artboard.
  const disabledEdges = $derived.by((): Edge[] => {
    const current = pending;
    if (!current) return [];
    const square = squareRect();
    const region = current.candidates[current.selected].region;
    return EDGES.filter(
      (edge) => !intersectsArtboard(mirrorPoints(region, edge, square), ARTBOARD_SIZE),
    );
  });

  let drawing = false;
  let capture: Pt[] = [];

  function toArtboard(event: PointerEvent): Pt | undefined {
    if (!notan || !canvas) return undefined;
    const bounds = canvas.getBoundingClientRect();
    const viewPoint = new notan.scope.Point(
      event.clientX - bounds.left,
      event.clientY - bounds.top,
    );
    const point = notan.view.viewToProject(viewPoint);
    return { x: point.x, y: point.y };
  }

  function onPointerDown(event: PointerEvent): void {
    if (!notan || event.button !== 0) return;
    const point = toArtboard(event);
    if (!point) return;

    drawing = true;
    capture = [point];
    hint = '';
    pending = undefined;
    try {
      canvas?.setPointerCapture(event.pointerId);
    } catch {
      /* synthetic or already-released pointer; drawing still works */
    }
    notan.clearPreview();
    notan.setLiveStroke(capture);
  }

  function onPointerMove(event: PointerEvent): void {
    if (!drawing || !notan) return;
    const point = toArtboard(event);
    if (!point) return;

    const last = capture[capture.length - 1];
    if (Math.hypot(point.x - last.x, point.y - last.y) >= DEFAULT_FIT_OPTIONS.minDistance) {
      capture.push(point);
      notan.setLiveStroke(capture);
    }
    // Magnet indicator: show when the pointer is near the silhouette boundary.
    notan.updateDrawSnap(point, DEFAULT_CLOSURE_PX.snapRadiusPx * unitsPerPx());
  }

  function onPointerUp(event: PointerEvent): void {
    if (!drawing || !notan) return;
    drawing = false;
    try {
      canvas?.releasePointerCapture(event.pointerId);
    } catch {
      /* pointer capture may not have been established */
    }

    const silhouette = notan.getSilhouette();
    if (!silhouette) return;

    const options = closureOptionsFromScale(unitsPerPx());
    const crosses = (points: readonly Pt[]): boolean => strokeCrossesItself(points, options);
    const fitted = fitPreservingTopology(
      capture,
      getFitter(STRATEGY),
      DEFAULT_FIT_OPTIONS,
      crosses,
    );

    if (crosses(fitted.points)) {
      hint = 'A cut cannot cross itself.';
      notan.clearPreview();
      return;
    }

    const result = closeRegion(notan.scope, fitted.points, silhouette, options);

    if (!result) {
      hint = 'A cut must close on itself or start and end on an edge.';
      notan.clearPreview();
      return;
    }

    const candidates: RegionCandidate[] =
      result.kind === 'self'
        ? [{ region: result.region, area: polygonArea(result.region) }]
        : result.candidates;

    pending = {
      candidates,
      selected: 0,
      snapPoints: result.snapPoints,
      rawPoints: capture.slice(),
      fitOptions: fitted.options,
    };
    notan.showPreviewRegion(candidates[0].region, result.snapPoints);
  }

  function selectPiece(index: number): void {
    if (!pending || !notan) return;
    if (index < 0 || index >= pending.candidates.length) return;
    pending = { ...pending, selected: index };
    notan.showPreviewRegion(pending.candidates[index].region, pending.snapPoints);
  }

  function commit(reflect: Edge | null): void {
    if (!pending || !notan) return;

    const op: CutOp = {
      id: crypto.randomUUID(),
      rawPoints: pending.rawPoints,
      region: pending.candidates[pending.selected].region,
      fit: { strategy: STRATEGY, options: pending.fitOptions },
      reflect,
    };

    pending = undefined;
    hint = '';
    notan.clearPreview();
    addCut(op);
  }

  function onHover(edge: Edge | null): void {
    if (!notan || !pending) return;
    if (!edge) {
      notan.setHover(null, null);
      return;
    }
    const mirrored = mirrorPoints(pending.candidates[pending.selected].region, edge, squareRect());
    notan.setHover(edge, mirrored);
  }

  function cancel(): void {
    pending = undefined;
    hint = '';
    notan?.clearPreview();
  }

  function onKeydown(event: KeyboardEvent): void {
    if (event.key === 'Escape' && pending) cancel();
  }

  onMount(() => {
    if (!canvas || !host) return;

    const hostEl = host;
    const canvasEl = canvas;
    const instance = createNotanCanvas(canvasEl);
    notan = instance;

    const resize = () => {
      instance.resize(hostEl.clientWidth, hostEl.clientHeight);
    };
    resize();

    const observer = new ResizeObserver(resize);
    observer.observe(hostEl);

    // Signal readiness for screenshot/automation tooling after the first paint.
    requestAnimationFrame(() => {
      document.body.dataset.notanReady = 'true';
    });

    return () => {
      observer.disconnect();
      instance.destroy();
      notan = undefined;
      delete document.body.dataset.notanReady;
    };
  });

  // Rebuild the scene whenever the operation log or seam visibility changes.
  $effect(() => {
    notan?.setScene(getOps(), getSeamVisible());
  });
</script>

<svelte:window onkeydown={onKeydown} />

<div class="canvas-host" bind:this={host}>
  <canvas
    bind:this={canvas}
    aria-label="Notan drawing area"
    onpointerdown={onPointerDown}
    onpointermove={onPointerMove}
    onpointerup={onPointerUp}
    onpointercancel={onPointerUp}
  ></canvas>

  {#if pending}
    <CommitBar
      onreflect={(edge) => commit(edge)}
      onholeonly={() => commit(null)}
      oncancel={cancel}
      onhover={onHover}
      disabledEdges={disabledEdges}
      pieceCount={pending.candidates.length}
      selectedPiece={pending.selected}
      onselectpiece={selectPiece}
    />
  {:else if hint}
    <p class="hint" role="status">{hint}</p>
  {/if}
</div>

<style>
  .canvas-host {
    position: absolute;
    inset: 0;
  }

  canvas {
    display: block;
    width: 100%;
    height: 100%;
    touch-action: none;
    cursor: crosshair;
  }

  .hint {
    position: absolute;
    bottom: 1rem;
    left: 50%;
    margin: 0;
    padding: 0.5rem 0.75rem;
    transform: translateX(-50%);
    border-radius: var(--thud-radius-sm);
    background: rgba(17, 17, 17, 0.85);
    color: #fff;
    font-size: 0.875rem;
  }
</style>
