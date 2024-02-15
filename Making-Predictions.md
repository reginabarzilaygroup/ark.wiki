Once the server is running, one makes predictions by sending DICOM images via POST.  

## Example data and scripts
Example scripts for bash, batch, and powershell:
[ark_predict.zip](https://github.com/reginabarzilaygroup/ark/files/14299465/ark_predict.zip)

Each of these scripts accepts a directory, host, and port as input. The script then submits every DICOM image in the input directory to the host, assuming that the ark server is running.

[Mirai example data](https://www.dropbox.com/scl/fi/xfrti6z41ihzs9i7587ju/mirai_demo_data.zip?rlkey=iq3957hio9b3tmogwb5uljdrc&dl=0)  

[Sybil example data](https://www.dropbox.com/scl/fi/covbvo6f547kak4em3cjd/sybil_example.zip?rlkey=7a13nhlc9uwga9x7pmtk1cf1c&dl=0)

## Prediction using published container

Here we show an example of using the [Mirai](https://github.com/reginabarzilaygroup/Mirai) container to run prediction on a set of example data.

```bash
# Run published container
docker run --rm -d -p 5000:5000 mitjclinic/mirai:latest

# Check that container is running, and get version
curl http://localhost:5000/info

# Download and unzip zip file with scripts
curl -L -o ark_predict.zip "https://github.com/reginabarzilaygroup/ark/files/14299465/ark_predict.zip"
tar -xf ark_predict.zip

# Download example data
curl -L -o mirai_demo_data.zip "https://www.dropbox.com/scl/fi/xfrti6z41ihzs9i7587ju/mirai_demo_data.zip?rlkey=iq3957hio9b3tmogwb5uljdrc&dl=0"
mkdir mirai_demo_data && tar -xf mirai_demo_data.zip -C mirai_demo_data

# Submit images for prediction
./ark_predict.sh mirai_demo_data
```