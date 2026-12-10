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

Ens connectem per SSH per a més comoditat.

![](./img/7.png)

Instal·la el servei i les eines de diagnosi:

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

![](./img/8.png)

![](./img/9.png)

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
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.2.13; };

    forwarders {
        8.8.8.8;
    };
    forward only;
};
```

Editem el fitxer `/etc/bind/named.conf.options`

![](./img/10.png)

La llista `xarxa_local` limita les consultes i la recursió al mateix servidor i als equips del laboratori. `forward only;` fa que les consultes externes s'enviïn al reenviador, en lloc de començar una cerca iterativa des del servidor. No habilitis la recursió per a qualsevol origen ni obris les transferències de zona globalment.

Comprova la sintaxi, reinicia el servei i consulta un domini extern:

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
dig @127.0.0.1 google.com A
```

Consultem totes les comandes:

![](./img/11.png)


La resposta ha de tenir `status: NOERROR` i una adreça a la secció `ANSWER`. Si no és així, no continuïs amb les zones fins a resoldre la configuració o la connectivitat.

> **[CAPTURA 1 — Identitat, xarxa i reenviament absolut]** Inclou `hostname -f`, les interfícies i la ruta del servidor, i la consulta `dig @127.0.0.1 google.com A`. Ha de quedar clar que la consulta s'ha fet al BIND local i que ha retornat una resposta vàlida; no presentis sortides d'exemple com si fossin de la teva màquina.

---

<a id="zones"></a>

## Bloc 3. Crear les zones directa i inversa

### 3.1 Declarar les zones

Crea el directori dels fitxers de zona:

```bash
sudo mkdir -p /etc/bind/zones
```

![](./img/12.png)

Edita `/etc/bind/named.conf.local` i declara la zona pròpia i la zona inversa del segment `/24`. Substitueix `XX` pel codi de la zona, `C` pel tercer octet de la xarxa i `IP_SECUNDARI_AUTORITZAT` per la IP real del secundari del company:


```conf
zone "serveis13.test" {
    type primary;
    file "/etc/bind/zones/db.serveis13.test";
    allow-transfer { 192.168.2.4; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.2.4; };
    notify yes;
};
```

![](./img/13.png)


`primary` és el terme actual de BIND per al servidor que manté la zona editable; en configuracions antigues també es pot trobar `master`. La zona inversa d'una xarxa `192.168.C.0/24` es forma invertint els tres primers octets: `C.168.192.in-addr.arpa`.

### 3.2 Crear el fitxer de zona directa

Primerament, agafem el nostre darrer octet de la nostra màquina física (el nostre pc) i la posem com a darre octet del nostre client (Zorin OS).

![](./img/14.png)

![](./img/15.png)


Pots partir de `/etc/bind/db.local`, però elimina o adapta els registres de loopback que no corresponguin al teu domini. El fitxer ha de contenir:

- Un registre `SOA` amb el servidor primari, el contacte administratiu i els temporitzadors.
- Un registre `NS` per al servidor autoritatiu.
- Registres `A` per al servidor (`nsl`), el gateway (`gw`) i el client.
- Un àlies `server` que apunti al nom canònic del servidor.

Estructura de referència. Substitueix `XX` pel codi de la zona, `C` pel tercer octet, `X` per l'últim octet del servidor i `Y` per l'últim octet del client:

```dns
$TTL 604800
@   IN  SOA nsl.serveis13.test. admin.serveis13.test. (
        2026113001 ; serial: incrementa'l cada vegada que edites la zona
        3600       ; refresh
        900        ; retry
        2419200    ; expire
        86400 )    ; negative cache TTL

@       IN  NS      nsl.serveis13.test.
nsl     IN  A       192.168.2.13
gw      IN  A       192.168.2.254
client  IN  A       192.168.2.227
server  IN  CNAME   nsl.serveis13.test.
```

<br>

![](./img/16.png)


Canvia les adreces pels valors reals assignats. El punt final dels FQDN dins d'un fitxer de zona indica que són noms absoluts; ometre'l pot fer que BIND hi afegeixi el domini de la zona.

### 3.3 Crear el fitxer de zona inversa

La zona inversa ha d'incloure els registres `PTR` corresponents als noms que has publicat a la zona directa:

```dns
$TTL 604800
@   IN  SOA nsl.serveisXX.test. admin.serveisXX.test. (
        2026113001
        3600
        900
        2419200
        86400 )

@       IN  NS      nsl.serveis13.test.
13      IN  PTR     nsl.serveis13.test.
254     IN  PTR     gw.serveis13.test.
227     IN  PTR     client.serveis13.test.
```

![](./img/17.png)


En aquest fitxer, `X` i `Y` són només els últims octets de les adreces del servidor i del client (no escriguis la IP completa al camp `PTR`). `C` continua sent el tercer octet de la xarxa. Desa el fitxer com `/etc/bind/zones/db.192.168.C` i incrementa el número de sèrie del `SOA` cada vegada que canviïs les dades de la zona.

### 3.4 Validar i provar les zones

Abans de reiniciar BIND, substitueix `XX` i `C` pels valors assignats i valida la configuració general i cadascun dels fitxers:

```bash
sudo named-checkconf
sudo named-checkzone serveisXX.test /etc/bind/zones/db.serveisXX.test
sudo named-checkzone C.168.192.in-addr.arpa /etc/bind/zones/db.192.168.C
```

Comprovem...

![](./img/18.png)


Si les comprovacions no mostren errors, reinicia el servei i consulta el DNS local:

```bash
sudo systemctl restart bind9
sudo systemctl status bind9
dig @192.168.C.X nsl.serveisXX.test A
dig @192.168.C.X server.serveisXX.test A
dig @192.168.C.X gw.serveisXX.test A
dig @192.168.C.X -x 192.168.C.X
```

![](./img/19.png)

![](./img/20.png)

![](./img/21.png)


Comprova que els noms resolen a les adreces assignades i que la consulta inversa retorna el FQDN esperat. Una resposta `NXDOMAIN` és diferent d'un error de servei: indica que el nom consultat no existeix a la zona que ha respost.

> **[CAPTURA 2 — Zones directa i inversa]** Mostra els registres dels dos fitxers de zona i les sortides de `named-checkconf` i `named-checkzone` per a cada zona. Afegeix consultes `dig` de la zona directa (inclòs l'àlies) i una consulta inversa; han de correspondre a les IP i als noms assignats al teu laboratori.

---

<a id="secundaria"></a>

## Bloc 4. Configurar la zona secundària i les transferències

En aquesta pràctica hi ha dues tasques relacionades però diferents:

1. Configurar el teu servidor com a **secundari** de `waytoit.test`, descarregant la zona del seu servidor primari.
2. Autoritzar el servidor secundari del teu company perquè pugui obtenir una còpia de la teva zona `serveisXX.test`.

Una transferència només funcionarà si hi ha connectivitat entre els servidors i el primari autoritza explícitament la IP del secundari. Coordina les dades amb el company i el docent.

### 4.1 El teu servidor com a secundari de `waytoit.test`

Afegeix a `/etc/bind/named.conf.local` una declaració de zona secundària. Substitueix `IP_DEL_SERVIDOR_PRIMARI` per l'adreça del servidor mestre de `waytoit.test` que t'hagi indicat el docent:

```conf
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { IP_DEL_SERVIDOR_PRIMARI; };
};
```

![](./img/22.png)

En versions o exemples antics de BIND es pot trobar `slave` en lloc de `secondary`, i `masters` en lloc de `primaries`. Fes servir una sola sintaxi coherent amb la versió instal·lada. El servidor primari de `waytoit.test` ha de permetre la transferència cap a la IP del teu secundari.

Demana a BIND que actualitzi la còpia i comprova que la zona respon:

```bash
sudo rndc refresh waytoit.test
sudo journalctl -u bind9 -n 50 --no-pager
dig @127.0.0.1 waytoit.test SOA
```

![](./img/23.png)

La còpia secundària es desa a `/var/cache/bind`. Si no apareix o no respon, comprova la IP del primari, la connectivitat i els permisos de transferència al servidor primari. `rndc refresh` demana una comprovació d'actualització; no és el mateix que editar el fitxer d'una zona primària.

### 4.2 Autoritzar el secundari perquè copiï la teva zona

A les declaracions de les teves zones primàries, limita `allow-transfer` a la IP del servidor secundari del company. `notify yes;` informa els secundaris quan hi ha canvis. No utilitzis `allow-transfer { any; };`.

Després de validar i reiniciar el servei, demana al company que configuri la seva zona secundària i comprova la transferència des dels dos extrems. Substitueix `IP_SECUNDARI` per l'adreça real del servidor secundari, no pel text del marcador:

```bash
dig @IP_SECUNDARI serveisXX.test SOA
dig @IP_SECUNDARI serveisXX.test NS
```

La resposta del secundari ha de contenir les dades de la zona i un número de sèrie coherent amb el primari. Si edites la zona, incrementa el serial i torna a validar-la abans de recarregar BIND.

> **[CAPTURA 3 — Zona secundària i transferència]** Documenta les dues parts: `waytoit.test` descarregada al teu servidor secundari i la teva zona pròpia consultable des del secundari del company. Identifica quin equip fa de primari i quin de secundari en cada cas, i mostra les consultes i els serials que permeten comprovar les dades transferides.

---

<a id="condicional"></a>

## Bloc 5. Configurar el reenviador condicional

Per enviar les consultes de `escolapia.cat` al servidor DNS concret indicat pel PDF (`81.88.57.102`), afegeix aquesta zona a `/etc/bind/named.conf.local`. Si el docent et proporciona una altra IP, utilitza la que t'indiqui:

```conf
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```

Abans d'executar les proves, substitueix `C` pel tercer octet de la teva xarxa i `X` pel darrer octet de la IP del servidor DNS. Després, valida la configuració, reinicia BIND i consulta un nom del domini indicat:

```bash
sudo named-checkconf
sudo systemctl restart bind9
dig @192.168.C.X escolapia.cat NS
```

També pots comprovar-ho amb `nslookup`:

```text
nslookup
> server 192.168.C.X
> set type=NS
> escolapia.cat
> exit
```

La resposta dependrà de la connectivitat i de les dades vigents del domini. Registra el que has observat; no copiïs una resposta d'exemple ni donis per fet que un domini extern sempre retorna els mateixos valors.

---

<a id="client"></a>

## Bloc 6. Configurar i provar el client

Configura el client amb l'adreça IP que t'hagin assignat: a `192.168.C.Y`, `C` és el tercer octet de la subxarxa i `Y` l'últim octet del client. Configura la màscara `/24`, el gateway `192.168.C.254` i el DNS `192.168.C.X` (la IP del servidor, amb el seu `X` assignat). El client i el servidor han d'estar al mateix segment de xarxa.

En les consultes següents, substitueix `XX` pel mateix identificador de domini indicat a la llegenda, i `C.X` per la IP real del servidor DNS.

Des del client, comprova:

1. La connectivitat IP amb el servidor DNS.
2. La resolució del servidor i dels noms de la zona pròpia.
3. La resolució inversa de la IP del servidor.
4. La resolució d'un domini extern mitjançant el reenviador absolut.
5. La resolució de `escolapia.cat` mitjançant el reenviador condicional.

Exemples de comprovació des d'un client Linux:

```bash
ip address
ip route
resolvectl status
dig @192.168.C.X nsl.serveisXX.test A
dig @192.168.C.X -x 192.168.C.X
dig @192.168.C.X google.com A
dig @192.168.C.X escolapia.cat NS
```

Si fas servir Windows, pots comprovar el servidor configurat amb `ipconfig /all` i consultar noms amb `nslookup`. No confonguis un error de `ping` amb un error DNS: ICMP pot estar filtrat encara que la resolució del nom funcioni.

> **[CAPTURA 4 — Client i proves de resolució]** Mostra que el client utilitza la IP del servidor DNS del laboratori i les consultes a un nom propi, la IP del servidor amb `-x`, `google.com` i `escolapia.cat`. Deixa visibles el servidor consultat i els resultats; si fas servir Windows, pots aportar la sortida equivalent de `nslookup`.

---

<a id="diagnosi"></a>
