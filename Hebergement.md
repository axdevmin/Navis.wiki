## Hébergement

### Réseau local

La connexion en réseau local est le mode par défaut. Le MJ lance le serveur et les joueurs se connectent via `http://<IP_DU_MJ>:3000`.

### Accès à distance

Pour permettre aux joueurs d'accéder à distance, deux approches :

- **VPN** : beaucoup de routeurs modernes intègrent un serveur VPN. Consultez la documentation de votre routeur.
- **DDNS + redirection de port** : utilisez un service DDNS (gratuit ou payant) pour associer un nom de domaine à votre IP. Configurez une redirection de port sur votre routeur.

### Hébergement sur un serveur (VPS)

#### Architecture

Le VPS étant une machine à faibles ressources (1 vCPU, 1 Go RAM), la compilation n'est pas réalisée dessus :

- **GitHub Actions** (runner puissant) construit l'image Docker et la pousse sur Docker Hub
- **VPS** (faibles ressources) tire seulement l'image pré-construite et l'exécute

```
push sur master
      │
      ▼
① Build image Docker (GitHub Actions)
      │
      ▼
② Push image vers Docker Hub
      │
      ▼
③ SSH → VPS → docker pull + redémarrage (~1 min)
      │
      ▼
✅  App mise à jour sur https://votre-domaine.duckdns.org
```

#### Prérequis

- Compte Oracle Cloud avec VM gratuite (Ubuntu 20.04+) ou tout autre VPS
- IP publique réservée (statique)
- Sous-domaine [DuckDNS](https://www.duckdns.org) pointant vers votre IP
- Ports 22, 80 et 443 ouverts dans le pare-feu
- Compte [Docker Hub](https://hub.docker.com)

#### Étape 1 — Installer Docker sur le VPS

Connectez-vous en SSH, puis :

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu focal stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

#### Étape 2 — Lancer le conteneur

```bash
sudo docker pull votre-user/navis:latest

sudo docker run -d \
  --name navis \
  --restart always \
  -p 3000:3000 \
  -v /home/ubuntu/navis-data:/var/data/navis \
  -e DATA_DIRECTORY=/var/data/navis \
  -e DM_PASSWORD='votre-mot-de-passe-mj' \
  -e PC_PASSWORD='votre-mot-de-passe-joueurs' \
  votre-user/navis:latest
```

> **Persistance des données :** le flag `-v` monte un dossier de l'hôte dans le conteneur. Toutes les cartes, tokens et notes y sont stockés et survivent aux redémarrages et mises à jour.

#### Étape 3 — HTTPS avec nginx + Let's Encrypt

```bash
sudo apt-get install -y nginx certbot python3-certbot-nginx

# Ouvrir les ports 80 et 443 dans le pare-feu
sudo iptables -I INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables-save | sudo tee /etc/iptables/rules.v4

# Configuration nginx
sudo tee /etc/nginx/sites-available/navis > /dev/null << 'EOF'
server {
    listen 80;
    server_name votre-domaine.duckdns.org;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        client_max_body_size 100m;
    }
}
EOF

sudo ln -sf /etc/nginx/sites-available/navis /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl restart nginx

# Certificat SSL — certbot mettra à jour la configuration nginx automatiquement
sudo certbot --nginx -d votre-domaine.duckdns.org --non-interactive --agree-tos -m votre@email.com
```

L'application est accessible sur :
- `https://votre-domaine.duckdns.org` — Joueurs
- `https://votre-domaine.duckdns.org/mj` — Maître du Jeu

#### Étape 4 — Déploiement automatique (GitHub Actions)

Deux workflows sont disponibles :

| Pipeline | Fichier | Déclencheur |
|----------|---------|-------------|
| Build, Push & Deploy | `deploy.yml` | Chaque push sur `master` |
| Build & Push (manuel) | `docker.yml` | Déclenchement manuel seulement |

Ajoutez les secrets suivants dans **Settings → Secrets and variables → Actions** :

| Secret | Description |
|--------|-------------|
| `VPS_HOST` | IP publique du VPS |
| `VPS_SSH_KEY` | Clé SSH privée pour la connexion au VPS |
| `DOCKERHUB_USERNAME` | Nom d'utilisateur Docker Hub |
| `DOCKERHUB_TOKEN` | Token d'accès Docker Hub |
| `DM_PASSWORD` | Mot de passe interface MJ |
| `PC_PASSWORD` | Mot de passe interface joueurs |

### Utilisation avec un reverse proxy

Configurez l'URL de base avec la variable `PUBLIC_URL` :

```bash
PUBLIC_URL=https://mon-site.com/navis npm start
```

#### Exemple nginx

```conf
upstream navis {
    server 127.0.0.1:3000;
}

server {
    listen       80;
    server_name  mon-site.com;

    location /navis {
        rewrite ^/navis(/.*)$ $1 break;
        proxy_pass http://navis/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

#### Exemple Apache HTTPD

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule proxy_wstunnel_module modules/mod_proxy_wstunnel.so

<VirtualHost *:80>

  RewriteEngine On

  RewriteCond %{HTTP:Upgrade} websocket               [NC]
  RewriteRule /navis/(.*)           ws://127.0.0.1:3000/$1  [P]

  ProxyPass /navis http://127.0.0.1:3000
  ProxyPassReverse /navis http://127.0.0.1:3000
</VirtualHost>
```
