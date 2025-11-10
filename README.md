# Generative IA - Image Generation Projects

Ce repository contient trois implémentations de modèles génératifs pour la création d'images : GAN (Generative Adversarial Network), VAE (Variational AutoEncoder) et Diffusion Models.

## Structure du Projet

```
generative_ia/
├── GAN/                 # Generative Adversarial Network
├── VAE/                 # Variational AutoEncoder
├── DIFFUSION/           # Diffusion Models
└── README.md
```

---

## GAN (Generative Adversarial Network)

Implémentation d'un réseau antagoniste génératif pour la génération d'images.

### Fichiers
- `GAN_model.py` : Architecture du générateur et discriminateur
- `GAN_training.py` : Script d'entraînement du GAN
- `GAN_generation.ipynb` : Notebook pour générer des images avec le modèle entraîné

### Structure
- `model_weights/` : Poids des modèles sauvegardés
  - `Model_530.pth` : Modèle principal utilisé
  - Autres checkpoints disponibles
- `image/` : Images d'entraînement
- `output/` : Images générées par le modèle

### Utilisation
```bash
# Entraînement du GAN
cd GAN
python GAN_training.py

# Génération avec le modèle pré-entraîné
# Ouvrir GAN_generation.ipynb dans Jupyter
```

**Note** : Modèles pré-entraînés disponibles dans `model_weights/`

---

## VAE (Variational AutoEncoder)

Implémentation d'un auto-encodeur variationnel pour l'apprentissage de représentations latentes et la génération d'images.

### Fichiers
- `VAE_model.py` : Architecture de l'encodeur et décodeur
- `vae_train.py` : Script d'entraînement du VAE
- `fine_tune.py` : Script pour le fine-tuning du modèle
- `VAE_utils.py` : Fonctions utilitaires
- `VAE_inference.ipynb` : Notebook pour l'inférence et la génération

### Caractéristiques
- Apprentissage de l'espace latent
- Génération par échantillonnage
- Reconstruction d'images
- Fine-tuning possible

### Utilisation
```bash
# Entraînement du VAE
cd VAE
python vae_train.py

# Fine-tuning (optionnel)
python fine_tune.py

# Inférence et génération
# Ouvrir VAE_inference.ipynb dans Jupyter
```

## DIFFUSION Models

Implémentation de modèles de diffusion pour la génération d'images de haute qualité, avec support pour Classifier-Free Guidance Diffusion (CFGD).

### Fichiers
- `model.py` : Architecture du modèle de diffusion (U-Net)
- `train_cfgd.py` : Script d'entraînement avec guidance
- `utils.py` : Fonctions utilitaires (scheduler, sampling, etc.)
- `inference.ipynb` : Notebook pour générer des images

### Structure
- `WEIGHTS/` : Poids du modèle et logs d'entraînement
  - `diffusion.pt` : Poids du modèle entraîné
  - `training_log.txt` : Historique d'entraînement
- `SAMPLES/` : Échantillons générés


### Utilisation
```bash
# Entraînement du modèle de diffusion
cd DIFFUSION
python train_cfgd.py

# Génération avec le modèle pré-entraîné
# Ouvrir inference.ipynb dans Jupyter
```

**Note** : Modèle pré-entraîné disponible dans `WEIGHTS/diffusion.pt`

---

## Installation

### Prérequis
```bash
pip install torch torchvision numpy matplotlib pillow jupyter
```

### Dépendances optionnelles
```bash
pip install tqdm tensorboard wandb  # Pour le suivi d'entraînement
```


## Configuration

Pour modifier les hyperparamètres d'entraînement, consultez :
- GAN : Variables en début de `GAN_training.py`
- VAE : Variables en début de `vae_train.py`
- Diffusion : Variables en début de `train_cfgd.py`
