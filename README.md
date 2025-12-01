WEBQR – QR Code Generator & Scanner (Streamlit App)

WEBQR is a lightweight and fast **QR Code Generator and Scanner** built using **Python** and **Streamlit**.
It allows users to generate QR codes from text/links and scan uploaded QR images to extract embedded data.


🚀 Features

QR Code Generator

* Generate QR codes from text, URLs, IDs, contact info, etc.
* Instant QR preview
* Download QR image

QR Code Scanner

* Upload any QR image and decode it
* Supports PNG/JPG/JPEG formats
* Fast & accurate scanning

Clean UI (Streamlit-based)

* Simple interface
* Fast performance
* Mobile-friendly design

🛠 Tech Stack

* **Python 3.x**
* **Streamlit**
* **Segno** (QR generator)
* **Pyzbar** (QR scanner)
* **Pillow (PIL)**


📁 Project Structure

WEBQR/
│── app.py               # Main QR application
│── requirements.txt     # Dependencies
│── .gitignore
│── .streamlit/          # Streamlit config
│── libs/                # Supporting scripts


⚙️ Installation & Run

1. Clone the Repository


git clone https://github.com/your-username/WebQR.git
cd WebQR


2. Create Virtual Environment (Optional but recommended)

python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows


3. Install Dependencies

pip install -r requirements.txt

4. Run the App

streamlit run app.py











