# Evidence and data terms

The [notebook](table_grid.ipynb) retains the original three-seed CPU results and a separate follow-up on the seed-13 teacher. The editable default runs the 48-crop smoke check. The original external results used a separate fresh-kernel execution with the frozen fit.

## Check the scores

Download [evidence.json.gz](evidence.json.gz) beside the notebook. Its SHA-256 is `5ce77557247d1cc003028674d7648f41ca1d868138d69237497891f3af6e281b`. Follow **Recompute the published scores** in the notebook to verify the bundle and each reference/prediction pair without fitting, loading model state, or running inference.

| Lane | Samples | Decoded records | Seeds |
| --- | ---: | ---: | --- |
| Original generated holdout | 800 | 8,800 | 13, 29, 47 |
| Original reference, line-drop and blur controls | 24 per control | 360 total | 13 |
| Original PubTables-1M holdout | 168 | 1,848 | 13, 29, 47 |
| Follow-up generated holdout | 800 | 1,600 | 13 |

Original generated and external runs use all five methods at seed 13 and M2, M3 and M4 at seeds 29 and 47. The follow-up compares two decoders using the same seed-13 teacher. Reference records list source pixel edges and the resize and padding transform. Prediction records contain ordered integer canvas edges or an abstention reason. Localization uses matched boundaries on the 256 × 256 model canvas. The original fit is `25d350ffa573edee64878b3e5a13e4e978b7fee8908ff1de2d422fdbe729735c`. The follow-up freeze is `b8d2e877206dadf0262868fa9e23343e57f0810661e406e884d2b9db956e5e7f`.

### External reference

The bundle includes the approved crop IDs, article grouping, layout classification, intake totals, model predictions, and expected reference hash. Obtain the 29,925,736-byte **Structure Annotations Test** archive from the pinned source and pass its local path to `replay_public_evidence`. The notebook checks SHA-256 `be13440e09f9ecc2b502dc87898420080bf572986a2ae74e0b8713d5cebaa384`, rebuilds the reference in the sealed order, and requires exact agreement with the original reference hash before scoring. This reproduces the scores for the selected cohort. The image-based eligibility review requires the original images. [Pinned annotations](https://huggingface.co/datasets/bsmock/pubtables-1m/blob/35b1c097807e0b07ec5313879b85956b7b3890db/PubTables-1M-Structure_Annotations_Test.tar.gz)

## Restore the original protocol

For a fresh fit from this checkout, set `MODE = "FULL"` and leave the other execution switches at their defaults. Keep the same source and runtime when you later open that run using `SAVED_RUN`. Saved runs check code, configuration, runtime and weight identities.

To reconstruct the source protocol of the original archived fit, save the notebook from the linked Git revision as `table_grid.ipynb` in a separate directory. Remove the opening **Displayed run.** paragraph and the Markdown cell headed **Findings from the generated holdout**. Clear outputs if desired. This recovers protocol `3f3e48bddd7d262dcf63db1d57ea00e1defb780fa652e1912de1f1d1a3726e9b`. Use the score-only bundle for the recorded predictions. Local numeric checkpoints are required to restore a specific fit and are kept outside Git. [Original notebook revision](https://github.com/DavidoffichW/table-grid/blob/8f7c300fd9df91e3c1d9f02f386f123b9eaca8b8/table_grid.ipynb)

## Sources and license

The [MIT license](LICENSE) covers independently authored project code, documentation, generated evidence and original prediction records. Dependencies retain their own terms and are installed separately. No dependency source, dataset archive, publisher image, article text, or rewritten third-party annotations are included.

PubTables-1M is by Brandon Smock, Rohith Pesala, and Robin Abraham. The dataset provider lists CDLA-Permissive-2.0 for the pinned dataset. Obtain annotations from that source under its terms. Publisher material and underlying articles can have separate rights. The checksums and source index support reproducing evaluation without redistributing those materials. [PubTables-1M paper](https://arxiv.org/abs/2110.00061) · [Pinned dataset](https://huggingface.co/datasets/bsmock/pubtables-1m/tree/35b1c097807e0b07ec5313879b85956b7b3890db) · [CDLA-Permissive-2.0](https://cdla.dev/permissive-2-0/) · [PMC copyright notice](https://pmc.ncbi.nlm.nih.gov/about/copyright/)
