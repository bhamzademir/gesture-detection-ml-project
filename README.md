# Gesture Detection · Midterm E01–E06

The midterm notebook records the team's gesture data workflow, from ELAN
annotation and frame analysis to feature selection and preprocessing.

## Run the notebook

Use Python 3.12 with the versions in `requirements.txt`. From the project root:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook midterm_submission_sheet.ipynb
```

Choose **Restart Kernel and Run All Cells**. The walkthrough uses Hamza's rotate
recording, and the team analysis uses the nine checked-in clips and landmark CSVs.
The notebook regenerates its example and labeled CSV exports under `data/`.

- `videos/` and `hamza_data/` contain Hamza's source recordings, annotations
  and landmark data.
- `ahad_data/` and `begum_data/` contain Ahad's and Begüm's equivalent files.
- `optional_gesture_annotations/` contains the separate final-project gesture data.
- `process_videos/` contains the MediaPipe video processing code.

If a landmark CSV is missing, E01 can extract landmarks from its source video.
MediaPipe downloads the pose model on first use if it is missing. ELAN start
and end times are inclusive, and frames outside the intervals are labeled `idle`.
