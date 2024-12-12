# Update SSL certificates on Norlab NAS

- ULaval will usually provide new certificates to François
- On the NAS, open `Panneau de configuration`, `Sécurité`, `Certificats`
- Get the private key `Action`, `Renouvelement de la certification`, this will allow you to download `Achive.zip` containing `server.key`
- `Importer un certificat`, `Remplacer le certificat`
  - `Clé privée`: Upload `privkey.pem`
  - `Certificat`: .pem file sent by ULaval

