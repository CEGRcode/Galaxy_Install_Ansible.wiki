Installing ChIP-exo pipeline tools:

A. Tools of the pipeline that are available on Galaxy tool-shed can be installed through command line using Ephemeris package as the following:

1. `virtualenv -p python3 ~/ephemeris_venv`

2. `. ~/ephemeris_venv/bin/activate`

3. `pip install ephemeris`

4. `shed-tools install -g https://your-galaxy -a <api-key> -t pairedPEGR003_tools.yml`

where api-key can be found in Galaxy web interface under `Admin->Users`
and the pairedPEGR003_tools.yml is included in the repository.

B. Local tools are available in CEGR repository and can be downloaded using git clone.

1- https://github.com/CEGRcode/scriptmanager-galaxy_tools

2- https://github.com/CEGRcode/pegr-galaxy_tools

3- https://github.com/CEGRcode/general-galaxy_tools

Installation instructions are given within each repository