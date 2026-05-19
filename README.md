# ComfyUI Civitai Downloader

A ComfyUI custom node for downloading model files from Civitai and public Hugging Face file URLs directly into ComfyUI model folders.

## Features

- Download Civitai model files with optional API key support.
- Download public Hugging Face files from `blob`, `raw`, or direct `resolve` URLs.
- Choose the target ComfyUI model folder from the node UI.
- Optionally override the saved file name.
- Skips downloads when the target file already exists.

## Installation

Clone this repository into your ComfyUI `custom_nodes` directory:

```bash
git clone https://github.com/AnqiPudding/ComfyUI-Civitai-Downloader.git
```

Restart ComfyUI after installing.

## Usage

Add the `Civitai / Hugging Face Model Downloader` node from `model/download`.

Inputs:

- `download_url`: Civitai download API URL or a public Hugging Face file URL.
- `model_type`: target ComfyUI model folder, such as `checkpoints`, `loras`, `vae`, or `controlnet`.
- `api_key`: optional Civitai API key for restricted downloads.
- `file_name`: optional output file name override.

## Requirements

Dependencies are listed in `requirements.txt`.
