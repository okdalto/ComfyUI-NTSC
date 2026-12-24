# ComfyUI-NTSC

ComfyUI nodes that apply an analog NTSC/VHS effect to images and video, with signal processing code from ntscqt.

[Original code](https://github.com/JargeZ/ntscqt)

The effect is a simulation of the composite signal, not an overlay: the picture is converted to YIQ, the color is modulated into the luma and decoded back, and noise, ringing, color bleed and VHS tape losses are added on the way. It runs on the CPU.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/okdalto/ComfyUI-NTSC.git
cd ComfyUI-NTSC
pip install -r requirements.txt
```

Restart ComfyUI. Run `pip` in the Python environment ComfyUI uses.

## Models

There are no models to download.

## Nodes

| Node | ID | Category | Input | Output |
|---|---|---|---|---|
| NTSC Image Processor | `NTSCImageProcessor` | image/utils | `image` (IMAGE, one or a batch) | IMAGE |
| NTSC Video Processor | `NTSCVideoProcessor` | video/utils | `video` (VIDEO) | VIDEO, with the original audio and frame rate |

The video node works with ComfyUI's own Load Video and Save Video nodes. The old IDs `ImageProcessor` and `VideoProcessor` still load in saved workflows, but they are marked deprecated because other packs could easily use the same names.

Both nodes have the same settings. The defaults already give the basic NTSC encode and decode.

| Input | Type | Default | Meaning |
|---|---|---|---|
| `_image_size` | INT, 128–2048 | 512 | Output height in pixels. The width follows the aspect ratio and is cut to a multiple of 4. |
| `_composite_preemphasis` | FLOAT, 0–10 | 0.0 | Boosts fine luma detail in the composite signal. |
| `_composite_in_chroma_lowpass` | BOOLEAN | off | Softens the color before encoding. |
| `_composite_out_chroma_lowpass` | BOOLEAN | off | Softens the color after decoding. |
| `_composite_out_chroma_lowpass_lite` | BOOLEAN | off | Lighter version of the filter above. Only used when that one is on. |
| `_color_bleed_horiz`, `_color_bleed_vert` | INT, 0–10 | 0 | Shifts the color right and down against the luma. |
| `_color_bleed_before` | BOOLEAN | off | Applies the bleed before the other steps instead of after them. |
| `_ringing` | FLOAT, 0–1 | 1.0 | 1 is off. Lower values cut high frequencies and leave echoes around edges. |
| `_freq_noise_size` | FLOAT, 0–2 | 0.0 | Noise in the frequencies that ringing cuts. Needs `_ringing` below 1 and `_enable_ringing2` off. |
| `_freq_noise_amplitude` | INT, 0–5 | 0 | Strength of that noise. |
| `_enable_ringing2` | BOOLEAN | off | Uses a stored ringing pattern instead. Needs `_ringing` below 1; the exact value is then ignored. |
| `_ringing_power` | INT, 0–10 | 0 | Strength of that pattern. |
| `_ringing_shift` | FLOAT, 0–3 | 0.0 | Spread of that pattern. |
| `_video_noise` | INT, 0–4200 | 0 | Luma noise. |
| `_video_chroma_noise` | INT, 0–16384 | 0 | Color noise. |
| `_video_chroma_phase_noise` | INT, 0–50 | 0 | Hue changes from line to line. |
| `_video_chroma_loss` | INT, 0–800 | 0 | Chance, out of 100000, that a line loses its color. |
| `_video_scanline_phase_shift` | INT, 0–270 | 0 | Subcarrier phase between lines. Only 90, 180 and 270 differ from 0. |
| `_video_scanline_phase_shift_offset` | INT, 0–3 | 0 | Offset for the phase above. |
| `_nocolor_subcarrier` | BOOLEAN | off | Leaves the color undecoded, so only its dot pattern shows. |
| `_output_ntsc` | BOOLEAN | off | Uses NTSC line counts instead of PAL. Affects head switching and the vertical chroma blend. |
| `_vhs_head_switching` | BOOLEAN | off | Bends the lines at the bottom of the frame. Needs an `_image_size` of at least 512 with `_output_ntsc` on, or 576 with it off. |
| `_head_switching_speed` | INT, 0–100 | 0 | Moves that bend from frame to frame. Video only. |
| `_black_line_cut` | BOOLEAN | off | Black strip along the right edge. |
| `_emulating_vhs` | BOOLEAN | off | Adds the VHS tape stage. The four settings below need it. |
| `_vhs_out_sharpen` | INT, 1–5 | 1 | Sharpening on playback. |
| `_vhs_edge_wave` | INT, 0–10 | 0 | Wavy vertical edges. |
| `_vhs_chroma_vert_blend` | BOOLEAN | off | Blends the color of neighboring lines. Also needs `_output_ntsc`. |
| `_vhs_svideo_out` | BOOLEAN | off | Skips the second composite encode after the tape. |

## Example workflows

There is no example file yet. Connect Load Image → NTSC Image Processor → Save Image, or Load Video → NTSC Video Processor → Save Video.

## Known issues

- Processing is slow. Lower `_image_size` for long videos.
- The random seed is fixed, so the same settings give the same noise, and every image of a batch gets the same pattern. The frequency noise and the head switching jitter are the exceptions and change every time.
- The top pixel row is left unprocessed.

## Credits and citation

The signal code has passed through several projects:

1. [composite-video-simulator](https://github.com/joncampbell123/composite-video-simulator) by joncampbell123, the original simulator.
2. [zhuker/ntsc](https://github.com/zhuker/ntsc), a Python rewrite of it.
3. [JargeZ/ntscqt](https://github.com/JargeZ/ntscqt), the desktop app this repository takes `ntsc.py` and `ringPattern.npy` from.

`ntsc_processing_node/app/ntsc.py` is modified; the changes are listed at the top of the file.

## License

| Part | License |
|---|---|
| Code in this repository | [Apache-2.0](LICENSE), as in ntscqt and zhuker/ntsc |

composite-video-simulator, which zhuker/ntsc says it is a rewrite of, is GPL-2.0. This repository does not settle whether GPL-2.0 terms carry over to the rewrite, so check this yourself if it matters for your use.

## More ComfyUI nodes

[PersonaLive](https://github.com/okdalto/ComfyUI-PersonaLive) · [FlashPortrait](https://github.com/okdalto/ComfyUI-FlashPortrait) · [WithAnyone](https://github.com/okdalto/ComfyUI-WithAnyone) · [VideoMaMa](https://github.com/okdalto/ComfyUI-VideoMaMa) · [Video-As-Prompt](https://github.com/okdalto/ComfyUI-Video-As-Prompt) · [Color-Matcher](https://github.com/okdalto/ComfyUI-Color-Matcher) · **NTSC**
