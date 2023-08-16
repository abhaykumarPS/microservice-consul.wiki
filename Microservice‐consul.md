This sample is like the sample for my Microservices Book ([English](http://microservices-book.com/) / [German](http://microservices-buch.de/)) that you can find at https://github.com/ewolff/microservice.

This project creates a complete micro-service demo system in Docker containers. The services are implemented in Java using Spring and Spring Cloud.
It uses three microservices:

* Order to process orders. (http://localhost:8080/ when started locally)
* Customer to handle customer data. (http://localhost:8080/)
* Catalog to handle the items in the catalog. (http://localhost:8080/)

### Consul
Consul has a Web UI. You can access it at port 8500 of your Docker host. Also, the homepage at port 8080 contains a link to the Consul UI
Also, you can use Consul's DNS interface with e.g. dig:
```
dig @192.168.99.100 -p 8600  order.service.consul.
dig @192.168.99.100 -p 8600  order.service.consul. ANY
dig @192.168.99.100 -p 8600  order.service.consul. SRV
```
### Apache HTTP Load Balancer
Apache HTTP is used to provide the web page of the demo at port 8080. It also forwards HTTP requests to the microservices whose ports are not exposed! Apache HTTP is configured as a reverse proxy for this - and as a load balancer i.e. if you start multiple instances of a microservices e.g. via `docker-compose scale catalog=2`, Apache will recognize the new instance.

To configure this Apache HTTP needs to get all registered services from Consul. [Consul Template](https://github.com/hashicorp/consul-template) is used for this. It uses a template for the Apache HTTP configuration and fills in the IP addresses of the registered services.

### Prometheus
[Prometheus](https://prometheus.io/) is a monitoring system. The code of the [microservice-consul-demo-order](https://github.com/ewolff/microservice-consul/blob/master/microservice-consul-demo/microservice-consul-demo-order) project includes code to export metrics to Prometheus in com.ewolff.microservice.order. Prometheus. Also, the docker-compose configuration in docker-compose-prometheus.yml includes a Prometheus instance. It will listen on port 9090 on the Docker host. That way you can monitor the application. Run it with `docker-compose -f docker-compose-prometheus.yml up -d`.

### Elastic Stack
The [Elastic Stack](https://www.elastic.co/de/products) provides a set of tools to handle log data. The projects contain a Logback configuration in logback-spring.xml so that the services log JSON formatted data.

### Zipkin
[Zipkin](http://zipkin.io/) is a tool to trace calls across microservices. The project includes all necessary libraries to provide traces.

The docker-compose configuration in docker-compose-zipkin.yml includes

### Technologies
* Consul for Lookup/ Discovery
* Apache as a reverse proxy to route calls to the appropriate SCS.
* [Ribbon](https://github.com/netflix/Ribbon) for client-side Load Balancing. See the classes CatalogClient and CustomerClient in the package com.ewolff.microservice.order.clients in the [microservice-demo-order](https://github.com/innoq/microservice-consul/tree/master/microservice-consul-demo/microservice-consul-demo-order) project.

### How To Run
The demo can be run with [Docker Machine and Docker Compose](https://github.com/ewolff/microservice-consul/blob/master/docker/README.md) via `docker-compose up`.

You can  follow the steps given in [How to Run](https://github.com/ewolff/microservice-consul/blob/master/HOW-TO-RUN.md#how-to-run) file
**Build:** 
After changing the directory to microservice-consul-demo and running ./mvnw clean package command it is running successfully and we are getting output as below:

```
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO]
[INFO] --- maven-jar-plugin:3.2.0:jar (default-jar) @ microservice-consul-demo-order ---
[INFO] Building jar: /home/ubuntu/microservice-consul/microservice-consul-demo/microservice-consul-demo-order/target/microservice-consul-demo-order-0.0.1-SNAPSHOT.jar
[INFO]
[INFO] --- spring-boot-maven-plugin:2.3.3.RELEASE:repackage (repackage) @ microservice-consul-demo-order ---
[INFO] Replacing main artifact with repackaged archive
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO]
[INFO] microservice-consul-demo ........................... SUCCESS [  0.631 s]
[INFO] microservice-consul-demo-customer .................. SUCCESS [ 24.057 s]
[INFO] microservice-consul-demo-catalog ................... SUCCESS [ 20.844 s]
[INFO] microservice-consul-demo-order ..................... SUCCESS [ 18.949 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:06 min
[INFO] Finished at: 2023-05-01T08:55:19Z
[INFO] Final Memory: 44M/150M
[INFO] ------------------------------------------------------------------------

```

**Run the containers:** 

After updating a few docker images to the latest tag, I was able to build and run containers successfully.

I was able to build the Docker images successfully after changing the directory to docker and run `docker-compose build`:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker-compose build --no-cache
 => [msconsul_apache 3/8] RUN apt-get install -y -qq apache2 &&     a2enmod proxy proxy_http proxy_ajp rewrite deflate headers proxy_balance  14.9s
 => [msconsul_apache 4/8] RUN apt-get install -y -qq wget unzip &&     wget -nv https://releases.hashicorp.com/consul-template/0.31.0/consul-  5.3s
 => [msconsul_apache 5/8] COPY index.html /var/www/html/index.html                                                                             0.1s
 => [msconsul_apache 6/8] COPY 000-default.conf  /etc/apache2/sites-enabled/000-default.conf                                                   0.1s
 => [msconsul_apache 7/8] COPY 000-default.ctmpl /etc/apache2/sites-enabled/000-default.ctmpl                                                  0.0s
 => [msconsul_apache 8/8] RUN ["chmod", "+x", "/usr/bin/consul-template"]                                                                      0.4s

```
Afterwards the Docker images were created. They have the prefix msconsul:
```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker images | grep msconsul
msconsul_apache                                 latest         203dc52d564a   2 minutes ago       274MB
msconsul_catalog                                latest         efb3720b401e   2 minutes ago       314MB
msconsul_customer                               latest         6e11f9050972   2 minutes ago       314MB
msconsul_order                                  latest         70a2e4515b53   2 minutes ago       314MB
```

After this started the containers using `docker-compose up -d`:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker-compose up -d
[+] Running 6/6
 ⠿ Network msconsul_default       Created                                                                                                      0.1s
 ⠿ Container msconsul-consul-1    Started                                                                                                      0.7s
 ⠿ Container msconsul-order-1     Started                                                                                                      1.6s
 ⠿ Container msconsul-customer-1  Started                                                                                                      1.8s
 ⠿ Container msconsul-catalog-1   Started                                                                                                      1.6s
 ⠿ Container msconsul-apache-1    Started                                                                                                      1.9s

```

Checked using docker ps and all containers were running:
```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker ps
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS          PORTS                                                                                                                          NAMES
f203173b1b8e   msconsul_apache     "/bin/sh -c '/usr/bi…"   16 seconds ago   Up 13 seconds   0.0.0.0:8080->80/tcp, :::8080->80/tcp                                                                                          msconsul-apache-1
adeacefadf2f   msconsul_customer   "/bin/sh -c '/usr/bi…"   16 seconds ago   Up 14 seconds   8080/tcp                                                                                                                       msconsul-customer-1
4893c8bd1a01   msconsul_catalog    "/bin/sh -c '/usr/bi…"   16 seconds ago   Up 13 seconds   8080/tcp                                                                                                                       msconsul-catalog-1
0f890e8d8a2c   msconsul_order      "/bin/sh -c '/usr/bi…"   16 seconds ago   Up 13 seconds   8080/tcp                                                                                                                       msconsul-order-1
366f72085ae0   consul:latest       "docker-entrypoint.s…"   16 seconds ago   Up 15 seconds   8300-8302/tcp, 8600/tcp, 8301-8302/udp, 0.0.0.0:8500->8500/tcp, :::8500->8500/tcp, 0.0.0.0:8600->8600/udp, :::8600->8600/udp   msconsul-consul-1

```
I was able to access Consul dashboard at http://localhost:8500/:

![image](https://github.com/abhaykumarPS/microservice-consul/assets/92078754/3cff3414-eb2a-4e83-b7d2-e46d52aa7cef)

And the microservices at http://localhost:8080/:

![image](https://github.com/abhaykumarPS/microservice-consul/assets/92078754/e62242b5-c738-47ae-a1de-e24c521e0b07)

**Run the Elastic example:**

Built the images using `docker-compose -f docker-compose-elastic.yml build` command.
Then ran the example using `docker-compose -f docker-compose-elastic.yml up -d`. This will pull an extra Docker image for Kibana:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker-compose -f docker-compose-elastic.yml up -d
[+] Running 22/22
 ⠿ kibana Pulled                                                                                                                              16.1s
   ⠿ 95e9c9b381a6 Already exists                                                                                                               0.0s
   ⠿ 81670d907c62 Pull complete                                                                                                                1.8s
   ⠿ 66332524a7b9 Pull complete                                                                                                                2.0s
   ⠿ 09ad0948ef21 Pull complete                                                                                                                2.2s
   ⠿ 68448b7097f2 Pull complete                                                                                                                2.6s
   ⠿ 89732bc75041 Pull complete                                                                                                                2.7s
   ⠿ bb1b98e46639 Pull complete                                                                                                                2.8s
   ⠿ 070d13c6212b Pull complete                                                                                                               14.6s
   ⠿ 73ae6f44307d Pull complete                                                                                                               14.8s
   ⠿ 15d64a614287 Pull complete                                                                                                               14.9s
   ⠿ 38b4376f1216 Pull complete                                                                                                               14.9s
   ⠿ a45a3d868b2d Pull complete                                                                                                               15.0s
   ⠿ 26e51a0b623c Pull complete                                                                                                               15.1s
   ⠿ 32497db24c26 Pull complete                                                                                                               15.2s
 ⠿ consul Pulled                                                                                                                               3.5s
   ⠿ 5f621e34cdf4 Pull complete                                                                                                                0.4s
   ⠿ a60bd458a3d5 Pull complete                                                                                                                0.5s
   ⠿ ee48b0248366 Pull complete                                                                                                                2.7s
   ⠿ 76dd562b87ed Pull complete                                                                                                                2.9s
   ⠿ d72b431a09a2 Pull complete                                                                                                                3.0s
   ⠿ 03401417cf60 Pull complete                                                                                                                3.1s
[+] Running 9/9
 ⠿ Network msconsul_default            Created                                                                                                 0.1s
 ⠿ Container msconsul-elasticsearch-1  Started                                                                                                 1.2s
 ⠿ Container msconsul-consul-1         Started                                                                                                 1.2s
 ⠿ Container msconsul-catalog-1        Started                                                                                                 2.3s
 ⠿ Container msconsul-order-1          Started                                                                                                 3.0s
 ⠿ Container msconsul-apache-1         Started                                                                                                 3.2s
 ⠿ Container msconsul-customer-1       Started                                                                                                 2.8s
 ⠿ Container msconsul-kibana-1         Started                                                                                                 3.2s
 ⠿ Container msconsul-filebeat-1       Started

```

Afterwards, following containers were running:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker ps
CONTAINER ID   IMAGE                                   COMMAND                  CREATED         STATUS         PORTS
                                                                                          NAMES
55bd8e780127   msconsul_order                          "/bin/sh -c '/usr/bi…"   9 seconds ago   Up 5 seconds   8080/tcp
                                                                                          msconsul-order-1
52c4f2e48672   msconsul_apache                         "/bin/sh -c '/usr/bi…"   9 seconds ago   Up 6 seconds   0.0.0.0:8080->80/tcp, :::8080->80/tcp                                                                                          msconsul-apache-1
b98436274cfa   msconsul_customer                       "/bin/sh -c '/usr/bi…"   9 seconds ago   Up 5 seconds   8080/tcp
                                                                                          msconsul-customer-1
430b9b4094b8   msconsul_catalog                        "/bin/sh -c '/usr/bi…"   9 seconds ago   Up 6 seconds   8080/tcp
                                                                                          msconsul-catalog-1
b4f0ce223784   msconsul_filebeat                       "/usr/bin/tini -- /u…"   9 seconds ago   Up 7 seconds
                                                                                          msconsul-filebeat-1
e3e54af115d6   docker.elastic.co/kibana/kibana:8.7.0   "/bin/tini -- /usr/l…"   9 seconds ago   Up 6 seconds   0.0.0.0:5601->5601/tcp, :::5601->5601/tcp                                                                                      msconsul-kibana-1
5e37ba8fe6b7   msconsul_elasticsearch                  "/bin/tini -- /usr/l…"   9 seconds ago   Up 8 seconds   9200/tcp, 9300/tcp
                                                                                          msconsul-elasticsearch-1
5fce4c1dea3a   consul:1.8.4                            "docker-entrypoint.s…"   9 seconds ago   Up 8 seconds   8300-8302/tcp, 8600/tcp, 8301-8302/udp, 0.0.0.0:8500->8500/tcp, :::8500->8500/tcp, 0.0.0.0:8600->8600/udp, :::8600->8600/udp   msconsul-consul-1

```

I was able to access Kibana at http://localhost:5601/:

![image](https://github.com/abhaykumarPS/microservice-consul/assets/92078754/f3dc58e1-12d5-4d40-9d19-ae12d491a748)

Then stopped the containers using `docker-compose -f docker-compose-elastic.yml down` command.

Run the Prometheus example:
To build the images used `docker-compose -f docker-compose-prometheus.yml build` command:

```
 => => extracting sha256:aa26eff482ccdf86e483f661c50fb1c6c718c6b788050e103a6b37a4c0b51715                                                      0.0s
 => => extracting sha256:63132aee33f8e0415cba8ec6c4994fe92111002083472813de97d3dae27ba54e                                                      0.0s
 => => extracting sha256:7a7ea736512bb730136f5907b3d79035537c541af270848e5a676b07b97b344d                                                      0.0s
 => => extracting sha256:07bd42ccd146197a16ed416c9386bb8653172abf27de330b965811af30a4f040                                                      0.0s
 => CACHED [msconsul_order 2/2] COPY target/microservice-consul-demo-order-0.0.1-SNAPSHOT.jar .                                                0.0s
 => CACHED [msconsul_catalog 2/2] COPY target/microservice-consul-demo-catalog-0.0.1-SNAPSHOT.jar .                                            0.0s
 => CACHED [msconsul_customer 2/2] COPY target/microservice-consul-demo-customer-0.0.1-SNAPSHOT.jar .                                          0.0s
 => [msconsul_prometheus 2/2] COPY prometheus.yml /etc/prometheus/

```

Then ran the containers using `docker-compose -f docker-compose-prometheus.yml up -d` command:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker-compose -f docker-compose-prometheus.yml up -d
[+] Running 7/7
 ⠿ Network msconsul_default         Created                                                                                                    0.1s
 ⠿ Container msconsul-consul-1      Started                                                                                                    0.6s
 ⠿ Container msconsul-catalog-1     Started                                                                                                    2.0s
 ⠿ Container msconsul-apache-1      Started                                                                                                    2.0s
 ⠿ Container msconsul-customer-1    Started                                                                                                    1.9s
 ⠿ Container msconsul-order-1       Started                                                                                                    1.3s
 ⠿ Container msconsul-prometheus-1  Started

```
The following containers should be running then:

```
 ⠿ Container msconsul-prometheus-1  Started                                                                                                    2.1s
ubuntu@ip-172-31-16-109:~/disha/microservice-consul/docker$ sudo docker ps
CONTAINER ID   IMAGE                 COMMAND                  CREATED              STATUS              PORTS                                                                                                                          NAMES
c7f5cb9a0a43   msconsul_prometheus   "/bin/prometheus --c…"   About a minute ago   Up 59 seconds       0.0.0.0:9090->9090/tcp, :::9090->9090/tcp                                                                                      msconsul-prometheus-1
e25b7049f65a   msconsul_order        "/bin/sh -c '/usr/bi…"   About a minute ago   Up About a minute   8080/tcp                                                                                                                       msconsul-order-1
05a6c941e85a   msconsul_apache       "/bin/sh -c '/usr/bi…"   About a minute ago   Up 59 seconds       0.0.0.0:8080->80/tcp, :::8080->80/tcp                                                                                          msconsul-apache-1
451360c4d9c5   msconsul_catalog      "/bin/sh -c '/usr/bi…"   About a minute ago   Up 59 seconds       8080/tcp                                                                                                                       msconsul-catalog-1
7f347905039c   msconsul_customer     "/bin/sh -c '/usr/bi…"   About a minute ago   Up 59 seconds       8080/tcp                                                                                                                       msconsul-customer-1
9a5a77adc947   consul:1.8.4          "docker-entrypoint.s…"   About a minute ago   Up About a minute   8300-8302/tcp, 8600/tcp, 8301-8302/udp, 0.0.0.0:8500->8500/tcp, :::8500->8500/tcp, 0.0.0.0:8600->8600/udp, :::8600->8600/udp   msconsul-consul-1
```
I was able to access Prometheus at http://localhost:9090/:

![image](https://github.com/abhaykumarPS/microservice-consul/assets/92078754/05eb2633-8b11-449c-8aba-bb70dd364a0c)

Then stopped the containers using `docker-compose -f docker-compose-prometheus.yml down` command.

Run the Zipkin example:
Zipkin is a tool to trace calls across multiple microservices. To build the images use `docker-compose -f docker-compose-zipkin.yml build`:

```
 => => naming to docker.io/library/msconsul_customer                                                                                           0.0s
 => => writing image sha256:c62d812fe383ce6ddf3d87f0d96c81932cbf5701065356d8805891f0d679bd7f                                                   0.0s
 => => naming to docker.io/library/msconsul_catalog                                                                                            0.0s
 => CACHED [msconsul_order 2/2] COPY target/microservice-consul-demo-order-0.0.1-SNAPSHOT.jar .                                                0.0s
 => CACHED [msconsul_customer 2/2] COPY target/microservice-consul-demo-customer-0.0.1-SNAPSHOT.jar .                                          0.0s
 => CACHED [msconsul_catalog 2/2] COPY target/microservice-consul-demo-catalog-0.0.1-SNAPSHOT.jar .
```
Then started the setup using docker-compose -fdocker-compose-zipkin.yml up -d. This will download the missing Docker images:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker-compose -fdocker-compose-zipkin.yml up -d
[+] Running 7/7
 ⠿ Network msconsul_default       Created                                                                                                      0.1s
 ⠿ Container msconsul-consul-1    Started                                                                                                      0.9s
 ⠿ Container msconsul-zipkin-1    Started                                                                                                      0.8s
 ⠿ Container msconsul-apache-1    Started                                                                                                      2.4s
 ⠿ Container msconsul-order-1     Started                                                                                                      2.3s
 ⠿ Container msconsul-customer-1  Started                                                                                                      2.0s
 ⠿ Container msconsul-catalog-1   Started
```

Checked to see whether all seven containers are running:

```
ubuntu@ip-172-31-16-109:~/microservice-consul/docker$ sudo docker ps
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS                    PORTS                                                                                                                          NAMES
3c30ea9db6d2   msconsul_customer   "/bin/sh -c '/usr/bi…"   53 seconds ago   Up 51 seconds             8080/tcp                                                                                                                       msconsul-customer-1
1fe9c5c451f0   msconsul_catalog    "/bin/sh -c '/usr/bi…"   53 seconds ago   Up 50 seconds             8080/tcp                                                                                                                       msconsul-catalog-1
fd4e301bae77   msconsul_order      "/bin/sh -c '/usr/bi…"   53 seconds ago   Up 50 seconds             8080/tcp                                                                                                                       msconsul-order-1
71ff0107aa7f   msconsul_apache     "/bin/sh -c '/usr/bi…"   53 seconds ago   Up 50 seconds             0.0.0.0:8080->80/tcp, :::8080->80/tcp                                                                                          msconsul-apache-1
efc89cd7d0b3   openzipkin/zipkin   "start-zipkin"           53 seconds ago   Up 52 seconds (healthy)   9410-9411/tcp, 0.0.0.0:9412->9412/tcp, :::9412->9412/tcp                                                                       msconsul-zipkin-1
9cd22eaa929a   consul:latest       "docker-entrypoint.s…"   53 seconds ago   Up 52 seconds             8300-8302/tcp, 8600/tcp, 8301-8302/udp, 0.0.0.0:8500->8500/tcp, :::8500->8500/tcp, 0.0.0.0:8600->8600/udp, :::8600->8600/udp   msconsul-consul-1 
```
I was able to access Zipkin at http://localhost:9411/:

![image](https://github.com/abhaykumarPS/microservice-consul/assets/92078754/ff8320b0-9668-4106-833e-b86aea08b82c)

Then stopped the containers using `docker-compose -f docker-compose-zipkin.yml down` command.