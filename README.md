# Packet Tracer Parancsok

## 1. Router / Switch

### 1.1 Módok

Alapvető módok:
- felhasználói végrehajtó (user execution) mód: alap mód
- privilegizált mód: `en` / `enable` beírása után
- globális konfigurációs mód: `conf t` / `configure terminal` után (itt állítjuk be a dolgokat)
- interfész konfigurációs mód: `int g0/0` / `interface vlan 1` után

```bash
# belépés privilegizált módba
en

# belépés globális konfigurációs módba
conf t 

# belépés interfész konfigurációs módba (g0/0, vlan 1, g0/1 stb.)
int g0/0

# visszalépés az előző módba
exit
```

### 1.2 Jelszavak

Alapvető jelszavak:
- **Privilegizált mód jelszava**: `en` / `enable` beírása után ezt kell beírni
- **Konzol jelszó**: Ha (kék) konzol kábellel csatlakozunk, ezt kell beírni
- **Telnet jelszó**: Ha CMD-vel csatlakozunk, ezt kell beírni( `telnet 192.168.10.253` )

```bash
# enable password / secret (privilegizált mód jelszava)
enable password SuperSecretPassword123
enable secret SuperSecretPassword123

# konzol jelszó
line con 0
password SuperSecretPassword123
login
exit

# telnet jelszó
line vty 0 15
password SuperSecretPassword123
login
exit

# jelszavak titkosítása
service password-encription
```

### 1.3 Egyéb

**Message of the day**: User exec módban ezt látjuk elsőként

```bash
# a nap üzenete / message of the day / motd banner
banner motd "Üdv a klubban!"

# hosname
hostname KONVEKTOR_KAROLY_ROUTER
```

## 2. Switch

### 2.1 IP beállítások

```bash
# IP adás a Switchnek
int vlan 1
ip addr 192.168.10.253 255.255.255.0
no shut

# default gateway megadása
ip default-gateway 192.168.10.254
```

## 3. Router

### 3.1 Alap IP beállítások
```bash
# router beállítása default gatewayként
int g0/0
ip addr 192.168.10.254 255.255.255.0
no shut
```

### 3.2 Statikus forgalomirányítás

**Fontos**: Ne felejts el megadni IP címeket az interfészeknek (`int g0/0`)!

```bash
# ip route <célhálózat HÁLÓZATI címe> <célhálózat alhálózati maszkja> <MÁSIK router IP-je>
ip route 192.168.10.0 255.255.255.0 192.168.30.2
```

### 3.3 DHCP

```bash
# DHCP
ip dhcp pool KINA
network 192.168.10.0
default-router 192.168.10.254
dns-server 10.10.10.1
```