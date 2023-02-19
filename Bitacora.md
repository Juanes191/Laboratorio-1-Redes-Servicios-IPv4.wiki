### Juan Esteban Villalobos, Juan Sebastián Viracachá

## ARCHIVO 

[SOLUCIÓN PACKET TRACER](https://unisabanaedu-my.sharepoint.com/:u:/g/personal/marianachca_unisabana_edu_co/EZcsyzE6ZP9FrEIZkn6a8fEBDoDgRqC9ZJJc13DjO4wmlw?e=SXD2KM)

## VIDEO 
[VIDEO SOLUCIÓN](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/marianachca_unisabana_edu_co/EbNFrWuAW69Fot4diC2Zk_EB9JfPnNvpPpJVV9FY_hFqYA?e=B4DAq0)

# Procedimiento

Para la elaboración de este laboratorio se utilizó la topología de red empleada en el Challenge #2 de este curso.
![image](https://user-images.githubusercontent.com/94433515/219909835-46007238-7198-4892-b011-508c302a4a39.png)


Seguido de esto se le asignó una IP a cada dispositivo correspondiente a su VLAN por medio del protocolo DHCP y a partir de las IP's del documento se realizó el subneteo.

![image](https://user-images.githubusercontent.com/94433515/219909970-f191c793-c65c-4357-8ed3-42393479d225.png)

![image](https://user-images.githubusercontent.com/94433515/219909980-e58cef9e-19d0-4997-8d41-3d4fd92a8a58.png)

Se realizó la configuración básica de los switches y routers siguiendo la lista de comandos y se le asignaron las IP establecidas en la tabla anterior a cada interfaz de red.

# Análisis y Resultados

## Verificación direcciones IP 

**Comando IP CONFIG**

![image](https://user-images.githubusercontent.com/78554835/195930158-62c0bbef-d430-455f-a7c3-7dbe076eaed9.png)

## Verificación de VLANS

**Comando SHOW VLAN**

![image](https://user-images.githubusercontent.com/78554835/195930883-6bf1150f-69ea-42a3-86e6-e3cbd4efa9b7.png)

## Configuración interVLANS

1. ¿En qué interface del router se debe configurar? 
Se debe configurar en la interface Fa 0/1

2. ¿Cuántas subinterfaces se deben crear y configurar? 
Se deben crear 4 subinterfaces.

3. ¿Qué protocolo de encapsulamiento se debe configurar?

Se debe utilizar el protocolo de encapsulamiento IEEE 802.1Q o (dot1Q) utilizado para que multiples redes puedan compartir datos por el mismo medio físico sin presentar interferencia. 

## Conectividad entre PCs

**Conectividad de PCs conectados a la msima VLAN - Comando PING + IP del PC de la misma VLAN**

![image](https://user-images.githubusercontent.com/78554835/195945032-a10bbabd-bffa-4e57-b63c-e661bdf2e186.png)


**Conectividad de los PCs con su puerta de enlace**

![image](https://user-images.githubusercontent.com/78554835/195949959-94533c3b-6cc1-4c5e-b44c-f581975ee7f5.png)


**Conectividad de PCs conectados a la msima VLAN - Comando PING + IP del PC de VLAN distinta**

![image](https://user-images.githubusercontent.com/78554835/195949456-0d25b5f0-98ea-45f5-9d73-205917a59f56.png)


##  Verificación Telnet

![image](https://user-images.githubusercontent.com/78554835/195950216-e1e9493e-baae-427c-b889-4255ad9eeeeb.png)

## Tráfico generado
![image](https://user-images.githubusercontent.com/94433515/195956785-5accbecf-723d-49a7-b3a1-686efea37a20.png)
![image](https://user-images.githubusercontent.com/94433515/195956795-e3664325-fc5a-43b3-bb7c-e16bbfd555df.png)
En las imagenes anteriormente mostradas se demuestra que hay un tráfico de paquetes dentro de la red.

# Conclusiones & Desafíos

La practica de laboratorio nos permitió identificar situaciones de aplicación de diferentes protocolos de enrutamiento, asi mismo la aplicación de conocimientos previos como DHCP(Protocolo de configuración dinámica de host), DNS y entre otros.

Por otro lado, a pesar del intento de configurar los distintos dispositivos se presentaron diversas fallas de conectividad y no encontramos solución.


‌