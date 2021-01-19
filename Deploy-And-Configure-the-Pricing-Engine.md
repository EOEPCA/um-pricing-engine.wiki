In order to initialize a local Pricing Engine instance, it will be necessary to:
* Pre-configure the Pricing Engine
* Build the Pricing Engine Docker Image
* Select a method for the deployment

## Configuration


The Pricing Engine gets all its configuration (if the env variables are not used) from the file located under `config/config.json`.
The parameters that are accepted, and their meaning, are as follows:

- **auth_server_url**: complete url (with "https") of the Authorization server.
- **prefix**: "/path"-formatted string to indicate where the reverse proxy should listen. The proxy will catch any request that starts with that path. Default is "/pricing"
- **host**: Host for the proxy to listen on. For example, "0.0.0.0" will listen on all interfaces
- **port**: Port for the proxy to listen on. By default, **to be determinated**. Keep in mind you will have to edit the docker file and/or kubernetes yaml file in order for all the prot forwarding to work.
- **check_ssl_certs**: Toggle on/off (bool) to check certificates in all requests. This should be forced to True in a production environment
- **debug_mode**: Toggle on/off (bool) a debug mode of Flask. In a production environment, this should be false.
- **client_id**: string indicating a client_id for an already registered and configured client. **This parameter is optional**. When not supplied, the PEP will generate a new client for itself and store it in this key inside the JSON.
- **client_secret**: string indicating the client secret for the client_id. **This parameter is optional**. When not supplied, the PEP will generate a new client for itself and store it in this key inside the JSON.

## Deployment using Docker
### Usage & functionality

For simplicity, docker is the best approach to run. First build the image (make sure you are in the folder where Dockerfile is):

```sh
docker build -t um-pricing-engine .
```

Then simply run:
```sh
docker run -p <port>:<port>-d um-pricing-engine
```

If by any reason you are unable to bind port(to be determinated), you can use a different one:

```sh
docker run -p <desired-port>:<port> -d um-pricing-engine
```

If this is running in a development environment without proper DNS setup, add the following to your docker run command:
```sh
--add-host <auth-server-dns>:<your-ip>
```

Where **configured-port** is the port configured inside the config.json file inside the image. The default image is called **eoepca/um-pricing-engine:latest**. In addition to this, it is possible to override configuration parameters through Docker Environment variables.

If this is running in a development environment without proper DNS setup, add the following to your docker run command:
```sh
--add-host <auth-server-dns>:<your-ip>
```

## Deployment using Helm Charts

### Pre-requisites

Installed Helm v2 ([Official installation guide](https://v2.helm.sh/docs/using_helm/))

Installed Minikube (Can be achieved by following the instructions in the main [EOEPCA Repository](https://github.com/EOEPCA/eoepca))

### Configuration

The global values used in the definition of the charts can be modified in the [values.yaml](https://github.com/EOEPCA/um-pricing-engine/blob/develop/charts/pricing-engine/values.yaml) of the chart definition.

### Installation

In order to deploy this repository with Helm Charts is needed to navigate to the ```/charts``` path within the repo.
Run the following command specifying the name of the release:

```sudo helm install --name myRelease ./pricing-engine/```
