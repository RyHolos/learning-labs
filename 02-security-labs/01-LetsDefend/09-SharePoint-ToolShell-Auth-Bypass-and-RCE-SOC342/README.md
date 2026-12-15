# Lab09 : SharePoint ToolShell Auth Bypass and RCE (SOC342)
## 1. Résumé
* **Date :** 15/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC342
* **Verdict :** **True Positive**

## 2. Fiche d'identité de l'alerte
* **Alert Name / Event ID :** `SOC342 - CVE-2025-53770 SharePoint ToolShell Auth Bypass and RCE` / `320`
* **Date / Heure :** `2025-07-22T13:07:10+03:00`
* **Source de détection :** `SIEM (Web Attack)`
* **Actifs concernés :** `SharePoint01`
* **MITRE ATT&CK :** `T1078, T1190, T1047, T1059.003, T1204.002, T1569.002, T1505.003, T1543.003, T1016, T1033, T1049, T1057, T1082, T1083, T1087, T1518`
* **IP Address :** `107.191.58.76` (Source) -> `SharePoint01` (Destination)
* **Device Action :** `Allowed`
* **Trigger Reason :** `CVE-2025-53770 SharePoint ToolShell Auth Bypass and RCE (Referer: /_layouts/SignOut.aspx | Content-Length: 7699)`
* **URL demandée / Méthode :** `/_layouts/15/ToolPane.aspx?DisplayMode=Edit&a=/ToolPane.aspx` (`POST`)

* **Verdict final :** `True Positive`
* **Temps de résolution de l'incident :** `10 mn`


## 3. Analyse envoyée sur LetsDefend (EN)


<table>
  <tr>
    <td width="0%">
    <img src="images/virustotal.png" width="100%">
    <img src="images/execution-post.png" width="100%">
    </td>
    <td width="50%">

**True Positive**.
External IP `107.191.58.76` exploited **CVE-2025-53770** (SharePoint Auth Bypass & RCE) on `SharePoint01` via an allowed `POST` request to `/_layouts/15/ToolPane.aspx`. Actions Taken: isolated `SharePoint01` via EDR and escalated to Tier 2.

</td>
  </tr>
</table>

## 4. IoC
Adresse ip de l'attaquant : `107.191.58.76`

## 5. Remédiations
* Ajouter l'adresse IP de l'attaquant en liste noire.
* Supprimer le fichier malveillant `spinstall0.aspx`
* Appliquer les correctifs Microsoft corrigeant la vulnérabilité `CVE-2025-53770`
* Réinitialiser les identifiants des comptes de service SharePoint et comptes administrateurs associés.

## 6. Bilan
L'attaquant à forcé le serveur à exécuter le contenu de sa requête POST. Il a eu accès à tout le serveur à cause de la vulnérabilité de Microsoft SharePoint Server. Un pare-feu applicatif en mode blocage aurait pu détecter et stopper l'incident.