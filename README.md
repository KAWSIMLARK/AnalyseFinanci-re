# Analyse financière et expansion commerciale — Québec

Projet Claude Code pour analyser **une enseigne dans une ville, un secteur ou un immeuble précis**, du point de vue d'un **investisseur propriétaire bailleur**.

> L'objectif n'est jamais d'acheter ou d'exploiter la franchise : c'est de déterminer si une enseigne pourrait devenir un locataire commercial de qualité permettant une acquisition, un bail durable et un financement viable.

## Démarrage

```bash
git clone https://github.com/KAWSIMLARK/AnalyseFinanci-re.git
cd AnalyseFinanci-re
claude
```

Claude Code lit automatiquement [CLAUDE.md](CLAUDE.md). Puis utiliser :

```text
/analyser-implantation Wendy's | Victoriaville
/analyser-implantation Jack le Coq | Drummondville
/analyser-implantation Dollarama | Bécancour | boul. des Acadiens
```

La commande est dans [`.claude/commands/analyser-implantation.md`](.claude/commands/analyser-implantation.md).
Le prompt d'installation complet est dans [`docs/PROMPT_INSTALLATION_CLAUDE.md`](docs/PROMPT_INSTALLATION_CLAUDE.md).

## Fonctionnement

1. **Enseigne + ville** : expansion, localisateur officiel, concurrence, marché, besoins immobiliers, qualité probable du signataire, prochain contact.
2. **Enseigne + ville + secteur** : géomarketing, axes, visibilité, accès et compatibilité du secteur (sans inventer le DJMA).
3. **Enseigne + ville + immeuble** : diligence immobilière, zonage vérifiable, coûts, bail net, financement relais et refinancement.
4. **Recherche de propriétés** : uniquement sur demande explicite.

Les analyses indiquent **APPROCHER**, **SURVEILLER**, **ÉCARTER** ou **INFORMATIONS INSUFFISANTES** et séparent le score commercial du score locatif. Les sources sont datées; aucune absence de succursale n'est supposée à partir de Google Maps seul.

## Arborescence

- `CLAUDE.md` : consignes opérationnelles persistantes
- `.claude/commands/analyser-implantation.md` : commande Claude Code
- `docs/METHODOLOGIE.md` : vérification, pondération et qualité locative
- `docs/PROMPT_INSTALLATION_CLAUDE.md` : prompt à coller
- `templates/fiche_enseigne_ville.md` : fiche de décision
- `schemas/analyse_cas.schema.json` : modèle de sortie JSON

## Confidentialité

Ce dépôt est actuellement public. **Ne pas publier** les listes de contacts, fichiers Excel de prospection, données de financement, accords de location, secrets ou rapports confidentiels. Utiliser un dossier privé distinct et `.gitignore`. Aucun service payant tiers n'est nécessaire pour les modèles; l'analyse Web dépend des outils disponibles dans Claude Code.
