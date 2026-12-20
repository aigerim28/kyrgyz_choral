# Derived data for "Harmonizing Kyrgyz Folk Melodies for Mixed Choir"

The digitized melodies and generated scores are not shared, because the source edition
(Vinogradov, 1956) may still be under copyright. These files let readers check the results
without the scores.

| File | Contents |
|---|---|
| item_list.csv | Corpus ID, title, item number(s) in Vinogradov (1956), mode, final, key signature, split, song or instrumental |
| melody_features_and_modes.csv | The 25 melody features and the mode assignment of each melody |
| evaluation_per_melody.csv | For every melody and system (W, K, H): fallbacks, voice-leading counts, ending on the final, pitch fidelity, foreign pitch classes, drone ratio, chord entropy, Bach-model log-probability and the chosen chord sequence |
| paired_tests.csv | Wilcoxon signed-rank tests between the systems (Holm-corrected) |
| chord_entropy_tests.csv | Wilcoxon tests for chord entropy (Holm-corrected) |
| kyrgyz_vs_bach_feature_tests.csv | Mann-Whitney tests of the 25 features, Kyrgyz vs Bach soprano lines (Holm-corrected) |

For titles with several variants, item_list.csv gives the range of item numbers for the title
(for example 1-2 for both Koshok files).
