## Comment bien configurer les accès au jeu ?
Pour des raisons de sécurité et de bon fonctionnement du jeu, certaines précautions sont à prendre quant aux accès aux fichiers du jeu.
### Permissions du dossier DoubleLangue
Nous vous conseillons de laisser uniquement les accès de lecture et d'execution des fichiers de base :  
**Dans le dossier contenant le jeu :**
```bash
chmod 755 ./DoubleLangue
```

### Permissions des sous-dossiers et des fichiers du jeu
- **Fichiers .sh**
---
```bash
chmod 755 ./compile.sh
chmod 755 ./run.sh
chmod 755 ./README.md
```
- **Autres fichiers**
---
```bash
chmod 711 ./files
chmod 711 ./ressources
chmod 711 ./lib
chmod 711 ./shots
chmod 711 ./src
chmod 711 ./classes
```

Une question ? Ouvrez un post dans [Issues](https://github.com/IceCubeFr/DoubleLangue/issues)