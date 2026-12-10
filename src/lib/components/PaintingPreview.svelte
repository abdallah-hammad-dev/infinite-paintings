<script lang="ts">
    import "cropperjs"
    import type CropperImage from '@cropper/element-image';
    import { onMount } from "svelte";

    let { width, height, selectionId }: { width: number, height: number, selectionId: string } = $props();

    let viewer: HTMLElement;

    // cropper-viewer 2.3.1 sizes its copy of the image in a callback that waits for the image to load,
    // with the zoom it had when it queued it. It queues one as soon as it's mounted, before the selection
    // exists, so where a data URL image loads asynchronously (Firefox) that stale size lands last and the
    // preview stays empty until the selection moves. Render once more after both images have loaded.
    onMount(() => {
        const internals = viewer as unknown as { $image?: CropperImage, $sourceImage?: CropperImage, $render(): void };
        const { $image: copy, $sourceImage: source } = internals;
        if (!copy || !source) return;
        Promise.all([source.$ready(), copy.$ready()])
            .then(() => setTimeout(() => {
                if (viewer.isConnected) internals.$render();
            }))
            .catch(() => {});
    });

    const previewDimensions = $derived.by(() => {
        const maxW = 288;
        const maxH = 380;
        const aspectRatio = width / height;

        let w = maxH * aspectRatio;
        let h = maxH;

        if (w > maxW) {
            w = maxW;
            h = maxW / aspectRatio;
        }

        return { width: Math.round(w), height: Math.round(h) };
    });
</script>

<div style="display: flex; justify-content: center; align-items: center; height: 380px;">
    <cropper-viewer
        bind:this={viewer}
        selection={"#" + selectionId}
        style="
            display: block;
            width: {previewDimensions.width}px;
            height: {previewDimensions.height}px;
            background-color: #f9fafb;
            border: 1px solid #e5e7eb;
            overflow: hidden;
        "
    ></cropper-viewer>
</div>
