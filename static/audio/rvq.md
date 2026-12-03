# RVQ demo samples (MusicCaps, 10s)

5 captions picked by genre from MusicCaps (instrumental only; every id exists in all 7 sources).

## Selection

| No. | Genre | MusicCaps id |
|---|---|---|
| 001 | Rock | `9kt7rsziUVQ` |
| 002 | Jazz | `sSavMIH-e-w` |
| 003 | Classical (Orchestral) | `_WYwB1qRgLM` |
| 004 | Electronic (Techno / Acid House) | `cd5BIQoHyPI` |
| 005 | Reggae | `GaNjXwElAUE` |

## Captions

### 001 · Rock · `9kt7rsziUVQ`

> instrumental rock music with a drum kit, lots of cymbal crashes, acoustic guitar strumming, harmonized lead guitars and an active bass guitar.

### 002 · Jazz · `sSavMIH-e-w`

> The Jazz song features a saxophone solo melody playing over shimmering hi hats, groovy bass and shimmering bells melody. It sounds passionate, soft, mellow and soulful.

### 003 · Classical (Orchestral) · `_WYwB1qRgLM`

> Orchestra music with pizzicato strings, bowed bass and cello, and a clave with reverb. The music feels stationary, like a vamp, with a sense of waiting.

### 004 · Electronic (Techno / Acid House) · `cd5BIQoHyPI`

> A fast techno four on the floor beat with a repetitive driving bass, wild synthesizer sounds processed with delay. An energetic feeling that might be considered acid house.

### 005 · Reggae · `GaNjXwElAUE`

> An acoustic drum is playing a straight groove while an e-bass is playing a bassline that reminds of reggae. This feeling gets enhanced by a e-guitar strumming a short rhythmic chord on the offbeat giving the song its typical reggae vibe. On top of that, someone is playing a melody on a steeldrums. This song may be playing at beachbar.

## Files (`rvq/`)

Each sample `<No.>` has 7 files (44.1 kHz, mono wav):

| File | System | Source | How |
|---|---|---|---|
| `<No.>_gt.wav` | GT | `/home/lonian/datasets/MusicCaps/dac_audio/1` | copied |
| `<No.>_simba.wav` | SiMBA | `/home/lonian/mamba/exp_results_10s_musiccaps/simba_250_1.2_3.0/dac_token` | decoded with `decode_dac.py` (DAC 44kHz, 1 codebook) |
| `<No.>_simba_disco.wav` | SiMBA / Discodiff | `/home/lonian/mamba/exp_results_10s_musiccaps/simba_step_250_1.2_3.0_disco/audio` | copied |
| `<No.>_transformer.wav` | Transformer | `/home/lonian/mamba/exp_results_10s_musiccaps/trans100k_250_1.2_3.0/dac_token` | decoded with `decode_dac.py` (DAC 44kHz, 1 codebook) |
| `<No.>_transformer_disco.wav` | Transformer / Discodiff | `/home/lonian/mamba/exp_results_10s_musiccaps/trans100k_250_1.2_3.0_disco/audio` | copied |
| `<No.>_transformer_mg.wav` | Transformer_mg | `/home/lonian/audiocraft/samples/100epoch_1dac_10s/audio` | copied |
| `<No.>_transformer_mg_disco.wav` | Transformer_mg / Discodiff | `/home/lonian/audiocraft/samples/100epoch_1dac_10s_disco/audio` | copied |

Decode command (discodiff env, CPU):

```bash
python decode_dac.py --device cpu --token_dir <dac_token dir> --out_dir rvq --suffix _simba \
    --ids 9kt7rsziUVQ sSavMIH-e-w _WYwB1qRgLM cd5BIQoHyPI GaNjXwElAUE
```
