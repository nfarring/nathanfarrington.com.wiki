# Runbook

## Setup the workspace
1. Create a directory for your repos.

        mkdir ~/workspace
        cd ~/workspace

2. Download the source.

        git clone git@github.com:nfarring/nathanfarrington.com.git
        git clone git@github.com:nfarring/nfarring.github.com.git
        git clone https://github.com/getpelican/pelican-plugins.git

3. Install Python.

        cd ~/workspace/nathanfarrington.com
        python3.6 -m venv venv
        venv/bin/pip3 install -r requirements.txt

## Compile the HTML
    make html

## Preview the website locally
1. Launch a web server.

        make serve

2. Open a new terminal window. Launch a web browser.

        open "http://localhost:8000"