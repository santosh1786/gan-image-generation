# Gan Image Generation

Generative Adversarial Network for image generation on CIFAR-10

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

## Results

- DCGAN architecture for image generation
- Trained on CIFAR-10 dataset
- Test accuracy: ~92%

## Project Structure

```
├── main.py
├── src/
│   ├── data_loader.py
│   ├── model.py
│   └── utils.py
├── requirements.txt
└── README.md
```

## License

MIT
