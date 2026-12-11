# Datasets

Two UTF-8 CSV files, one question per row, each with the original English text and a Portuguese translation.

## `joined_dataset_translated_deepl.csv`: Bloom's Taxonomy

6,401 questions labelled with the first three levels of Bloom's Taxonomy: `BT1` Remember (2,689), `BT2` Understand
(2,113) and `BT3` Apply (1,599). The file joins several question collections (see [Sources](#sources)). Badly
formatted rows, duplicate questions and questions at Bloom levels 4–6 were removed. All Portuguese text was
translated with the DeepL API.

## `question_type_handpicked.csv`: question format

339 questions selected from the Bloom's Taxonomy collection and labelled with their format:

| `question_type` | Questions | Answer options in the file |
|---|---|---|
| `true_false` | 84 | `True` / `False` |
| `multiple_choice` | 85 | up to five |
| `short_answer` | 85 | none |
| `long_answer` | 85 | none |

The questions were selected and labelled by the author (a student, not teaching staff). The short/long answer
distinction is partly subjective. Portuguese text: 315 questions translated with DeepL, 24 with Google Translate
(column `tl_source`).

## Columns

| Column | Description |
|---|---|
| `text_en` | Question text in English (original) |
| `text_pt` | Portuguese translation |
| `label` | Bloom level: `BT1`, `BT2` or `BT3` |
| `source` | Collection the question comes from (see [Sources](#sources)) |
| `tl_source` | Translation service used for the Portuguese text: `deepl` or `google` |
| `question_type` | Question format (only in `question_type_handpicked.csv`) |
| `option_a` … `option_e` | Answer options in English; `N/A` when the question has no such option |
| `option_a_pt` … `option_e_pt` | Portuguese translation of the answer options |

## Sources

| `source` value | Questions (Bloom file / format file) | Reference |
|---|---|---|
| `blooms_taxonomy_dataset` | 5,784 / 248 | Hamid, M., Malik, S., Saleem, M., Zahary, A. T., & Jaghdam, I. H. (2026). Enhancing educational assessment through automated question classification using a RoBERTa-based ensemble model. *Scientific Reports*. https://doi.org/10.1038/s41598-026-45486-1 |
| `Canterbury` | 303 / 86 | The Canterbury QuestionBank (Sanders et al., ITiCSE 2013 working group, https://doi.org/10.1145/2543882.2543885), as used by Zhang, J., Wong, C., Giacaman, N., & Luxton-Reilly, A. (2021). Automated Classification of Computing Education Questions using Bloom's Taxonomy. *Proceedings of the 23rd Australasian Computing Education Conference*. https://doi.org/10.1145/3441636.3442305 |
| `Sangodiah` | 256 / 4 | Sangodiah, A., Ahmad, R., & Wan Ahmad, W. F. (2017). Taxonomy based features in question classification using support vector machine. *Journal of Theoretical and Applied Information Technology*. |
| `Mohammed` | 57 / 0 | Mohammed, M., & Omar, N. (2020). Question classification based on Bloom's taxonomy cognitive domain using modified TF-IDF and word2vec. *PLOS ONE*. https://doi.org/10.1371/journal.pone.0230442 |
| `Yahya` | 1 / 1 | Yahya, A. A., Toukal, Z., & Osman, A. (2012). Bloom's Taxonomy–Based Classification for Item Bank Questions Using Support Vector Machines. In *Modern Advances in Intelligent Systems and Tools*. Springer. https://doi.org/10.1007/978-3-642-30732-4_17 |

## Licensing

- **The author's own contributions** are released under the
  [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/):
  the Portuguese translations, the question-format labels, and the selection, cleaning and merging of the questions.
- **The original questions and their Bloom labels** come from the sources above and remain under their original
  terms. The questions from Mohammed & Omar (2020) were published with an open-access PLOS ONE article (CC BY 4.0).
  No explicit license was found for the other collections; they are included here only so the research can be
  reproduced. If you hold rights to any of these questions and want them removed, please open an issue.
