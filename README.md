<div align="center">

  # Agent IA pour les démarches administratives

  **Une base NestJS pour construire un agent qui guide les citoyens ivoiriens dans leurs démarches.**

  ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
  ![OpenAI](https://img.shields.io/badge/OpenAI-222222?style=flat-square)
</div>

## Où en est le projet

| Élément | État |
|---|---|
| API NestJS et client OpenAI | En place |
| Données : démarches, centres, coûts et délais | En place |
| Fonctions de recherche dans ces données | En place |
| Logique de l'agent | À faire, dans `src/agent/agent.service.ts` |

La route `POST /agent/execute` existe, mais elle renvoie une réponse vide pour l'instant.

## Les données

- **4 démarches** : carte d'identité, passeport, extrait d'acte de naissance et mariage.
- **4 centres** : trois à Abidjan, un à Bouaké.
- **Estimations** : coût, délai et conditions.

Ce sont des données d'exemple. Pour une vraie démarche, vérifiez auprès de l'administration.

## Lancer le projet

```sh
git clone https://github.com/ClichyMercury/ai-agent-cote-ivoire.git
cd ai-agent-cote-ivoire
npm install
export OPENAI_API_KEY=votre-cle
npm run start:dev
```

```sh
curl -X POST http://localhost:3000/agent/execute \
  -H "Content-Type: application/json" \
  -d '{"message": "Comment obtenir un passeport à Abidjan ?"}'
```

## Organisation du code

```
src/
├── agent/    Route et service de l'agent
├── common/   Client OpenAI
└── mocks/    Données d'exemple et fonctions de recherche
```

## Auteurs

Base du projet : **Charles Nseke**. Dépôt publié par [Gaël Sassan](https://github.com/ClichyMercury).
