# Capri Head Pet

An unofficial animated head-only pet inspired by Capri from *Cyberpunk: Edgerunners 2*. The sprite features pink hair, cybernetic eyes, and a glitch effect while moving.

![Capri running to the right](previews/running-right.gif)
![Capri looking in different directions](previews/look-loop.gif)

## Download and use

Download [capri-head.png](assets/capri-head.png) and use it in a project that supports the ChatGPT Pets v2 sprite-sheet format. The image has a transparent background and contains nine animation states and 16 gaze directions.

| Sprite sheet | Value |
| --- | --- |
| Image size | 1536 × 2288 px |
| Grid | 8 columns × 11 rows |
| Frame size | 192 × 208 px |
| Format | PNG with transparency |

This repository contains artwork and previews, not a standalone application or an installer. It does not include a `pet.json` manifest or a verified installation for Codex Desktop.

## Previews

- [All animation states](previews/all-states.gif) · [MP4 version](previews/all-states.mp4)
- [Idle](previews/idle.gif) · [Jumping](previews/jumping.gif) · [Waving](previews/waving.gif)
- [Running left](previews/running-left.gif) · [Running right](previews/running-right.gif)
- [Gaze directions](previews/look-loop.gif)
- [All preview files](previews/)

## Quality checks

The original ChatGPT Pets technical check reported `valid: true`. An independent review confirmed the four cardinal gaze directions. Some intermediate vertical directions were ambiguous and require review; see the [review results](qa/blind-validated.json) and [direction grid](qa/direction-grid.png). The original technical validation report is not included in this repository.

## Attribution

This fan artwork was generated with OpenAI tools using character reference material. It is an unofficial project and is not affiliated with the owners of the character or series. *Cyberpunk: Edgerunners* and related rights belong to their respective owners; this repository does not grant rights to those properties.
