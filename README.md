# Durcissement de ma Raspberry Pi

J'ai audité puis durci la Raspberry Pi qui me sert de petit serveur chez moi : SSH par clé seule, pare-feu relu règle par règle (avec le contournement par Docker), fail2ban et mises à jour de sécurité automatiques.

## Contexte

Ma Pi est une Raspberry Pi 4 sous Raspberry Pi OS 64 bits (Debian 13 « Trixie »). Elle tourne en continu et héberge mon VPN WireGuard, plusieurs sites perso en Node.js (ports 3000 à 3005, gérés par pm2), un serveur Minecraft et Docker. Deux tunnels WireGuard séparés servent aussi à des proches, chacun pour un seul service.

De l'extérieur, on n'y accède que par le VPN. Chez moi, deux appareils y accèdent sans VPN : mon PC et mon iPhone.

Je l'avais installée petit à petit, sans vraiment penser à la sécurité. Un premier bilan en octobre a montré plusieurs problèmes : SSH acceptait encore le mot de passe, Jellyfin était joignable depuis tout le réseau de chez moi, rien ne freinait une attaque sur SSH et je faisais les mises à jour à la main. J'ai donc fait un audit complet, puis j'ai corrigé chaque point en gardant une preuve.

## Méthode

1. Audit de départ avec Lynis 3.1.4, et mes propres tests : connexion SSH sans clé, `Test-NetConnection` depuis le PC, `ss -tulpn` sur la Pi.
2. Entraînement sur une VM Debian 13 (VirtualBox, un instantané avant chaque étape) pour les étapes qui risquent de me couper l'accès : SSH, ufw, Docker et fail2ban.
3. Application sur la Pi, après une sauvegarde des configurations copiée sur le PC. Mon accès de secours était Raspberry Pi Connect : il ne passe pas par SSH, donc une erreur dans SSH ou dans ufw ne me bloque pas dehors.
4. Nouvel audit Lynis et mêmes tests qu'au départ.

J'ai noté chaque commande et chaque résultat dans un journal de bord. Les captures de ce dépôt viennent de ce journal.

## Constats de départ

| # | Constat | Risque | Preuve |
|---|---------|--------|--------|
| 1 | SSH accepte la connexion par mot de passe : `50-cloud-init.conf` contient `PasswordAuthentication yes` | Élevé | [01](screenshots/01-ssh-probe-before.png), [02](screenshots/02-sshd-T-before.png) |
| 2 | Jellyfin (port 8096) répond depuis tout le réseau de chez moi, alors qu'aucune règle ufw ne l'autorise : Docker passe à côté du pare-feu | Élevé | [03](screenshots/03-listening-ports-before.png), [04](screenshots/04-jellyfin-lan-before.png) |
| 3 | SSH ouvert à tout le réseau de chez moi (`192.168.1.0/24`) | Moyen | [ufw-avant-2026-11-29.txt](configs/ufw-avant-2026-11-29.txt), règle 5 |
| 4 | Pas de fail2ban : rien ne limite les essais de connexion sur SSH | Moyen | Lynis `DEB-0880` |
| 5 | Mises à jour faites à la main : 8 correctifs de sécurité en attente le 10/12 | Moyen | [19](screenshots/19-updates-pending.png) |

Indice Lynis au départ : 64.

Lynis n'a pas vu les deux constats les plus graves. Il ne teste pas `PasswordAuthentication`, et il ne voit pas que Docker contourne ufw. Je les ai trouvés avec mes propres tests.

## Corrections

### 1. SSH par clé seule

Une seule clé est autorisée sur la Pi : celle de mon PC. J'ai créé le fichier `/etc/ssh/sshd_config.d/10-cle-seule.conf` avec deux lignes :

```
PasswordAuthentication no
PermitRootLogin no
```

À l'installation, Raspberry Pi OS crée aussi `50-cloud-init.conf`, qui contient `PasswordAuthentication yes`. sshd lit les fichiers de `sshd_config.d/` dans l'ordre alphabétique et garde la première valeur lue. Si j'avais seulement modifié `sshd_config`, ce fichier aurait remis le mot de passe. Mon fichier commence donc par `10` pour être lu avant lui. J'avais d'abord reproduit ce piège sur la VM ([08](screenshots/08-vm-sshd-file-order-trap.png)).

`sshd -T`, qui affiche la configuration que sshd applique vraiment, montre le résultat ([05](screenshots/05-ssh-key-only-applied.png)). Puis j'ai testé depuis le PC, avec une fenêtre de secours toujours ouverte ([06](screenshots/06-ssh-tests-after.png), [07](screenshots/07-ssh-log-after.png)) :

- sans clé : `Permission denied (publickey)`, le mot de passe n'est plus proposé
- en root : refusé
- avec ma clé : la connexion marche

### 2. Le contournement d'ufw par Docker

Jellyfin tournait dans un conteneur Docker avec son port 8096 publié. Aucune règle ufw ne l'autorisait, et pourtant il répondait depuis le PC.

| Avant | Après |
|-------|-------|
| ![Jellyfin joignable depuis le PC](screenshots/04-jellyfin-lan-before.png) | ![Jellyfin fermé](screenshots/13-jellyfin-lan-after.png) |

J'ai d'abord reproduit le problème sur la VM, avec un conteneur nginx publié sur le port 8080. Depuis le PC, le port 9000 (sans règle) était bien bloqué, mais le 8080 répondait ([10](screenshots/10-vm-docker-bypass-test.png)).

Le trafic vers un conteneur traverse la machine pour aller au conteneur. Il passe donc par la chaîne FORWARD du pare-feu, où Docker place ses propres règles (`DOCKER-USER`, `DOCKER`) avant celles d'ufw. Les règles d'entrée d'ufw (chaîne INPUT) ne le voient jamais.

![Chaîne FORWARD de la VM : les règles de Docker passent avant celles d'ufw](screenshots/09-vm-docker-forward-chain.png)

Sur la VM, j'ai corrigé en publiant le conteneur seulement sur `127.0.0.1` : il répond dans la VM mais plus depuis le PC ([11](screenshots/11-vm-docker-localhost-fix.png), [12](screenshots/12-vm-docker-fix-test.png)).

Sur la Pi, je n'utilisais plus Jellyfin. Je l'ai d'abord passé en réseau de l'hôte (`network_mode: host`) pour que son trafic passe par ufw, puis je l'ai supprimé : un service qui écoute sans servir reste une porte ouverte. Le port 8096 ne répond plus ([13](screenshots/13-jellyfin-lan-after.png)). Docker reste installé, sans conteneur. Pour un futur conteneur, je publierai le port sur une seule adresse (celle du VPN par exemple), ou j'utiliserai le réseau de l'hôte avec une règle ufw.

### 3. Accès chez moi réservé à deux appareils

La politique d'ufw est `deny (incoming)`, `allow (outgoing)` et `deny (routed)` : tout ce qui entre ou traverse la Pi sans règle est refusé. Avant, SSH était ouvert à tout le réseau de chez moi. Maintenant, sans VPN, seuls deux appareils entrent :

- le PC (`192.168.1.16`), sur tous les ports
- l'iPhone (`192.168.1.22`), seulement sur les sites (ports 3000 à 3005)

Ces règles visent une adresse IP. J'ai donc fixé les deux adresses sur la box (bail DHCP statique), sinon la box pourrait un jour donner l'adresse du PC à un autre appareil.

Depuis l'extérieur, tout passe par le VPN : SSH et les sites ne sont ouverts que sur l'interface `wg0`. Les tunnels des proches n'ouvrent chacun qu'un port, sur leur propre interface. J'ai aussi testé l'IPv6, souvent oubliée : depuis la 4G, l'adresse IPv6 publique de la Pi ne répond pas sur les sites.

Une règle `route` est nécessaire pour que les appareils connectés au VPN aient Internet. Leur trafic traverse la Pi du tunnel (`wg0`) vers le réseau (`eth0`), et la politique `deny (routed)` le bloquerait :

```
sudo ufw route allow in on wg0 out on eth0
```

Chaque règle a maintenant un commentaire qui dit à quoi elle sert. Règles finales : [14](screenshots/14-ufw-final-rules.png) (fin de l'étape) et [ufw-apres-2026-12-14.txt](configs/ufw-apres-2026-12-14.txt) (état actuel). Dans le journal du noyau, on voit aussi ufw jeter le trafic de l'iPhone qui ne correspond à aucune règle, ici des paquets IGMP ([15](screenshots/15-ufw-block-iphone.png)).

### 4. fail2ban

fail2ban lit le journal de SSH et bannit une adresse après trop d'échecs. Ma configuration ([jail.local](configs/jail.local)) :

- 5 échecs en 10 minutes donnent 1 heure de bannissement, puis plus longtemps si l'adresse recommence (une semaine au maximum)
- jamais bannis : la Pi elle-même et le réseau du VPN, qui me sert de porte de secours si je me bannis depuis chez moi. Le réseau de chez moi n'y est pas.

Pour tester sans me bannir moi-même, j'ai banni à la main une adresse de documentation (`192.0.2.10`) : elle apparaît bien dans la liste de nftables, donc l'action marche ([16](screenshots/16-fail2ban-banip-unbanip.png)). Puis j'ai fait 2 échecs depuis le PC, sous le seuil : fail2ban les a bien comptés ([17](screenshots/17-fail2ban-detection.png)). Le bannissement complet, je l'ai testé sur la VM : 5 échecs, puis `Ban` ([18](screenshots/18-vm-fail2ban-ban.png)). Pour l'adresse bannie, la connexion finit en délai dépassé : nftables jette ses paquets sans répondre.

Avec la clé seule, une attaque par mot de passe ne peut plus réussir. fail2ban sert quand même : il coupe vite une adresse qui insiste et réduit le bruit dans les journaux.

### 5. Mises à jour de sécurité automatiques

J'ai installé unattended-upgrades et réglé ses deux minuteurs : liste des paquets à 3 h 30, installation à 4 h, quand personne n'utilise la Pi (par défaut, c'était à 6 h avec un délai au hasard d'une heure). J'ai ajouté le dépôt Raspberry Pi aux sources autorisées, pour que les correctifs du noyau et du firmware s'installent aussi. La Pi ne redémarre jamais seule : je choisis le moment.

Preuves : [20](screenshots/20-unattended-upgrades-enabled.png), [21](screenshots/21-update-timers.png), [22](screenshots/22-update-origins-dry-run.png) et les fichiers [20auto-upgrades](configs/20auto-upgrades), [apt-daily.timer](configs/apt-daily.timer-override.conf), [apt-daily-upgrade.timer](configs/apt-daily-upgrade.timer-override.conf).

Le journal d'unattended-upgrades montre que ça marche ([logs/unattended-upgrades.txt](logs/unattended-upgrades.txt)). Les lignes du 10/12 sont mes deux simulations. Le 11/12 à 4 h, les 8 correctifs en attente se sont installés seuls, puis d'autres les nuits suivantes. Le 14/12, il ne reste plus aucune mise à jour en attente.

## Résultats

| Point | Avant | Après |
|-------|-------|-------|
| Indice Lynis | 64 | 66 |
| Connexion SSH par mot de passe | acceptée | refusée |
| Connexion root par SSH | possible par clé | interdite |
| SSH chez moi sans VPN | tout le réseau | le PC seul |
| Sites chez moi sans VPN | le PC | le PC et l'iPhone |
| Jellyfin (8096) depuis chez moi | joignable, Docker contournait ufw | fermé (supprimé) |
| fail2ban | absent | actif |
| Mises à jour de sécurité | à la main, en retard | chaque nuit à 4 h |

![Comparaison Lynis avant et après](screenshots/23-lynis-before-after.png)

L'indice ne gagne que 2 points. Lynis a vu fail2ban et les mises à jour automatiques (les suggestions `DEB-0880` et `PKGS-7420` ont disparu), mais pas le reste. Ses 260 tests portent surtout sur d'autres sujets (PAM, partitions, noyau, bannières…). Il reste aussi un faux positif, `PKGS-7388` : Lynis 3.1.4 ne lit pas le nouveau format `.sources` de Debian 13 et croit qu'il n'y a pas de dépôt de sécurité. Les autres lignes du tableau, Lynis ne les mesure pas : ce sont mes tests qui les prouvent.

## Risques restants

| Risque | Décision | Pourquoi |
|--------|----------|----------|
| Une règle par adresse IP n'est pas une authentification : un appareil qui copie l'adresse du PC a les mêmes droits | accepté | il faut déjà être connecté à mon Wi-Fi, et la Pi ne contient rien de sensible : elle me sert surtout pour mes projets perso. En échange, j'y accède depuis chez moi sans rallumer le VPN à chaque fois |
| Clé SSH du PC sans phrase de passe | accepté | si un virus vole la clé, il entre sur la Pi. Mais la Pi n'a rien de sensible, et taper une phrase à chaque connexion ne vaut pas le coup ici |
| Mon compte dans le groupe `docker` | accepté | c'est presque root, mais il faut d'abord voler ma clé SSH |
| Réseau du VPN jamais banni par fail2ban | accepté | c'est ma porte de secours, et SSH n'accepte que ma clé |
| Réglages SSH conseillés par Lynis (`MaxAuthTries`, `X11Forwarding`, `AllowTcpForwarding`) | à faire | peu de risque avec la clé seule, mais facile à corriger |
| Carte SD qui s'abîme | corrigé en partie | sauvegarde sur le PC et contrôle de la carte à chaque démarrage, mais pas encore de copie ailleurs que chez moi |

## Ce que j'ai appris

- Lynis ne suffit pas. Sans mes tests à la main, je serais passé à côté du mot de passe SSH et de Docker.
- Docker écrit ses propres règles de pare-feu, avant celles d'ufw. Pour savoir si un port est fermé, il faut le tester depuis une autre machine.
- Pour sshd, la première valeur lue gagne, donc l'ordre des fichiers de `sshd_config.d/` compte.
- S'entraîner sur une VM avec des instantanés, puis garder une session et un accès de secours ouverts, permet de toucher à SSH ou au pare-feu sans peur de se bloquer dehors.

Pour conclure, la suite serait d'appliquer les réglages SSH conseillés par Lynis, d'avoir une sauvegarde ailleurs que chez moi et de recevoir une alerte quand fail2ban bannit une adresse.

## Références

- ANSSI, *Recommandations de sécurité relatives à un système GNU/Linux* (ANSSI-BP-028)
- CISOfy, documentation de Lynis
- Documentation Docker, *Packet filtering and firewalls*
- Wiki Debian, *UnattendedUpgrades*
