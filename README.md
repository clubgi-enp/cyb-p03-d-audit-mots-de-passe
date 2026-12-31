# Audit local de mots de passe

Un prénom suivi d'une année de naissance paraît difficile à deviner. Pour un ordinateur, c'est l'une des premières choses à essayer.

Nous construisons un outil qui le fait comprendre. On saisit un mot de passe d'exemple, et l'outil dit s'il est faible, estime le temps qu'il faudrait pour le deviner et explique pourquoi. Une fiche de conseils l'accompagne, pour aider à en choisir un meilleur.

Ce projet est mené par le groupe D de la section Cybersécurité du [Club Génie Informatique](https://github.com/clubgi-enp), à l'ENP Campus Lomé. Les groupes [A](https://github.com/clubgi-enp/cyb-p03-a-audit-mots-de-passe), [B](https://github.com/clubgi-enp/cyb-p03-b-audit-mots-de-passe) et [C](https://github.com/clubgi-enp/cyb-p03-c-audit-mots-de-passe) travaillent sur le même sujet, chacun à sa manière. Nous avons commencé le 19 décembre 2026 et nous présentons le projet au jury le samedi 9 janvier 2027.

## Comment nous travaillons

Tout se passe sur l'ordinateur de l'utilisateur : le mot de passe n'est ni envoyé, ni enregistré. Nous travaillons uniquement avec des mots de passe inventés, jamais avec ceux de vrais comptes. Le temps affiché reste une estimation, et nous en expliquons les limites.

Devant le jury, nous essaierons trois mots de passe, du plus fragile au plus solide, et nous comparerons les temps obtenus.

## Mise en ligne

L'outil s'utilise d'abord sur son propre ordinateur. S'il est écrit en HTML et JavaScript, il peut aussi être publié avec GitHub Pages, car le calcul se fait dans le navigateur et le mot de passe ne part nulle part. Les étapes sont dans le [guide de mise en ligne](https://github.com/clubgi-enp/.github/blob/main/guides/mise-en-ligne.md).

## L'équipe

| Partie du projet | Membre | Pour le | Fichiers |
|:--|:--|:--|:--|
| Comprendre comment un mot de passe est deviné | | | |
| Calcul de l'estimation | | | |
| Page de résultat | | | |
| Fiche de conseils et présentation | | | |

Chacun signe avec son prénom ou un pseudo. Les membres qui débutent confient leur travail au chef de projet ou au tuteur, qui le dépose à leur nom.

## Dans ce dépôt

- `recherche` : ce que nous avons lu et compris
- `travail` : ce que nous fabriquons
- `livrables` : ce que nous présentons au jury
- [`context.md`](context.md) : nos décisions et la suite, pour ceux qui reprendront le projet

## Récupérer le projet

```bash
git clone https://github.com/clubgi-enp/cyb-p03-d-audit-mots-de-passe.git
```

Pour déposer un travail, avec ou sans Git, tout est dans le [guide des membres](https://github.com/clubgi-enp/.github/blob/main/guides/membres.md).
