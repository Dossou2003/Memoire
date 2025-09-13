# 🧠 NeuroScan AI - Détection Automatique d'AVC

Système d'intelligence artificielle pour la détection précoce de l'AVC ischémique par analyse automatique de l'effacement des sillons corticaux.

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.2+-green.svg)](https://www.djangoproject.com/)
[![Next.js](https://img.shields.io/badge/Next.js-14+-black.svg)](https://nextjs.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13+-orange.svg)](https://www.tensorflow.org/)

## 📋 Vue d'ensemble

NeuroScan AI est une application web complète qui utilise l'intelligence artificielle pour analyser des images CT cérébrales et détecter automatiquement les signes précoces d'accident vasculaire cérébral (AVC) ischémique.

### 🎯 Fonctionnalités Principales

- **Analyse Automatique**: Détection des signes d'AVC via U-Net
- **Interface Moderne**: UI/UX intuitive avec Next.js et TailwindCSS
- **API RESTful**: Backend Django avec endpoints documentés
- **Territoires Vasculaires**: Analyse des ACM, ACA, ACP
- **Rapports Détaillés**: Recommandations médicales automatiques
- **Stockage**: Historique des analyses avec base de données

## 🏗️ Architecture

```
neuroscan/
├── app/                    # Frontend Next.js
│   ├── components/         # Composants React
│   ├── globals.css         # Styles globaux
│   ├── layout.tsx          # Layout principal
│   └── page.tsx            # Page principale
├── backend/                # API Django
│   ├── neuroscan_api/      # Configuration Django
│   ├── prediction/         # App principale
│   │   ├── models.py       # Modèles de données
│   │   ├── views.py        # Endpoints API
│   │   ├── serializers.py  # Sérialiseurs
│   │   └── ml_model.py     # Modèle U-Net
│   ├── media/              # Fichiers uploadés
│   └── unet_territories.h5 # Modèle IA entraîné
├── public/                 # Assets statiques
└── start_neuroscan.sh      # Script de lancement
```

## 🚀 Démarrage Rapide

### Prérequis

- **Python 3.8+**
- **Node.js 18+**
- **Git**

### Installation et Lancement

1. **Cloner le repository**
   ```bash
   git clone <repository-url>
   cd neuroscan
   ```

2. **Lancement automatique (recommandé)**
   ```bash
   chmod +x start_neuroscan.sh
   ./start_neuroscan.sh
   ```

3. **Ou lancement manuel**

   **Backend (Terminal 1):**
   ```bash
   cd backend
   pip install -r requirements.txt
   python manage.py migrate
   python manage.py runserver 8000
   ```

   **Frontend (Terminal 2):**
   ```bash
   npm install
   npm run dev
   ```

4. **Accéder à l'application**
   - Frontend: http://localhost:3000
   - API Backend: http://localhost:8000
   - Health Check: http://localhost:8000/api/health/

## 🔧 Configuration

### Variables d'environnement

Créer un fichier `.env` dans le dossier `backend/`:

```bash
DEBUG=True
SECRET_KEY=votre_clé_secrète_ici
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3
```

### Modèle U-Net

Le modèle pré-entraîné `unet_territories.h5` doit être placé dans `backend/`.

## 📡 API Endpoints

| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/health/` | GET | Vérification de l'état de l'API |
| `/api/predict/` | POST | Analyse d'une image CT |
| `/api/predictions/` | GET | Liste des prédictions |
| `/api/predictions/{id}/` | GET | Détails d'une prédiction |

### Exemple d'utilisation

```bash
# Upload et analyse d'une image
curl -X POST -F "image=@brain_ct.jpg" http://localhost:8000/api/predict/

# Vérification de l'état
curl http://localhost:8000/api/health/
```

## 🧪 Tests

### Tests automatiques
```bash
# Backend
cd backend
python test_api.py

# Frontend
cd app
npm test
```

### Tests manuels

1. **Ouvrir l'application** sur http://localhost:3000
2. **Naviguer vers "Démo Interactive"**
3. **Uploader une image CT** (formats: JPG, PNG, DICOM)
4. **Observer les résultats** d'analyse IA

## 📊 Format des Données

### Requête d'Analyse
```json
{
  "image": "fichier_image"
}
```

### Réponse d'Analyse
```json
{
  "id": "uuid",
  "stroke_detected": true,
  "confidence": 85.5,
  "sulcal_effacement": 72.3,
  "territories": {
    "ACM_d": 45.8,
    "ACM_g": 12.1,
    "ACA": 15.2,
    "ACP": 23.4
  },
  "recommendations": [
    "Consultation neurologique urgente recommandée",
    "Surveillance continue des signes vitaux"
  ],
  "image_url": "http://localhost:8000/media/uploads/image.jpg",
  "created_at": "2025-01-08T14:30:00Z"
}
```

## 🔒 Sécurité

- **Validation des fichiers**: Limite de taille (10MB), formats autorisés
- **CORS configuré**: Accès contrôlé depuis le frontend
- **Authentification**: Préparé pour extension future
- **Logs**: Suivi des analyses et erreurs

## 🐛 Dépannage

### Erreur de chargement du modèle
```bash
# Vérifier la présence du fichier
ls -la backend/unet_territories.h5

# Vérifier les permissions
chmod 644 backend/unet_territories.h5
```

### Erreur de migration Django
```bash
cd backend
rm db.sqlite3
find . -path "*/migrations/*.py" -not -name "__init__.py" -delete
python manage.py makemigrations
python manage.py migrate
```

### Erreur de dépendances
```bash
# Backend
cd backend
pip install -r requirements.txt --upgrade

# Frontend
cd app
rm -rf node_modules package-lock.json
npm install
```

### Port déjà utilisé
```bash
# Trouver le processus
lsof -i :8000
lsof -i :3000

# Tuer le processus
kill -9 <PID>
```

## 📈 Performance

- **Temps d'analyse**: ~2-3 secondes par image
- **Mémoire requise**: ~2GB RAM pour le modèle
- **Formats supportés**: JPG, PNG, DICOM
- **Résolution optimale**: 256x256 pixels

## 🤝 Contribution

1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📝 Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👥 Auteurs

- **Alex Armel Dossou DAHOUI** - *Développement initial*
- **Licence en Intelligence Artificielle**

## 🙏 Remerciements

- **TensorFlow/Keras** pour les outils de deep learning
- **Django REST Framework** pour l'API
- **Next.js** pour le frontend moderne
- **Roboflow** pour le dataset d'entraînement

---

## 🔗 Liens Utiles

- [Documentation Django](https://docs.djangoproject.com/)
- [Documentation Next.js](https://nextjs.org/docs)
- [Guide TensorFlow](https://www.tensorflow.org/guide)
- [API REST Django](https://www.django-rest-framework.org/)

---

**⚠️ Important**: Cette application est destinée à des fins éducatives et de recherche. Les résultats ne doivent pas être utilisés pour un diagnostic médical réel sans validation par un professionnel de santé qualifié.
