# RAG System - Salon Nouvel'Hair Tahiti

Système RAG (Retrieval-Augmented Generation) pour le salon de coiffure Nouvel'Hair à Tahiti, spécialisé en coloration végétale et lissage naturel.

## Structure du Projet

```
nouvelhair/
├── taxonomy.json              # Taxonomie officielle (catégories, types, intentions)
├── schema_rag.json            # Schéma RAG complet avec documentation
├── prompt_system.md           # Prompt system pour le RAG
├── README.md                  # Ce fichier
└── documents/                 # Documents structurés pour Qdrant
    ├── salon_info/            # Informations salon (horaires, tarifs, RDV)
    ├── brand_info/            # Informations marques (L'Envolée des Couleurs, Belma KosmetiK)
    ├── services/              # Détails des prestations
    ├── faq/                   # Questions fréquentes
    ├── objections/            # Gestion des objections
    ├── process/               # Processus de traitement
    └── conseils/              # Conseils personnalisés
```

## Fichiers de Configuration

### `taxonomy.json`
Définit la structure taxonomique du système :
- **Catégories** : salon_info, brand_info, services, faq, objections, produits, process, conseils
- **Types de services** : coloration_vegetale, lissage_enzymotherapie, soins_naturels, coupe_cheveux, etc.
- **Intentions** : information, reassurance, conversion, objection_handling, education, diagnostic

### `schema_rag.json`
Schéma officiel que tous les documents doivent respecter. Chaque document contient :
- `id` : Identifiant unique
- `category` : Catégorie principale
- `service_type` : Sous-type si applicable
- `intent` : Intention principale
- `title` : Titre descriptif
- `question` : Question associée (pour FAQ)
- `keywords` : Mots-clés pour recherche
- `content` : Contenu principal
- `important_points` : Points clés à retenir
- `cta_suggestion` : Suggestion d'appel à l'action
- `priority` : Priorité (1-10)
- `confidence_weight` : Poids de confiance (0.0-1.0)
- `last_update` : Date de mise à jour

### `prompt_system.md`
Instructions complètes pour le système RAG, incluant :
- Contexte et identité du salon
- Rôle et responsabilités de l'assistant
- Règles de réponse par intention
- Informations techniques importantes
- Gestion des cas limites
- Ton et style de communication

## Documents pour Qdrant

Tous les documents sont structurés selon le schéma RAG et organisés par catégorie dans le dossier `documents/`.

### Salon Info
- **horaires.json** : Horaires d'ouverture du salon
- **prise_rdv.json** : Processus de prise de rendez-vous
- **tarifs.json** : Tarifs détaillés de toutes les prestations

### Brand Info
- **lenvolee_des_couleurs.json** : Présentation, valeurs, gamme de L'Envolée des Couleurs
- **belma_kosmetik.json** : Présentation et gamme Belma KosmetiK

### Services
- **coloration_vegetale.json** : Détails complets sur la coloration végétale
- **lissage_enzymotherapie.json** : Détails sur le lissage enzymothérapie
- **soins_naturels.json** : Soins capillaires naturels
- **coupe_cheveux.json** : Services de coupe

### FAQ
- **coloration_questions.json** : Questions fréquentes sur la coloration végétale
- **lissage_questions.json** : Questions fréquentes sur le lissage enzymothérapie

### Objections
- **objections_communes.json** : Réponses aux objections courantes (prix, durée, résultats, sécurité)

### Process
- **process_coloration.json** : Processus détaillé de coloration végétale
- **process_lissage.json** : Processus détaillé de lissage enzymothérapie

### Conseils
- **conseils_couleur.json** : Conseils pour choisir la couleur selon la carnation
- **entretien.json** : Conseils d'entretien post-traitement

## Utilisation avec n8n et Qdrant

### 1. Préparation des Documents

Tous les fichiers JSON dans `documents/` contiennent des tableaux de documents. Chaque document doit être :
1. Validé selon le schéma RAG
2. Vectorisé avec text-embedding-3 d'OpenAI
3. Inséré dans Qdrant avec les métadonnées (payload)

### 2. Structure pour Qdrant

Chaque document doit être inséré dans Qdrant avec :
- **Vector** : Embedding généré avec text-embedding-3-small ou text-embedding-3-large
- **Payload** : Tous les champs du schéma RAG comme métadonnées

Exemple de structure Qdrant :
```json
{
  "id": "doc_coloration_vegetale_001",
  "vector": [0.123, -0.456, ...],
  "payload": {
    "category": "services",
    "service_type": "coloration_vegetale",
    "intent": "information",
    "title": "Coloration végétale 100% naturelle",
    "keywords": ["coloration végétale", "100% naturel", ...],
    "content": "...",
    "important_points": [...],
    "priority": 10,
    "confidence_weight": 1.0,
    "last_update": "2025-01-15"
  }
}
```

### 3. Workflow n8n Recommandé

1. **Lecture des fichiers JSON** : Lire chaque fichier dans `documents/`
2. **Extraction des documents** : Extraire chaque document du tableau
3. **Génération d'embeddings** : Utiliser OpenAI pour générer les embeddings (text-embedding-3)
4. **Insertion dans Qdrant** : Insérer chaque document avec son vector et payload
5. **Indexation** : S'assurer que les métadonnées sont indexées pour la recherche filtrée

### 4. Recherche RAG

Lors d'une requête utilisateur :
1. **Embedding de la requête** : Générer l'embedding de la question avec text-embedding-3
2. **Recherche vectorielle** : Rechercher dans Qdrant les documents similaires
3. **Filtrage optionnel** : Filtrer par catégorie, service_type, intent selon le contexte
4. **Récupération du contexte** : Récupérer les documents les plus pertinents
5. **Génération de réponse** : Utiliser le prompt system avec le contexte récupéré

## Informations Clés du Salon

- **Nom** : Nouvel'Hair
- **Localisation** : Tahiti, Polynésie Française
- **Horaires** : 
  - Mardi et vendredi : 8h-18h
  - Jeudi : 8h-19h
  - Samedi : 8h-16h
  - Dimanche, lundi, mercredi : FERMÉ
- **Spécialités** : Coloration végétale L'Envolée des Couleurs, Lissage enzymothérapie Belma KosmetiK
- **Tarifs** : Voir `documents/salon_info/tarifs.json` pour les détails complets

## Marques Partenaires

### L'Envolée des Couleurs
- Coloration capillaire 100% végétale
- Marque française, laboratoire à Nice
- 17 nuances et 3 bases
- Sans PPD, paraben, résorcinol

### Belma KosmetiK
- Soins capillaires sans formol
- Lissage par enzymothérapie
- Exclusivité Nouvel'Hair à Tahiti

## Maintenance

### Ajouter un Nouveau Document

1. Choisir la catégorie appropriée dans `documents/`
2. Créer ou modifier le fichier JSON correspondant
3. Respecter le schéma RAG défini dans `schema_rag.json`
4. Générer un ID unique
5. Définir les keywords pertinents
6. Définir priority et confidence_weight appropriés
7. Mettre à jour `last_update`

### Mettre à Jour un Document Existant

1. Modifier le contenu dans le fichier JSON
2. Mettre à jour `last_update` avec la date actuelle
3. Régénérer l'embedding si le contenu a significativement changé
4. Mettre à jour dans Qdrant

## Notes Techniques

- **Embedding Model** : text-embedding-3-small ou text-embedding-3-large d'OpenAI
- **Format des dates** : YYYY-MM-DD (ISO 8601)
- **Encodage** : UTF-8
- **Format JSON** : Tableaux de documents dans chaque fichier

## Support

Pour toute question ou modification, référez-vous aux fichiers de configuration :
- `taxonomy.json` pour la structure taxonomique
- `schema_rag.json` pour le schéma des documents
- `prompt_system.md` pour les instructions du système RAG
# rag_nouvelhair
