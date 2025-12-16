# QR Code Generator - Documentation

Un module et utilitaire console V Lang pour générer des codes QR avec support Unicode et multi-plateforme.

## 🚀 Installation

### Option 1: Module V (recommandé)
```bash
# Installation via gestionnaire de modules V
v install qr

# Ou installation manuelle depuis les sources
git clone https://github.com/tpanj/qr
cd qr
v -shared qr.v
cp -r . ~/.vmodules/qr/
```

### Option 2: Utilitaire CLI
```bash
# Cloner le repository
git clone https://github.com/tpanj/qr
cd qr

# Compiler l'executable
v -prod main.c.v -o qr

# Déplacer dans le PATH
sudo mv qr /usr/local/bin/
```

## 📖 Utilisation

### API Module V

#### Importation
```v
import qr
```

#### Usage simple
```v
fn main() {
    // Générer un QR code avec configuration par défaut
    qr_code := qr.text("Hello World! 😊")
    println(qr_code)
}
```

#### Usage avancé avec configuration
```v
fn main() {
    // Configuration personnalisée
    config := qr.CodeConfig{
        is_inverse: true  // Inverser les couleurs (pour console claire)
        is_small: true    // Forcer petite taille
        is_big: false     // Ne pas forcer grande taille
    }
    
    qr_code, raw_data := qr.text_conf("https://example.com", config)
    println(qr_code)
    println("Taille du QR: ${qr.get_size(raw_data.str)}")
}
```

#### Fonctions utilitaires
```v
fn main() {
    text := "ABC123"
    
    // Vérifier si le texte est numérique
    is_num := qr.is_numeric(text)
    println("Numérique: $is_num")
    
    // Vérifier si le texte est alphanumérique
    is_alpha := qr.is_alphanumeric(text)
    println("Alphanumérique: $is_alpha")
    
    // Obtenir les coordonnées d'un module
    raw_data := qr.text_conf(text, qr.CodeConfig{})[1]
    module_at := qr.get_module(raw_data.str, 0, 0)
    println("Module (0,0): $module_at")
}
```

### Utilitaire CLI

#### Syntaxe de base
```bash
qr "texte à encoder" [options]
```

#### Options disponibles
```bash
-i, --inverse    Inverser les couleurs (utile pour console à fond clair)
-s, --small      Forcer la génération d'un petit QR code
-b, --big        Forcer la génération d'un grand QR code
-h, --help       Afficher l'aide
-v, --version    Afficher la version
```

#### Exemples d'utilisation
```bash
# QR code simple
qr "Hello World!"

# URL avec inversion de couleurs (console claire)
qr -i "https://github.com/tpanj/qr"

# Forcer petit format pour texte court
qr -s "Text"

# Forcer grand format pour données complexes
qr -b "Données complexes avec plus d'information"

# Afficher l'aide
qr --help

# Afficher la version
qr --version
```

## 🎨 Caractéristiques

### Support Multi-plateforme
- **Linux/macOS**: Unicode complet avec caractères semi-graphiques
- **Windows**: Support Unicode et fallback ASCII pour anciennes versions

### Taille automatique
Le module détecte automatiquement la meilleure taille:
- **Petit**: Pour QR codes < 38 modules (mode compact)
- **Grand**: Pour QR codes ≥ 38 modules (mode détaillé)

### Inversion de couleurs
Utile pour:
- Terminaux à fond clair (`-inverse`)
- Meilleure lisibilité selon le thème

### Encodage supporté
- **Texte Unicode**: Support complet (emojis, caractères spéciaux)
- **URL**: Parfait pour les liens web
- **Données binaires**: Via les fonctions bas niveau

## 📋 Exemples de sortie

### Format petit (compact)
```
██████████████████
██  ██  ██  ████  ██
██████  ████  ████
██  ██████  ██  ████
██████████████████
```

### Format grand (détaillé)
```
██████████████████████████████████████████████
██              ██      ██  ██              ██
██  ██████████  ████    ██████  ██████████  ██
██  ██      ██  ██████  ██████  ██      ██  ██
██████████████████████████████████████████████
```

## 🔧 Configuration avancée

### Structure CodeConfig
```v
pub struct CodeConfig {
pub:
    is_inverse  bool  // Inverser couleurs noir/blanc
    is_small    bool  // Forcer petit format
    is_big      bool  // Forcer grand format
}
```

### Fonctions de bas niveau
```v
// Accéder aux modules individuels
fn get_module(qr_code string, x int, y int) bool

// Obtenir la taille du QR
fn get_size(qr_code string) int

// Validation de contenu
fn is_numeric(qr_code string) bool
fn is_alphanumeric(qr_code string) bool

// Manipulation de bas niveau
fn append_bits(val u32, num_bits int, mut buffer[]u8, mut bit_len &int)
```

## 🐛 Dépannage

### Erreurs communes
```bash
# Module non trouvé
error: cannot import module "qr"
# Solution: v install qr

# Chaîne UTF-8 invalide (versions anciennes)
error: invalid utf8 string
# Solution: Mettre à jour V vers dernière version

# Champ privé inaccessible
error: cannot access private field
# Solution: Utiliser la dernière version du module
```

### Performance
- **Temps de génération**: < 10ms pour QR codes standards
- **Mémoire**: ~8KB pour QR codes maximum (version 40)
- **Support**: Jusqu'à 2953 caractères (mode binaire)

## 📝 Dépendances

### Zéro dépendance externe
- **V Lang**: 0.4+
- **Bibliothèque C**: Inclus (qrcodegen.c - Nayuki)

### Compilation
```bash
# Module partagé
v -shared qr.v

# Executable CLI
v -prod main.c.v -o qr

# Tests
v test qr_trivial_test.v
```

## 📄 Licence

MIT License - Voir `LICENSE.txt` pour détails

## 🔗 Liens utiles

- **Repository**: https://github.com/tpanj/qr
- **Documentation V**: https://vlang.io
- **QR Code Spec**: ISO/IEC 18004
- **Bibliothèque C**: https://www.nayuki.io/page/qr-code-generator-library