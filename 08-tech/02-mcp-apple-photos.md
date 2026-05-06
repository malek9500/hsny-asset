# 📸 MCP Apple Photos — Organiser tes photos avec IA

## Pourquoi ?

Une fois installé, **Claude Desktop** (ou Claude Code) sur ton Mac pourra :

- Trier toutes tes photos par événement
- Faire un album par voyage
- Supprimer les doublons et photos floues
- Créer un album spécial enfants par reconnaissance des visages
- Tout ça en langage naturel

Tu lui dis :
> *"Trie mes photos par événement, fais un album par voyage de 2025, supprime les doublons, et fais un album spécial avec les meilleures photos de mes enfants."*

Et il le fait pour de vrai.

---

## Avant de commencer — vérifie 2 choses

### 1. T'as Claude Desktop ou Claude Code installé ?
- **Claude Desktop** : [claude.ai/download](https://claude.ai/download)
- **Claude Code** : voir [01-installer-claude-code-mac.md](./01-installer-claude-code-mac.md)

### 2. T'as Homebrew installé ?
Ouvre **Terminal** et colle :
```bash
brew --version
```
Si ça affiche un numéro = OK. Sinon installe-le :
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## Installation — étape par étape

### ÉTAPE 1 : Outils de base (5 min)

Une commande à la fois :

```bash
brew install python@3.12
```

```bash
brew install uv
```

### ÉTAPE 2 : Installer osxphotos (le moteur qui parle à Photos)

```bash
uv tool install osxphotos
```

Vérifier que ça marche :
```bash
osxphotos --version
```

Tu dois voir un numéro genre `0.69.x`.

**Note bien le chemin** affiché par :
```bash
which osxphotos
```

Genre `/Users/tonprenom/.local/bin/osxphotos`. **Garde-le sous la main.**

### ÉTAPE 3 : Installer le MCP serveur

```bash
uv tool install mcp-osxphotos
```

C'est tout.

### ÉTAPE 4 : Connecter à Claude Desktop

```bash
open -e "$HOME/Library/Application Support/Claude/claude_desktop_config.json"
```

Si le fichier est vide, **colle exactement** (en remplaçant `/Users/tonprenom/.local/bin/osxphotos` par CE QUE TU AS NOTÉ à l'étape 2) :

```json
{
  "mcpServers": {
    "mcp-osxphotos": {
      "command": "uvx",
      "args": ["mcp-osxphotos"],
      "env": {
        "OSXPHOTOS_BIN": "/Users/tonprenom/.local/bin/osxphotos"
      }
    }
  }
}
```

Si le fichier a déjà des trucs dedans, rajoute juste `mcp-osxphotos` dans la section `mcpServers` existante.

**Sauvegarde** (Cmd+S) et **ferme**.

### ÉTAPE 5 : Redémarrer Claude Desktop

- **Quitte complètement** Claude Desktop (Cmd+Q, pas juste fermer la fenêtre)
- **Rouvre** l'app

### ÉTAPE 6 : Donner la permission Photos

La 1ère fois, **macOS demandera la permission** d'accéder à ta bibliothèque Photos. Accepte.

Si la fenêtre n'apparaît pas :
**Réglages Système → Confidentialité & Sécurité → Photos** → coche **Claude** et **Terminal**.

### ÉTAPE 7 : Test

Dans Claude Desktop, nouvelle conversation, tape :

> *"Combien de photos j'ai dans ma bibliothèque Apple Photos ?"*

Si Claude te répond avec un chiffre = **ça marche**.

---

## Exemples de commandes après installation

```
"Range mes photos prises à La Mecque dans un album Hajj"
"Crée un album par enfant en utilisant la reconnaissance des visages"
"Trouve mes photos floues et liste-les"
"Fais un album des photos prises ce mois-ci"
"Combien de photos avec mes enfants en 2025 ?"
"Trie toutes mes photos par événement, fais un album par voyage que j'ai fait en 2025"
"Supprime les doublons"
"Fais un album spécial avec les meilleures photos de mes enfants"
```

---

## Si ça plante

### Erreur "command not found: osxphotos"
Refais l'étape 2, et vérifie que `~/.local/bin` est dans ton PATH :
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Claude ne voit pas le MCP
Vérifie que tu as bien sauvegardé le JSON, et qu'il est valide. Teste-le ici : [jsonlint.com](https://jsonlint.com)

### Permission refusée Photos
Réglages Système → Confidentialité → Photos → ajouter **Claude** et **Terminal**.

---

## Sources

- [mcp-osxphotos sur GitHub](https://github.com/marcomc/mcp-osxphotos) — le serveur MCP
- [osxphotos sur GitHub](https://github.com/RhetTbull/osxphotos) — le moteur qui lit ta lib Photos
- [Claude Desktop](https://claude.ai/download)

---

## Bonus — Autres MCPs utiles pour ton Mac

Une fois que tu maîtrises celui-là :

- **apple-mcp** (supermemoryai) : Mail, Notes, Contacts, Calendar
- **mcp-apple-mail** (s-morgan-jeffries) : gestion email avancée
- **filesystem** (officiel) : lecture/écriture fichiers

Liste complète : [mcpservers.org](https://mcpservers.org)
