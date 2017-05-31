```bash
# 1. Setup a vm for docker
# '-d' is short for driver. This command will create a vm with the name of
# 'falcon' by using virtualbox
docker-machine create -d virtualbox falcon

# 2. Start the vm
docker-machine start falcon

# 3. Tell docker to point to the compat-db vm
eval $(docker-machine env falcon)

# 4. Get the IP address of your docker machine
docker-machine ip falcon

# 5. cd to the falcon-core directory
cd falcon-core

# 6. Initialize and run the project's containers
# `-d` tells docker-compose to run in the background
docker-compose up -d
```