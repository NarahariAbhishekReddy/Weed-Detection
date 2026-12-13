# Weed Plant Detection using AI Camera

The idea behind this project is pretty simple: if a camera mounted in a field can tell a weed apart from a crop plant, farmers can deal with the weeds early and spray a lot less. So we built a system that does exactly that — it looks at images from an AI camera and classifies what it's seeing.

![Demo](demo.gif)

## What it does

- Detects weed plants in real time from camera input
- Separates weeds from crop plants with high accuracy
- Has a simple web interface to check what's been detected
- Designed so it can be hooked up to existing farm equipment later

## Stack

Python, OpenCV and TensorFlow/Keras for the detection side, Flask and React for the interface, and a Raspberry Pi running the camera. Detection images are stored in AWS S3.

## What's in the repo

- `main.py` — the main training/pipeline entry point
- `inference.py` — runs detection with a trained model
- `model.py` and `base_model.py` — the model definitions
- `Deepweeddetection_model (1).ipynb` — the notebook where the model was developed
- `args_parser.py`, `test_utils.py` — helper utilities
- `create_gif.py` / `create_gif.sh` — how the demo GIF above was made

## Getting it running

```bash
git clone https://github.com/NarahariAbhishekReddy/Weed-Detection.git
cd Weed-Detection

python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

pip install .
```

Connect the camera, train or load a model through `main.py` (the notebook walks through the full training process), then run `inference.py` to start detecting.

## A note on training

You'll need your own dataset of weed and crop images to train from scratch. The notebook shows the approach we used — dataset prep, training, and saving the model so `inference.py` can pick it up.

## License

See [LICENSE](LICENSE).

## Contact

I'm Abhishek Narahari Reddy, a full stack engineer at CME Group in Chicago (Java, Spring Boot, React).

- Email: abhisheknarahari@gmail.com
- LinkedIn: https://www.linkedin.com/in/abhishekr998/

Questions or suggestions are welcome — open an issue.
