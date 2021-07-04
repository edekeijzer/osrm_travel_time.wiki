## Docker
The easiest way to set up an OSRM server is by running it in Docker containers. You can find the images [here](https://hub.docker.com/r/osrm/osrm-backend). Since configuring OSRM is not within scope for this plugin, I'll keep this brief and only document the steps with Docker.
For multiple profiles (car, bicycle, foot) you will need to run multiple containers on different ports.

## Retrieve maps
Retrieve the .osm.pbf URL for your region through [Geofabrik](http://download.geofabrik.de/) and download it to the directory where you want to store your data.
```
curl http://download.geofabrik.de/europe/netherlands-latest.osm.pbf
```

## Process maps
To have routing data, the downloaded map file has to be processed through OSRM. 
```
docker run -t --rm --name osrm-car-extract --network=none -v "${PWD}:/data" osrm/osrm-backend:latest osrm-extract -p /opt/car.lua /data/netherlands-latest.osm.pbf
docker run -t --rm --name osrm-car-partition --network=none -v "${PWD}:/data" osrm/osrm-backend:latest osrm-partition /data/netherlands-latest.osrm
docker run -t --rm --name osrm-car-customize --network=none -v "${PWD}:/data" osrm/osrm-backend:latest osrm-customize /data/netherlands-latest.osrm
```
Please note that you will have to do this for each profile you want to support! For multiple profiles, create a separate data directory with its own extraction profile.

_Tip: create a hard link to the .osm.pbf file in each directory so you don't have to download and store it three times._

## Run the container
This will start the routing daemon on port 5001 using the processed data.
```
docker run --name osrm-car -dit --network=bridge -p 5001:5000/tcp -v "${PWD}:/data" osrm/osrm-backend:latest osrm-routed -a MLD /data/europe-netherlands.osrm
```

## Proxy
If you are running nginx or another web server, you could choose to place a proxy in front of your OSRM containers instead of pointing to their port numbers. This is where the profile name is coming in handy. This is an example config for nginx:
```
server {
  listen 80;
  listen [::]:80;
  server_name route.example.com osrm.example.com;

  location /route/v1/car {
    proxy_set_header  Host $host;
    proxy_set_header  X-Real-IP $remote_addr;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_pass http://localhost:5001;
  }

  location /route/v1/bike {
    proxy_set_header  Host $host;
    proxy_set_header  X-Real-IP $remote_addr;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_pass http://localhost:5002;
  }

  location /route/v1/foot {
    proxy_set_header  Host $host;
    proxy_set_header  X-Real-IP $remote_addr;
    proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_pass http://localhost:5003;
  }
}
```

## Test the plugin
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