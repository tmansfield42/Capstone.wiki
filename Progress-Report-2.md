# Documentation for Progress Report 2

### This page covers some of our progress we have made since beginning Spring semester

___

**1 - Designing the network scanner**

We switched our device to an Intel NUC and had to install kali linux to this machine. You can find Kali iso's on [this](https://www.kali.org/) page.

Once Kali is installed, we cloned this repo and began working on a temporary backend for the pi to communicate with.


- Ensure all files from [ProbePoint Scripts](https://github.com/tmansfield42/Capstone/tree/main/probepoint) are saved to the local machine. 

- Install PyYAML v6.0: ```pip install "PyYAML==6.0"```

- ```main.py``` must be run in a venv sandbox environment. To do this follow these instructions:

```
sudo apt update
sudo apt install -y python3-venv python3-pip
python3 -m venv .venv
source .venv/bin/activate
```
- run ```sudo python3 main.py``` in the ProbePoint directory

___

**2 - Designing the backend**

To make the backend before we had AWS, we created a simple python http server that accepts POST requests from our scanner. The scanner would produce .json files and then send POST requests to our python server. 

Setting up the python server:

- Install flask ```pip install flask requests```

- Create ```server.py```

```
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/scan", methods=["POST"])
def receive_scan():
    data = request.get_json()

    if not data:
        return jsonify({"error": "No data received"}), 400

    print("Data received:", data)

    return jsonify({"status": "success"}), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=True)
```

- Run the server ```python server.py```

- Send POST request to the server with .json data

```
curl -X POST http://127.0.0.1:5000/scan \
  -H "Content-Type: application/json" \
  -d @scan_results_1.json
```

From here we could process the data using our NVD script and produce a .pdf using the same methods we used in Progress Report 2. 
___

# Next Steps

From here, we are going to build the same infrastructure in AWS, where the processing and backend will be hosted in the cloud instead of on a local machine. We will utilize Lambda functions and API Gateway to make this happen. From that point onwards, we can shift our focus towards the Risk Model and honing in on finalizing the project!
___ 

# Troubleshooting

- We had an issue where we couldn't actually get Kali linux to install, something with OpenWRT and our old router was causing issues and Kali couldn't install all the necessary packages and would fail on install. To solve this, we torrented kali using the official kali website's .torrent link. This caused other issues with all of the text being a garbled mess. We fixed this by:


```nano /etc/default/grub```

change: ```GRUB_CMDLINE_LINUX_DEFAULT="quiet"``` to ```GRUB_CMDLINE_LINUX_DEFAULT="quiet nomodeset"``` 

```update-grub```

