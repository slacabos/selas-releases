# Processing quality

Choose **Control Panel → Audio** in the standalone instrument or the Audio Unit.

- **Live** is the default. It keeps the original rendering path and is the safer choice for dense live sets or small audio buffers.
- **Studio** spends more CPU to reduce aliasing. Try it on bright, high notes, wide bends, aggressive drive and samples played well above their root.

The standalone app remembers the choice on this Mac. Each hosted instrument stores it in AU state. Older projects open in Live. The setting is independent of the factory library, patch parameters, A/B and undo. A mode change during playback briefly fades down and back up over about 4 ms to avoid a click. For recording, choose the mode before playing.

## Processing

Studio uses cascaded polyphase half-band filters on selected paths. It keeps the host sample clock, envelopes, modulation intervals, note scheduling and delay lengths at their original rates.

| Path | Studio implementation |
|---|---|
| Warped wavetables | Four oscillator evaluations per sample. FM interpolates causal modulation taps and selects a more conservative mip level. Sync smooths discontinuities around master resets. |
| Voice and effect ring modulation | 2× multiplication. The effect also smooths square and saw carrier edges. |
| Distortion and non-ladder filter drive | 4× nonlinear processing. |
| Ladder | 2× drive and feedback cascade with recalculated coefficients. |
| Modelled delay and shimmer saturation | 2× soft clipping. |
| Sampler and grains | 32-tap Blackman-windowed sinc with interpolated phase and speed-dependent bandwidth. Stereo channels share weights. Playback respects the zone and forward loop boundaries. |

The sampler table is shared and built during engine construction. Signal histories belong to the voice or effect. Rendering uses fixed storage. The oversampling filters introduce frequency-dependent phase shifts, which can change the sound of parallel paths. This mode reduces aliasing but cannot eliminate it. Extreme transposition, hard transitions, discontinuous source material and nonlinear feedback can still produce artifacts. Intentional bit crushing remains unchanged.
