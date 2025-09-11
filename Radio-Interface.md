The Radio Interface area of Wavelog allows you to control radios which are available within the Radio dropdown, at any time you can delete a radio if you no longer require it.

It's possible to interface Wavelog to amateur radio equipment via external APIs at the moment this is possible using the following tools.

These third-party tools require API keys which can be generated from _**Admin -> API**_

## CAT Control

Highly recommend checking the [Third Party Tools](https://github.com/wavelog/Wavelog/wiki/Third-Party-Tools) page on the wiki for a full list of radio interface applications.

We recommend [WavelogGate](https://github.com/wavelog/WaveLogGate) created by Joerg (DJ7NT). This cross-platform tool works on Mac, Windows and Linux and provides a GUI tool to interface FlRig to Wavelog via the API.

Due the fact that Wavelog is a Fork of Cloudlog you also can use some Cloudlog Tools like:  
- [cloudlog-rigctl-interface](https://github.com/Manawyrm/cloudlog-rigctl-interface)
- [CloudlogBashCat](https://github.com/g0wfv/CloudlogBashCat)

## Select the Radio in the QSO Panel

<img width="1356" alt="image" src="https://github.com/wavelog/wavelog/assets/1410708/ff16adf8-e567-4a07-86bc-d3fc24fe99de">

After configuring the Radio, you need to select what you'd like to use for QSOs, to do this go to the QSO area, then the **Station** tab, then find **Radio** this is a drop-down select menu, select the correct radio then Log a QSO, this option will be set as a cookie and will be remembered in till you unselect it or the cookie expires.

## Configuring a callback URL for a radio

This feature allows sending data from Wavelog to a software which is connected to one of the configured radio, allowing new functionalities like clicking an entry in the Bandmap (a.k.a. cluster) and tuning the selected radio to that frequency.

Once the radio devices are properly talking with Wavelog (see the sample code snippet below, or by using any supported third-party software), and listed in the `Hardware Interfaces` page, each radio can be configured with its own callback URL by clicking the `Edit` button.

Whenever an entry in the Bandmap is selected, the callback URL will be notified and whatever client software is used, should tune the radio to such frequency.

By default, the callback URL is the same address which is currently browsing the Wavelog instance, thus `127.0.0.1:54321`. A TCP server should be listening on that machine on port `54321`, where a GET request is performed as soon as an entry in the cluster is selected. The target URL will be something like: `http://127.0.0.1:54321/7010600/cw` to tune the transceiver to 7010.6 KHz in CW mode.

## Sample python code to send radio data to Wavelog

The following code snippet can be used to send data to the Wavelog Radio interface.

### 1. Configuration file

Create a `config.py` file that will store your credentials and settings. A read+write API key must be configured in your account.

```python
wavelog_api_url = "https://wavelog.example.com/api/radio"
wavelog_api_key = "aaBBccDDeeFFgg"
radio_name = "ICOM IC-7850"
```

### 2. Main code

Now you can create the Python code to send data to the Wavelog instance

> [!NOTE]
> This is just a demonstration script, it is not reading frequency from any device. A proper connection routine to the transceiver should be added and some loop or other trigger should be used to send the update to the Wavelog instance

```python
import requests
from datetime import datetime

import config

# Define the URL where to send requests
if (hasattr(config, 'wavelog_api_url') and config.wavelog_api_url):
    WAVELOG_API_URL = config.wavelog_api_url
else:
    raise ValueError("wavelog_api_url is not defined in config.py")

# Check if API key is defined
if (hasattr(config, 'wavelog_api_key') and config.wavelog_api_key):
    WAVELOG_API_KEY = config.wavelog_api_key
else:
    raise ValueError("wavelog_api_key is not defined in config.py")

# Check radio name
if (hasattr(config, 'radio_name') and config.radio_name):
    RADIO_NAME = config.radio_name
else:
    RADIO_NAME = "Python radio"  # Default value

# Define required headers
headers = {
    "Content-Type": "application/json",
    "Accept": "application/json"
}

payload = {
   "key": WAVELOG_API_KEY, 
   "radio": RADIO_NAME,
   "frequency": 14075000,
   "mode": "SSB",
   "power": '', # Optional field defined in watts
   "timestamp": datetime.now().strftime("%Y/%m/%d %H:%M")
}

# Send the POST request
try:
    response = requests.post(WAVELOG_API_URL, json=payload, headers=headers)
    # Check if the request was successful
    if response.status_code == 200:
        print("Request successful!")
        print("Response:", response)
    else:
        print(f"Request failed with status code: {response.status_code}")
        print("Response:", response.text)
except requests.exceptions.RequestException as e:
    print("An error occurred:", e)

```

### 3. Test

Now we can check if everything was set up correctly.

First we need to make sure the python dependencies were installed

```bash
pip install requests
```

Then we can run the script

```bash
python ./main.py
```

If all the parameters in the configuration file were set up correctly, we should see:

```bash
$#> python .\main.py
Request successful!
Response: <Response [200]>
```

And when accessing the `Hardware interfaces` option in the user menu, we should see the new Radio device being listed with the right frequency.