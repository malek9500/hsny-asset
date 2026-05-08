# 💻 Installer Claude Code sur ton Mac

## Pourquoi Claude Code sur ton Mac ?

Quand tu lances Claude Code **directement sur ton Mac**, il peut :

✅ Accéder à tous tes fichiers
✅ Lancer des commandes terminal
✅ Coder des trucs pour toi
✅ Automatiser n'importe quoi (workflow OPCO, SIRET formateurs, etc.)
✅ Faire tourner les MCPs (comme le Photos MCP)
✅ Modifier tes scripts, documents, projets

C'est **un autre niveau** d'utilisation comparé à Claude web/téléphone.

---

## Installation en 3 étapes (5 min)

### Étape 1 — Ouvre le Terminal sur ton Mac

`Cmd + Espace` → tape **"Terminal"** → Entrée.

### Étape 2 — Une seule commande à coller

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Tu attends 1-2 minutes. Ça télécharge et installe.

### Étape 3 — Lancer Claude

```bash
claude
```

**Première fois** : il te demandera de te connecter avec ton compte Anthropic. Il ouvrira ton navigateur, tu valides, fini.

---

## Bosser sur un projet précis

Pour bosser dans un dossier spécifique :

```bash
cd ~/Documents/mon-projet
claude
```

Ou plus simple : tu ouvres **Finder**, vas dans le dossier, fais `cd ` (avec un espace) dans le Terminal puis glisses le dossier dessus, ça met le chemin tout seul.

---

## Récupérer tout ce qu'on a fait

Sur ton Mac, dans le Terminal :

```bash
git clone http://github.com/malek9500/hsny-asset.git
cd hsny-asset
git checkout claude/micro-business-setup-chd1o
```

Tu auras tous les fichiers qu'on a créés.

Ensuite tu peux lancer Claude dans ce dossier :

```bash
claude
```

Et tu lui dis :
> *"Salut, lis le README.md et tous les fichiers .md dans ce repo. C'est mon plan de vie + business. Je veux que tu m'aides à le mettre en place."*

Il rattrape tout le contexte et continue à bosser avec toi.

---

## Ce qui changera pour toi

| Avant (web/téléphone) | Après (Mac) |
|---|---|
| Je conseille mais touche rien | Claude **fait** vraiment sur tes fichiers |
| Tu dois recopier mes commandes | Claude les exécute lui-même |
| Pas accès à ton Mac | Claude bosse partout |
| Pas de MCP perso | MCP installés et utilisés |

---

## Permissions à donner (1ère fois)

macOS demandera plusieurs permissions :

- **Accessibilité** (pour piloter d'autres apps)
- **Plein disque** (pour accéder à tes fichiers)
- **Photos** (si tu installes le MCP Photos)
- **Contacts, Mail, Calendar** (selon les MCPs)

→ **Accepte tout ce dont t'as besoin.** Tu peux retirer plus tard via Réglages Système → Confidentialité.

---

## Coût

- Inclus dans **Claude Pro** (~20€/mois)
- Ou **Claude Max** (~100€/mois) pour usage intensif

---

## Si tu butes à l'installation

Copie-colle le message d'erreur dans une nouvelle conversation Claude (ici ou sur ton Mac), il te débloque direct.

**Erreurs classiques** :
- `command not found: claude` → relance le Terminal après installation
- Permissions refusées → Réglages Système → Confidentialité → ajoute Claude/Terminal
- Login qui marche pas → ouvre directement [claude.ai](https://claude.ai), connecte-toi, puis retourne au Terminal

---

## Documentation officielle

- [docs.anthropic.com/claude-code](https://docs.anthropic.com/en/docs/claude-code)
- [Claude Code installation](https://docs.anthropic.com/en/docs/claude-code/quickstart)
