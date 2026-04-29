# Serveur VPN déployé et accessible depuis l'extérieur

## Capture d'écran

![Serveur VPN déployé](IMG_3228.JPEG)

## Description

Cette capture d'écran illustre les problèmes rencontrés lors du déploiement du serveur VPN et les tentatives de résolution.

### Problèmes courants et solutions essayées :

#### 1. Problème : Le serveur n'est pas accessible depuis l'extérieur
- **Cause possible :** Le pare-feu bloque les connexions entrantes
- **Solutions essayées :**
  - Ouverture du port VPN (ex: 1194/UDP) sur le pare-feu
  - Redirection des ports sur le routeur
  - Vérification de la configuration NAT

#### 2. Problème : La connexion VPN échoue
- **Cause possible :** Certificats invalides ou expirés
- **Solutions essayées :**
  - Régénération des certificats avec `easy-rsa`
  - Vérification de la date de validité
  - Import des certificats sur le client

#### 3. Problème : Authentification échouée
- **Cause possible :** Mauvais identifiants ou configuration client
- **Solutions essayées :**
  - Vérification du fichier de configuration `.ovpn`
  - Recréation des clés et certificats
  - Vérification des logs (`/var/log/openvpn.log`)

#### 4. Problème : DNS ne fonctionne pas après connexion
- **Cause possible :** Serveur DNS non configuré
- **Solutions essayées :**
  - Ajout de `push "dhcp-option DNS 8.8.8.8"` dans la config
  - Vérification du fichier `/etc/resolv.conf`