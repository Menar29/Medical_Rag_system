# MediMind AI : assistant médical par IA, en français et en haoussa

Assistant conversationnel de santé, spécialisé dans la **prévention et le dépistage du cancer du col de l'utérus**.
Il répond en **français et en haoussa** à partir d'une base documentaire médicale, avec un modèle d'IA qui tourne **en local**, sans dépendre d'un service cloud.

> 🎓 Projet de mémoire, **noté 17/20**.

---

## Pourquoi

Au Niger, l'information médicale fiable n'est pas toujours disponible dans la langue des patientes, et l'accès à Internet est irrégulier.
MediMind AI s'appuie uniquement sur des documents de référence. Il fonctionne sur un serveur local et répond dans la langue de la personne, à l'écrit ou à la voix.

## Fonctionnalités

- **Questions-réponses ancrées dans les sources (RAG).** Les réponses s'appuient sur les documents indexés, et non sur la seule mémoire du modèle.
- **Bilingue.** La langue de la question (français ou haoussa) est détectée automatiquement. L'interface est disponible en français, en anglais et en haoussa.
- **Voix.** Les questions peuvent être dictées et les réponses lues à voix haute (reconnaissance et synthèse vocales).
- **Analyse des bilans de laboratoire.** L'utilisateur joint un bilan (image ou PDF). Un module OCR-NLP en extrait les résultats, qui servent ensuite de contexte patiente dans la conversation.
- **Base documentaire administrable.** Ajout, liste et suppression des documents PDF indexés.
- **Comptes et suivi.** Inscription et connexion par JWT, rôles, administration des utilisateurs, historique des conversations, retours sur les réponses et statistiques d'usage.
- **Réponses en streaming.**

## Architecture

```
React (Vite, TanStack Router)
        │  REST + streaming
        ▼
FastAPI ── Auth JWT / clé API ── PostgreSQL (utilisateurs, conversations, retours)
        │
        ├── Pipeline RAG
        │     1. détection de la langue (FR / HA)
        │     2. reformulation de la question (synonymes médicaux FR / EN / HA, hors ligne)
        │     3. recherche sémantique + reranking  →  ChromaDB
        │     4. génération de la réponse          →  Gemma 4 via Ollama (local, GPU)
        │
        └── Client OCR-NLP  →  service d'extraction des bilans de laboratoire
```

**Embeddings :** `paraphrase-multilingual-mpnet-base-v2` (Sentence-Transformers), choisi pour sa prise en charge multilingue.

## Résultats

- **Temps de réponse ramené de 8,5 s à 2,4 s.** Le mode raisonnement de Gemma 4 a été désactivé et les réponses rendues plus concises.
- **Corrections du retrieval :** seuils de distance, reranking sur trois fois plus de candidats, contexte élargi.
- **Déploiement en une commande** avec Docker Compose : API, PostgreSQL et Ollama sur GPU.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C)
![Ollama](https://img.shields.io/badge/Ollama_·_Gemma_4-000000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Python, FastAPI, LangChain, ChromaDB, Sentence-Transformers, Ollama (Gemma 4), SQLAlchemy, PostgreSQL, React, TypeScript, Docker.

## Lancer le projet

```bash
cp .env.example .env              # renseigner les secrets
docker compose up -d              # API, PostgreSQL et Ollama
python scripts/seed_knowledge_base.py --dir data/docs   # indexer les documents PDF
```

Frontend :

```bash
cd medimind-ai-main
npm ci && npm run dev             # VITE_API_BASE=http://localhost:8000/api/v1
```

## Équipe

- **[Manirou Abdoulaye](https://www.linkedin.com/in/manirou-abdoulaye/)** : architecture, API FastAPI, pipeline RAG, gestion des utilisateurs, voix, conteneurisation Docker.
- **[ast116](https://github.com/ast116)** : module OCR-NLP d'extraction des bilans ([Medical OCR-NLP System](https://github.com/ast116/Medical_OCR-NLP_System)), son intégration au RAG et les optimisations finales.

> ⚠️ Outil d'information et de sensibilisation : il ne remplace pas l'avis d'un professionnel de santé.
