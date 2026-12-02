# Créer un agent vocal Claude sous WSL

Dans cet article, je construis un agent IA à qui je parle au micro : ma voix est transcrite par Whisper, l'agent Claude exécute la demande, puis Piper lit la réponse à voix haute. Tout tourne sous WSL (Ubuntu 24.04) sur Windows 11.

## Prérequis

- Windows 11 avec WSL et Ubuntu 24.04 (WSLg gère le micro et le son)
- Python 3.12, fourni avec Ubuntu 24.04
- Un compte sur la console Claude avec un peu de crédit API (minimum 5 $)

## 1. Environnement Python et Agent SDK

Ubuntu 24.04 refuse pip hors d'un environnement virtuel, on en crée donc un :

```bash
sudo apt install python3-venv
python3 -m venv agent
source agent/bin/activate
pip install claude-agent-sdk
```

Pour l'activer automatiquement à chaque terminal :

```bash
echo 'source ~/agent/bin/activate' >> ~/.bashrc
```

## 2. La clé API

Sur la console Claude : Billing, puis « Buy credits » pour un achat unique. J'ai évité la recharge automatique pour garder le contrôle des dépenses. Ensuite, on crée une clé avec une expiration de 30 jours et on la copie tout de suite, car elle ne s'affiche qu'une fois.

On l'ajoute à la fin de `~/.bashrc` avec `nano`, puis on vérifie :

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
source ~/.bashrc
echo ${ANTHROPIC_API_KEY:0:10}
```

Astuce : par défaut le SDK utilise Opus, le modèle le plus cher. Pour des essais, préciser `model="claude-sonnet-5-5"` ou Haiku dans les options.

## 3. Les outils audio

```bash
sudo apt install -y pulseaudio-utils ffmpeg
parecord --channels=1 test.wav   # parler, puis Ctrl+C
paplay test.wav
```

Si rien ne s'entend : autoriser le micro aux applications de bureau dans les paramètres Windows, puis `wsl --shutdown` depuis PowerShell.

## 4. Whisper et Piper

Attention à bien taper ces commandes dans WSL et non dans PowerShell, sinon tout s'installe côté Windows.

```bash
pip install faster-whisper piper-tts
mkdir -p ~/voix && cd ~/voix
python -m piper.download_voices fr_FR-siwis-medium
cd ~
echo "Bonjour, la voix fonctionne." | piper -m ~/voix/fr_FR-siwis-medium.onnx -f ~/voix/test.wav
paplay ~/voix/test.wav
```

## 5. Le script de l'agent vocal

Première version, premier bug : `open() got an unexpected keyword argument 'metadata_errors'`. La dernière version de la bibliothèque `av` n'est plus compatible avec faster-whisper. La correction : enregistrer directement en 16 kHz et lire soi-même le WAV avec `wave` et `numpy`, sans passer par `av`.

```python
import subprocess
import wave
import numpy as np
import anyio
from faster_whisper import WhisperModel
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

VOIX = "/home/dannc/voix/fr_FR-siwis-medium.onnx"
whisper = WhisperModel("small", device="cpu", compute_type="int8")

options = ClaudeAgentOptions(
    model="claude-sonnet-5-5",
    allowed_tools=["Bash", "Read"],
    system_prompt="Tu réponds en français, en deux ou trois phrases simples, car ta réponse sera lue à voix haute.",
)

def ecouter():
    input("Appuie sur Entrée pour parler...")
    rec = subprocess.Popen(["parecord", "--channels=1", "--rate=16000", "--format=s16le", "/tmp/question.wav"])
    input("Parle, puis appuie sur Entrée pour arrêter.")
    rec.terminate()
    rec.wait()
    with wave.open("/tmp/question.wav", "rb") as f:
        audio = np.frombuffer(f.readframes(f.getnframes()), dtype=np.int16).astype(np.float32) / 32768.0
    segments, _ = whisper.transcribe(audio, language="fr")
    return " ".join(s.text for s in segments).strip()

def parler(texte):
    subprocess.run(["piper", "-m", VOIX, "-f", "/tmp/reponse.wav"], input=texte.encode(), check=True)
    subprocess.run(["paplay", "/tmp/reponse.wav"])

async def main():
    while True:
        question = ecouter()
        print(f"Toi : {question}")
        if not question or "au revoir" in question.lower():
            parler("Au revoir.")
            break
        async for message in query(prompt=question, options=options):
            if isinstance(message, ResultMessage):
                print(f"Agent : {message.result}")
                print(f"Coût : {message.total_cost_usd:.4f} $")
                parler(message.result)

anyio.run(main)
```

On lance avec `python agent_vocal.py` : Entrée pour parler, Entrée pour arrêter, et « au revoir » pour quitter.

## Bonus : GitHub et l'advisor

- Avec `sudo apt install gh` puis `gh auth login`, l'agent peut cloner, committer et pousser sur GitHub.
- La commande `/advisor opus`, envoyée comme prompt via le SDK, fait consulter Opus pour les décisions difficiles pendant que Sonnet fait le travail courant.

## Bilan

Un agent vocal fonctionnel en quelque minute seulement, pour quelques centimes par question. Prochaine étape : garder la mémoire entre les questions avec `ClaudeSDKClient`.
