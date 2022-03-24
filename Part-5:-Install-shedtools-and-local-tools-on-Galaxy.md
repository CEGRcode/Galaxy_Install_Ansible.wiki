## Install Galaxy tools

This Wiki page assumes you already finished Part 1, Part 2, Part 3 and Part 4. So, you have a working Galaxy. In this section, tools of ChIP-exo pipeline which are available on Galaxy Shedtools are going to be installed with `Ephemeris` (~30min)


### Install tools avaiable on Galaxy toolshed:
login to Galaxy machine as `ubuntu` user:

```
virtualenv -p python3 ~/ephemeris_venv

## Install Galaxy tools 
. ~/ephemeris_venv/bin/activate

pip install ephemeris

shed-tools install -g https://your-galaxy -a <api-key> -t pairedPEGR003_tools.yml
```

where api-key can be found in Galaxy web interface under `Admin->Users`
and the pairedPEGR003_tools.yml is under `ephemeris_tool_installation` folder in this repository.

### Install tools not available on Galaxy toolshed:

After you are done with installing tools available in Galaxy shedtools, local tools needs to be installed. Follow the README files of the below 4 repositories to install them.

https://github.com/CEGRcode/scriptmanager-galaxy_tools

https://github.com/CEGRcode/pegr-galaxy_tools ->branch py3

https://github.com/CEGRcode/stencil-galaxy_tools

https://github.com/CEGRcode/ChIP_general-galaxy_tools
