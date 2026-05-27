# 🚦 Two-Wheeler Traffic Violation Detection Demo

This guide explains how to **set up and run the Two-Wheeler Traffic Violation Detection Demo on a new Windows system**.

---

# 📁 Project Structure

After extracting the project ZIP, your folder should look like this:

```plaintext
Demo/

│── app.py
│── requirements.txt
│── readmeV1.md

├── models/
│   ├── two-wheeler.pt
│   ├── helmet-detection.pt
│   ├── yolov8n-pose.pt
│   ├── alpr.pt
│   └── easyocr/        (optional if pre-downloaded)

├── .streamlit/
│   └── config.toml

│── run_app_cpu.bat
│── run_app_gpu.bat
│── restart_app_gpu.bat
│── run_app_gpu_debug.bat
```

### Optional Model

```plaintext
models/two-wheeler-nano.pt
```

If available, this model can be used as a **smaller two-wheeler detector**.

---

# 🐍 Install Python

Install **Python 3.10 or newer**:

https://www.python.org/downloads/

During installation, enable:

✅ `Add Python to PATH`

Verify installation:

```bash
py --version
```

---

# 📂 Open Project Folder

Open **Command Prompt** and navigate to your project folder.

Example:

```bash
cd /d D:\Demo
```

Desktop example:

```bash
cd /d C:\Users\YourName\Desktop\Demo
```

---

# 🧪 Create Virtual Environment

Create a virtual environment:

```bash
py -m venv .venv
```

---

# ⚡ Activate Virtual Environment

Activate it:

```bash
.venv\Scripts\activate
```

After activation:

```plaintext
(.venv)
```

Example:

```plaintext
(.venv) D:\Demo>
```

---

# 📦 Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install required packages:

```bash
python -m pip install -r requirements.txt
```

---

# 💻 Run Demo on CPU

CPU mode works on most systems.

Run:

```bash
python -m streamlit run app.py
```

Open in browser:

```plaintext
http://localhost:8501
```

---

# 🚀 Run Demo on NVIDIA GPU

Use this only if your system has an **NVIDIA GPU**.

## Step 1 — Verify GPU

```bash
nvidia-smi
```

If GPU details appear, continue.

---

## Step 2 — Install CUDA PyTorch

```bash
python -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
```

---

## Step 3 — Verify CUDA

```bash
python -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA')"
```

If output shows:

```plaintext
True
```

Run the application:

```bash
python -m streamlit run app.py
```

Inside the app choose:

```plaintext
Inference Device → GPU
```

If GPU fails:

```plaintext
Inference Device → CPU
```

---

# ⚡ Quick Launch Using Batch Files

### CPU

```plaintext
run_app_cpu.bat
```

### GPU

```plaintext
run_app_gpu.bat
```

### Restart Server

```plaintext
restart_app_gpu.bat
```

### Debug Mode

```plaintext
run_app_gpu_debug.bat
```

---

# 🛠️ How To Use The Application

## 1. Start the App

Launch the application.

Open:

```plaintext
http://localhost:8501
```

---

## 2. Add Mock Owner Details

Enter:

- Owner Name
- Phone Number
- Email Address

---

## 3. Upload Traffic Video

Upload the traffic surveillance video.

---

## 4. Select Speed Mode

Choose one:

- Best Accuracy
- Faster — Every 2nd Frame
- Faster — Every 3rd Frame
- Faster — Every 5th Frame

---

## 5. Select Two-Wheeler Detector

Choose:

- Current Custom Detector
- Smaller COCO Nano Detector

---

## 6. Select Inference Device

Choose:

- Auto
- GPU
- CPU

---

## 7. Process Video

Click:

```plaintext
Process Video
```

---

## 8. View Results

After processing, the application displays:

- ✅ Processed Video
- ✅ FPS
- ✅ Total Frames
- ✅ Processing Time
- ✅ Violation Table
- ✅ Downloadable Challans

---

# 🔤 EasyOCR First Run

During the first OCR execution, **EasyOCR may download model files**.

Stored at:

```plaintext
models/easyocr/
```

After successful download, files are reused automatically.

---

# 📤 Output Files

The application automatically creates an **outputs/** directory.

Output locations:

```plaintext
outputs/processed_videos/     Processed videos
outputs/evidence/             Evidence images
outputs/challans/             Generated PDF challans
outputs/uploads/              Uploaded videos
outputs/mock_owners.json      Mock owner database
outputs/demo_sms_log.csv      Demo SMS logs
```

---

# ❗ Common Problems & Fixes

## Streamlit Not Recognized

Use:

```bash
python -m streamlit run app.py
```

Instead of:

```bash
streamlit run app.py
```

---

## GPU Not Detected

Check:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

If output is:

```plaintext
False
```

Use **CPU mode** or install CUDA-enabled PyTorch.

---

## No Space Left On Device

Free disk space.

EasyOCR models are stored in:

```plaintext
models/easyocr/
```

---

## Streamlit Connection Error

Close:

- Browser tab
- Terminal

Restart:

```plaintext
restart_app_gpu.bat
```

Open again:

```plaintext
http://localhost:8501
```

---

## Application Running Slow

Try:

```plaintext
Speed Mode → Faster: process every 2nd frame
```

Or:

```plaintext
Inference Device → GPU
```

(if available)

---

# ⚠️ Important Note

This project is an **academic demonstration system**.

The system:

- ❌ Does **not** connect to a real government database.
- ❌ Does **not** send real telecom SMS messages.

Instead:

- ✅ Owner mapping uses **mock owner information** entered by users.
- ✅ Demo SMS activity is logged locally for simulation purposes.
