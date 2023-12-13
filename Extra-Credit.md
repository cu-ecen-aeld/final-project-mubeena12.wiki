Welcome to Mubeena's final project extra credit wiki!

# Overview

The project is based on building the Yocto image which must support docker and docker-compose to host a web server and Postgresql db. I have used `kirkstone-l4t-32.7.x` branch as the base to flash on the jetson nano 2gb devkit. 

# Issue

To forward a specific port to expose the webserver, docker uses iptables port forwarding option, which is incompatible with the Yocto image in my project. The iptables v1.8.7 has been installed in Yocto image with the `--destination` option and docker is using iptables `--to-destination` option which is an unknown option in the Yocto image. Here is the screenshot for the issue:

![image](https://github.com/cu-ecen-aeld/final-project-mubeena12/assets/38264552/3f5a0cbf-2bb1-44da-8505-c95e9bd7af7e)

# Exploration 

I have explored the Yocto project by upgrading iptables layer to v1.8.10. However, the error did not resolve with the version upgrade to v1.8.10. Also, I want to point out that, while I was building the image with v1.8.10 I got a warning as shown in the screenshot below.

![image](https://github.com/cu-ecen-aeld/final-project-mubeena12/assets/38264552/cc1f5f8a-a01e-41d3-b7d0-69c51726bc49)

Next, I followed the suggested link, https://lists.yoctoproject.org/g/meta-virtualization/message/6812 to resolve the solution.

# Implementation 

* I have explored two ways to solve the iptables option issue, as specified below.
   1. Using `network_mode = host` in the docker-compose.yml ([code](https://github.com/cu-ecen-aeld/final-project-mubeena12/commit/e54ab716e49fc65a3aa170533d1f6c8c62c8f5a4))
   2. Add an `IMAGE_INSTALL:append = " kernel-modules"` in `/conf/local.conf` file ([code](https://github.com/cu-ecen-aeld/final-project-mubeena12/commit/3a7690acaa8e6cb9c9ecdeec7e09864ef7a17697#diff-4afba1b1e3d20b41249cb1c6c5c50932becc6990bf390f4277302b5ee71e2120)) and specify the specific ports in the docker-compose.yml ([code](https://github.com/cu-ecen-aeld/final-project-mubeena12/commit/3a7690acaa8e6cb9c9ecdeec7e09864ef7a17697#diff-b1ab22c313767c212e9a0943524852ea96eb47b3fd280bf1b44cff4990f02986)) as shown below,
       ```yaml
       ports:
          - "5500:5500"
       ```

* Another noteworthy learning experience was that the `kirkstone-l4t-32.7.x` branch Yocto image does not have docker-compose installed into the board. Although, this recipe is present in `layers/meta-virtualization`, I had to update the `conf/local.conf` file with the below instructions. 
    ```
    IMAGE_INSTALL:append = " python3-docker-compose"
    IMAGE_INSTALL:append = " python3-distutils"
    ```

After the above changes, I had to rebuild the image by running `bitbake demo-image-full` and was able successfully forward the docker container ports. 






