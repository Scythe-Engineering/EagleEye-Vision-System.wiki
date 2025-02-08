# How to Use the Training Script

This guide explains how to run the training script that utilizes the [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) package to train a YOLO model with custom parameters. The script interacts via the terminal by prompting you for model, dataset, and training configuration inputs.
## Overview

The training script is designed to:

- **Load a YOLO Model:**  
  Prompt for a starting model (default model like `yolo11n.pt` or a previously saved checkpoint such as `your_model.pt`).

- **Start Training:**  
  Request various training parameters including:
  - Dataset path (it is recommended to use datasets from [Roboflow](https://roboflow.com/)
  - Image size
  - Number of epochs
  - Model name for the output
  - Device for training (e.g., GPU index or CPU)
  - Patience value for training (to help with early stopping criteria)

Upon entering these details, the script loads the model, starts training, and confirms completion when done.

---

## Prerequisites

Before using the script, make sure you have the following installed:

- **Python 3.7+**
- **Ultralytics YOLO Package:**  
  Install via pip:
  ```bash
  pip install ultralytics
  ```
- **Dataset:**  
  Prepare a dataset (for example, one from [Roboflow](https://roboflow.com/).

---

## Installation

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/frc3322/EagleEye-Object-Detection.git
   cd EagleEye-Object-Detection
   ```

2. **(Optional) Create a Virtual Environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Required Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

### Step-by-Step Instructions

1. **Run the Script:**

   Navigate to /src/model_creation and execute:
   ```bash
   python train.py
   ```

2. **Follow the Prompts:**

   - **Model Selection:**  
     The script will ask:
     ```
     Enter the starting model for training, either a default model (yolo11n.pt) or a previus ending point (your_model.pt):
     ```
     Enter the filename for the model you wish to start with.

   - **Dataset Path:**  
     Next, you’ll see:
     ```
     Input dataset path, recommend using roboflow:
     ```
     Enter the full path to your dataset.

   - **Image Size:**  
     Then, specify the image size:
     ```
     Enter the image size, 320 is a good starting point:
     ```
     A typical value is `320`, though you can adjust it based on your requirements.

   - **Number of Epochs:**  
     The script will prompt:
     ```
     Enter the number of epoches you want to train for, 180 is a larger number for this:
     ```
     Input the number of training epochs.

   - **Model Name:**  
     Enter a name for your trained model:
     ```
     Enter the name of the model:
     ```

   - **Device Selection:**  
     Specify the device for training:
     ```
     Enter what device to train with, 0 is first gpu, cpu is for cpu, and an array of numbers for multi gpu:
     ```
     You can enter:
       - `0` for the first GPU,
       - `cpu` if training on the CPU,
       - or an array (e.g., `[0,1]`) for multi-GPU setups.

   - **Patience Value:**  
     Finally, set a patience value:
     ```
     Enter the patience value, 20 is a good starting point:
     ```
     This value can help in defining early stopping during training.

3. **Training Process:**  
   After the parameters are entered, the script loads the model, begins training, and prints messages to confirm the progress. Once training is complete, a final message is displayed:
   ```
   Training complete.
   ```

Once your training is done it should save the weights (.pt file) in /src/model_creation/detect/runs/(model name)/weights/best.pt
Now use this wiki page to convert to the correct format for your system: [Convert your model](https://github.com/frc3322/EagleEye-Object-Detection/wiki/exporting-converting-your-model)