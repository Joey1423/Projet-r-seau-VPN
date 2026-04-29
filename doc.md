
# Guide Complet : Création, Configuration et Vérification du Serveur OpenVPN MFA

Ce document unique regroupe l'historique des commandes de création ainsi que les procédures de vérification pour votre serveur OpenVPN avec double authentification (Google Authenticator) sur Ubuntu.

## PARTIE 1 : Commandes de Création et Configuration
Ces étapes ont été suivies pour installer le service et sécuriser les accès.

### 1.1 Installation des composants
| Commande | Rôle |
|---|---|
| `sudo apt install openvpn libpam-google-authenticator` | Installe le serveur VPN et le module de double authentification. |
| `google-authenticator` | Génère la clé secrète (QR Code) pour votre téléphone. |

### 1.2 Sécurité et Certificats
| Commande | Rôle |
|---|---|
| `sudo openssl dhparam -out /etc/openvpn/server/dh.pem 2048` | Génère le fichier de paramètres Diffie-Hellman pour le chiffrement. |
| `sudo chown vpn:vpn /home/vpn/.google_authenticator` | Attribue le fichier secret à l'utilisateur VPN. |
| `sudo chmod 600 /home/vpn/.google_authenticator` | Sécurise l'accès au code secret (lecture seule par l'utilisateur). |

---

## PARTIE 2 : Procédures de Vérification (Dépannage)
À utiliser si la connexion ne s'établit pas après un redémarrage de la VM.

### 2.1 Diagnostic Rapide
| Commande | Vérification |
|---|---|
| `ip addr` | L'IP doit être **192.168.1.20** (ou celle configurée dans le fichier .ovpn). |
| `date` | L'heure doit être identique à celle de votre téléphone (à la minute près). |
| `sudo systemctl status openvpn@server` | Vérifie que le service est bien **Active (running)**. |

### 2.2 Surveillance des connexions
- `sudo journalctl -u openvpn@server -f` : Affiche les erreurs de connexion en direct.
- `sudo tail -f /var/log/auth.log` : Affiche si le code Google Authenticator est accepté ou refusé.

---

## PARTIE 3 : Rappel Client Windows
Dans votre application OpenVPN Connect sur Windows, assurez-vous que :

- L'IP distante est bien **192.168.1.20**.
- L'option `auth-user-pass` est présente dans le fichier `.ovpn`.
- Vous saisissez votre nom d'utilisateur (`vpn`) et votre code Google à 6 chiffres.

> **Note :** Ce serveur est configuré pour démarrer automatiquement (**enabled**).
