If your setup does not work, but you are sure your OSRM server is set up correctly, please check if you can reach [this page](https://router.project-osrm.org/route/v1/driving/5.1213124,52.0906894;13.397634,52.529407;5.387201,52.155172?overview=false) create a sensor with the following config:
```
sensor:
  - platform: osrm
    name: OSRM Test
    server: 'http://router.project-osrm.org'
    profile: driving
    origin_latitude: '52.155172'
    origin_longitude: '5.387201'
    destination_latitude: '52.0906894'
    destination_longitude: '5.1213124'
```
This should result in a route of about 23 km with a duration of 26 minutes.