
# 🧾 Automated Answer Sheet Scoring using OCR & Ollama

This project extracts handwritten or printed answers from scanned PDF answer sheets using OCR, evaluates them using an AI model via the Ollama API, and annotates the sheet with ✅ marks and short feedback comments.

---

## 📌 Features

- 📄 Extracts and converts first page of PDF to image
- 🔍 Performs OCR using EasyOCR
- 🔗 Pairs related questions and answers
- 🧠 Sends paired data to Ollama for scoring and short comment
- 🖊️ Annotates the answer sheet with feedback
- 📤 Supports running Ollama via WSL

---

## 🛠️ Setup

1. Clone the repo and install dependencies:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
pip install -r requirements.txt
```

2. Run the notebook:

```bash
jupyter notebook clean_demo_file.ipynb
```

Or open the folder in VS Code:

```bash
code .
```

---

## ✅ Example Output

The model produces:

- A marked answer sheet (e.g., `annotated_output.png`)
- AI-generated feedback like:

```
✓ Correct understanding of topic  
✓ Good structure, lacks depth on point 3  
```

You can modify prompt and behavior via the `get_eval_response()` function.

---

## 📁 File Structure

```
.
├── clean_demo_file.ipynb         # Main notebook
├── requirements.txt              # Dependencies
├── /input_output_images          # Extracted image from PDF and output image marked
├── YANL.pdf                      # Sample input PDF
├── README.md                     # Project overview
└── .gitignore                    # Ignore unnecessary files
```

---

## 📦 Dependencies

- easyocr
- pillow
- opencv-python
- matplotlib
- requests
- pymupdf
- pandas
- numpy

---

## 🐞 Known Issues

- Currently processes only the first page of PDF.
- Handwriting accuracy depends on OCR quality.

## ✅ TODO

- Support for multipage PDFs  
- Add GUI using Gradio or Streamlit  
- Export final marksheet as PDF  

---

## 👨‍💻 Author

Muhammad Irfan  
[LinkedIn](https://www.linkedin.com/in/muhammad-irfan-011120179/) 
