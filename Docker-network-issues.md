# Temporary failure resolving ...
Problem with resolving dns names while building a docker file. Details here: https://stackoverflow.com/a/40516974/304285

## 1. Find your current DNS server
```
$ nmcli dev show | grep 'IP4.DNS'
IP4.DNS[1]:              10.0.0.2
IP4.DNS[2]:              10.0.0.3
```

## 2. Setup docker on your dev machine
Using these addresses when creating file daemon.json in docker configuration: 

`sudo vi /etc/docker/daemon.json`

Put this in /etc/docker/daemon.json:
```
{                                                                          
    "dns": ["10.0.0.2", "10.0.0.3"]                                                                           
}   
```  

## 3. Restart docker
`sudo service docker restart`


# Set proxy in your dockerfile
```
ENV http_proxy http://server:port
ENV https_proxy http://server:port
```