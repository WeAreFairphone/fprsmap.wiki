## 1. Installation

First, make sure, you have [Python](https://www.python.org/downloads/) installed. Version `3.7.1` is confirmed to be working.

Then run `pip install -r requirements.txt` and you are ready to start.

## 2. Show the map in your browser

1. Run the two Python scripts in the `scripts` directory.
1. Create a `data/.env` file with `CARTO_API_KEY=<insert the API key here>`
1. Open a command line window in the map's root directory.
2. Run `python serve.py` to start a local development server (which inserts the key from the `.env` file into `main.js`).
3. Visit [localhost:8000](http://localhost:8000/).

Note: If you try running this on a Windows machine, you might encounter problems with the character encoding. To solve this, simply execute `chcp 65001` in your current PowerShell/cmd window.