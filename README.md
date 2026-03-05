Support Ticket Search System

Support Ticket Search System — TF-IDF + Inverted Index A Flask-based web application that allows users to describe a support issue in plain English and instantly find the most relevant matching ticket from a knowledge base. The system uses TF-IDF vectorisation, an inverted index for candidate retrieval, and cosine similarity for ranking — providing transparent, explainable results at every phase of the search pipeline.

About Me
Author: Ranjini R
Roll No: 2303121034
Department: Information Science and Engineering

Live Demo
https://support-ticket-search-2.onrender.com/   

Features
-Natural language search for support tickets
-TF-IDF vectorization for document representation
-Inverted index for efficient search
-Cosine similarity ranking
-Web interface using Flask
-Displays ranked results with similarity scores

Technologies used in the project:
Python 3.x
Flask — web framework
scikit-learn — TF-IDF vectorisation and cosine similarity
NLTK — tokenisation, lemmatisation, stop word removal
NumPy — vector operations
Gunicorn — production WSGI server (for deployment)
HTML / CSS / JavaScript — frontend interface

Installation
1.Ensure Python 3.x is installed on your system.
2.Create a virtual environment (recommended)
python -m venv venv
3.Activate the virtual environment
Windows
venv\Scripts\activate
Mac / Linux
source venv/bin/activate
4.Install the required dependencies
pip install -r requirements.txt
Run Locally
Clone the project
  git clone  https://github.com/ranjianu/support-ticket-search
 to the project directory
 cd support-ticket-search
Install dependencies
  pip install -r requirements.txt
Start the server
  python app.py
Open your browser and visit
  http://localhost:8080
The Support Ticket Search System interface will appear, where you can enter a query and retrieve relevant support tickets.
Deployment
The application is deployed using Render with Gunicorn as the production server.
Live deployment:
https://support-ticket-search.onrender.com
API Reference
Method	Route	Description
GET	/	Displays the search interface
POST	/search	Accepts search query and returns ranked tickets
Example request
{ "query": "internet not working", "top_k": 3 }
Usage/Examples
Example ticket format in tickets.txt
T001|Internet connection not working|Restart router and check cable connections
Example query
wifi not connecting
The system returns the most relevant support tickets.
Documentation
Project Structure
project-folder/
├── app.py
├── assign.py
├── tickets.txt
├── requirements.txt
├── README.md
├── .gitignore
├── screenshots/
│   ├── homepage.png
│   ├── results.png
└── templates/
    └── index.html

Screenshots
1. Application Homepage (Live)
 
2. Search Results
 
Authors
Ranjini R
Department: Information Science and Engineering
Support
If you find this project useful or want to improve it, feel free to open an issue or contribute.
License
This project is for educational and academic purposes.
