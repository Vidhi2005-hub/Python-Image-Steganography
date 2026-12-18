# Steganography Web App

A Flask web application for hiding and revealing encrypted secret messages inside images using Least Significant Bit (LSB) steganography and Fernet symmetric encryption.

## Features

- **Encode (`/encode`):** Encrypts a secret message with your secret key (Fernet via `cryptography`), embeds the encrypted bits into the least significant bits of an uploaded image, and downloads the resulting PNG (`encoded_image.png`).
- **Decode (`/decode`):** Extracts the embedded bits from an encoded image and decrypts the original message using the matching secret key.
- **Home (`/`)**: Navigation landing page linking to the Encode and Decode workflows.

## Project Structure

```text
steganography_app/
├── app.py               # Flask routes, LSB encode/decode, and Fernet encryption
├── requirements.txt     # Python dependencies (Flask, Pillow, numpy, cryptography)
├── run.bat              # Windows one-click launcher (runs on port 5002)
├── static/
│   ├── style.css
│   └── decode.css
├── templates/
│   ├── home.html
│   ├── encode.html
│   └── decode.html
└── uploads/             # Uploaded and generated PNG images
```

## Quick Start (Windows)

Double-click `run.bat` (or run it from Command Prompt):

```bat
cd C:\Users\admin\Desktop\steganography_app
run.bat
```

It creates `venv` and installs `requirements.txt` if needed, starts the Flask server on `http://127.0.0.1:5002`, and opens it in your browser. Keep the terminal window open while using the app.

## Manual Start (PowerShell)

1. Create/activate the virtual environment and install dependencies:

```powershell
cd 'C:\Users\admin\Desktop\steganography_app'
python -m venv venv
& '.\venv\Scripts\Activate.ps1'
pip install -r requirements.txt
```

2. Run the app:

```powershell
python app.py 5002
```

3. Open `http://127.0.0.1:5002` in your browser (running `python app.py` without a port argument defaults to port `5000`).

## How to Use

1. Go to **Encode a Message**, choose an image, type your secret message and secret key, and submit to download `encoded_image.png`.
2. Go to **Decode a Message**, upload the downloaded `encoded_image.png`, enter the same secret key, and submit to reveal the hidden message.
