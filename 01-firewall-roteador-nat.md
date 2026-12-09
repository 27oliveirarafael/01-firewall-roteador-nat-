01-firewall-roteador-nat/
├── README.md
├── configs/
│   ├── interfaces
│   ├── 99-forward.conf
│   └── rules.v4
└── images/
    ├── topologia.png
    ├── 01-ifconfig-firewall.png
    ├── 02-ping-8-8-8-8.jpg
    └── 03-acesso-web-debian.jpg

# 🛡️ Servidor Firewall e Roteador Linux (LAN, DMZ e NAT)

Implantação de um servidor **Debian GNU/Linux 13** virtualizado no **Oracle VirtualBox** atuando como **roteador de borda e firewall** para segmentação de rede entre **LAN**, **DMZ** e **WAN (Internet)**, utilizando encaminhamento de pacotes via kernel Linux e **NAT (`MASQUERADE`)** com `iptables`.

---

## 📐 Topologia e Endereçamento IP

![Topologia da Rede](./images/topologia.png)

A infraestrutura foi projetada com três interfaces de rede distintas no servidor `firewall`:

| Interface | Modo VirtualBox | Zona / Rede | Endereço IP / Máscara | Função |
| :--- | :--- | :--- | :--- | :--- |
| `enp0s3` | Bridge | WAN (ISP / Internet) | DHCP (`192.168.18.19/24`) | Acesso externo e saída NAT|
| `enp0s8` | Rede Interna | LAN (Clientes / DHCP) | `192.168.12.254/24` | Gateway da rede interna|
| `enp0s9` | Rede Interna | DMZ (Servidores) | `10.0.12.6/29` | Gateway da zona desmilitarizada (DNS, Web, E-mail)|

---

## ⚙️ Etapas de Configuração

### 1. Identificação do Host
Alteração do hostname do sistema em `/etc/hostname` para `firewall`, seguida de reinicialização (`init 6`).

### 2. Configuração das Interfaces de Rede (`/etc/network/interfaces`)
Definição de endereçamento dinâmico (DHCP) na interface externa e endereçamento estático nas interfaces internas:

```text
auto lo
iface lo inet loopback

# INTERFACE ACESSO INTERNET (WAN)
auto enp0s3
iface enp0s3 inet dhcp

# INTERFACE REDE LAN
auto enp0s8
iface enp0s8 inet static
    address 192.168.12.254
    netmask 255.255.255.0

# INTERFACE DMZ
auto enp0s9
iface enp0s9 inet static
    address 10.0.12.6
    netmask 255.255.255.248