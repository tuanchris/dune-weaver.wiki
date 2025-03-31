Setup any Dune Weaver to run a preset "kiosk" playlist automatically upon startup or power loss. Kiosk Mode doesn't need WiFi, enabling playlist playback away from a home network. 

### Setup `start_playlist.py`

1. Open a terminal and connect to Pi via SSH: (replace "pi" with your device name)
   ```sh
   ssh pi@raspberrypi.local
   ```
2. Create `start_playlist.py`
   ```sh
    nano start_playlist.py
   ```
3. Add the following, then press `ctrl+X` then `y` and `enter`
    ```sh
   import requests
   import time
   
   PLAYLIST_REQUEST_PAYLOAD = {
       "playlist_name": "kiosk",
       "files": [],
       "pause_time": 180,
       "clear_pattern": "adaptive",
       "run_mode": "indefinite",
       "shuffle": True
   }
   
   STATUS_URL = "http://localhost:8080/serial_status"
   RUN_PLAYLIST_URL = "http://localhost:8080/run_playlist"
   
   def check_status_and_run():
       while True:
           try:
               print("Checking serial status...")
               response = requests.get(STATUS_URL, timeout=2)
               if response.status_code == 200:
                   print("Serial status OK. Triggering playlist.")
                   run_playlist()
                   break
           except requests.RequestException as e:
               print(f"Error checking serial status: {e}")
           time.sleep(1)
   
   def run_playlist():
       try:
           response = requests.post(RUN_PLAYLIST_URL, json=PLAYLIST_REQUEST_PAYLOAD, timeout=5)
           print(f"Playlist trigger response: {response.status_code} - {response.text}")
        except requests.RequestException as e:
           print(f"Error triggering playlist: {e}")
   
   if __name__ == "__main__":
       check_status_and_run()
    ```
4. Save the script to /home/pi/start_playlist.py and make it executable: (change "pi" to device name)
   ```sh
   chmod +x /home/pi/start_playlist.py
   ```
5. Create a systemd service:
   ```sh
   sudo nano /etc/systemd/system/start-playlist.service
   ```
6. Add the following: (change "pi" to device name)
   ```sh
      [Unit]
   Description=Start Playlist on Boot
   After=network.target
   
   [Service]
   ExecStart=/usr/bin/python3 /home/pi/start_playlist.py
   Restart=on-failure
   User=pi
   
   [Install]
   WantedBy=multi-user.target
   ```
7. Enable and start the service:
   ```sh
   sudo systemctl enable start-playlist.service
   sudo systemctl start start-playlist.service
   ```
### Configuring the "kiosk" playlist
1. Power on Pi and load into web UI: (replace "raspberrypi" with device location name)
   ```sh
   raspberrypi.local:8080
   ```
2. Create a playlist named "kiosk"
3. Choose patterns and add to "kiosk" playlist. These patterns will be played by `start_playlist.py`

Test by powering off the Pi and powering back on. After startup and homing sequence is complete the "kiosk" playlist should begin to play.