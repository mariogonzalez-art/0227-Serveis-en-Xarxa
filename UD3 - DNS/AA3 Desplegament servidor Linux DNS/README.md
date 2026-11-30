## Bloc 1. Preparar Ubuntu Server

### 1.1 Assignar el nom i comprovar les interfícies

Fes servir el nom complet assignat al servidor i comprova les interfícies i la ruta per defecte:

```bash
sudo hostnamectl set-hostname nsl
sudo nano /etc/hosts
```

Conserva l'entrada de `localhost` i adapta la línia local del servidor. Aquí `XX` és l'identificador de domini de la llegenda; per exemple, si és `17`, escriu `nsl.serveis17.test`:

```text
127.0.1.1 nsl.serveisXX.test nsl
```

Comprova el nom, les interfícies i la ruta per defecte:

```bash
hostname
hostname -f
ip -br address
ip route
```

`hostname -f` ha de mostrar el nom complet. Identifica el nom real de la interfície de xarxa (`enp0s3`, `ens33` o un altre); no donis per fet que es diu `eth0`.

### 1.2 Configurar una IP estàtica

Edita el fitxer Netplan existent dins de `/etc/netplan/`. Conserva'n la resta de la configuració. Substitueix `INTERFICIE_REAL` pel nom trobat amb `ip -br link`, `C` pel tercer octet assignat i `X` pel darrer octet de la IP del servidor:

```yaml
network:
  version: 2
  ethernets:
    INTERFICIE_REAL:
      dhcp4: false
      addresses:
        - 192.168.C.X/24
      routes:
        - to: default
          via: 192.168.C.254
      nameservers:
        addresses:
          - 8.8.8.8
```

Abans d'instal·lar i provar BIND, el servidor pot utilitzar el DNS extern indicat. Quan BIND funcioni, canvia el DNS del servidor perquè apunti a la seva pròpia IP (`192.168.C.X`).

Valida i aplica la configuració:

```bash
sudo netplan generate
sudo netplan try
```

Si les proves de xarxa són correctes, confirma el canvi i comprova l'adreça, la ruta i la resolució de noms abans de continuar.

---