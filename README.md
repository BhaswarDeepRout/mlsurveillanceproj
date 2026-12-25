<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BhaswarDeepRout/BhaswarDeepRout/main/assets/readme-mlsurveillanceproj-narrow-dark.svg">
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/BhaswarDeepRout/BhaswarDeepRout/main/assets/readme-mlsurveillanceproj-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BhaswarDeepRout/BhaswarDeepRout/main/assets/readme-mlsurveillanceproj-dark.svg">
  <img src="https://raw.githubusercontent.com/BhaswarDeepRout/BhaswarDeepRout/main/assets/readme-mlsurveillanceproj-light.svg" width="100%" alt="Conveyor Surveillance: Counts people in a conveyor zone with YOLOv8 and logs a violation when there are more than five.">
</picture>

A surveillance tool for a conveyor area. It uses YOLOv8 to find people in an image, counts those inside a marked zone,
and records a violation when there are more than five.

## How it works

1. You upload an image in the desktop app.
2. YOLOv8 finds the people in it, and the app counts those whose centre lies inside the zone.
3. The app shows the image with the zone shaded, a box around each person counted, and the total.
4. From the sixth person on, it saves a snapshot of each one and logs it in the database.
5. A web page at <http://localhost:5000> lists every violation with its snapshot and position.

## Built with

| Part | Tool |
|---|---|
| Person detection | YOLOv8 (Ultralytics) |
| Image processing | OpenCV |
| Desktop app | Tkinter |
| Web page | Flask, HTML and CSS |
| Violation log | SQLite |

## Setup

The model files are stored with [Git LFS](https://git-lfs.com), so install that first. Then:

```bash
git lfs install
git clone https://github.com/BhaswarDeepRout/mlsurveillanceproj.git
cd mlsurveillanceproj
pip install -r requirements.txt
```

Create the folder `static/violations` inside the project. Snapshots are saved there.

## Run it

```bash
python project.py    # opens the desktop app and starts the web page
python check.py      # prints every logged violation
```

The zone is set for one camera view. For another camera, change the four corner points in `project.py`, in both
`detect_persons` and `roi_overlay`.

## Train your own model

Put your labelled images in `dataset/`, then run:

```bash
python newmod.py
```

This trains YOLOv8x for 50 epochs with the settings in `conveyor.yaml`. To use the result, copy `best.pt` from the
`weights` folder of the new run in `runs/detect/` to `detect/best.pt`.

## Files

| Path | Contents |
|---|---|
| `project.py` | Desktop app, detection and web page |
| `check.py` | Prints the violation log |
| `newmod.py` | Training script |
| `conveyor.yaml` | Dataset settings for training |
| `dataset/` | Labelled images for training and validation |
| `detect/` | Model files, including the one the app uses |
| `runs/` | Results of the training run |
