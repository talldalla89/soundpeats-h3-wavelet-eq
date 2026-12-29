# SOUNDPEATS H3: Wavelet EQ profiles

Five EQ profiles for the SOUNDPEATS H3, made for the **Rock&roll preset with ANC off**.

![Two H3 "Classic" preset curves compared, and the EQ curves of the five Wavelet profiles](h3-eq-overview.png)

## Before you import

1. In the SOUNDPEATS or PeatsAudio app, select the **Rock (Rock&roll)** preset.
2. Turn **ANC off**. With ANC on, sub-bass rises by roughly 7 dB at 20 Hz.
3. Use only one of the two apps. PeatsAudio re-sends its own EQ after connecting.
4. Download a `.txt` file and import it in Wavelet. Start with **2 Mild Neutral**.

All five are matched for loudness by calculation.

## Why not "Classic"? Two different curves share that name

The app presets are not stored in the app itself. According to the PairFree project's documentation,
SOUNDPEATS' apps download the curves from the manufacturer's server and send ten EQ bands to the
earbuds. For the H3, PairFree has recorded two different "Classic" curves:

| Band | Older "Classic" (gain, Q) | Newer "Classic" (gain, Q) |
|---|---|---|
| 50 Hz | +3.5 dB, 0.5 | +5 dB, 0.5 |
| 160 Hz | −6 dB, 1.6 | −5 dB, 1.6 |
| 350 Hz | −2.6 dB, 0.7 | −0.5 dB, 0.7 |
| 800 Hz | +3.7 dB, 1.0 | +0.5 dB, 1.0 |
| 1.6 kHz | +5.5 dB, 1.0 | +4 dB, 1.0 |
| **2.8 kHz** | **+6.5 dB, 1.5** | **−3 dB, 2.8** |
| **4.6 / 5 kHz** | **−2.5 dB, 1.8** (4.6 kHz) | **+4 dB, 2.0** (5 kHz) |
| 8 kHz | −3.5 dB, 6.0 | −5 dB, 6.0 |
| 12 kHz | +1.2 dB, 1.5 | +2.5 dB, 1.0 |
| 17 kHz | −0.2 dB, 1.5 | −1 dB, 1.0 |

- **Older:** captured from the PeatsAudio app.
- **Newer:** from SOUNDPEATS' preset data recorded in November 2026. It is identical to "Electronic".

Overall, the newer curve has about 6 dB more at 5 kHz and about 6.5 dB less at 2.5–3 kHz (relative to
the midrange). In plain words: vocals step back and sharpness steps forward.

**Measurements show both.** Vortex Reviews and Hi End Portable match the older curve. ToneDeafMonk and
Earphones Archive match the newer one, and their preset names follow the SOUNDPEATS app's naming.
The newer curve was therefore already in use by November 2025.

**How sure is this?**

- Two different "Classic" curves exist: confirmed by both the preset data and the measurements.
- The app or server decides which one you get: likely.
- Firmware plays no role: not confirmed. Nobody has tested both curves on the same pair.

**Check yours by ear** (Wavelet and ANC off, same song, same volume):

1. Switch between Classic and Electronic. If they sound the same, you have the newer curve.
2. Switch to Rock&roll. If vocals come closer and "s" sounds get softer, that confirms it.

**Why Rock&roll?** It was the common reference in all four preset measurement sets I could compare. One
open question: the preset data says Rock should differ from the older Classic by roughly 1–2 dB, but
Vortex Reviews and Hi End Portable measured them as practically identical.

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

## Listening impressions

From the owner of this repository, by ear, on one pair:

- **1 Relaxed** is very light, with a lot of air, though vocals can lack a bit of presence.
- If you miss that presence, I recommend **2 Mild Neutral**, or **4 Light Fun**, which is 2 with added bass.
- **3 Open Neutral** has slightly too much midrange presence for me on most tracks.
- **5** is a typical Harman sound.

Of the sources I had checked myself beforehand, ReganCipher's measurements were the closest to what I
hear. Many thanks for the inspiration!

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
