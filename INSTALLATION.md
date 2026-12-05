# Adél — installation and first test

This guide explains how to run the purchased Adél voice model with the current Piper TTS Python package on Linux or Windows.

Adél is supplied as two matching files:

- **Adel.onnx** — the voice model
- **Adel.onnx.json** — the model configuration

Keep both files in the same folder. The configuration filename must remain exactly **Adel.onnx.json**.

## 1. Extract the purchased ZIP

Extract the ZIP you received from Ko-fi into a folder you can find easily, for example:

- Linux: `~/voices/adel/`
- Windows: `C:\voices\adel\`

For the commercial package, keep the included licence document with your purchase records. The licence governs the permitted use of generated audio and the model files.

## 2. Install Piper on Linux

Open a terminal and run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install piper-tts
```

Change to the folder containing the two Adél files, or use their full paths in the command below.

## 3. Install Piper on Windows

Open PowerShell in a working folder and run:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install piper-tts
```

You can run Piper through the virtual environment's Python executable without activating the environment.

## 4. Generate a test WAV

Run the command from the folder containing the Adél model files.

### Linux

```bash
python -m piper \
  -m ./Adel.onnx \
  -c ./Adel.onnx.json \
  -f ./Adel-test.wav \
  -- "Dobrý den, tohle je test českého hlasu Adél."
```

### Windows PowerShell

```powershell
.\.venv\Scripts\python.exe -m piper -m .\Adel.onnx -c .\Adel.onnx.json -f .\Adel-test.wav -- "Dobrý den, tohle je test českého hlasu Adél."
```

The command creates **Adel-test.wav** in the current folder. Open the WAV file in your audio player to listen to the result.

## 5. Troubleshooting

**Piper cannot find the model**

Check that the command points to the exact location of Adel.onnx. Use an absolute path if needed.

**Piper cannot find or read the configuration**

Keep Adel.onnx.json beside Adel.onnx, preserve the filename, and pass it with the -c option.

**The command says that the Piper module is missing**

Make sure you are using the Python interpreter from the environment where you installed the package:

- Linux: activate the environment with source .venv/bin/activate.
- Windows: call .\.venv\Scripts\python.exe -m piper.

**The WAV plays, but pronunciation or rhythm differs from the preview**

Text normalization, punctuation, unusual names and synthesis settings can affect the result. Try a short, clearly punctuated Czech sentence first.

## 6. Home Assistant and other integrations

This guide tests the model directly with Piper. Home Assistant installations normally run Piper through a compatible Wyoming/Piper service or add-on. Copy both model files into the voice directory used by that Piper service, then follow the setup instructions for the specific add-on or service you use. The exact directory and restart procedure depend on your installation.

## Compatibility and licence

The guide uses the standard piper-tts Python package and a local ONNX model. You do not need a cloud TTS account for this local command-line test.

Your licence governs how you may use generated recordings. It does not permit resale, rental, sharing or public redistribution of the Adél model files. Refer to the licence document supplied with your purchase.

## Official Piper references

- [Piper command-line documentation](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/CLI.md)
- [Piper Python API documentation](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/API_PYTHON.md)
