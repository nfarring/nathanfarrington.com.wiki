# Runbook

## Step 1. Setup the workspace for development
1. Create a directory for your repos.

        mkdir ~/workspace
        cd ~/workspace

2. Download the source.

        git clone git@github.com:nfarring/nathanfarrington.com.git
        git clone git@github.com:nfarring/nfarring.github.com.git
        git clone https://github.com/getpelican/pelican-plugins.git

3. Create a Python virtual environment.

        cd ~/workspace/nathanfarrington.com
        python3.6 -m venv venv
        venv/bin/pip3 install -r requirements.txt

## Step 2. Regenerate HTML upon file modification
1. Create a new terminal window.
2. Start the daemon.

    cd ~/workspace/nathanfarrington.com
    venv/bin/pelican -r content

## Step 3. Preview the website locally
1. Create a new terminal window.
2. Start the daemon.

        cd ~/workspace/nathanfarrington.com/output
        ../venv/bin/python -m pelican.server

3. Create a new terminal window.
4. Launch a web browser.

        open "http://localhost:8000"

## Step 4. Publish website
1. Stop all daemons created in previous steps.
2. Generate the website.

        cd ~/workspace/nathanfarrington.com
        rm -rf ~/workspace/nathanfarrington.com/output
        venv/bin/pelican content

