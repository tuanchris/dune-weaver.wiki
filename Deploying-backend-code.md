## There are two modes of deployment for backend code: **Docker** and **Python script**. If you are using any of the following supported devices, it is recommended to use Docker. Ensure that the OS is **64-bit**.

## Supported Devices
- Raspberry Pi 3B, 4, 5
- Raspberry Pi Zero 2W
- Any other PC/Mac (Python script deployment only)
---

## Setting Up a Raspberry Pi
Setting up a Raspberry Pi should be straightforward. The recommended way is to use [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

### Steps:
1. **Download and install** Raspberry Pi Imager.
2. **Select** your hardware, Raspberry Pi OS (64-bit), and your SD card.

   ![image](https://github.com/user-attachments/assets/eef5c900-3c6d-4b8d-97b9-3e06c158aa2a)

3. **Configure advanced options**:
   - Enable SSH
   - Configure Wi-Fi credentials

   ![image](https://github.com/user-attachments/assets/5660e8d9-e433-440f-a0d3-903ac6b0699d)

4. **Write the image** to your SD card.

---

## SSH into Your Raspberry Pi
SSH allows you to remotely access your Raspberry Pi for setup and maintenance.

### Steps:
1. Insert the SD card into the Raspberry Pi and power it on.
2. You can connect to your Raspberry Pi using its hostname instead of an IP address. By default, you can use `raspberrypi.local`.
3. Open a terminal and connect via SSH:
   ```sh
   ssh pi@raspberrypi.local
   ```
4. When prompted, enter the default password (`raspberry`) or the one you configured during setup.
5. Disable WLAN Power Save:
   ```sh
   sudo nmcli connection
   sudo nmcli connection modify <connection_name> 802-11-wireless.powersave 2 #Fill in connection name from previous step
   sudo reboot
   ```



6. Update and upgrade your pi (highly recommended)
   ```sh
   sudo apt update
   sudo apt full-upgrade
   sudo reboot
   ```

---

## Docker Deployment
Using Docker for deployment provides several advantages:
- **Automatic Restart**: Services will restart after power outages.
- **Auto-Update Feature**: Software can be updated directly from the browser.

### Install Docker on Raspberry Pi
1. Install Docker:
   ```sh
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   ```
2. Add your user to the Docker group to run Docker without `sudo`:
   ```sh
   sudo usermod -aG docker $USER
   ```
3. **Important:** You need to log out and log back in for the group changes to take effect.
   ```sh
   exit
   ```
   Then reconnect via SSH:
   ```sh
   ssh pi@<your-pi-ip-address>
   ```
4. Verify Docker is installed correctly:
   ```sh
   docker --version
   ```

### Deploying Dune Weaver Using Docker Compose
Instead of manually running Docker commands, use the provided `docker-compose.yml` file to deploy Dune Weaver.

1. Clone the Dune Weaver repository:
   ```sh
   git clone https://github.com/tuanchris/dune-weaver --single-branch
   cd dune-weaver
   ```
2. Run the service using Docker Compose:
   ```sh
   docker compose up -d
   ```
3. Visit `<raspberrypi_ip_address>:8080` and confirm that the backend is up. If this succeeds, you DO NOT need to deploy the Python backend below!


To stop the service:
   ```sh
   docker compose down
   ```

This method ensures that all necessary dependencies and configurations are managed automatically.

---

## Python Script Deployment
For devices that do not support Docker or if you prefer a manual setup, you can run the backend as a Python script. If you want the script to start automatically on boot, follow the instructions below.

### One-Time Running of the Script
If you want to run the script manually without setting it up to start on boot, use the following commands:

1. Clone and change directory:

   ```sh
   git clone https://github.com/tuanchris/dune-weaver --single-branch
   cd dune-weaver
   ```

2. Install Python virtual environment:
   ```sh
   sudo apt install python3-venv
   ```
3. Create and activate a virtual environment:
   ```sh
   python3 -m venv .venv
   source .venv/bin/activate
   ```
4. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
5. Run the application:
   ```sh
   python main.py
   ```

### Start the Script on Boot (Linux based system)
To ensure the script runs on startup, create a systemd service. If you change your username, substitute yours for pi below.

1. Create a new service file:
   ```sh
   sudo nano /etc/systemd/system/dune-weaver.service
   ```
2. Add the following content:
   ```ini
   [Unit]
   Description=Dune Weaver Backend
   After=network.target

   [Service]
   ExecStart=/home/pi/dune-weaver/.venv/bin/python /home/pi/dune-weaver/main.py
   WorkingDirectory=/home/pi/dune-weaver
   Restart=always
   User=pi
   
   [Install]
   WantedBy=multi-user.target
   ```
3. Save the file and reload systemd:
   ```sh
   sudo systemctl daemon-reload
   ```
4. Enable and start the service:
   ```sh
   sudo systemctl enable dune-weaver
   sudo systemctl start dune-weaver
   ```
5. To check the status of the service:
   ```sh
   sudo systemctl status dune-weaver
   ```

If you see `Failed to start dune-weaver.service - Dune Weaver Backend.`, chances are you deployed the Docker backend first, so the Python backend cannot start on the same port 8080. You only need to deploy Docker or Python! 

### Running on Windows
1. Clone and change directory:

   ```sh
   git clone https://github.com/tuanchris/dune-weaver --single-branch
   cd dune-weaver
   ```
2. Create and activate a virtual environment:
   ```sh
   python3 -m venv .venv
   .venv\Scripts\activate.bat
   ```
4. Install dependencies:
   ```sh
   pip install -r requirements-nonrpi.txt
   ```
5. Run the application:
   ```sh
   python main.py
   ```



---

## Accessing the Web UI

Open up a browser on your phone or on your computer to access the web UI. 

- If you run your backend on your computer, you can access the UI by going to `localhost:8080`.
- If deployed onto a raspberry pi, the address should be `raspberry.local:8080` or `<raspberrypi_ip_address>:8080`

---
## Setting up UART over Pin
```
sudo nano /boot/firmware/config.txt
```
Add the following lines at the bottom of the file and reboot your pi. Do `ctrl+x` then `y` to save the file. 
```
dtoverlay=miniuart-bt
dtoverlay=disable-bt
dtoverlay=pi3-miniuart-bt
```

Run `sudo raspi-config` -> Interface Options -> Serial Port -> No -> Yes

Add the following to the bottom of your firmware config: 
```
uart1:
  txd_pin: gpio.19
  rxd_pin: gpio.18
  baud: 115200
  mode: 8N1
uart_channel1:
  uart_num: 1
```
**Important**: Make sure you have a shared ground connection between the Pi and the DLC32. If you power the Pi from the DLC32, this will suffice. 
---

## Troubleshooting
### Check Docker Logs
If you encounter issues with the Docker deployment, check the logs:
```sh
docker compose logs -f
```

