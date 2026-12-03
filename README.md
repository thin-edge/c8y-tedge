# c8y-tedge

[go-c8y-cli](https://goc8ycli.netlify.app/) extension to add some useful command to help manage thin-edge.io with Cumulocity IoT.

## What is included?

**Note**

Use ✅ or 🔲 indicates if the extension includes the given functionality or not.


|Type|Included|Notes|
|----|:-:|-----|
|Commands|✅|Commands to manage thin-edge.io devices|
|Views|✅|thin-edge.io specific views|

## Install

The extension can be installed using the following command.

```sh
c8y extensions install thin-edge/c8y-tedge
```

Or if you have it already installed, then update to the latest version using:

```sh
c8y extensions update tedge
```

## Examples

### Start a demo container

Start a demo container using a randomly generated device name:

```sh
c8y tedge demo start
```

Or you can specify the device name to be used:

```
c8y tedge demo start tedge0001
```

Or you can specify the auth-type you want to use (e.g. certificate (default) or basic):

```sh
c8y tedge demo start tedge0001 --auth-type basic

c8y tedge demo start tedge0001 --auth-type certificate

# Connect to Cumulocity using the MQTT Service (e.g. port 9883)
c8y tedge demo start tedge0001 --mqtt-service
```

### Stop/Delete a demo container

To stop a running demo, use the following command. This will stop the container but keep the container and its information.

```sh
c8y tedge demo stop tedge0001
```

If you want to fully delete the demo (including deleting it from the cloud), then run:

```sh
c8y tedge demo delete tedge0001
```

### List demo containers

You can list the demo container that are already configured on your machine using the following command:

```sh
c8y tedge demo restart
```

### Start a tedge-container-bundle container

The [tedge-container-bundle](https://github.com/thin-edge/tedge-container-bundle) is a lighter weight containerized version of thin-edge.io where it can be used to deploy on devices which are already running a container engine and you don't want to install thin-edge.io on the host.

The `container-bundle` subcommands provide an easy way to start/stop/list instances of the tedge-container-bundle on your machine so that you can explore the functionality provided by it.

Start a [tedge-container-bundle](https://github.com/thin-edge/tedge-container-bundle) container that can be used to managed other containers. See the project for more details.

```sh
# Start with an auto generated name
c8y tedge container-bundle start

# Start and use a given name
c8y tedge container-bundle start tedge12345

# Start and use basic auth credentials
c8y tedge container-bundle start tedge12345 --auth-type basic

# Start but don't publish any of the ports on the host
c8y tedge container-bundle start tedge12345 --no-ports

# Start and publish ports to randomly assigned ports on the host
c8y tedge container-bundle start tedge12345 --publish-all

# Start using the image built from the main branch (tedge-container-bundle-main)
c8y tedge container-bundle start tedge12345 --channel main
```

Then you can list and then stop the instances using (note: only the instances which were started with the c8y-tedge extension will be shown)

```sh
# list existing instances
c8y tedge container-bundle list

# stop / remove an instances
c8y tedge container-bundle stop tedge12345
```

#### Try the Cumulocity Deployment Manager (Private Preview)

The tedge-container-bundle includes thin-edge.io flows for the Cumulocity Deployment Manager (Private Preview). The flows are off by default, so you need to enable them when starting the instance:

```sh
# Start an instance with the Cumulocity Deployment Manager (Private Preview) flows enabled
c8y tedge container-bundle start tedge12345 --deployment-manager --channel main

# Use a custom deployment key (defaults to 'demo'). This also enables the flows
c8y tedge container-bundle start tedge12345 --deployment-key factory-a --channel main
```

The options only apply when a new instance is created. Use `--channel main` if the release image does not include the flows yet. Your Cumulocity tenant also needs access to the Private Preview.

The options set the `DEPLOYMENT_MANAGER=1` and `DEPLOYMENT_KEY=<key>` environment variables in the container, so you can also use these variables if you start the container yourself.

### Start a fleet of tedge-container-bundle containers

The `container-bundle fleet` subcommands start multiple tedge-container-bundle instances from a single docker compose file. This is useful to try out features that work on groups of devices, like the Cumulocity Deployment Manager (Private Preview), which is enabled by default in a fleet.

Each device is registered in Cumulocity using the Cumulocity Certificate Authority feature (or basic auth if the feature is not available). The instances don't publish any ports on the host and don't mount the container engine socket, so they don't conflict with each other.

The devices are added to a root device group named after the fleet, so the fleet is easy to find in Cumulocity. The group is opened in Device Management unless `--skip-website` is given. The group is created if it doesn't exist, and each device joins it when it connects for the first time. Use `--group <name>` to choose another group, or `--no-group` to skip it.

```sh
# Start a fleet called 'demo' with 3 devices (demo-01, demo-02, demo-03)
c8y tedge container-bundle fleet start demo --channel main

# Start the fleet (or start it again) without opening its device group in Device Management
c8y tedge container-bundle fleet start demo --skip-website

# Start a fleet with 10 devices which evaluate the 'factory-a' deployment
c8y tedge container-bundle fleet start factory --count 10 --deployment-key factory-a --channel main

# Use a custom device prefix (site1_01, site1_02, ...) and basic auth
c8y tedge container-bundle fleet start site1 --prefix site1_ --auth-type basic

# Start a fleet without the Cumulocity Deployment Manager (Private Preview) flows
c8y tedge container-bundle fleet start plain --no-deployment-manager

# Show the compose file which would be generated, without changing anything
c8y tedge container-bundle fleet start demo --dry
```

The fleet files are written to `~/.c8y-tedge/fleets/<name>/` (or `$C8Y_TEDGE_FLEET_DIR/<name>/`):

* `docker-compose.yaml`: one service per device, each with its own volumes
* `.env`: the image, deployment settings and device secrets (only readable by the current user)
* `devices.txt`: the device ids, used to delete the devices from Cumulocity
* `group.txt`: the id of the fleet's device group

You can manage a fleet with the generated files directly, e.g. `docker compose -f ~/.c8y-tedge/fleets/demo/docker-compose.yaml logs -f`, or edit the `.env` file to change the image or the deployment key and run `fleet start` again.

```sh
# List the fleets
c8y tedge container-bundle fleet list

# Stop a fleet (start it again using 'fleet start')
c8y tedge container-bundle fleet stop demo

# Delete a fleet, its volumes and its devices in Cumulocity
c8y tedge container-bundle fleet delete demo
```

`fleet delete` also removes the device group, but only if `fleet start` created it and it doesn't contain any other assets.

A fleet started before device groups were added gets its group the next time you run `fleet start`. The devices which have already connected are added to it then; run `fleet start` again later for the others.

The fleet instances also show up in `c8y tedge container-bundle list`, and you can open a shell in one of them using `c8y tedge container-bundle shell demo-01`.

### Bootstrap device via ssh

Bootstrap a thin-edge.io enable device using SSH.

```sh
c8y tedge bootstrap root@raspberrypi3-64.local
```

The bootstrapping processes does:

* Create the device certificate (if required)
* Fetch public device certificate and upload it to Cumulocity IoT (private key does not leave the device)
* Open the device in the Cumulocity IoT Device Management application
