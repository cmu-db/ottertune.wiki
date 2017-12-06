This page discusses how to use the scripts located in the [controller_simulator](https://github.com/cmu-db/ottertune/tree/master/server/website/script/controller_simulator) directory to generate fake knob/metric data and then load it into a user's application. All of the commands issued below are being executed in the [website's root directory](https://github.com/cmu-db/ottertune/tree/master/server/website).

## How to generate data

The [data_generator.py](https://github.com/cmu-db/ottertune/blob/master/server/website/script/controller_simulator/data_generator.py) script creates fake workload data. It requires two command-line arguments: (1) the number of workloads to generate data for and (2) the number of knob/metric samples to create per workload. For example, to create data for 2 workloads, with 5 samples per workload, run:

```sh
python script/controller_simulator/data_generator.py 2 5
```

The generated data will be output into the directory `script/controller/simulator/generated_data`.

## How to upload data
The [upload_data.py](https://github.com/cmu-db/ottertune/blob/master/server/website/script/controller_simulator/upload_data.py) script uploads workload results for a given application. It takes two command-line arguments: (1) the path to the directory where the data is stored, and (2) the application's upload code (see [finding the upload code](https://github.com/cmu-db/ottertune/wiki/Finding-an-Application's-Upload-Code)). For example, to upload the data we just generated to the test user's basic_application, run:

```sh
python script/controller_simulator/upload_data.py script/controller_simulator/generated_data 1234567890
```
You should now see that this generated data has been uploaded to the user's basic_application. Specifically, the number of knob/metric samples for workloads "workload-0" and "workload-1" increased from 20 to 25.

