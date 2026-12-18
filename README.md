# Offline-GenAI-Chatbot
An AI-based chatbot that answers user questions in simple English using the SmolLM2 language model. It works locally after downloading the model and supports follow-up questions using chat history.

## Project Overview

The **Offline GenAI Chatbot** is a simple AI teaching assistant built using the `SmolLM2-360M-Instruct` language model from Hugging Face. It answers questions in simple English and can use recent conversation history to provide follow-up answers.

The model is downloaded and saved locally. After the model files have been downloaded successfully, the chatbot can load the model from the local `smollm2_model` folder without downloading it again.

## Features

- Answers questions using a small instruction-tuned language model.
- Explains concepts in simple English.
- Supports follow-up questions using conversation history.
- Provides an interactive command-line chat.
- `/reset` clears the conversation history.
- `/exit` stops the chatbot.
- Loads the saved model locally.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face SmolLM2-360M-Instruct

## Project Structure

```text
AI_Project/
├── AI_Project.ipynb
├── AI_Project.Rmd
└── smollm2_model/
    ├── model files
    └── tokenizer files
```

The `smollm2_model` folder is created when the model is downloaded and saved. The model files are not included in this project by default.

## Requirements

- Python 3.10 or later recommended
- pip
- Internet connection for the first model download
- Sufficient RAM and disk space for the model and Python packages

## Installation

1. Open a terminal in the project folder.
2. Install or upgrade pip:

```bash
python -m pip install --upgrade pip
```

3. Install CPU version of PyTorch:

```bash
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
```

4. Install Transformers:

```bash
python -m pip install --upgrade transformers
```

## How to Run

1. Open `AI_Project.ipynb` in Jupyter Notebook or VS Code.
2. Run the notebook cells in order.
3. The first model-download cell downloads the tokenizer and model from Hugging Face.
4. The model and tokenizer are saved in the `smollm2_model` folder.
5. Run the model-loading cell to load the saved files.
6. Run the chatbot function and test cells.
7. Run the final interactive chatbot cell to start chatting.

For later runs, keep the `smollm2_model` folder in the project directory. The local-loading code uses `local_files_only=True`, so it expects the model files to be present.

## Chat Commands

| Command | Description |
|---|---|
| `/reset` | Clears the current conversation history |
| `/exit` | Exits the chatbot |

## Conversation History

The chatbot keeps recent messages to support follow-up questions. The response function uses up to the most recent six history messages. The interactive chat also limits stored history to twelve messages.

## Model Configuration

- Model: `HuggingFaceTB/SmolLM2-360M-Instruct`
- Device: CPU
- Maximum new tokens: 120
- Temperature: 0.7
- Top-p: 0.9
- Repetition penalty: 1.1

These settings are defined in the project code and can be adjusted if required.

## Notes and Limitations

- An internet connection is required for the initial model download.
- The model must be saved locally before using local-only loading.
- Response quality and speed depend on the computer's available memory and processing power.
- The chatbot may sometimes generate incorrect or incomplete answers. Verify important information.
- The interactive chatbot uses terminal input and output.

## Author

## Shubhangi Kharde
