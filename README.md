# Hikari 光 · IA anime

Chat IA spécialisé anime, propulsé par Grok (xAI). Créée par Shade.

## Déploiement sur Render
- **Build Command** : `npm install`  ·  **Start Command** : `npm start`
- Variables : `XAI_API_KEY` (clé de console.x.ai) ; optionnelles : `XAI_MODEL` (nom du modèle, à vérifier dans ta console xAI), `LIMIT_10MIN` (messages par IP et par 10 min, 20 par défaut).
- Test : `/api/health` doit répondre `{"ok":true,...}`.

La clé reste sur le serveur. Les discussions sont enregistrées dans le navigateur de chaque visiteur.
