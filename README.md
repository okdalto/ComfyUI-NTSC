# comfy_ntsc_node

ComfyUI nodes that apply an analog NTSC/VHS effect to images and video, with signal processing code from [ntscqt](https://github.com/JargeZ/ntscqt).

The effect is a simulation of the composite signal, not an overlay: the picture is converted to YIQ, the colour is modulated into the luma and decoded back, and noise, ringing, colour bleed and VHS tape losses are added on the way. It runs on the CPU.

## Installation

1. Clone this repository into `ComfyUI/custom_nodes`. The folder name does not matter.

   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/okdalto/comfy_ntsc_node
   ```

2. Install the dependencies in the Python environment ComfyUI uses.

   ```bash
   pip install -r comfy_ntsc_node/requirements.txt
   ```

3. Restart ComfyUI.

There are no models to download. The pack is not in the ComfyUI-Manager list.

## Nodes

| Node | ID | Category | Input | Output |
|---|---|---|---|---|
| NTSC Image Processor | `NTSCImageProcessor` | image/utils | `image` (IMAGE, one or a batch) | IMAGE |
| NTSC Video Processor | `NTSCVideoProcessor` | video/utils | `video` (VIDEO) | VIDEO, with the original audio and frame rate |

The video node works with ComfyUI's own Load Video and Save Video nodes. The old IDs `ImageProcessor` and `VideoProcessor` still load in saved workflows, but they are marked deprecated because other packs could easily use the same names.

Both nodes have the same settings. The defaults already give the basic NTSC encode and decode.

| Input | Range (default) | What it does |
|---|---|---|
| `_image_size` | 128–2048 (512) | Output height in pixels. The width follows the aspect ratio and is cut to a multiple of 4. |
| `_composite_preemphasis` | 0–10 (0) | Boosts fine luma detail in the composite signal. |
| `_composite_in_chroma_lowpass` | off | Softens the colour before encoding. |
| `_composite_out_chroma_lowpass` | off | Softens the colour after decoding. |
| `_composite_out_chroma_lowpass_lite` | off | Lighter version of the filter above. Only used when that one is on. |
| `_color_bleed_horiz`, `_color_bleed_vert` | 0–10 (0) | Shifts the colour right and down against the luma. |
| `_color_bleed_before` | off | Applies the bleed before the other steps instead of after them. |
| `_ringing` | 0–1 (1) | 1 is off. Lower values cut high frequencies and leave echoes around edges. |
| `_freq_noise_size`, `_freq_noise_amplitude` | 0–2 (0), 0–5 (0) | Noise in the frequencies that ringing cuts. Needs `_ringing` below 1 and `_enable_ringing2` off. |
| `_enable_ringing2` | off | Uses a stored ringing pattern instead. Needs `_ringing` below 1; the exact value is then ignored. |
| `_ringing_power`, `_ringing_shift` | 0–10 (0), 0–3 (0) | Strength and spread of that pattern. |
| `_video_noise` | 0–4200 (0) | Luma noise. |
| `_video_chroma_noise` | 0–16384 (0) | Colour noise. |
| `_video_chroma_phase_noise` | 0–50 (0) | Hue changes from line to line. |
| `_video_chroma_loss` | 0–800 (0) | Chance, out of 100000, that a line loses its colour. |
| `_video_scanline_phase_shift` | 0–270 (0) | Subcarrier phase between lines. Only 90, 180 and 270 differ from 0. |
| `_video_scanline_phase_shift_offset` | 0–3 (0) | Offset for the phase above. |
| `_nocolor_subcarrier` | off | Leaves the colour undecoded, so only its dot pattern shows. |
| `_output_ntsc` | off | Uses NTSC line counts instead of PAL. Affects head switching and the vertical chroma blend. |
| `_vhs_head_switching` | off | Bends the lines at the bottom of the frame. Needs an `_image_size` of at least 512 with `_output_ntsc` on, or 576 with it off. |
| `_head_switching_speed` | 0–100 (0) | Moves that bend from frame to frame. Video only. |
| `_black_line_cut` | off | Black strip along the right edge. |
| `_emulating_vhs` | off | Adds the VHS tape stage. The four settings below need it. |
| `_vhs_out_sharpen` | 1–5 (1) | Sharpening on playback. |
| `_vhs_edge_wave` | 0–10 (0) | Wavy vertical edges. |
| `_vhs_chroma_vert_blend` | off | Blends the colour of neighbouring lines. Also needs `_output_ntsc`. |
| `_vhs_svideo_out` | off | Skips the second composite encode after the tape. |

## Known limits

- Processing is slow. Lower `_image_size` for long videos.
- The random seed is fixed, so the same settings give the same noise (only the head switching jitter varies). Every image of a batch gets the same noise pattern.
- The video output is one frame behind the input: the first frame appears twice and the last one is missing. The audio is not shifted.
- The top pixel row is left unprocessed.

## Credits

The signal code has passed through several projects:

1. [composite-video-simulator](https://github.com/joncampbell123/composite-video-simulator) by joncampbell123, the original simulator.
2. [zhuker/ntsc](https://github.com/zhuker/ntsc), a Python rewrite of it.
3. [JargeZ/ntscqt](https://github.com/JargeZ/ntscqt), the desktop app this repository takes `ntsc.py` and `ringPattern.npy` from.

`ntsc_processing_node/app/ntsc.py` is modified; the changes are listed at the top of the file.

## License

Apache-2.0, see [LICENSE](LICENSE). This is the licence of ntscqt and zhuker/ntsc. composite-video-simulator, which zhuker/ntsc says it is a rewrite of, is GPL-2.0. This repository does not settle whether GPL-2.0 terms carry over to the rewrite, so check this yourself if it matters for your use.

## More ComfyUI nodes

[PersonaLive](https://github.com/okdalto/ComfyUI-PersonaLive) · [FlashPortrait](https://github.com/okdalto/ComfyUI-FlashPortrait) · [WithAnyone](https://github.com/okdalto/ComfyUI-WithAnyone) · [VideoMaMa](https://github.com/okdalto/ComfyUI-VideoMaMa) · [Video-As-Prompt](https://github.com/okdalto/ComfyUI-Video-As-Prompt) · [Color-Matcher](https://github.com/okdalto/ComfyUI-Color-Matcher) · **NTSC**
