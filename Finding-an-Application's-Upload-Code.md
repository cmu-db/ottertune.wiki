A unique upload code is created for every Application and is displayed on each application's "Application Info" webpage. The upload code must be provided when uploading data for an application. Check out [upload_data.py](https://github.com/cmu-db/ottertune/blob/master/server/website/script/controller_simulator/upload_data.py) to see how it's used.

### Upload codes for the test user
Initializing the website by loading the `test_website` fixture creates a test user with two applications (see [Getting Started](https://github.com/cmu-db/ottertune/wiki/Getting-Started)). The upload codes for the test user's applications are *always the same* and easy to remember:

* `basic_application`: 1234567890
* `tuning_application`: 0987654321