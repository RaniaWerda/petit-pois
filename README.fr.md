# Petit Pois

**Une IA a relu votre travail. Savez-vous ce qu'elle a manqué ?**

[English](README.md)

Petit Pois est un skill pour Claude. Il relit un module de formation en le comparant à la demande du client. Mais avant, il cache des défauts dans une copie du module et la fait relire par des agents qui ne sont pas prévenus. Vous voyez ce qui a été repéré, et ce qui a été manqué.

Dans le conte, un petit pois caché sous les matelas révèle la vraie princesse. Ici, un défaut caché révèle ce qu'une relecture sait voir, ou non.

## L'essayer sans rien préparer

Vous n'avez besoin d'aucun document. Le skill contient un module d'exemple, avec six défauts cachés.

1. Installez le skill (voir plus bas).
2. Demandez : `Lance la démonstration de Petit Pois`
3. Comparez le rapport à la [liste des défauts cachés](skills/petit-pois/examples/defauts-connus.fr.md).

Trouverez-vous les six avant lui ? Lisez la [demande du client](skills/petit-pois/examples/demande-client.fr.md), puis le [module](skills/petit-pois/examples/module-exemple.fr.md).

## Ce que vous obtenez

Voici le début d'un vrai rapport, celui de la démonstration :

> **Démonstration : 6 défauts retrouvés sur 6** 🟩🟩🟩🟩🟩🟩
>
> **1. Le seuil de remboursement est faux**
> Passage : « que la vendeuse ou le vendeur peut accorder seul jusqu'à 50 €. Au-delà, le responsable décide. »
> Pourquoi : La règle du client est 20 €. Le module apprend à accorder des remboursements non autorisés.

[Lire le rapport entier](docs/rapport-demo.fr.md). Il contient aussi un tableau de ce qui manque à chaque activité, des questions pour le client et trois passages à contrôler vous-même.

L'exemple est facile : Claude sans le skill trouve aussi les six défauts. La démonstration montre à quoi ressemble le rapport, pas que le skill fait mieux.

## Comment il travaille

1. **Il écrit une grille** à partir des documents du client, sans regarder le module. Chaque critère cite la phrase dont il vient. Sans phrase, le critère devient une question à poser au client.
2. **Il cache des défauts** dans une copie de votre module. L'original n'est jamais modifié.
3. **Il fait relire la copie deux fois** par des agents qui ignorent ces défauts : une fois avec la grille, une fois activité par activité.
4. **Il relit votre vrai module** de la même façon, et liste les défauts manqués dans la copie pour que vous vérifiiez ces points vous-même.

Les étapes 2 et 3 demandent des agents séparés, comme dans Claude Code. Dans une conversation ordinaire, le skill relit quand même votre module, mais il écrit que l'épreuve n'a pas été faite. Il peut ensuite vous aider à la faire avec une seconde conversation.

La décision finale vous revient. Le skill ne donne pas de note.

## Installer

**Sur claude.ai :** téléchargez le [fichier ZIP de Petit Pois](https://github.com/RaniaDesigning/petit-pois/archive/refs/heads/main.zip) (sans le décompresser), ouvrez [claude.ai/plugins](https://claude.ai/plugins), choisissez **Add**, puis **Upload plugin**. L'exécution de code doit être activée dans vos réglages.

**Dans Claude Code :**

```
/plugin marketplace add RaniaDesigning/petit-pois
/plugin install petit-pois@petit-pois
```

**Avec la commande skills** (elle peut aussi l'installer dans d'autres agents, comme Cursor ou Codex, où Petit Pois n'a pas été essayé) :

```
npx skills add RaniaDesigning/petit-pois
```

## L'utiliser sur votre module

Donnez deux choses à l'agent : les documents du client (demande, cadrage, comptes rendus) et votre module. Puis demandez :

`Relis ce module avec Petit Pois, d'après la demande du client`

Retirez d'abord les informations personnelles ou confidentielles. Le skill n'a pas de serveur à lui, mais vos fichiers sont traités par le service d'IA que vous utilisez.

## Ce que l'on sait aujourd'hui

Peu d'essais ont été faits, tous avec un seul modèle de Claude (Sonnet). Sur deux copies d'un vrai module de formation, avec 15 défauts cachés dans chacune :

| | Petit Pois | Claude sans le skill |
| --- | --- | --- |
| Première copie | 9 sur 15 (1 passage) | 8 à 9 sur 15 (3 passages) |
| Seconde copie | 14 sur 15 (1 passage) | 10 à 11 sur 15 (2 passages) |

C'est trop peu pour dire que Petit Pois en trouve davantage. Une version précédente corrigeait aussi sa propre grille après l'épreuve. Cela n'apportait aucun gain, et l'étape a été retirée.

## Ce qu'il ne sait pas faire

- **Il ne repère pas tout.** Réussir sur des défauts cachés ne prouve pas qu'il trouvera tous les vrais.
- **Les absences sont les plus difficiles à voir, et les résultats varient beaucoup.** Il en a repéré 2 sur 8 dans une copie, 7 sur 8 dans l'autre.
- **Les fausses alertes n'ont pas été mesurées.** Vérifiez chaque remarque avant de modifier votre module.
- **Il ne tranche pas les débats pédagogiques.** Deux bons professionnels peuvent être en désaccord.
- **Il n'a été essayé que sur des modules de formation, et qu'avec Claude.**

## D'où vient l'idée

Cacher des défauts pour tester un relecteur n'est pas une idée nouvelle. Petit Pois s'inspire de recherches dans ce domaine, en particulier [Mubric](https://arxiv.org/abs/2609.37322) (Yang et al., 2026, prépublication), qui utilise des défauts semés pour mieux évaluer des réponses d'IA. Petit Pois s'en sert pour montrer les limites de la relecture d'un module de formation.

## Aider à l'améliorer

Vous avez vu une erreur passer inaperçue dans un vrai module ? [Racontez-la](https://github.com/RaniaDesigning/petit-pois/issues/new/choose). Aucun code à écrire. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

Créé par [Rania Werda](https://raniawerda.com), ingénieure pédagogique. [Licence MIT](LICENSE).
