# Setup guide: Python, VS Code and Groq

This guide takes about 20 minutes. At the end you will have Python, a code editor, a project folder, a Groq API key, and the BrightCart app running on your computer.

| You will install | What it is for |
| --- | --- |
| Python | Runs the project code |
| VS Code | Where you open and edit the code |
| A terminal | Where you type commands (built into VS Code) |
| A Groq API key | Lets the app call the AI model |

## Step 1: Install Python

1. Go to [python.org/downloads](https://www.python.org/downloads/) and click the yellow Download button.
2. Open the file you downloaded.
3. **Windows only:** on the first screen, tick **Add python.exe to PATH**, then click Install Now.
4. **Mac:** click Continue through the screens and finish the install.

To check it worked, you will run `python --version` in Step 3. Use Python 3.10 or newer.

## Step 2: Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com/) and click Download.
2. Open the file and follow the installer. Keep the default options.
3. Open VS Code. Click the Extensions icon on the left bar, search for **Python**, and install the one by Microsoft.

## Step 3: Open the terminal and make the project folder

1. In VS Code, click Terminal in the top menu, then New Terminal. A panel opens at the bottom.
2. Check Python by typing this and pressing Enter. You should see a version number.

   ```
   python --version
   ```

   On Mac, if this fails, use `python3 --version` and use `python3` in place of `python` in every step below.
3. Make the project folder and go into it:

   ```
   mkdir brightcart-agent
   cd brightcart-agent
   ```

4. In VS Code, click File, then Open Folder, and choose `brightcart-agent`.
5. Download the project files from the course page (link is on the lecture page) into this folder. You should see `app.py`, `classify.py`, `tools.py`, `orders.json`, `policy.md` and `requirements.txt`.

Illustration of the finished project folder:

![Project folder with six files plus .env](images/folder.png)

## Step 4: Get a Groq API key

1. Go to [console.groq.com](https://console.groq.com/) and sign up or log in.
2. Open [API Keys](https://console.groq.com/keys) and click Create API Key.
3. Give it a name, such as `brightcart`, and click Submit.
4. Copy the key now. Groq shows it only once.
5. In VS Code, create a new file named `.env` in the project folder. Add this one line, with your key in place of the text after the equals sign:

   ```
   GROQ_API_KEY=paste-your-key-here
   ```

Never share this key, post it online or put it on a slide.

Illustration of the `.env` file:

![The .env file with one line holding the Groq key](images/env-file.png)

## Step 5: Install packages and check everything works

1. In the terminal, install the packages the project needs:

   ```
   pip install -r requirements.txt
   ```

   This takes a few minutes. Use `pip3` on Mac if `pip` is not found.
2. Start the app:

   ```
   streamlit run app.py
   ```

3. Your browser opens the BrightCart app. If it does not, open the address the terminal prints, usually `http://localhost:8501`.
4. To stop the app, click the terminal and press Ctrl + C.

Illustration of what the terminal looks like through these steps. Your version numbers can differ:

![Terminal showing the commands from steps 3 and 5](images/terminal-check.png)

## If something goes wrong

| You see | Fix |
| --- | --- |
| `python` is not recognized (Windows) | Reinstall Python and tick Add python.exe to PATH |
| `command not found: python` (Mac) | Use `python3` and `pip3` |
| `streamlit` is not recognized | Run `pip install -r requirements.txt` again in the project folder |
| Invalid API key or 401 error | Check the `.env` file: no spaces or quotes around the key, and the file is in the project folder |
| Nothing opens in the browser | Open `http://localhost:8501` yourself |
