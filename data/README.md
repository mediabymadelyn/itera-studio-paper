# Research data

The data behind the paper. Each folder has its own README.

| Folder | What it holds |
|---|---|
| [user-study/](user-study/) | Anonymized interview notes and theme counts from 10 participants, and anonymous System Usability Scale (SUS) answers from 8 |
| [model-comparison/](model-comparison/) | The 40-image test comparing Gemma and two Gemini models |
| [eval/](eval/) | The 38-work lighting evaluation: labels (`itera_eval_manifest.json`), license checks (`provenance_report.json`), and a report and CSV of every judgment for each prompt version (`reports/`) |

These are copies of the `data` folder in the
[project repository](https://github.com/mediabymadelyn/Itera-Studiov0/tree/69873d6/data),
where the scripts that produced them live. Interview recordings and the original notes are not included, to
protect participants' privacy.

The reports in `eval/reports` were scored with the labels in place when each
version ran. Four dramatic labels changed during development, so the paper
rescores every version with the final labels in `itera_eval_manifest.json`.
Those rescored numbers (Table 2 in the paper) are in
`eval/rescored_final_labels.csv`: a run counts as a true positive when the
model called a work dramatic and its final label is yes. Percentages use
answered judgments only.
