# Bilateral Wave Synthesizer

A browser synthesizer that glues smooth irrational partials (the real side, ℝ) to a p-adic counter (ℤₚ), with nine ways to join the two.

[![Frame from the demo video](demo/poster.jpg)](demo/bilateral-wave-synthesizer-demo.mp4)

**[Demo video](demo/bilateral-wave-synthesizer-demo.mp4)** (1:36, 720p, with sound). If GitHub doesn't play it, choose "View raw" to download it.

The track builds up from drums to bass, chords and lead, then adds an arpeggio and bells. Every sound comes from the synth's engine. Some drum settings go beyond the page's sliders, and the mix adds filtering, saturation, echo and ducking.

## Run it

Download `index.html` and open it in a current browser. There is nothing to install or build. Pick a patch to start the sound, and play notes with the keys A to K.

## The nine gluings

| Gluing | Idea |
|---|---|
| Superposition | ψ∞ + γψₚ |
| Amplitude | ψ∞ · (1 + γψₚ) |
| Phase kick | the p-adic side pushes the phase of each partial |
| Carry feedback | an overflow in the mix adds one carry to the counter |
| **Solenoid character** | each αᵏ is rounded to a/pᵏ, then real and p-adic characters are multiplied |
| **Periodization** | Σₘ f∞(x − m) · fₚ(n − m) |
| Level pairing | partial k meets only digit level k |
| Product formula | when \|n\|ₚ shrinks by p⁻ᵛ, pitch rises by pᵛ (octave-folded by default) |
| Digit mirror | the Monna map reflects the digits of n across the radix point |

The two in bold are true functions on the solenoid (ℝ × ℤₚ)/ℤ when γ ≥ 1: they don't change under (x, n) → (x + 1, n + 1). The page measures this live as the **seam defect**, where 0 means glued.
