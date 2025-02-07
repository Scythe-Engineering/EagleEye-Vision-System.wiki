This guide explains how to export your `.pt` YOLO inference model into different formats for various hardware targets. You can export your model to a format that best suits your deployment needs by specifying the `format` argument in your export command. After exporting, you can directly run predictions or validations on these models.

&gt; **Note:** Usage examples for each format are provided after the export process completes.

---

## 1. Exporting to Edge TPU (Google Coral)

Follow these steps to export your `.pt` model for use with Google Coral’s Edge TPU:

### Step-by-Step Instructions

1. **Open the Google Colab Script**  
   Use this link to open the recommended Google Colab script:  
   [Google Colab Script](https://colab.research.google.com/drive/19VfYa3CKeZ4PXzAz0QUfa-8egsPzn1Rj?usp=sharing)

2. **Upload Your Model File**  
   - In Colab, click on the file explorer icon (folder with two dots):
     
     <img width="424" alt="image" src="https://github.com/user-attachments/assets/120fa7cd-c25a-458d-b793-c3c659bc229c" />
     
   - Click the upload icon and select your `.pt` model file:
     
     <img width="267" alt="Screenshot 2025-02-05 at 10 51 09 AM" src="https://github.com/user-attachments/assets/f37039ec-9415-4eeb-9c76-08c691ecadf4" />
     
   - Verify that your file appears in the explorer:
     
     <img width="671" alt="image (1)" src="https://github.com/user-attachments/assets/2f8cd7fd-c0f9-4c9b-8c27-175dd9b42af3" />

3. **Update the Script with Your Model’s Name**  
   Find the section in the Colab script that specifies the file name and update it to match your uploaded file:
   
   <img width="759" alt="image (2)" src="https://github.com/user-attachments/assets/3075b47f-b33c-4841-bfd9-1dd5b332d29b" />

4. **Run the Script and Export**  
   Click the **Run** button in the Colab interface and wait for the export process to complete. When finished, the output will indicate the location of your exported model:
   
   <img width="1107" alt="image (3)" src="https://github.com/user-attachments/assets/f1e0fa80-5edf-4a52-b43b-b7cbdf171c29" />
   <img width="480" alt="image (4)" src="https://github.com/user-attachments/assets/c46190bf-1f29-462e-835a-040ff048c830" />

5. **Deploy the Exported Model**  
   - **Download the Model:** Save the exported model file from the Colab output.
   - **Place the Model:** Move the downloaded model into your project’s `models` folder.
   - **Run the Upload Script:** Execute the `upload.py` script in your project. Your Raspberry Pi will automatically load the new model and begin inferencing with the Coral TPU!

---

## 2. Exporting to Other Formats

In addition to Edge TPU, YOLO models can be exported to many formats by specifying the `format` argument, simply change where it says edgetpu to any of the below formats based on what hardware you will be using.
<h3>Available Export Formats</h3>
<p>Below is a table summarizing the available export formats, their corresponding arguments, output names, supported metadata, key arguments, and the recommended hardware for deployment.</p>

Format | Format Argument | Model File/Folder | Metadata | Arguments | Recommended Hardware
-- | -- | -- | -- | -- | --
PyTorch | - | yolo11n.pt | ✅ | – | Standard CPU/GPU
TorchScript | torchscript | yolo11n.torchscript | ✅ | imgsz, optimize, nms, batch | Standard CPU/GPU
ONNX | onnx | yolo11n.onnx | ✅ | imgsz, half, dynamic, simplify, opset, nms, batch | PC/Server with ONNX Runtime (CPU/GPU)
OpenVINO | openvino | yolo11n_openvino_model/ | ✅ | imgsz, half, dynamic, int8, nms, batch, data | Intel CPU with OpenVINO / Intel Neural Compute Stick 2
TensorRT | engine | yolo11n.engine | ✅ | imgsz, half, dynamic, simplify, workspace, int8, nms, batch, data | NVIDIA GPU (e.g., Tesla, RTX series)
CoreML | coreml | yolo11n.mlpackage | ✅ | imgsz, half, int8, nms, batch | Apple devices (iPhone, iPad, macOS with Apple Silicon)
TF SavedModel | saved_model | yolo11n_saved_model/ | ✅ | imgsz, keras, int8, nms, batch | Systems running TensorFlow (CPU/GPU)
TF GraphDef | pb | yolo11n.pb | ❌ | imgsz, batch | Legacy TensorFlow systems
TF Lite | tflite | yolo11n.tflite | ✅ | imgsz, half, int8, nms, batch, data | Mobile and embedded devices
TF Edge TPU | edgetpu | yolo11n_edgetpu.tflite | ✅ | imgsz | Google Coral devices (USB Accelerator, Dev Board, Raspberry Pi)
TF.js | tfjs | yolo11n_web_model/ | ✅ | imgsz, half, int8, nms, batch | Web browsers (desktop/mobile) or Node.js
PaddlePaddle | paddle | yolo11n_paddle_model/ | ✅ | imgsz, batch | Systems supporting PaddlePaddle (typically CPU/GPU)
MNN | mnn | yolo11n.mnn | ✅ | imgsz, batch, int8, half | Embedded devices, mobile
NCNN | ncnn | yolo11n_ncnn_model/ | ✅ | imgsz, half, batch | Android devices or other embedded systems
IMX500 | imx | yolov8n_imx_model/ | ✅ | imgsz, int8, data | NXP i.MX based devices
RKNN | rknn | yolo11n_rknn_model/ | ✅ | imgsz, batch, name | Rockchip devices (e.g., RK3399Pro)