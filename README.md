# YOLOv8 Face and Object Detection

Face and object detection on images and live webcam video using Python, OpenCV and pretrained YOLOv8 models. No custom training is done.

## Features
- Detect everyday objects (person, cat, laptop, cup and more) with `yolov8n.pt`
- Detect faces with a community YOLOv8 face model
- Combine object and face detection on one image or video frame
- Optional GPU (CUDA) processing for live video

## Project files
| File | Purpose |
|---|---|
| `face_detection_images.ipynb` | Detection on still images |
| `face_detection_live.ipynb` | Detection on webcam video |
| `requirements.txt` | Python packages |

## Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Pothamsuresh/yolov8-face-object-detection.git
   cd yolov8-face-object-detection
   ```
2. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Download `yolov8m-face.pt` from a source you trust, such as [akanametov/yolo-face](https://github.com/akanametov/yolo-face), and put it in this folder. Model files can run code when loaded. `yolov8n.pt` downloads automatically.
4. Add your own images named `demo.jpg`, `demo2.jpg` and `demo4.jpg`.

## Usage
Start Jupyter with `jupyter notebook`, open a notebook and run the cells. In live video, click the video window and press `x` to quit.

## GPU (optional)
The GPU cell needs an NVIDIA GPU and a CUDA build of PyTorch. Use the install command for your system from [pytorch.org](https://pytorch.org/get-started/locally/).

## Troubleshooting
| Problem | Fix |
|---|---|
| `FileNotFoundError` for the model | Put `yolov8m-face.pt` in the notebook's folder |
| `No module named 'dill'` | Run `pip install dill`, then restart the kernel |
| `'source' is missing` warning | Check the image path or camera number |
| `No frame from camera` | Try camera `1` and close other camera apps |

## Author
Pothamsetty Suresh Babu ([GitHub](https://github.com/Pothamsuresh))
