# Weed Plant Detection using AI Camera

With advances in artificial intelligence and computer vision, it's possible to detect and classify weed plants directly in agricultural fields. This project uses an AI camera to identify and distinguish weed plants from crop plants, helping farmers manage and reduce weed growth efficiently.

![Demo](demo.gif)

## Features

- Real-time weed plant detection using an AI camera
- High accuracy in distinguishing weed plants from crops
- User-friendly web interface to monitor and manage detections
- Easy integration with existing agricultural equipment

## Technologies Used

- Python
- OpenCV
- TensorFlow / Keras
- Flask
- React.js
- HTML5 / CSS
- Raspberry Pi (for AI camera integration)
- AWS S3 (for storing detection images)

## Repository contents

- `main.py` — training / pipeline entry point
- `inference.py` — run detection with a trained model
- `model.py`, `base_model.py` — model definitions
- `Deepweeddetection_model (1).ipynb` — model development notebook
- `args_parser.py`, `test_utils.py` — supporting utilities
- `create_gif.py` / `create_gif.sh` — demo GIF generation
- `pyproject.toml`, `setup.py` — packaging and tooling configuration

## Installation

1. Clone the repository:

    ```bash
    git clone https://github.com/NarahariAbhishekReddy/Weed-Detection.git
    cd Weed-Detection
    ```

2. Set up a virtual environment:

    ```bash
    python -m venv venv
    source venv/bin/activate   # On Windows: venv\Scripts\activate
    ```

3. Install the project:

    ```bash
    pip install .
    ```

## Usage

1. Connect the AI camera to your system.
2. Train or load a model with `main.py` (see the notebook for the full training walkthrough).
3. Run detection with `inference.py` against live camera input or stored images, and review the detections in the web interface.

## Model Training

1. Prepare your dataset of weed and crop images.
2. Follow the training flow in `Deepweeddetection_model (1).ipynb`, or run the pipeline in `main.py`.
3. Use the trained model with `inference.py` for detection.

## Contributing

1. Fork the repository.
2. Create a new branch: `git checkout -b feature-branch`
3. Make your changes and commit them: `git commit -m "Description of changes"`
4. Push to the branch: `git push origin feature-branch`
5. Create a pull request.

## License

See [LICENSE](LICENSE).

## Contact

**Abhishek Narahari Reddy**
Full Stack Engineer — Java, Spring Boot & React at CME Group

Email: abhisheknarahari@gmail.com
LinkedIn: https://www.linkedin.com/in/abhishekr998/
