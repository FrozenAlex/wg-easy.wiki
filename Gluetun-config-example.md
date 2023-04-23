```yml
version: '3.6'
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    restart: always
    cap_add:
      - NET_ADMIN
    container_name: gluetun
    ports:
      # Cause we are using gluetun network, we should open ports to wg-easy here
      - "51821:51821/udp"
      - "51822:51822/udp"
    networks:
      - proxy
    volumes:
      - ./gluetun/:/gluetun/
    environment:
      # There are other providers, look up vpn gluetun docs to learn more
      - VPN_SERVICE_PROVIDER=mullvad
      - OPENVPN_USER=0000000000000000
      - SERVER_CITIES=Frankfurt  
      - HEALTH_ADDRESS_TO_PING=1.1.1.1
    labels:
      - autoheal=true

  wireguard:
    image: frozenalex/wg-easy:latest
    container_name: wireguard
    restart: unless-stopped
    depends_on:
      - gluetun
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    environment:
      # Specify your domain name to be used in the client configs
      - WG_HOST=wg.yourdomainname.com
      # Port of wireguard to listen on
      - WG_PORT=51822
      # Default subnet here, client ip range 10.0.69.2-255
      - WG_DEFAULT_ADDRESS=10.0.69.x
      # Interface of our internet connection (tun0 for openvpn wg0 for wireguard, wireguard was not tested)
      - INTERNET_INTERFACE=tun0
      # Wireguard interface name. If you use wireguard vpn you need to change it to non taken one. (wg1 here)
      - WG_INTERFACE=wg1
    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv4.conf.all.src_valid_mark=1
    healthcheck:
      test: wget -nv -t1 --spider 'https://google.com/' || exit 1
      timeout: 5s
      retries: 2
      start_period: 5s
    # Here we specify that we are using gluetun networking to see gluetun tun0 interface for OpenVPN
    network_mode: "service:gluetun"
    labels:
      - autoheal=true
    volumes:
      - ./data:/etc/wireguard

  # Used to automatically restart unhealthy containers
  autoheal:
    image: willfarrell/autoheal
    container_name: autoheal
    restart: always
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```