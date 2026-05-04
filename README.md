# PixelSuite UI Test Automation

## 📌 Project Description
This project focuses on performing manual and automated UI testing for the PixelSuite web application.  
The goal is to verify the functionality of various tools provided by the website and identify any defects.

---

## 🛠️ Technologies Used
- Python  
- Playwright  
- OpenPyXL  
- Visual Studio Code  

---

## 📂 Project Structure
test_automation_ui/
├── image_preview_test.py
├── sample.png
├── execution_results.csv
├── results/
│   └── preview_pass.png
├── README.md

---

## ⚙️ Setup Instructions

1. Install Python (version 3.10 or above recommended)

2. Install required packages:
py -m pip install playwright openpyxl

3. Install Playwright browsers:
py -m playwright install

---

## ▶️ How to Run the Test

Run the following command in the terminal:

py image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png"

---

## 📊 Test Execution Output

The test results are stored in:

execution_results.csv

Columns included:
- file_type  
- file_path  
- preview_detected  
- status  
- screenshot  

---

## 🧪 Features Tested

The following features were tested:

- Document Conversion  
- PDF Editing  
- Image Resizing  
- Cropping  
- Compression  
- Image Format Conversion  
- Meme Generation  
- Color Picker  
- Image Rotation  
- Image Flipping  

---

## 📋 Test Case Coverage

- Total Test Cases: 36  
- Includes:
  - Positive test cases  
  - Negative test cases  

---

## 📈 Results Summary

- Several features worked as expected (PASS)  
- Some issues were identified:
  - Missing validation messages  
  - Incorrect format conversion behavior  
  - Acceptance of invalid inputs  

---

## ✅ Conclusion

The application provides useful tools and performs most operations correctly.  
However, improvements are needed in input validation and error handling.

---

## 👤 Author
Biranavy Raveendran