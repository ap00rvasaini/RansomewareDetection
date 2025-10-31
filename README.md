🚀 Quick Start Guide
Prerequisites
Ensure you have the following installed:

Python 3.12+
Google Colab Account (recommended) or local Jupyter environment

Step-by-Step Setup

Step 1: Clone the Repository
bashgit clone https://github.com/ap00rvasaini/RansomwareDetection.git

Step 2: Get Your ngrok Auth Token
Go to ngrok.com and sign up for a free account
Navigate to Dashboard → Your Authtoken
Copy your authtoken (it looks like: 2abc...xyz123)

Step 3: Open the Notebook
Google Colab (Recommended)

Open the notebook file ransomware.ipynb in Google Colab, run all cells
Click on File → Upload and select the dataset file Annex A - Dataset with 50 chosen features.csv

Step 4: paste your ngrok auth token when prompted

============================================================
✅ WEB APP IS LIVE!
============================================================

🌐 Public URL: https://xxxx-xx-xxx-xxx-xxx.ngrok.io

⏹️  Press Ctrl+C to stop the server
============================================================

**Copy the Public URL** and open it in your browser!


step 5: once you open the public URL, you'll see the ransomware detection interface:
<img width="602" height="313" alt="image" src="https://github.com/user-attachments/assets/63e83a82-db39-471f-b8ea-0c9a082966d8" />

1. Click on the **"Upload CSV File"** box or drag-and-drop your test CSV
2. Select a CSV file containing malware samples for analysis
3. Click **"🔍 Analyze File"** button

View Analysis Results

The system will display:
- Total Samples Analyzed
- Unique Classes Detected
- Detailed per-sample classification with confidence scores

**Sample Test CSV**

A synthetic test file is generated automatically: `synthetic_ransomware_test_input.csv`

You can download and use this for testing!
