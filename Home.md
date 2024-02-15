# Introduction

This project contains a web server which accepts DICOM images and processes them with an ML model. It is generally intended to be run inside a container, and other processes can have the ML model run on their DICOM images by submitting them through an HTTP POST request.

Current models implemented are:  
* [Mirai](https://github.com/reginabarzilaygroup/Mirai)  
* [Sybil](https://github.com/reginabarzilaygroup/Sybil)

# ark

## Standalone
###### The following has been designed and tested on Mac and Linux. It should work on Windows as well, provided that conda and Docker are installed.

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

## Build Docker Container
### Empty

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

### Models
Building the Docker images for Mirai or Sybil follows a similar process.

Mirai:
```
docker build -f docker/mirai.Dockerfile -t mirai .
```

Sybil
```
docker build -f docker/sybil.Dockerfile -t mirai .
```

## Submit images for prediction

The `/dicom/files` endpoint accepts a POST request containing multiple files. For example:

```bash
curl -s -X POST -F 'data={}' \
-F 'dicom=@mirai_demo_data/mlor2.dcm' \
-F 'dicom=@mirai_demo_data/mlol2.dcm' \
-F 'dicom=@mirai_demo_data/ccr1.dcm' \
-F 'dicom=@mirai_demo_data/ccl1.dcm' \
http://localhest:5000/dicom/files
```

With a larger number of files, it may be more convenient to have them all contained in a zip file.
The `/dicom/uri` endpoint accepts a POST request of JSON content containing a direct link to a `.zip` file.

Valid JSON:

    {'uri': 'https://directlink.com/file'}

Example CURL usage:

    curl -X POST -H 'Content-Type: application/json' -d '{'uri': 'https://directlink.com/file'}' http://localhost:5000/dicom/uri

The structure of the `.zip` file must be similar to as follows:

```
.
├── 1
│   ├── DICOMDIR
│   ├── IDME0GFT
│   │   ├── 1EDCG2GO
│   │   │   ├── I7000000
│   │   │   └── VERSION
│   │   └── VERSION
│   ├── LOCKFILE
│   └── VERSION
├── 2
│   ├── DICOMDIR
│   ├── IDME0GFT
│   │   ├── 4OD4G2GO
│   │   │   ├── I1100000
│   │   │   └── VERSION
│   │   └── VERSION
│   ├── LOCKFILE
│   └── VERSION
├── 3
│   ├── DICOMDIR
│   ├── IDME0GFT
│   │   ├── 1PDCG2GO
│   │   │   ├── I1200000
│   │   │   └── VERSION
│   │   └── VERSION
│   ├── LOCKFILE
│   └── VERSION
└── 4
    ├── DICOMDIR
    ├── IDME0GFT
    │   ├── 05D4G2GO
    │   │   ├── I1300000
    │   │   └── VERSION
    │   └── VERSION
    ├── LOCKFILE
    └── VERSION
```

Where a DICOMDIR file describing the DICOM dataset structure is contained within each subdirectory at the root level.