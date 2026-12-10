# Lab07 : Passwd Found in Requested URL - Possible LFI Attack (SOC170)
## 1. Résumé
* **Date :** 10/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC170
* **Verdict :** **True Positive**

## 2. Fiche d'identité de l'alerte
* **Alert Name / Event ID :** `SOC170 - Passwd Found in Requested URL - Possible LFI Attack` / `120`
* **Date / Heure :** `2022-03-01T10:10:41+03:00`
* **Source de détection :** `SIEM (Web Attack)`
* **Actifs concernés :** `WebServer1006` (`172.16.17.13`)
* **MITRE ATT&CK :** `T1190`
* **IP Address :** `106.55.45.162` (Source) -> `172.16.17.13` (Destination)
* **Device Action :** `Allowed`
* **Trigger Reason :** `URL Contains passwd`
* **URL demandée / Méthode :** `https://172.16.17` (`GET`)
* **User-Agent :** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)`
* **Verdict final :** `True Positive`
* **Temps de résolution de l'incident : `10 mn`**

## 3. Analyse envoyée sur LetsDefend (EN)

![alt text](image/firewall-log-blocked.png)
![alt text](images/virustotal-ip-source.png)

* * An external IP address (`106.55.45.162`, hosted by Tencent Cloud in China) attempted a Local File Inclusion (`LFI`) attack against `WebServer1006` (`172.16.17.13`) using the payload `/?file=../../../../etc/passwd`. Although the firewall allowed the request, log analysis shows the server responded with an `HTTP 500` error (`0 bytes`), confirming the attack failed and no sensitive data was exposed. No `Tier 2` escalation or host containment is required.


## 4. IoC
* 106.55.45.162 : IP address of the attacker

## 5. Remédiations
### Remédiations recommandées
* **Blocage réseau :** Bloquer l'adresse IP source `106.55.45.162` sur le pare-feu périmétrique et le WAF.
* **Durcissement WAF :** Passer l'action du pare-feu applicatif de `Allowed` à `Block` pour les signatures de traversée de répertoires (`../`) et d'accès aux fichiers système (`/etc/passwd`).

## 6. Bilan
L'attaquant a voulu savoir si une faille existait sur le serveur en trompant le site web pour le forcer à afficher la liste de tous les utilisateurs du serveur, qui devrait rester privée. Si la faille avait été présente, il aurait pu voler des fichiers bien plus sensibles.