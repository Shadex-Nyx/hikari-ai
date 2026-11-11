# Hikari 光 · IA anime

Chat IA spécialisé anime, propulsé par Groq. Créée par Shade.

## Déploiement sur Render
- **Build Command** : `npm install`  ·  **Start Command** : `npm start`
- Variables : `GROQ_API_KEY` (clé gratuite de console.groq.com/keys) ; optionnelles : `GROQ_MODEL` (défaut : llama-3.3-70b-versatile), `GROQ_FALLBACK_MODEL` (défaut : llama-3.1-8b-instant, utilisé si le premier est limité), `LIMIT_10MIN` (messages par IP et par 10 min, 20 par défaut).
- Test : `/api/health` doit répondre `{"ok":true,...}`.

La clé reste sur le serveur. Les discussions sont enregistrées dans le navigateur de chaque visiteur.
