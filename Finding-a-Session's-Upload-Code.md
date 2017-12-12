A unique upload code is created for each session and is displayed on the session's "Session Info" webpage. The upload code must be provided when uploading knob/metric data a session. Check out [upload_data.py](https://github.com/cmu-db/ottertune/blob/master/server/website/script/controller_simulator/upload_data.py) to see how it's used.

### Upload codes for the test user
Initializing the website by loading the `test_website` fixture creates a test user with two sessions (see [Getting Started](https://github.com/cmu-db/ottertune/wiki/Getting-Started)). The upload codes for the test user's sessions are *always the same* and easy to remember:

* `basic_session`: 1234567890
* `tuning_session`: 0987654321