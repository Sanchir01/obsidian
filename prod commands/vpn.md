route add 10.0.44.0 mask 255.255.255.0 192.168.62.1 -p
route add 192.168.9.0 mask 255.255.255.0 192.168.62.1 metric 1 if 44 -p
route add 192.168.9.233 mask 255.255.255.255 192.168.62.1 metric 1 if 44 -p
route add 10.0.44.238 mask 255.255.255.255 192.168.62.1 metric 1 if 44 -p
route add 172.20.0.0 mask 255.255.255.0 192.168.62.1 metric 1 if 44
route add 192.168.9.0 mask 255.255.255.0 192.168.62.1 metric 1 if 44 -p







ssh server
route add 172.20.0.197 mask 255.255.255.255 192.168.62.1
route add 172.20.0.0 mask 255.255.0.0 192.168.62.1
route add 192.168.9.0 mask 255.255.255.0 192.168.62.1


3x-ui
hasDefaultCredential: false
port: 46136
webBasePath: /BFy1AWyy56wkknmNoJ/ 
Access URL: http://103.74.92.37:46136/BFy1AWyy56wkknmNoJ/



sudo docker run -d \ --name=amnezia-wg-easy \ -e LANGUAGE=en \ -e WG_HOST=186.243.229.143 \ -e PASSWORD=sanchirgarik01 \ -e PORT=51821 \ -e WG_PORT=51820 \ -e WG_PATH=/etc/amnezia/amneziawg \ -v ~/.amnezia-wg-easy:/etc/amnezia/amneziawg \ -p 51820:51820/udp \ -p 51821:51821/tcp \ --cap-add=NET_ADMIN \ --cap-add=SYS_MODULE \ --sysctl="net.ipv4.conf.all.src_valid_mark=1" \ --sysctl="net.ipv4.ip_forward=1" \ --device=/dev/net/tun:/dev/net/tun \ --restart unless-stopped \ ghcr.io/imbtqd/amnezia-wg-easy -bash: 🚨YOUR_SERVER_IP: No such file or directory