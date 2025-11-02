CIFAR-10 Classification using ai.sooners.us (gemma3:4b)

This project classifies 100 images from the CIFAR-10 dataset (10 images per class) using the VLM model gemma3:4b via the API at https://ai.sooners.us. The script sends images as base64, collects predictions, computes accuracy, and saves a confusion matrix.

Folder structure:

cifar10-soonerai/
cifar10_classify.py          (main script)
requirements.txt             (dependencies)
README.md                    (this file)
.soonerai.env                (contains your API key, do not commit)
confusion_matrix.png         (generated after running script)
misclassifications.jsonl     (generated after running script)

Setup: Install Python 3.10 (64-bit). Create a virtual environment: python -m venv venv, activate it: venv\Scripts\activate, upgrade pip: python -m pip install --upgrade pip, install dependencies: pip install -r requirements.txt. Add your API key in .soonerai.env:

SOONERAI_API_KEY=your_api_key_here
SOONERAI_BASE_URL=https://ai.sooners.us
SOONERAI_MODEL=gemma3:4b

Run the script: python cifar10_classify.py. The script downloads CIFAR-10, samples 10 images per class, sends each image to the API, collects predictions, computes accuracy, and saves confusion_matrix.png and misclassifications.jsonl. Example accuracy: 63%.

The system prompt used: You are an expert image classifier. Look at the image carefully. Classify it as exactly one of the CIFAR-10 classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck. Respond with exactly one label only. Keeping instructions clear and restricting output to one-word CIFAR-10 labels improves accuracy. Some confusions may occur between similar classes like cat/dog or deer/horse. Temperature is set to 0.0 for deterministic results. References: CIFAR-10 dataset (https://www.cs.toronto.edu/~kriz/cifar.html), PyTorch (https://pytorch.org), ai.sooners.us API (https://ai.sooners.us)
