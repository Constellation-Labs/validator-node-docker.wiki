## 🔧 System Requirements
To run a Metagraph Validator Node, ensure your machine meets the following minimum requirements:
* Memory (RAM):
  * ✅ Minimum: 8 GB
  * 💡 Recommended: 16 GB or more for optimal performance
* Storage:
  * 💾 At least 1000 GiB (≈1 TB) of SSD storage
* CPU:
  * ✅ Minimum: 2 vCPU
  * 💡 Recommended: 4 vCPU

These requirements apply whether you’re running on a local machine or a cloud instance.

## ⚙️ Dependencies

This node runs inside a Docker container, so you’ll need the following installed on your local machine or cloud instance:
### Docker Engine
Ensure Docker is installed and running. Installation instructions can be found in the official documentation:

👉 [Docker Engine Install Guide](https://docs.docker.com/engine/install/)
### Docker Compose

Docker Compose is required to manage multi-container setups. You can install it by following this guide:

👉 [Docker Compose Install Guide](https://docs.docker.com/compose/install/)

We also need git
### Git

👉 [Git Install Guide](https://git-scm.com/downloads)

Make sure git, docker, and docker-compose commands are available in your terminal after installation.

## 🚀 Installation

To install and run a metagraph validator node, follow the steps below:

### 1. Clone the Repository

Clone the validator node Docker repository into your machine:
```bash
git clone https://github.com/Constellation-Labs/validator-node-docker.git
cd validator-node-docker
```

### 2. Prepare Required Files

**📂 P12 Files**
Place your .p12 keystore file (granted access to run on the metagraph) into the corresponding shared-data/:layer directory.

There are three layers:
  * metagraph-l0
  * currency-l1
  * data-l1

> Only place the .p12 file in the directories for which your node is authorized according to the metagraph seedlist.

### 3. Configure Docker Compose

By default, the setup uses the latest image of the PacaSwap metagraph.

**✅ If you’re running a PacaSwap node, no image changes are necessary.**

If you’re using a different metagraph, update the image tag in the docker-compose.yml accordingly.

### 4. Create Your .env File

This step is critical. Create a `.env` file using the `.env.example` as a template:
```bash
cp .env.example .env
```

Then, edit the .env file and make sure to (you can use nano to edit: `nano .env`):
* 🌐 Set your node IP (NODE_IP=)
* 🔑 Set your keystore credentials:
  * *_CL_KEYSTORE
  * *_CL_KEYALIAS
  * *_CL_PASSWORD
* 🌐 Provide source node details (IP, peer ID, ports)
* 🧬 Set the Metagraph ID and layers to run:
  * Example for single layer: LAYERS_TO_RUN=ML0
  * Example for multiple: LAYERS_TO_RUN=ML0,CL1,DL1
* 🌍 Configure the network environment and node information
* 📥 If using external seedlists or allowance lists, provide their:
  * URLs (*_SEEDLIST_URL, *_ALLOWANCE_LIST_URL)
  * Filenames (*_SEEDLIST_NAME, *_ALLOWANCE_LIST_NAME)

## ▶️ Starting the Service

Once you’ve configured everything, starting your validator node is simple using Docker Compose.

### 🔧 Run the Node (Detached with Logs)

You can use the following single command to:
1.	🧹 Stop any existing containers
2.	🔄 Pull the latest image
3.	🚀 Start the container in detached mode
4.	📜 Tail the logs immediately

```bash
docker-compose down && docker-compose pull && docker-compose up -d && docker-compose logs -f
```
This command ensures your node is running the latest version and provides real-time logs after startup.

If everything is set up correctly, you should see your node joining the network and transitioning to the Ready state in the logs.

## 📁 .env Examples

Below is a reference to example `.env` configurations for available metagraph node operators:

- [Pacaswap Node Operator `.env` Template](https://github.com/Constellation-Labs/pacaswap-metagraph/wiki/Pacaswap-node-operador-.env-template)