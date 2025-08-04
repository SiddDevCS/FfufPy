# FuzzPython - Ffuf endpoints scanner, recreated in python

---

I tried remaking the famous ffuf endpoint scanner, using mainly the requests library. The program is available here for copy paste:

```python
# Ffuf in Py! - Made by SiddDevCS on GitHub

# Imports
import requests
from urllib.parse import urljoin

# Functions for main loop
def Fuzz(url_to_fuzz):
    try:
        # ----------------- [] CHECK URL LOGIC -----------------
        response = requests.get(url_to_fuzz, timeout=5)
        # print("Response:", response.status_code, "\n")
        # print("Content:", response.text[:200], "\n")  # print first 200 chars

        print("INFO: [+] Checking if URL is valid.")

        if response.status_code == 200 and response.text:
            print("INFO: [+] URL is valid.\n")

        # ----------------- [] FUZZ -----------------
        """What do we need to do:
        1. Get the full url, make sure its added with /FUZZ
        2. Get each word out of the wordlist
        3. Then make requests to the url, and increment the word from the wordlist to the url
        4. Return response, 400? 404? 200?
        5. Return in pretty response
        """

        url_to_fuzz_wfuzz = join_fuzz_url(url_to_fuzz)
        print("INFO: [+] FUZZ url: ", url_to_fuzz_wfuzz)

        # Load wordlist
        with open("test_wordlist.txt", "r") as f:
            words = [line.strip() for line in f if line.strip()]

        # Replace /FUZZ with each word
        for word in words:
            fuzzed_url = url_to_fuzz_wfuzz.replace("FUZZ", word)
            try:
                response = requests.get(fuzzed_url, timeout=5)
                print(f"INFO: [+] [{response.status_code}] {fuzzed_url}")
            except requests.exceptions.RequestException:
                print(f"[ERROR] Could not reach {fuzzed_url}")


    except requests.exceptions.Timeout:
        print("The request timed out!", "\n")
    except requests.exceptions.RequestException as e:
        print(f"An error occurred: {e}", "\n")

def join_fuzz_url(url_to_fuzz):
    # print("INFO: [+]", urljoin(url_to_fuzz.rstrip('/') + '/', 'FUZZ'))
    return urljoin(url_to_fuzz.rstrip('/') + '/', 'FUZZ')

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
            print("\n\nLet's FUZZ!\nPlease have some patience while the website provided is being FUZZED!")
            print("\n====================================================================================\n")
            print("Info while FUZZING: \n")
            # Add fuzzing logic here
            Fuzz(url_to_fuzz)
            # TODO: When done it goes back to get a url, so fix this later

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

# Example Usage:

```bash
(venv) siddharthsehgal@192 FuzzPython % python3 main.py


=== Ffuf in Py! ===
Made by SiddDevCS on GitHub
=========================

Enter a URL to fuzz (must start with 'https://')
Or type '1' to exit:
> https://example.com/


Let's FUZZ!
Please have some patience while the website provided is being FUZZED!

====================================================================================

Info while FUZZING: 

INFO: [+] Checking if URL is valid.
INFO: [+] URL is valid.

INFO: [+] FUZZ url:  https://example.com/FUZZ
INFO: [+] [404] https://example.com/api
INFO: [+] [404] https://example.com/api1
INFO: [+] [404] https://example.com/api2
```

---