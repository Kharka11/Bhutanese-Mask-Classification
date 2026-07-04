# Bhutanese Traditional Mask Classifier

A Django web app that classifies 13 types of Bhutanese traditional masks using a CNN (LeNet5) trained on a custom image dataset.

## Classes

Bird, Dog, Horse, Monkey, Ox, Pig, Rabbit, Rat, Sheep, Snake, Tiger, Atsara, Dragon — each with cultural descriptions drawn from the Peling Nga Cham dance tradition.

## Tech Stack

- Python, Django
- PyTorch, Torchvision
- LeNet5 (custom CNN)
- Pillow, NumPy

## Getting Started

### Prerequisites

- Python 3.9+

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Kharka11/BhutaneseMaskClassifier.git
   cd BhutaneseMaskClassifier
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate   # Windows
   ```

3. Install dependencies:
   ```bash
   pip install django torch torchvision pillow
   ```

4. Run migrations and start the server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

5. Open `http://localhost:8000` in your browser, upload a mask image, and get the prediction.

## Notes

- The trained model (`lenet_final.pth`) is included in the repository.
- Confidence threshold is set to 90% — images below this threshold return "No masks of this type found".
- `media/` folder (uploaded images) is excluded from the repository.
