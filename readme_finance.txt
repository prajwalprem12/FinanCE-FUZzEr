API Fuzz Testing – Finance Module (Quick Guide)

1. Requirements

* Python 3.x installed

2. Setup

* Open terminal in project folder
* Run:
  python -m venv venv
  venv\Scripts\activate

3. Install Dependencies

* pip install -r requirements.txt

4. Run Finance API

* python app.py
* Runs on: http://127.0.0.1:5000/transfer

5. Configure Fuzzer

* Open config.py
* Set:
  API_URL = "http://127.0.0.1:5000/transfer"

6. Run Fuzzer

* python main.py

7. Output

* Terminal shows results
* Logs saved in results.csv

Notes:

* Tests financial transaction inputs (amount, account_id)
* Detects logic flaws, crashes, validation issues
* Run only this API (do not run retail at same time)

For educational use only.
