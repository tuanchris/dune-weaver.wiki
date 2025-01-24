## Docker deployment

To update the software, run the following commands:

```bash
cd dune-weaver
docker compose pull
docker compose up -d
```

**Notes:**

- If you have another docker container running on port `8080`, you won't be able to start the service. You can list docker services you have running with `docker ps`, and stop all running containers with `docker stop $(docker ps -a -q)`
- Right now, we only support running docker for Raspberry Pi (3, 4, 5) and Zero 2W, running 64-bit operating system. Consider the other method if you're on an older pi or are using 32 bit system. 

## Python script

If you are using python script, make sure that the current backend code is not running. 

```bash
cd dune-weaver
git pull
python app.py
```
