# Atlas Legacy

### An experimental browser-based AI assistant by Atlas.dev

Atlas Legacy is an archived generation of Atlas, an experimental AI project exploring browser-based artificial intelligence, model integration, memory systems and interactive AI controls.

This repository preserves an earlier version of Atlas and makes it available for developers and enthusiasts to explore, learn from and build upon.

**This is the Legacy edition, not the current development version of Atlas.**

---

## Screenshots

### Main interface

![Atlas Legacy chat interface](atlas-legacy-home.png)

### Operator console

![Atlas Legacy operator console](atlas-legacy-console.png)

---

## Features

### AI Chat Interface
- Browser-based conversational interface.
- Streaming AI responses.
- Model selection and loading.
- Token generation speed indicator.
- Chat controls and conversation clearing.

### Local AI Inference
Atlas is designed to run selected language models directly in the browser.

Supported inference technologies include:
- Hugging Face Transformers.js
- MLC WebLLM
- WebGPU acceleration where supported.
- CPU fallback options for selected models.

### Model Support
- Built-in model catalogue.
- Support for compatible ONNX model files.
- Ability to load your own model files.
- Model-specific configuration and precision options.

### Operator Console
The operator console provides controls for experimenting with Atlas's behaviour.

It includes:
- Supervised and autonomous modes.
- Self-edit connection controls.
- Memory and knowledge management.
- Personality and configuration controls.
- Selective data reset and full reset options.

### Model File Editor
Atlas includes a browser-based Python environment powered by Pyodide.

It allows users to:
- Load model folders and files.
- Inspect model configuration.
- Run Python scripts against loaded files.
- Experiment with model-related data.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Interface and styling |
| JavaScript | Application logic |
| Transformers.js | AI inference |
| MLC WebLLM | WebGPU-based inference |
| ONNX | Model format support |
| Pyodide | Python in the browser |
| WebGPU | Hardware acceleration |

---

## Getting Started

1. Download `index.html` from this repository.
2. Serve the file through a local web server or HTTPS static host.
3. Open Atlas in a compatible modern browser.
4. Select one of the available models or load compatible ONNX model files.
5. Allow the required model files to download and initialise.
6. Start chatting.

**Note:** Runtime libraries and model files are downloaded from external sources. An internet connection is needed to load these resources. Model compatibility and performance depend on your browser and hardware.

Custom model uploads require compatible ONNX-format files. A standalone `.safetensors` or `.gguf` file is not sufficient.

---

## Project Status

**Status: Archived**

This repository represents an earlier generation of Atlas.

It is published for educational purposes, experimentation and community exploration. Features and compatibility may vary between browsers and hardware configurations.

The current Atlas development project is maintained separately and is not included in this repository.

---

## About Atlas.dev

Atlas.dev is an independent development brand focused on websites, web applications and experimental AI projects.

**Building ideas into working products.**

---

## Licence

This project is released under the MIT Licence.

See [LICENSE](LICENSE) for details.
