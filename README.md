# 🚀 Auto-Sourcing Alternance : Veille Intelligente avec n8n & Gemini

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-Database-000000?style=for-the-badge&logo=notion&logoColor=white)

## 📖 À propos de ce projet
Dans la perspective de mon intégration au **MBA IA et Transformation des Organisations à Epitech (Rentrée 2026)**, j'ai conçu ce pipeline d'automatisation pour optimiser et structurer ma recherche d'alternance. 

L'objectif ? Remplacer la recherche manuelle chronophage par un système intelligent capable d'aspirer, de lire, de synthétiser et de classer les offres d'emploi pertinentes de manière 100% autonome. Ce projet illustre ma capacité à concevoir des architectures d'automatisation (NoCode/LowCode), à intégrer des LLM via API, et à piloter la donnée.

## ⚙️ Architecture du Workflow

Le système tourne en tâche de fond et s'articule autour de 4 nœuds principaux :

1. ⏱️ **Déclencheur (Cron) :** Le workflow s'active automatiquement toutes les 4 heures.
2. 📡 **Extraction (RSS) :** Interrogation d'un flux Google Alerts ciblant des mots-clés stratégiques liés à l'IA et à la transformation tech.
3. 🧠 **Qualification IA (Google Gemini) :** L'intelligence artificielle lit la donnée brute du flux RSS. Elle est promptée pour agir comme une assistante RH : elle isole l'information cruciale et rédige un résumé ultra-concis d'une phrase.
4. 🗄️ **Centralisation (Notion) :** Les données traitées sont envoyées via API vers un tableau de bord CRM personnel sur Notion. Le mapping récupère le lien d'origine, le titre exact, et y associe l'analyse de l'IA.

## 🛠️ Stack Technique
* **Orchestration :** n8n
* **Intelligence Artificielle :** Modèle `gpt-4o-mini` / `Gemini` (nœuds LangChain & Chat Models)
* **Base de données :** Notion API
* **Data Source :** Flux RSS / Google Alerts

## 🚀 Comment l'utiliser (Reproduction)
Si vous souhaitez déployer ce workflow sur votre propre instance n8n :

1. Téléchargez le fichier `workflow.json` présent dans ce dépôt.
2. Dans votre interface n8n, allez dans le menu et cliquez sur *Import from File*.
3. Configurez vos propres **Credentials** :
   * Une clé d'API Google AI Studio (pour Gemini).
   * Une intégration Notion (OAuth2 ou Internal Integration Token).
4. Modifiez le nœud `RSS Read` pour y insérer l'URL de votre propre flux.
5. Ciblez votre base de données dans le nœud `Notion`.
6. Activez le workflow !
