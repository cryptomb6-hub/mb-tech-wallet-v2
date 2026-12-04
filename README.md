# M.B TECH Wallet v2.0 — projet source de démonstration

Interface française, thème noir/vert, FCFA, architecture Android + Web et API locale de démonstration.

## État réel de cette livraison
Ceci est un **projet source de démarrage**, pas un APK installable. Aucun SDK Android ni Gradle n'était disponible dans l'environnement de création : aucun APK n'a donc été compilé. Le dossier Android est un squelette à ouvrir dans Android Studio. L'écran Web et l'API de démonstration sont fournis.

Les dépôts, retraits et paiements réels sont désactivés. Orange Money et MTN MoMo ne sont pas connectés. Il faudra obtenir les accès marchands officiels et faire valider les obligations légales/réglementaires au Cameroun/CEMAC avant toute activation. La conservation ou l'échange de crypto-actifs n'est pas implémenté.

## Dossiers
- `web/` : interface responsive de démonstration.
- `backend/` : API FastAPI + base SQLite locale, sans argent réel.
- `android/` : squelette Android WebView.
- `APK-original.apk` : copie de l'application initiale, pour référence.

## Démarrer l'API
Python 3.10+ :
```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
API : http://127.0.0.1:8000 ; documentation : http://127.0.0.1:8000/docs

Ouvrez `web/index.html` dans un navigateur pour voir l'interface statique.

## Compiler Android
Ouvrez `android/` dans Android Studio, synchronisez Gradle et compilez un APK de debug. Le package est `tech.mb.wallet`. La mise à jour de l'ancienne application dépend de la clé de signature : une nouvelle signature peut imposer la désinstallation de l'ancienne version. Sauvegardez avant toute opération.
