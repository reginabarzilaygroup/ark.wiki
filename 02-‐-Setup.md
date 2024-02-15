The following setup instructions have been designed and tested on Mac and Linux. It should work on recent versions of Windows as well, provided that conda and Docker are installed, as well as [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

# Standalone Use

If you wish to run `ark` standalone (outside of a container), we recommend using a [conda](https://docs.conda.io/en/latest/) environment.

* Install  

```
conda env create -f environment.yml
```

* Start the server  

```
python main.py --config api/configs/empty.json
```

You should see a message indicating that a Flask server has started, including a line like this:  

```* Running on http://<HOST_IP>:5000 (Press CTRL+C to quit)```

<HOST_IP> will be something like `192.168.1.123`

In a separate command prompt, run:
```
curl http://localhost:5000
```

This should return a response like:
```json
{
  "data": {
    "apiVersion": "0.2.0", 
    "modelName": "empty", 
    "modelVersion": "0.2.0"
  }, 
  "message": null, 
  "statusCode": 200
}
```

You can also test access from a different computer on the same network, although in this case the local IP must be used.
```
curl http://${HOST_IP}:5000
```

This `empty` configuration doesn't serve any model, and if images are submitted will simply return an empty prediction. It is intended for testing.

# Use with Docker

## Build Empty Container

To build a basic Docker container:
```
docker build -f docker/empty.Dockerfile -t ark_empty .
```

This container would run the Flask server with the `empty` config.

## Run Container

To run the published docker image:

    docker run --rm -d -p 5000:5000 ark_empty

After starting the container, you can test that it has launched with the following command:
```
curl http://localhost:5000/info
```

## Build Container with Models
Building the Docker images for Mirai or Sybil follows a similar process.

Mirai:
```
docker build -f docker/mirai.Dockerfile -t mirai .
```

Sybil
```
docker build -f docker/sybil.Dockerfile -t mirai .
```
