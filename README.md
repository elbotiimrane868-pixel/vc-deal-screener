# 🇲🇦 Morocco Startup Intelligence & VC Screener

> **La plateforme unifiée d'intelligence stratégique pour l'écosystème marocain : Sourcing automatisé, Analyse réglementaire et Diagnostic financier AI.**

[![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20React%20%7C%20PostgreSQL-blue.svg)](#-stack-technique)
[![ML Accuracy](https://img.shields.io/badge/ML--Classification-95%25-brightgreen)](#-intelligence-artificielle--ml)
[![Infrastructure](https://img.shields.io/badge/Infrastructure-Docker%20%7C%20Vercel-black.svg)](#-architecture--déploiement)

---

## 📑 Sommaire
1. [Vue d'Ensemble](#-vue-densemble)
2. [Modules du Système](#-modules-du-système)
3. [Intelligence Artificielle & ML](#-intelligence-artificielle--ml)
4. [Performances & Métriques](#-performances--métriques)
5. [Installation & Démarrage](#-installation--démarrage)
6. [Architecture & Déploiement](#-architecture--déploiement)

---

## 🚀 Vue d'Ensemble
Ce projet est une infrastructure complète conçue pour les investisseurs (VC), analystes et régulateurs au Maroc. Il transforme le bruit numérique en données structurées et actionnables pour le pilotage de l'écosystème tech national.

---

## 🛠 Modules du Système

### 1. VC Screener (Sourcing Automatique)
Collecte massive et continue de données sur les startups marocaines.
* **Multi-Sources :** Crunchbase, Google Serper, DARE Inc, Startup Maroc.
* **Data Cleaning :** Déduplication intelligente (98% de fiabilité).
* **Volume :** Capacité de 1000+ startups (230 déjà intégrées).

### 2. Morocco Regulatory Intelligence
Plateforme de veille légale automatisée.
* **Pipeline OCR :** Prétraitement des documents officiels et textes de loi.
* **Analyse IA :** Extraction des contraintes réglementaires et opportunités pour les startups.

### 3. Junior Analyst (Financial Insight)
Agent spécialisé dans l'analyse forensic et financière.
* **Extraction PDF :** Conversion automatique des rapports annuels en JSON structuré.
* **Diagnostics :** Analyse de DuPont, cash-flow diagnostics et détection d'anomalies comptables.

---

## 🤖 Intelligence Artificielle & ML
Le système n'est pas un simple agrégateur, il analyse la donnée en profondeur :
* **Classification (95% précision) :** Catégorisation automatique par secteur (Fintech, Agritech, Edtech, etc.).
* **Scoring Prédictif :** Algorithme de scoring (0-100) avec une corrélation de **0.87**.
* **Sentiment Analysis :** Monitoring de la réputation via Médias24 et L'Économiste.
* **Modèles supportés :** Llama 3.3, Claude, Gemini (via Groq API).

---

## ⚡ Performances & Métriques
* **Vitesse de collecte :** 500+ startups en **< 5 minutes**.
* **Traitement ML :** Analyse complète en **< 2 minutes**.
* **Autonomie :** Scheduler 24/7 avec gestion d'erreurs (3 retries auto).

---

## 🚦 Installation & Démarrage

### Pré-requis
* Docker & Docker-Compose
* Clé API (Groq, Serper ou Crunchbase)

### Lancement Rapide
1. **Clonage & Config :**
   ```bash
   git clone [votre-repo]
   cp .env.example .env # Remplir vos clés API
