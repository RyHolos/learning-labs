# Lab10 : Follina 0-Day Detected (SOC173)
## 1. Résumé
* **Date :** 18/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC173
* **Verdict :** **True Positive**

## 2. Fiche d'identité de l'alerte
* **Alert Name / Event ID :** `SOC173 - Follina 0-Day Detected` / `123`
* **Date / Heure :** `2022-06-02T15:22:24+03:00`
* **Source de détection :** `SIEM (Malware)`
* **Actifs concernés :** `JonasPRD`
* **MITRE ATT&CK :** `T1566, T1204`
* **IP Address :** `172.16.17.39` (Source)
* **Device Action :** `Allowed`
* **Trigger Reason :** `msdt.exe executed after Office document (CVE-2022-30190)`
* **Fichier impliqué / Hash :** `05-2022-0438.doc` (`52945af1def85b171870b31fa4782e52` - `10.01 Kb`)
* **Verdict final :** `True Positive`
* **Temps de résolution de l'incident :** `28 mn`

## 3. Analyse envoyée sur LetsDefend (EN)
<table>
  <tr>
    <td width="0%">

![alt text](images/phishing_Jonas.png)
![alt text](images/virustotal_mailsender.png)
![alt text](images/virustotal_hash.png)
![alt text](images/JonasPRD_logs.png)
![alt text](images/JonasPRD_terminal.png)
    </td>
    <td width="50%">

**True Positive**
On June 2, 2022, the host JonasPRD received a phishing email from `106.12.156.70` with malware named `05-2022-0438.doc` (MD5: `52945af1def85b171870b31fa4782e52`). It was downloaded and executed, which contacted the C2 at `141.105.65.149` (`www.xmlformats.com`) and downloaded a script executing commands to launch the final payload `rgb.exe` due to the vulnerability `CVE-2022-30190`.

Actions taken: Host was contained and escalated to Tier 2.

</td>
  </tr>
</table>

## 4. IoC
* `106.12.156.70` : IP source de l'email de phishing contenant le malware.
* `ria.ru` : domaine de l'adresse email de phishing.
* `141.105.65.149` : adresse IP du serveur C2 (hébergeant le payload).
* `www.xmlformats.com` : domaine du serveur C2 (hébergeant le payload).
* `52945af1def85b171870b31fa4782e52` : empreinte MD5 du malware.

## 5. Remédiations
* Installer les mises à jour de sécurité Microsoft dès qu'elles sont disponibles (faille 0-day).
* Bloquer les IoC : l'adresse IP C2, le domaine malveillant et l'adresse de l'expéditeur.
* Réinstaller complètement la machine compromise après son isolation.
* Réinitialiser les identifiants de l'utilisateur concerné.

## 6. Bilan
Cette analyse confirme l'importance de se méfier des archives protégées par mot de passe reçues par email, car elles contournent les analyses antivirus classiques. L'attaque est particulièrement sophistiquée : elle contourne les mécanismes de détection en détournant des outils légitimes de Windows.
