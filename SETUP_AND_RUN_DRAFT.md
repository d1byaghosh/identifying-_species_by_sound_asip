# Acoustic classifier: setup and run guide (draft)

## Scope and status

This guide describes the workflow currently present in `model.ipynb` and `predict.ipynb`. The notebooks implement a two-class **dog/cat** example. They do not implement a CWS species classifier, and the bundled model is not evidence of performance on wildlife recordings or new field sites. Treat this as a reproducibility draft for the existing prototype, not as an approved CWS analysis.

Before any CWS recording is used, agree in writing with the CWS Research team and the existing student on the target species, permitted recordings and labels, data access and storage, split/evaluation design, acceptance criteria, and who may review outputs. Keep recordings and derived location-revealing material in the approved private environment. Do not upload audio or publish data/results without CWS approval.

## Requirements

- Python 3.11 (the notebook metadata records Python 3.11.18).
- Jupyter Notebook or JupyterLab with a Python 3.11 kernel.
- Python packages: `numpy`, `librosa`, `tensorflow`, `matplotlib`, and `scikit-learn`.
- Local access to the authorized audio files. The current training notebook expects WAV files in two class directories. Prediction accepts a local audio file path.

There is no dependency lockfile in this repository, so exact package versions are not established. For a repeatable CWS run, record the Python and package versions actually installed, operating system, notebook revision, and model/checkpoint identity in the run record. Install within an isolated environment and follow CWS-approved software and storage practices.

Example environment setup from the project directory (confirm the versions and TensorFlow platform support for the machine before pinning a production environment):

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy librosa tensorflow matplotlib scikit-learn jupyter
python -m ipykernel install --user --name asip-audio --display-name "Python (asip-audio)"
jupyter notebook
```

Select the `Python (asip-audio)` kernel in the notebook UI. Do not put credentials, confidential paths, or audio contents in notebook outputs or version control.

## Input layout and preparation

The training code sets `DATASET_PATH = "dataset"` and looks for `.wav` files in `dataset/dog/` and `dataset/cat/`. Those labels are only the current demonstration classes. For any approved species work, change the class mapping and paths only after the team has agreed on a label definition and reviewed the pipeline; do not silently treat these example classes as wildlife labels.

The feature function loads audio as mono at 16 kHz, takes the first 3 seconds, zero-pads shorter clips, and truncates longer clips. It computes a 64-bin mel spectrogram with `n_fft=1024` and `hop_length=512`, converts it to dB relative to each clip's maximum, scales each clip to values from 0 to 1, and resizes it to 64 by 64. This is the model's actual input transform. It does not search a long recording for calls or preserve event timestamps.

Use only audio that the data owner has authorized for this project and this purpose. Keep the original files unchanged and make a separate, access-controlled working copy if permitted. Maintain a label manifest with stable clip IDs, label, annotator/reviewer, label source, and any approved grouping fields needed for a leakage-resistant split (for example recorder/site/session). Keep sensitive locations out of public artifacts. Document exclusions and label disagreements; do not infer labels from model predictions.

## Train and evaluate the current prototype

1. From the project directory, open `model.ipynb` and select the intended Python kernel.
2. Confirm the configured dataset path and class directories refer only to authorized inputs. Confirm each class has usable WAV files and that labels have been reviewed. The notebook prints class counts before training.
3. Run the feature extraction and training cells in order. The present code makes a stratified random 70/15/15 train/validation/test split (seed 42), trains a small CNN for up to 40 epochs with batch size 8 and early stopping on validation loss (patience 8), then reports held-out accuracy, a classification report, and a confusion matrix.
4. Inspect the class counts, failed-file messages, split composition, classification report, and confusion matrix. Record support (number of examples) and per-class precision/recall/F1, not accuracy alone. Save the full notebook output with the run record only in the approved private location.
5. The notebook saves `dog_cat_cnn.keras` and `training_graphs.png` in the current working directory. The first feature cell also writes an example spectrogram image under `melspectograms`. Check that expected files exist and can be opened, and record their hashes or other approved identifiers with the run record.

The current random clip split does not group clips by site, recorder, or recording session. If related clips can land in both training and test partitions, reported test performance may be optimistic. The current workflow also does not establish a field-site validation, calibrated decision threshold, prevalence-aware false-positive rate, or scientific acceptance criterion. Do not present these notebook metrics as validation for CWS research use until the Research team has approved and run a suitable evaluation design.

## Run prediction on one permitted clip

1. Open `predict.ipynb` from the project directory with the environment above.
2. Confirm `dog_cat_cnn.keras` is the intended model file in that working directory. The notebook loads it at the start.
3. Run the prediction cell and enter the path to one authorized local audio file when prompted. The current implementation accepts whatever `librosa` can decode, but its transform still uses only the first 3 seconds as described above.
4. Check the printed `Dog Probability`, `Cat Probability`, and `Predicted Animal`. The class order in the notebook is `Dog`, then `Cat`; the displayed probabilities are the model's softmax outputs, not validated confidence or proof of species presence.

For a reproducible prediction record, note the input's approved stable ID (not a sensitive path), model identifier, software versions, transform settings, date, output scores, and reviewer decision. A human reviewer should check the clip and record false alarms, missed calls, ambiguity, and noise conditions under the agreed annotation protocol. Do not use a single prediction as a scientific detection claim.

## Outputs and checks

| Output | Produced by | Checks |
| --- | --- | --- |
| Class counts and per-file processing messages | `model.ipynb` | Confirm intended classes and investigate every failed input. |
| Held-out metrics and confusion matrix | `model.ipynb` | Check per-class errors and support; verify split is appropriate for the scientific question. |
| `dog_cat_cnn.keras` | `model.ipynb` | Confirm file exists, can be loaded by `predict.ipynb`, and identify the exact model used. |
| `training_graphs.png` | `model.ipynb` | Open and inspect training/validation curves for divergence or instability. |
| Example mel image under `melspectograms` | Feature demonstration cell | Open it and verify the transform completed; it is a visualization, not an evaluation result. |
| Printed class scores and label | `predict.ipynb` | Confirm the model loaded and inspect the audio independently; scores are not calibrated confidence. |

## Run record for research review

For each run, retain a private record of the agreed objective and label definitions; authorized input manifest/version; inclusion/exclusion decisions; annotation and adjudication process; train/validation/test partition method and grouping; software/hardware versions; feature settings; model configuration and seed; class counts; per-class metrics and confusion matrix; known failure cases; model and output identifiers; and reviewer sign-off. State assumptions and limitations plainly. Share or publish only material CWS has approved.

## Open decisions before this becomes a CWS procedure

- Which species and which exact bounded deliverable are in scope?
- What audio formats, duration, sampling rate, access route, and approved storage apply?
- What do positive, negative, ambiguous, and unreviewed labels mean, and how will expert review be done?
- What independent split is required (for example by site, recorder, or time), and which metrics/thresholds are acceptable given rare detections?
- Which outputs may be retained, shared with the student/team, cited, or published?

Resolve these with CWS Research and the existing student before applying this prototype to CWS recordings.

