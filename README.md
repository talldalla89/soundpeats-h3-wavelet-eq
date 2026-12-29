# SOUNDPEATS H3: Wavelet EQ profiles

Five EQ profiles for the SOUNDPEATS H3, made for the **Rock&roll preset with ANC off**.

## Before you import

1. In the SOUNDPEATS or PeatsAudio app, select the **Rock (Rock&roll)** preset.
2. Turn **ANC off**. With ANC on, sub-bass rises by roughly 7 dB at 20 Hz.
3. Use only one of the two apps. PeatsAudio re-sends its own EQ after connecting.
4. Download a `.txt` file and import it in Wavelet. Start with **2 Mild Neutral**.

All five are matched for loudness by calculation.

## Why not "Classic"?

There are two different curves called "Classic" for the H3. The newer one is identical to
"Electronic": about 6 dB more at 5 kHz and about 6.5 dB less at 2.5–3 kHz than the older one.

**Quick check:** if Classic and Electronic sound the same to you, you have the newer one.
Whether the app, the server or the firmware decides which one you get is not fully confirmed.

## Profiles

Parametric version (RBJ filters, 48 kHz):

| Profile | Filters: type, Hz, dB, Q |
|---|---|
| 1 Relaxed | PK 52 −5.5 0.7 · PK 175 +3 1.2 · PK 2350 −8 0.95 |
| 2 Mild Neutral | PK 52 −5.5 0.7 · PK 175 +3 1.2 · PK 2200 −5 1.0 |
| 3 Open Neutral | same as 2, plus PK 5200 +3.5 1.8 |
| 4 Light Fun | PK 60 −2.5 0.7 · PK 175 +3 1.2 · PK 2200 −5 1.0 |
| 5 Harman IE 2019 (approx.) | LS 34 +6.5 0.707 · PK 160 +4 1.4 · PK 1650 −2.8 1.2 · PK 5200 +8.5 1.5 · PK 8000 −3 2.5 |

For parametric use, set a negative preamp at least as large as the highest total boost.

## Limitations

- Calculated from other people's measurements. The result with EQ has not been measured.
- Seven measurements form the base. Only ReganCipher's states ANC off explicitly; the other six
  were identified by the shape of their bass.
- Nothing narrow was corrected above about 8 kHz, where such measurements are unreliable.
- Bass depends on your tips and seal. Trust your ears.
- Made with the help of AI tools (Claude, GPT, Gemini).

## Credits

Measurements from squig.link: ReganCipher, Vortex Reviews, Practiphile, Bedrock Reviews, avishai,
Fernanda Gunsan, Hi End Portable. Cross-checks: Earphones Archive, ToneDeafMonk and others.
Preset data: [PairFree](https://github.com/Omega-Destroyer/PairFree).

These people did not review or endorse the profiles. Not affiliated with SOUNDPEATS.

## License

[CC0 1.0](LICENSE): use, change and share these profiles freely, no attribution needed.
This covers the profiles and this README, not the source measurements, which belong to their authors.
