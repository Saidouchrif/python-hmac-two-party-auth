# 🔐 Python HMAC Two-Party Authentication

## 📋 Vue d'ensemble

Ce projet implémente un système d'authentification et de vérification d'intégrité de messages entre deux parties (Personne A et Personne B) utilisant **HMAC (Hash-based Message Authentication Code)** avec l'algorithme de hachage **SHA-256**.

L'application démontre comment établir une communication sécurisée sans recourir au chiffrement asymétrique, en utilisant uniquement une clé secrète partagée pour garantir :
- ✅ **Authenticité** : Vérification de l'identité de l'expéditeur
- ✅ **Intégrité** : Détection de toute modification du message
- ✅ **Non-répudiation** : Preuve que le message provient bien de l'expéditeur

## 🏗️ Architecture du Projet

```python
python-hmac-two-party-auth/
├── README.md
├── Personne A/                    # Côté expéditeur
│   ├── generate_key.ipynb         # Génération de la clé partagée
│   ├── sign_message.ipynb         # Signature du message
│   ├── shared_hmac.key           # Clé secrète (32 octets)
│   ├── Message.txt               # Message à signer
│   └── HMAC.txt                  # Signature HMAC générée
└── Personne B/                    # Côté destinataire
    ├── verfication_sign.ipynb     # Vérification de la signature
    ├── shared_hmac.key           # Copie de la clé secrète
    ├── Message.txt               # Copie du message reçu
    └── HMAC.txt                  # Copie de la signature reçue
```

## 🔧 Prérequis Techniques

### Environnement
- **Python** 3.6 ou supérieur
- **Jupyter Notebook** ou **JupyterLab**
- Modules Python standard (aucune installation supplémentaire requise) :
  - `hmac` : Génération et vérification HMAC
  - `hashlib` : Algorithmes de hachage (SHA-256)
  - `os` : Génération de nombres aléatoires cryptographiquement sûrs

### Installation

```bash
# Cloner le projet
git clone https://github.com/Saidouchrif/python-hmac-two-party-auth.git
cd python-hmac-two-party-auth

# Installer Jupyter (si nécessaire)
pip install jupyter

# Lancer Jupyter Notebook
jupyter notebook
```

## 🚀 Guide d'Utilisation

### Étape 1 : Génération de la Clé Partagée

**Fichier :** `Personne A/generate_key.ipynb`

```python
import os

# Générer une clé cryptographiquement sûre de 32 octets (256 bits)
key = os.urandom(32)

# Sauvegarder la clé
with open("shared_hmac.key", "wb") as f:
    f.write(key)

print("✅ Clé HMAC partagée générée : 'shared_hmac.key'")
```

**⚠️ Important :** Cette clé doit être partagée de manière sécurisée entre les deux parties via un canal sécurisé (échange physique, canal chiffré, etc.).

### Étape 2 : Signature du Message (Personne A)

**Fichier :** `Personne A/sign_message.ipynb`

```python
import hmac
import hashlib

# Charger la clé secrète
with open('shared_hmac.key', 'rb') as f:
    secret_key = f.read()

# Charger le message à signer
with open('Message.txt', 'rb') as f:
    message = f.read()

# Calculer le HMAC-SHA256
hmac_calculated = hmac.new(secret_key, message, hashlib.sha256).hexdigest()

# Sauvegarder la signature
with open('HMAC.txt', 'w') as f:
    f.write(hmac_calculated)

print(f"HMAC calculé: {hmac_calculated}")
```

### Étape 3 : Vérification du Message (Personne B)

**Fichier :** `Personne B/verfication_sign.ipynb`

```python
import hmac
import hashlib

# Charger la clé partagée
with open('shared_hmac.key', 'rb') as file:
    shared_key = file.read()

# Charger le message reçu
with open('Message.txt', 'rb') as file:
    message = file.read()

# Charger la signature HMAC reçue
with open('HMAC.txt', 'r') as file:
    received_hmac = file.read().strip()

# Recalculer le HMAC
computed_hmac = hmac.new(shared_key, message, hashlib.sha256).hexdigest()

# Vérification sécurisée (résistante aux attaques temporelles)
if hmac.compare_digest(computed_hmac, received_hmac):
    print("✅ Le message est authentique et n'a pas été modifié.")
else:
    print("❌ Le message n'est pas authentique ou a été modifié.")
```

## 🔬 Détails Techniques

### Algorithme HMAC-SHA256

**HMAC** (Hash-based Message Authentication Code) est défini par la RFC 2104 :

```python
HMAC(K, M) = H((K ⊕ opad) || H((K ⊕ ipad) || M))
```

Où :
- `K` : Clé secrète partagée
- `M` : Message à authentifier
- `H` : Fonction de hachage (SHA-256)
- `opad` : Padding externe (0x5C répété)
- `ipad` : Padding interne (0x36 répété)
- `||` : Concaténation
- `⊕` : XOR

### Sécurité de la Clé

- **Taille** : 256 bits (32 octets) - recommandation NIST
- **Génération** : `os.urandom()` utilise le générateur cryptographique du système
- **Entropie** : ~256 bits d'entropie cryptographique
- **Stockage** : Format binaire pour préserver l'entropie maximale

### Résistance aux Attaques

- **Attaques temporelles** : `hmac.compare_digest()` effectue une comparaison en temps constant
- **Collision** : SHA-256 résiste aux attaques de collision
- **Préimage** : Impossible de retrouver le message ou la clé depuis le HMAC

## 📊 Exemple d'Exécution

### Données de Test

```python
Message : "Said Cava lbas elik"
Clé : [32 octets aléatoires]
HMAC : 023fbb704c852ebcd0aa92d5bfc72372c9614c525505fc54974c0ca08251830a
```

### Flux de Communication

```mermaid
sequenceDiagram
    participant A as Personne A
    participant B as Personne B
    
    Note over A,B: Partage sécurisé de la clé
    A->>B: shared_hmac.key (canal sécurisé)
    
    Note over A: Signature du message
    A->>A: HMAC = HMAC-SHA256(clé, message)
    
    Note over A,B: Transmission du message + signature
    A->>B: Message.txt
    A->>B: HMAC.txt
    
    Note over B: Vérification
    B->>B: HMAC_calculé = HMAC-SHA256(clé, message)
    B->>B: Comparer HMAC_reçu vs HMAC_calculé
    
    alt Signatures identiques
        B->>B: ✅ Message authentique
    else Signatures différentes
        B->>B: ❌ Message compromis
    end
```

## 🛡️ Considérations de Sécurité

### ✅ Bonnes Pratiques Implémentées

1. **Génération de clé sécurisée** : Utilisation d'`os.urandom()`
2. **Comparaison sécurisée** : `hmac.compare_digest()` contre les attaques temporelles
3. **Algorithme robuste** : SHA-256 (approuvé FIPS 140-2)
4. **Taille de clé appropriée** : 256 bits


## 📚 Références

- [RFC 2104 - HMAC: Keyed-Hashing for Message Authentication](https://tools.ietf.org/html/rfc2104)
- [FIPS 198-1 - The Keyed-Hash Message Authentication Code (HMAC)](https://csrc.nist.gov/publications/detail/fips/198/1/final)
- [NIST SP 800-107 - Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/publications/detail/sp/800-107/rev-1/final)
- [Python HMAC Documentation](https://docs.python.org/3/library/hmac.html)

## 🤝 Contribution

Les contributions sont les bienvenues ! Veuillez :

1. Fork le projet
2. Créer une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Commiter vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Pousser vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

**Said** - Implémentation du système d'authentification HMAC

---
*Ce projet est à des fins éducatives et de démonstration. Pour un usage en production, veuillez implémenter les recommandations de sécurité mentionnées ci-dessus.*
