## Deprecated with [Auto-play on boot](https://github.com/tuanchris/dune-weaver/releases/tag/v3.2.1)
Here's how to disable the old kiosk mode: 

- If kiosk mode is running: `sudo systemctl stop start-playlist.service`
- If it’s not running: `sudo systemctl disable start-playlist.service`


## Old instructions
Setup any Dune Weaver to run a preset "kiosk" playlist automatically upon startup or power loss. Kiosk Mode doesn't need WiFi, enabling playlist playback away from a home network. 

### Setup `start_playlist.py`

1. Open terminal and connect to Pi via SSH: (replace "pi" with your device name)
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
6. Add the following: (change "pi" to device name) then press `ctrl+X` then `y` and `enter`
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
### Configuring the "kiosk" Playlist Using Web UI
1. Power on Pi and load into web UI: (replace "raspberrypi" with device location name)
   ```sh
   raspberrypi.local:8080
   ```
2. Create a playlist named "kiosk"
3. Choose patterns and add to "kiosk" playlist. These patterns will be played by `start_playlist.py`

### Example "kiosk" Playlist via SSH
1. Open terminal and connect to Pi via SSH: (replace "pi" with your device name)
   ```sh
   ssh pi@raspberrypi.local
   ```
2. Navigate to `dune-weaver`
   ```sh
   cd dune-weaver
   ```
3. Edit `playlists.json`
   ```sh
   sudo nano playlists.json
   ```
4. Add the following, then press `ctrl+X` then `y` and `enter`
   ```sh
      "kiosk": [
       "0-0-rotating-hearts.thr",
       "0-1-hubcap.thr",
       "03 pnuttrellis (E) (N N).thr",
       "1-0-spirograph-medallion.thr",
       "13b Battlesbury (C C).thr",
       "6_sided_polygon.thr",
       "AcklingDykeDorset 6-4-2018.thr",
       "atwood-quote.thr",
       "BucklandDownDorset 5-26-2018.thr",
       "Butterfly.thr",
       "chartres_labyrinthe.thr",
       "circle-packer-rings.thr",
       "CleyHill 7-18-2017.thr",
       "dither_cells.thr",
       "dither_eccentricerase.thr",
       "dither_hypnogrid.thr",
       "dither_sisinfturn.thr",
       "dither_strangthang.thr",
       "dither_tri4.thr",
       "dither_yinyang.thr",
       "dune_weaver.thr",
       "even_sparser_sawtooth.thr",
       "fancy-tiles.thr",
       "feather.thr",
       "Hampton-on-Lucy 8-8-2015.thr",
       "HamptonHillsCross 2-18-2015.thr",
       "hero_11loop2.thr",
       "hero_13wave1.thr",
       "hero_5loop1.thr",
       "hero_9wave2.thr",
       "hexagoner (1).thr",
       "Hosta.thr",
       "LiddingtonCastle 6-24-2001.thr",
       "LongwoodWarrenHants 7-10-2018.thr",
       "MilkHill 7-8-2011.thr",
       "mountain.thr",
       "Muncombe Hill 7-14-2018.thr",
       "noise-cell.thr",
       "noise-star-reversible.thr",
       "Petalar.thr",
       "rose_2.thr",
       "SineVsBezier2.thr",
       "Spiral6.thr",
       "SpiralBezier (1).thr",
       "SpiralGyrations-2.thr",
       "square_erase2.thr",
       "StarryNight.thr",
       "SwoopyRadiance.thr"
     ]
   ```
5. Reload `raspberrypi.local:8080` verify "kiosk" playlist. (replace "raspberrypi" with device location name)

Test by powering off the Pi and powering back on. After startup and homing sequence is complete the "kiosk" playlist should begin to play.