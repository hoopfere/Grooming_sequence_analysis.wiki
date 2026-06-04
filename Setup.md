# Requirements
- uv, a package manager by Astral (https://docs.astral.sh/uv/#installation)
- A way to edit and run Jupyter notebooks, ex. VSCode (https://code.visualstudio.com/)
- Python (uv will help you install this)

## Setting up your environment

1. Download VSCode from this link https://code.visualstudio.com/ and run the installer, 
2. Open VSCode
3. Open the source control tab in the left menu

<img width="51" height="260" alt="image" src="https://github.com/user-attachments/assets/6ce8f4a4-3a85-4ef9-a6d1-25466f255553" />

4. Click "Clone repository". Follow the instructions to login, then choose the grooming_sequence_analysis repository to clone. Choose the repository destination carefully, since it will be hard to move the installation once it's in place.(more info available here: https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)
5. Once the repository is cloned, VSCode will open the project in the window. If it doesn't, click "File", "Open Folder" and navigate to the location that you chose in the previous step, then double-click the folder.

## Python

1. In VSCode click "Terminal" at the top of the screen. Then, "new Terminal". A window will open at the bottom of the screen.

2. Run the following command in the terminal to install `uv`

> `curl -LsSf https://astral.sh/uv/install.sh | sh`

2. If you have Anaconda installed, run "conda deactivate". You may have to do this twice, such that "(base)" is no longer prepended to terminal messages. If you don't have Anaconda, don't worry about this step.

3. Run `uv sync`. `uv` should automatically do a bunch of things: installing Python (or checking for existing Python), installing all of the necessary packages, and creating a virtual environment.

## Running Jupyter Notebooks

1. In VSCode, there's two super useful extensions for Jupyter usage. Click on the four blocks icon on the left menu in VSCode to open extensions.

2. In the search bar, type "Jupyter" and click "Jupyter", then install from the page that pops up. Do the same with "Python".

3. Open up a Jupyter file. Jupyter works from cells, which are chunks of code that you can run individually. They all store their variables in the environment's local memory.

4. In the top right, you should have the option to select a kernel. Click Python environments, and select fly-syntax-nlp as your kernel.

5. To test that everything works. Run the imports at the top of the Jupyter notebook by clicking on the play button.


Congratulations, you are ready to analyze fly data!
