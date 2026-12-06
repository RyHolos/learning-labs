# Lab05 : RDP Brute Force Detected (SOC176)
## 1. Résumé
* **Date :** 06/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC176 (EventID 234)
* **Verdict :** **True Positive – RDP brute force attack succeeded**

Le 7 mars 2024 à 09:44, l'IP `218.92.0.56` a compromis l'hôte de Matthew (`172.16.17.148`) par force brute RDP et effectué de la reconnaissance via cmd.exe (whoami, net user, netstat).
Aucun trafic C2 détecté. L'hôte a été isolé et l'incident escaladé.

## 2. Fiche d'identité de l'alerte
* **Alert Name / Event ID :** `SOC176 - RDP Brute Force Detected` / `234`
* **Date / Heure :** `2024-03-07T11:44:00+03:00`
* **Source de détection :** `SIEM / Pare-feu (Protocole RDP)`
* **Actifs concernés :** `Matthew` (`172.16.17.148`)
* **MITRE ATT&CK :** `T1078`, `T1078.002`, `T1059`, `T1059.003`, `T1110`, `T1087`
* **IP Address :** `218.92.0.56` (Source) -> `172.16.17.148` (Destination)
* **AV/EDR Action :** `Firewall Action : Allowed`
* **Trigger Reason :** `Login failure from a single source with different non existing accounts`
* **Verdict final :** `Vrai Positif` 
* **Temps de résolution de l'incident : `28 mn`**

## 3. Analyse envoyée sur LetsDefend (EN)

<table>
  <tr>
    <td width="40%">
      <img src="images/threat-intel-sourceip.png" width="100%">
        <img src="images/brute-force-log.png" width ="100%"> 
        <img src="images/reconnaisance.png" width ="100%"> 
    </td>
    <td width="50%">

**Verdict: True Positive**
- On March 7, 2024 starting at 09:44:00, the host of the user Matthew (`172.16.17.148`) was targeted by an RDP brute-force attack from the external IP `218.92.0.56`.
- The login succeeded at 09:44:59 on the Matthew account, and the attacker executed local reconnaissance commands via `cmd.exe` (`whoami`, `net user letsdefend`, `net localgroup administrators`, `netstat -ano`).
- No C2 communication, malicious files, or suspicious outbound network connections were found in the logs or on the host.
- Action taken: Isolated the host to prevent any further attacker activity or C2 contact, and escalated to Tier 2 for password reset and remediation.

</td>
  </tr>
</table>

## 4. IoC
* **IP de l'attaquant :** `218.92.0.56`

## 5. Remédiations
* **Réinitialisation des accès.** Forcer le changement de mot de passe de l'utilisateur Matthew  et activer l'authentification multifacteur.
* **Blocage réseau.** Bloquer l'adresse IP malveillante (`218.92.0.56`) au niveau du pare-feu.
* Fermer l'exposition directe du port RDP (`3389`) sur Internet, imposer l'usage d'un VPN pour l'accès distant et restreindre les connexions par liste blanche (IP autorisées) ou filtrage géographique.
* **Vérification.** Effectuer une analyse approfondie (niveau 2) sur le poste `172.16.17.148` avant de lever l'isolation réseau.

## 6. Bilan
Suite à l'erreur du lab04, j'ai bien vérifié l'ensemble des sources d'information disponibles (logs et hôte) pour affirmer qu'il n'y a pas de signes de connexions extérieures après le succès de l'attaque



