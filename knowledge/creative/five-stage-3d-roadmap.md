# Five-stage AI-assisted 3D workflow

- Category: 3D, animation & media production
- Source: [@kenonews](https://x.com/kenonews) (kenonews)
- Captured: 2026-11-30
- Source provenance: X profile link only; exact post permalink was not captured.
- Content: original explanatory notes and paraphrase of the captured post; not a verbatim transcript.

## Main idea

The post lays out a coherent pipeline: learn and model in Blender, generate initial meshes locally, apply textures, rig characters and publish the interactive model on a web page.

## Practical application

Prototype one simple object end to end: generate an editable mesh using Kiln or Modly; apply materials with Dream Textures; if it is a character, test UniRig; export GLB and preview in model-viewer. Check mesh topology, scale, materials and animation independently after each stage.

## Verification and caveats

GPU/model requirements vary. Modly license metadata requires review; do not assume all tools or generated assets have the same commercial permissions.

## Resources and fork status

| Upstream | Personal fork | Status at capture |
|---|---|---|
| [elithril/blender-kiln](https://github.com/elithril/blender-kiln) | [blender-kiln](https://github.com/benyamin-persia/blender-kiln) | new verified |
| [lightningpixel/modly](https://github.com/lightningpixel/modly) | [modly](https://github.com/benyamin-persia/modly) | existing verified |
| [carson-katri/dream-textures](https://github.com/carson-katri/dream-textures) | [dream-textures](https://github.com/benyamin-persia/dream-textures) | new verified |
| [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) | [UniRig](https://github.com/benyamin-persia/UniRig) | new verified |
| [google/model-viewer](https://github.com/google/model-viewer) | [model-viewer](https://github.com/benyamin-persia/model-viewer) | new verified |

## Related catalog

- [November 30 batch and verification history](../../ai-feed-2026-11-30/README.md)
