# FuzzPython - Ffuf endpoints scanner, recreated in python

---

I tried remaking the famous ffuf endpoint scanner, using mainly the requests library. The program is available here for copy paste:

```python
# Ffuf in Py! - Made by SiddDevCS on GitHub

# Imports
import requests

# Functions for main loop
def Fuzz(url_to_fuzz):
    try:
        response = requests.get(url_to_fuzz, timeout=5)
        print("Response:", response.status_code, "\n")
        print("Content:", response.text[:200], "\n")  # print first 200 chars
    except requests.exceptions.Timeout:
        print("The request timed out!", "\n")
    except requests.exceptions.RequestException as e:
        print(f"An error occurred: {e}", "\n")

# Main Loop
def main():
    print("\n\n=== Ffuf in Py! ===")
    print("Made by SiddDevCS on GitHub")
    print("=========================\n")

    while True:
        url_to_fuzz = input("Enter a URL to fuzz (must start with 'https://')\nOr type '1' to exit:\n> ").strip()

        if url_to_fuzz == '1':
            print("Bye :)")
            break

        if url_to_fuzz.startswith("https://"):
            print("The URL provided is valid and will be FUZZED!")
            print("Let's FUZZ!\nPlease have some patience while the website provided is being FUZZED!\n\n")
            # Add fuzzing logic here
            Fuzz(url_to_fuzz)
            # When done it goes back to get a url, so fix this later

        else:
            print("Invalid URL! Please use a valid and secure 'https://' URL.\n")

# Run the program
if __name__ == "__main__":
    main()
```

---

Or if you prefer cloning:

1. Clone the repository

```bash
git clone https://github.com/SiddDevCS/FfufPy
```

2. Navigate and set up env

```bash
cd FfufPy/
python3 -m venv venv
source venv/bin/activate
pip install -r -requirements.txt
```

3. Run

```bash
python3 main.py
```

> Note: This project is still in progress!

---