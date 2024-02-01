![](imge_from_wavelog_missing)

The Radio Interface area of Wavelog allows you to control radios which are available within the Radio dropdown, at any time you can delete a radio if you no longer require it.

It's possible to interface Wavelog to amateur radio equipment via external APIs at the moment this is possible using the following tools.

These third-party tools require API keys which can be generated from _**Admin -> API**_

## CAT Control

Highly recommend checking the [Third Party Tools](https://github.com/wavelog/Wavelog/wiki/Third-Party-Tools) page on the wiki for a full list of radio interface applications.

### Linux & Mac CAT Control

If you use Linux, Mac or just hate Omni-Rig then Tobias (DL4TMA) has made a script called [wavelog-rigctl-interface](https://github.com/Manawyrm/wavelog-rigctl-interface) this interfaces rigctl to Wavelogs CAT API. This script requires PHP-CLI to be installed.  If you would like a pure Bash version, Tony (G0WFV) has you covered with [WavelogBashCat](https://github.com/g0wfv/WavelogBashCat) which also synchronises Wavelog with rigctld.

Another tool is [WavelogGate](https://github.com/wavelog/WaveLogGate) created by Joerg (DJ7NT) this cross-platform tool works on Mac & Windows and provides a GUI tool to interface FlRig to Wavelog via the API.

## Select the Radio in the QSO Panel

<img width="1356" alt="image" src="https://github.com/wavelog/wavelog/assets/1410708/ff16adf8-e567-4a07-86bc-d3fc24fe99de">


After configuring the Radio, you need to select what you'd like to use for QSOs, to do this go to the QSO area, then the **Station** tab, then find **Radio** this is a drop-down select menu, select the correct radio then Log a QSO, this option will be set as a cookie and will be remembered in till you unselect it or the cookie expires.
