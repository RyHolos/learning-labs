# Lab08 : Whoami Command Detected in Request Body (SOC168)
## 1. Résumé
* **Date :** 13/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC168
* **Verdict :** **True Positive**

## 2. Fiche d'identité de l'alerte
* **Alert Name / Event ID :** `SOC168 - Whoami Command Detected in Request Body` / `118`
* **Date / Heure :** `2022-02-28T04:12:45+03:00`
* **Source de détection :** `SIEM (Web Attack)`
* **Actifs concernés :** `WebServer1004` (`172.16.17.16`)
* **MITRE ATT&CK :** `T1190`
* **IP Address :** `61.177.172.87` (Source) -> `172.16.17.16` (Destination)
* **Device Action :** `Allowed`
* **Trigger Reason :** `Request Body Contains whoami string`
* **URL demandée / Méthode :** `https://172.16.17` (`POST`)
* **User-Agent :** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)`
* **Verdict final :** `True Positive`
* **Temps de résolution de l'incident : `10 mn`**

## 3. Analyse envoyée sur LetsDefend (EN)
<table>
  <tr>
    <td width="0%">
    <img src="images/virustotal.png" width="100%">
    <img src="images/logs.png" width="100%">
      <img src="images/commandes.png" width="100%">
        <img src="images/terminal.png" width="100%">
    </td>
    <td width="50%">

**True Positive:** On `2022-02-28`, external IP `61.177.172.87` exploited a Command Injection vulnerability on `WebServer1004` (`172.16.17.16`) via HTTP `POST` requests targeting `https://172.16.17.16/video/`. The firewall allowed the traffic and the server returned HTTP `200 OK` responses with varying sizes, while EDR process lists and terminal history confirmed the successful execution of OS commands (`ls`, `whoami`, `uname`, `cat /etc/passwd`, and `cat /etc/shadow`) between `04:11` and `04:17`, proving privileged access without any subsequent outbound C2 traffic. Consequently, `WebServer1004` was isolated and the incident was escalated to Tier 2.

</td>
  </tr>
</table>

## 4. IoC
* `61.177.172.87` : adresse IP de l’attaqueur.

## 5. Remédiations
* Réinitialiser tous les mots de passe présents sur le serveur.
* Bloquer l'IP de l'attaquant en liste noire sur le pare-feu périmétrique et le WAF.
* Inspecter le répertoire /video/ sur le serveur web pour supprimer tout fichier malveillant ou corriger la fonction vulnérable qui exécute des commandes système.
* Appliquer le principe du moindre privilège de manière à ce que le serveur ne tourne pas avec les droits root.
* Passer le WAF en mode blocage.

## 6. Bilan
Contrairement à une attaque classique visible dans l'URL, l'attaquant a envoyé ses données de manière cachée dans le corps d'une requête HTTP POST. D'où l'importance de restreindre les privilèges. Le croisement des logs réseau et des logs EDR a permis de confirmer la compromission.


