# Dune Weaver Deployment Guide

There are two modes of deployment for backend code: **Docker** and **Python script**. If you are using any of the following supported devices, it is recommended to use Docker. Ensure that the OS is **64-bit**.

## Supported Devices
- Raspberry Pi 3, 4, 5
- Raspberry Pi Zero 2W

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
2. Find the IP address of your Raspberry Pi on your network. You can check this from your router or use a network scanning tool like `nmap`.
3. Open a terminal and connect via SSH:
   ```sh
   ssh pi@<your-pi-ip-address>
   ```
4. When prompted, enter the default password (`raspberry`) or the one you configured during setup.

---

## Docker Deployment
Using Docker for deployment provides several advantages:
- **Automatic Restart**: Services will restart after power outages.
- **Auto-Update Feature**: Software can be updated directly from the browser.

### Install Docker on Raspberry Pi
1. Update your system:
   ```sh
   sudo apt update && sudo apt upgrade -y
   ```
2. Install Docker:
   ```sh
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   ```
3. Add your user to the Docker group to run Docker without `sudo`:
   ```sh
   sudo usermod -aG docker $USER
   ```
4. **Important:** You need to log out and log back in for the group changes to take effect.
   ```sh
   exit
   ```
   Then reconnect via SSH:
   ```sh
   ssh pi@<your-pi-ip-address>
   ```
5. Verify Docker is installed correctly:
   ```sh
   docker --version
   ```

### Deploying Dune Weaver Using Docker Compose
Instead of manually running Docker commands, use the provided `docker-compose.yml` file to deploy Dune Weaver.

1. Install Docker Compose:
   ```sh
   sudo apt install docker-compose -y
   ```
2. Clone the Dune Weaver repository:
   ```sh
   git clone https://github.com/tuanchris/dune-weaver
   cd dune-weaver
   ```
3. Run the service using Docker Compose:
   ```sh
   docker-compose up -d
   ```
4. To stop the service:
   ```sh
   docker-compose down
   ```

This method ensures that all necessary dependencies and configurations are managed automatically.

---

## Python Script Deployment
For devices that do not support Docker or if you prefer a manual setup, you can run the backend as a Python script.

### Install Dependencies
1. Update your system:
   ```sh
   sudo apt update && sudo apt upgrade -y
   ```
2. Install Python and required dependencies:
   ```sh
   sudo apt install python3 python3-pip -y
   pip3 install -r requirements.txt
   ```

### Run the Script
1. Clone the Dune Weaver repository:
   ```sh
   git clone https://github.com/tuanchris/dune-weaver
   cd dune-weaver
   ```
2. Start the backend:
   ```sh
   python3 backend.py
   ```
3. If you want the script to run continuously, consider using `screen` or `tmux`:
   ```sh
   screen -S dune-weaver python3 backend.py
   ```

---

## Updating the Software
### Docker Auto-Update
If you are using Docker, updates can be applied from the web interface.

### Manual Update (Python Script)
To manually update the Python script version:
```sh
cd dune-weaver
git pull origin main
python3 backend.py
```

---

## Troubleshooting
### Check Docker Logs
If you encounter issues with the Docker deployment, check the logs:
```sh
docker logs dune-weaver
```

### Debugging Python Script Issues
For Python script issues, run the script in debug mode:
```sh
python3 backend.py --debug
```

For further assistance, check the project documentation or open an issue on the [GitHub repository](https://github.com/tuanchris/dune-weaver).

