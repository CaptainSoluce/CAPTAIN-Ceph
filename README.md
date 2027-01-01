# CAPTAIN-Ceph

Calcule l’espace utile d’un cluster Ceph, montre ce qui se passe à la perte d’un disque ou de plusieurs serveurs, conseille une protection et prépare les commandes de configuration. Un outil gratuit de [Captain Soluce](https://www.captainsoluce.fr).

Sur le site : https://www.captainsoluce.fr/calculateur-ceph

## Fichiers

- `index.html` : l’outil complet (style, structure et script), sans aucune dépendance. Il s’ouvre directement dans un navigateur.
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d’Odoo ; `{{PIECE}}` est le numéro de la pièce jointe publique qui contient `index.html`.

## Limites

- Les valeurs par défaut sont celles des versions Squid et Tentacle de Ceph : alerte à 85 % de remplissage, reconstruction arrêtée à 90 %, écritures bloquées à 95 %.
- Les pannes sont calculées au pire : serveurs perdus en même temps, les plus gros d’abord.
- Les commandes ont été vérifiées dans la documentation et le code de Ceph, mais n’ont pas été lancées sur un vrai cluster. Relisez-les avant de les utiliser.

## Données

Les valeurs saisies restent dans le navigateur. L’outil ne fait aucun appel réseau et n’enregistre rien.

## Droits

Auteur : Vincent Pleux. © 2027 Vincent Pleux et CAPTAIN SOLUCE. Code sous licence [PolyForm Noncommercial 1.0.0](LICENSE) : vous pouvez l'utiliser, le modifier et le partager à des fins non commerciales, en conservant la mention « Required Notice » du fichier `LICENSE`. L'usage commercial demande un accord : voir [USAGE-COMMERCIAL.md](USAGE-COMMERCIAL.md).

Les règles de calcul suivent la [documentation de Ceph](https://docs.ceph.com/en/latest/rados/). Captain Soluce n’est pas affilié au projet Ceph.
