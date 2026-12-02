# Piloter Minecraft Bedrock avec un agent Claude

Dans cet article, je connecte Minecraft Bedrock (version Microsoft Store, sur Windows 11) à un agent Claude qui tourne sous WSL (Ubuntu 24.04). J'écris une demande dans le chat du jeu, par exemple « construis un petit château en pierre », Claude la traduit en commandes Minecraft, et le script les exécute directement dans mon monde.

Le principe repose sur la commande `/connect` de Bedrock : elle relie le jeu à un serveur WebSocket. Ce serveur peut envoyer des commandes au jeu et recevoir des événements, comme les messages du chat.

## Prérequis

- Windows 11 avec WSL et Ubuntu 24.04
- Minecraft Bedrock pour Windows (Microsoft Store), sur un monde créatif
- L'environnement Python `agent` avec le Claude Agent SDK et une clé API configurée (voir l'article [Créer un agent vocal Claude sous WSL](../agent-vocal-wsl/README.md))

## 1. Réglages dans Minecraft

Sans ces trois réglages, la connexion est refusée.

| Où | Option | Valeur |
| --- | --- | --- |
| Paramètres > Jeu (section Monde) | Activer l'option de triche | Activé |
| Paramètres > Général > Paramètres réseau | Activer WebSockets | Activé |
| Paramètres > Général > Paramètres réseau | Exiger des websockets chiffrés | Désactivé |

Activer la triche désactive les succès Xbox pour ce monde. En mode créatif, ils le sont déjà, donc rien n'est perdu.

## 2. Installation dans WSL

```bash
source ~/agent/bin/activate
pip install websockets
```

## 3. Premier test : vérifier que le jeu et WSL se parlent

Ce script attend Minecraft sur le port 8000, puis envoie un message dans le chat et met la météo au beau.

```bash
nano minecraft_test.py
```

```python
import asyncio, json, uuid
from websockets.asyncio.server import serve

def commande(cmd):
    return json.dumps({
        "header": {"version": 1, "requestId": str(uuid.uuid4()),
                   "messagePurpose": "commandRequest", "messageType": "commandRequest"},
        "body": {"version": 1, "commandLine": cmd, "origin": {"type": "player"}},
    })

async def handler(ws):
    print("Minecraft connecté !")
    try:
        await ws.send(commande("say Bonjour, l'agent est connecté !"))
        await ws.send(commande("weather clear"))
        async for msg in ws:
            print(msg[:200])
    except Exception as e:
        print(f"Connexion fermée par Minecraft : {e}")

async def main():
    async with serve(handler, "0.0.0.0", 8000):
        print("En attente de Minecraft sur le port 8000...")
        await asyncio.Future()

asyncio.run(main())
```

On le lance :

```bash
python minecraft_test.py
```

Puis, dans le chat du jeu :

```
/connect localhost:8000
```

Le chat doit afficher « Connexion établie au serveur » puis « [Externe] Bonjour, l'agent est connecté ! ». On arrête le serveur avec Ctrl+C.

## 4. L'agent : construire à partir du chat

Ce script s'abonne aux messages du chat. Chaque message qui commence par `!` est envoyé à Claude Sonnet, qui répond uniquement avec des commandes Minecraft Bedrock. Le script les envoie ensuite au jeu, une par une.

```bash
nano minecraft_agent.py
```

```python
import asyncio, json, uuid
from websockets.asyncio.server import serve
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

PREFIXE = "!"

options = ClaudeAgentOptions(
    model="claude-sonnet-5-5",
    allowed_tools=[],
    max_turns=1,
    system_prompt=(
        "Tu traduis des demandes en commandes Minecraft Bedrock Edition. "
        "Réponds UNIQUEMENT avec les commandes, une par ligne, sans '/' au début, "
        "sans explication ni bloc de code. "
        "Utilise des coordonnées relatives (~) : le joueur est en ~ ~ ~. "
        "Construis devant lui vers +x, à au moins 3 blocs de distance. "
        "Privilégie fill et setblock. Chaque fill fait au maximum 32768 blocs. "
        "Maximum 60 commandes."
    ),
)

def message(purpose, body):
    return json.dumps({
        "header": {"version": 1, "requestId": str(uuid.uuid4()),
                   "messagePurpose": purpose, "messageType": "commandRequest"},
        "body": body,
    })

def commande(cmd):
    return message("commandRequest", {"version": 1, "commandLine": cmd, "origin": {"type": "player"}})

async def demander_a_claude(demande):
    texte = ""
    async for msg in query(prompt=demande, options=options):
        if isinstance(msg, ResultMessage):
            texte = msg.result or ""
            print(f"Coût : {msg.total_cost_usd:.4f} $")
    return [l.strip().lstrip("/") for l in texte.splitlines()
            if l.strip() and not l.strip().startswith("```")]

async def handler(ws):
    print("Minecraft connecté !")
    try:
        await ws.send(commande("say Connexion OK"))
        await asyncio.sleep(2)
        await ws.send(message("subscribe", {"eventName": "PlayerMessage"}))
        await asyncio.sleep(1)
        await ws.send(commande(f"say Agent prêt ! Écris {PREFIXE} suivi de ta demande."))
        async for brut in ws:
            data = json.loads(brut)
            header, body = data.get("header", {}), data.get("body", {})
            if header.get("messagePurpose") == "commandResponse":
                if body.get("statusCode", 0) < 0:
                    print("Erreur commande :", body.get("statusMessage"))
                continue
            if header.get("eventName") != "PlayerMessage":
                continue
            texte = body.get("message", "")
            if not texte.startswith(PREFIXE):
                continue
            demande = texte[len(PREFIXE):].strip()
            print(f"Demande : {demande}")
            await ws.send(commande("say Je réfléchis..."))
            for c in await demander_a_claude(demande):
                print(" >", c)
                await ws.send(commande(c))
                await asyncio.sleep(0.05)
            await ws.send(commande("say Terminé !"))
    except Exception as e:
        print(f"Connexion fermée : {e}")

async def main():
    async with serve(handler, "0.0.0.0", 8000):
        print("En attente de Minecraft sur le port 8000...")
        await asyncio.Future()

asyncio.run(main())
```

On le lance :

```bash
python minecraft_agent.py
```

Dans le jeu, `/connect localhost:8000`, puis une fois « Agent prêt ! » affiché :

```
!construis un petit château en pierre avec quatre tours
```

Le terminal affiche chaque commande envoyée, le coût de la demande, et les éventuelles erreurs de commandes.

## Problèmes rencontrés et solutions

| Problème | Cause | Solution |
| --- | --- | --- |
| « Les commandes de triche ne sont pas activées dans ce monde » | Triche désactivée | Paramètres > Jeu > Activer l'option de triche |
| « Requête du serveur WebSocket rejetée » | Le jeu exige un WebSocket chiffré | Désactiver « Exiger des websockets chiffrés » |
| `ProtocolError: invalid status code` côté Python | Minecraft ferme la connexion avec un code non standard | Entourer le code du `handler` d'un `try/except` |
| Connexion coupée juste après `/connect` | L'abonnement au chat était envoyé trop tôt | Attendre quelques secondes (`asyncio.sleep`) avant l'abonnement |
| Rien ne se passe après un message | Message sans préfixe | Commencer la demande par `!` |
| Code Python collé dans le terminal | Bash ne comprend pas le Python | Toujours passer par `nano fichier.py` |

## Conseils

- Se placer dans un endroit dégagé : `fill` remplace tout sur son passage.
- Commencer par des demandes simples (une tour, un mur) avant un château.
- Chaque demande coûte quelques centimes, affichés dans le terminal.
- Perdu sous terre ? `/tp @s ~ 150 ~` ou voler en créatif (deux appuis sur Espace).
- Ctrl+C dans le terminal arrête le serveur ; Ctrl+K dans `nano` supprime une ligne.

## Bilan

Avec une vingtaine de lignes de réglages et un script d'une soixantaine de lignes, Minecraft Bedrock devient pilotable en langage naturel. Prochaine étape : brancher l'agent vocal pour construire à la voix.
