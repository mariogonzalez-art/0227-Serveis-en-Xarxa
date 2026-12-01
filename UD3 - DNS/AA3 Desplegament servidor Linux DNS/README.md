## Bloc 1. Preparar Ubuntu Server

### 1.1 Assignar el nom i comprovar les interfícies

Fes servir el nom complet assignat al servidor i comprova les interfícies i la ruta per defecte:

```bash
sudo hostnamectl set-hostname nsl
sudo nano /etc/hosts
```

![](./img/1.png)

Conserva l'entrada de `localhost` i adapta la línia local del servidor. Aquí `XX` és l'identificador de domini de la llegenda; per exemple, si és `17`, escriu `nsl.serveis17.test`:

```text
127.0.1.1 nsl.serveisXX.test nsl
```

![](./img/2.png)

Comprova el nom, les interfícies i la ruta per defecte:

```bash
hostname
hostname -f
ip -br address
ip route
```

![](./img/3.png)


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

![](./img/4.png)

![](./img/5.png)

Abans d'instal·lar i provar BIND, el servidor pot utilitzar el DNS extern indicat. Quan BIND funcioni, canvia el DNS del servidor perquè apunti a la seva pròpia IP (`192.168.C.X`).

Valida i aplica la configuració:

```bash
sudo netplan generate
sudo netplan try
```

![](./img/6.png)



Si les proves de xarxa són correctes, confirma el canvi i comprova l'adreça, la ruta i la resolució de noms abans de continuar.

---

## Bloc 2. Instal·lar i protegir BIND9

### 2.1 Instal·lació

Instal·la el servei i les eines de diagnosi:

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

Els fitxers principals que utilitzaràs són:

| Fitxer | Contingut |
|---|---|
| `/etc/bind/named.conf` | Configuració principal i inclusió dels altres fitxers. |
| `/etc/bind/named.conf.options` | Opcions generals, ACL, recursió i reenviadors. |
| `/etc/bind/named.conf.local` | Declaracions de les zones del laboratori. |
| `/etc/bind/zones/` | Fitxers de les zones primària directa i inversa. |

### 2.2 Limitar les consultes i establir el reenviador absolut

Edita `/etc/bind/named.conf.options`. En aquest exemple, `C` és el tercer octet de la xarxa i `X` és el darrer octet de la IP del servidor. Substitueix-los abans de desar el fitxer:

```conf
acl "xarxa_local" {
    127.0.0.1;
    192.168.C.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.C.X; };

    forwarders {
        8.8.8.8;
    };
    forward only;
};
```

La llista `xarxa_local` limita les consultes i la recursió al mateix servidor i als equips del laboratori. `forward only;` fa que les consultes externes s'enviïn al reenviador, en lloc de començar una cerca iterativa des del servidor. No habilitis la recursió per a qualsevol origen ni obris les transferències de zona globalment.

Comprova la sintaxi, reinicia el servei i consulta un domini extern:

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
dig @127.0.0.1 google.com A
```

La resposta ha de tenir `status: NOERROR` i una adreça a la secció `ANSWER`. Si no és així, no continuïs amb les zones fins a resoldre la configuració o la connectivitat.

> **[CAPTURA 1 — Identitat, xarxa i reenviament absolut]** Inclou `hostname -f`, les interfícies i la ruta del servidor, i la consulta `dig @127.0.0.1 google.com A`. Ha de quedar clar que la consulta s'ha fet al BIND local i que ha retornat una resposta vàlida; no presentis sortides d'exemple com si fossin de la teva màquina.

---

<a id="zones"></a>