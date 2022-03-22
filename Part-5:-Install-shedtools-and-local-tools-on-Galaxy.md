This Wiki page assumes you already finished Part 1, Part 2, Part 3 and Part 4. So, you have a working Galaxy. In this section, tools of ChIP-exo pipeline which are available on Galaxy Shedtools are going to be installed with `Ephemeris` (~30min)


login to Galaxy machine as `ubuntu` user:

```
virtualenv -p python3 ~/ephemeris_venv

. ~/ephemeris_venv/bin/activate

pip install ephemeris

shed-tools install -g https://your-galaxy -a <api-key> -t pairedPEGR003_tools.yml
```

where api-key can be found in Galaxy web interface under `Admin->Users`
and the pairedPEGR003_tools.yml is under `ephemeris_tool_installation` folder in this repository.

After you are done with installing tools available in Galaxy shedtools, local tools needs to be installed. Follow the README files of the below 3 repositories to install them.

1- https://github.com/CEGRcode/scriptmanager-galaxy_tools

2- https://github.com/CEGRcode/pegr-galaxy_tools

3- https://github.com/CEGRcode/general-galaxy_tools
