# demo

## create containers
```
git clone https://github.com/blurdb/demo.git
cd demo
sudo docker-compose up -d --build
```

## open adminweb into a browser
```
http://<container_ip>:8080/login

user: admin
pass: admin1234
```

## blurdb-proxy listen on port 33060
connect to blurdb-proxy using a mysql client from commandline to the container IP and port 33060
```
mysql -u<user> -p<pass> -h <container_ip> -P 33060
```

## remove all blurdb containers
```
sudo docker-compose down -v
```