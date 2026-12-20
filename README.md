# Kyrgyz AI Choral Sheet Music

**Harmonizing Kyrgyz folk melodies for mixed choir (SATB) while keeping Kyrgyz melos**

Bachelor thesis project, BSc in Data Science and Intelligent Systems
Department of Applied Mathematics and Informatics, Faculty of Engineering and Informatics, Ala-Too International University, Bishkek, Kyrgyzstan

**Author:** Aigerim Bekibaeva · [ORCID 0009-0009-0784-9203](https://orcid.org/0009-0009-0784-9203)
**Supervisor:** Dr. Remudin Reshid Mekuria · [ORCID 0000-0001-6207-8143](https://orcid.org/0000-0001-6207-8143)

---

## What this project does

This project takes a Kyrgyz folk melody and writes a four-part choir score (soprano, alto, tenor, bass) as MusicXML, which can be opened in Finale or MuseScore.

Most automatic harmonizers learn from J. S. Bach's chorales and push every melody into major or minor. Kyrgyz melodies are modal: more than a third of the corpus ends on a tone other than the major tonic of its key signature. This project compares three harmonizers:

| System | Idea |
|---|---|
| **W**: Western baseline | Krumhansl–Schmuckler key finding and diatonic triads |
| **K**: Kyrgyz modal rules | The melody's final tone is the tonal centre; chords use only the melody's pitches and its key signature; drones and open fifths are preferred |
| **H**: Hybrid | K plus a random-forest chord model trained on 365 Bach chorales (weight λ = 0.5) |

All three share one search: the Viterbi algorithm chooses the chords and then the four voices under choir voice-leading rules (voice ranges, voice order, spacing, and no parallel fifths or octaves).

## Main results (65 melodies)

| Measure | W | K | H |
|---|---|---|---|
| Regular scores (no chord or voicing fallback) | 47 | 62 | 62 |
| Last chord on the melody's final, final in the bass | 44 | 65 | 65 |
| Melodies with foreign pitch classes | 24 | 0 | 0 |
| Drone ratio (final in the bass), mean | 0.36 | 0.78 | 0.50 |
| Chord entropy, mean (bits) | 1.33 | 2.00 | 1.85 |

The Western baseline missed the final in 7 of 8 Mixolydian and all 4 Phrygian melodies, against 8 of 40 Ionian melodies. The full analysis is in the accompanying article.

## Data

The corpus contains 65 melodies from:

> Vinogradov, V. (1956). *100 kirgizskikh pesen i naigryshei* [100 Kyrgyz songs and instrumental tunes] (S. V. Aksiuk, Ed.). Muzykal'nyi fond SSSR.

These are 61 song melodies and four instrumental tunes for komuz and kyl-kyiak, under 48 titles. The author digitized them by hand in Finale 2014.

**The melody files and the generated scores are not included in this repository**, because the source edition may still be under copyright. Instead, [`derived_data/`](derived_data/) contains everything needed to check the results without the scores:

| File | Contents |
|---|---|
| `item_list.csv` | Corpus ID, title, item number(s) in Vinogradov (1956), mode, split |
| `melody_features_and_modes.csv` | 25 melody features and the mode of each melody |
| `evaluation_per_melody.csv` | All evaluation measures and the chosen chord sequence for every melody and system |
| `paired_tests.csv`, `chord_entropy_tests.csv` | Wilcoxon tests between systems (Holm-corrected) |
| `kyrgyz_vs_bach_feature_tests.csv` | Mann–Whitney tests of the features, Kyrgyz vs Bach soprano lines |

## Repository contents

```
kyrgyz_choral/
├── 02_kyrgyz_satb_pipeline.ipynb   the full pipeline (Google Colab)
├── requirements.txt                Python packages
├── derived_data/                   results without copyrighted material
├── figures/                        figures used in the article
├── CITATION.cff                    how to cite this work
└── LICENSE                         MIT licence for the code
```

## How to run

The notebook runs in Google Colab without a GPU in about 5–10 minutes.

1. Open `02_kyrgyz_satb_pipeline.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Create the folder `My Drive/KyrgyzChoral/` and put `Data.zip` there. This is a zip of your own MusicXML melody files; the notebook works with any monophonic melodies in MusicXML.
3. Choose **Runtime → Run all** and allow access to Google Drive.
4. The results are saved to `My Drive/KyrgyzChoral/outputs/`:
   - cleaned melodies and the cleaning report
   - figures and EDA tables
   - model results (Kyrgyz-vs-Bach classifier, Bach chord model, λ tuning)
   - SATB scores for W, K and H, as MusicXML 3.0 (opens in Finale 2014 and later, and MuseScore) and MIDI
   - the evaluation tables and statistical tests
   - a listening-test kit with blind codes and a rating app

To run it locally instead:

```bash
pip install -r requirements.txt
export KC_BASE=./KyrgyzChoral   # folder that contains Data.zip
jupyter notebook 02_kyrgyz_satb_pipeline.ipynb
```

## Pipeline

```
Melody (MusicXML) → Cleaning → Features + EDA → Harmonizer (W / K / H) → SATB score (MusicXML + MIDI) → Evaluation
                                                       ↑
                                  365 Bach chorales → chord model (random forest)
```

## Built with

Python · [music21](https://web.mit.edu/music21/) · [scikit-learn](https://scikit-learn.org/) · pandas · NumPy · SciPy · Matplotlib · Google Colab · Finale 2014

## Citation

If you use this code or the derived data, please cite:

> Bekibaeva, A. (2026). *Harmonizing Kyrgyz folk melodies for mixed choir: Modal rules, a Bach-trained chord model and a Western baseline* [Manuscript in preparation]. Ala-Too International University.

## License

The code is released under the [MIT License](LICENSE). The derived data in `derived_data/` may be reused with attribution. The original melodies belong to the source edition and are not covered by this license.

## Contact

Aigerim Bekibaeva · aigerim.bekibaeva@alatoo.edu.kg
