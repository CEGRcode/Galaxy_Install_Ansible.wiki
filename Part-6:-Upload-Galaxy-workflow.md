This Part assumes Part 1 through 6 are already completed and you have a running instance of Galaxy and shedtools and local tools for ChIP-exo pipeline are already installed.

1- Download the workflow to a machine which has a graphical interface to open Galaxy web browser

```
cd Galaxy_Install_Ansible/ephemeris_tool_installation
scp Galaxy-Workflow-pairedPEGR_003.ga your_id@Machine_with_graphical_interface:/foo/
```
2-Open Galaxy through a web browser and navigate to `Wokflow -> import -> browse` and upload the workflow and rename it to `pairedPEGR_003`

