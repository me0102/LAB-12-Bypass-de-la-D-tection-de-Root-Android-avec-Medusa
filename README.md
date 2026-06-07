# LAB-12-Bypass-de-la-D-tection-de-Root-Android-avec-Medusa

> **Module : Sécurité des Applications Mobiles**
> **Environnement technique : Frida · Medusa · ADB · Émulateur Android**

---

## Objectif pédagogique

Ce laboratoire illustre les techniques d'instrumentation dynamique permettant de neutraliser les vérifications de root intégrées dans une application Android. Deux approches complémentaires sont explorées :

1. **Medusa** — un framework d'instrumentation modulaire s'appuyant sur Frida pour offrir une interface de haut niveau.
2. **Frida en mode direct** — injection d'un script JavaScript personnalisé via l'interface en ligne de commande de Frida.

L'application Android utilisée comme cible est **OWASP UnCrackable Level 1** (identifiant de paquet : `owasp.mstg.uncrackable1`).

---

## Prérequis techniques

| Composant | Version de référence |
|---|---|
| Python | 3.13.x |
| Frida | 17.9.1 |
| Frida-tools | 14.8.x |
| Medusa | branche dev |
| Émulateur Android | API 29 (architecture x86) |
| ADB | intégré à Android Studio |

---

## Mise en place de l'environnement

### Étape 1 — Récupérer Medusa

```bash
git clone https://github.com/Ch0pin/medusa.git
cd medusa
python -m pip install -r requirements.txt
```

### Étape 2 — Installer les dépendances supplémentaires

```bash
python -m pip install pyreadline3 cmd2 pyyaml pick frida frida-tools colorama requests
```

### Étape 3 — Démarrer l'émulateur

Ouvrir **Android Studio**, accéder au **Device Manager** et lancer un AVD x86 (API 27 à 29 recommandée).

### Étape 4 — Déployer le serveur Frida sur l'émulateur

```bash
# Identifier l'architecture de l'émulateur
adb shell getprop ro.product.cpu.abi
# Résultat attendu : x86

# Transférer le binaire frida-server adapté (x86, pas x86_64)
adb push frida-server-17.9.1-android-x86 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server

# Démarrer le serveur en arrière-plan
adb shell
/data/local/tmp/frida-server &
```

> ⚠️ L'architecture du binaire `frida-server` doit correspondre exactement à celle de l'émulateur. Un binaire `x86_64` ne fonctionnera pas sur un AVD `x86`.

### Étape 5 — Installer l'application cible

```bash
adb install UnCrackable-Level1.apk
```

---

## Méthode A — Bypass via Medusa

```bash
cd medusa
python medusa.py -d usb -p owasp.mstg.uncrackable1
```

Commandes à saisir dans la console interactive Medusa :

```
# Sélectionner le périphérique émulé
Enter the index of the device to use: 3

# Cibler l'application
(emulator-5554) medusa➤ 0

# Charger le module de contournement de root
(emulator-5554) medusa➤ use root_detection/universal_root_detection_bypass

# Recompiler le script après modification
Module list has been modified, do you want to recompile? (Y/n) Y

# Lancer l'application avec le bypass actif dès le démarrage
(emulator-5554) medusa➤ run -f owasp.mstg.uncrackable1
```

**Sortie console attendue :**

```
---------- LOADING ANTI ROOT DETECTION SCRIPT ------------------
Loaded 5041 classes!
Bypass return value for binary: su
Bypass test-keys check
Bypass return value for binary: Superuser.apk
```

---

## Méthode B — Bypass via Frida en mode script direct

```bash
frida -U -f owasp.mstg.uncrackable1 -l bypass_root.js
```

**Sortie console attendue :**

```
[+] Build.TAGS -> release-keys
[+] Runtime.exec hooks installed
[+] Java bypass installed
[+] File.exists bypass for /sbin/su
[+] File.exists bypass for /system/bin/su
[+] File.exists bypass for /system/xbin/su
...
```

---

## Résultats observés

| Scénario | Comportement de l'application |
|---|---|
| Sans instrumentation | Popup bloquant : *"Root detected! This is unacceptable. The app is now going to exit."* |
| Avec bypass actif | L'application s'initialise normalement et affiche le champ de saisie du code secret |

### Observations visuelles

**Avant le bypass :**
L'application identifie l'environnement rooté et interrompt son exécution via une alerte modale non-dismissible.

**Après activation du bypass :**
L'application démarre sans déclencher aucune alerte, donnant accès à l'interface principale.

---

## Analyse des vecteurs de détection contournés

| Mécanisme de détection | Stratégie de neutralisation |
|---|---|
| `Build.TAGS` contenant `test-keys` | Remplacement dynamique par la valeur `release-keys` |
| Appel système `Runtime.exec("su")` | Interception et redirection vers une commande inoffensive |
| `File.exists("/system/bin/su")` | Forçage du retour à `false` pour les chemins suspects |
| `File.exists("/system/app/Superuser.apk")` | Même traitement que ci-dessus |
| Vérifications internes de RootBeer | Hook sur les méthodes Java exposées par la bibliothèque |

---

## Organisation des fichiers du projet

```
.
├── bypass_root.js       # Script Frida utilisé en méthode B
├── README.md            # Documentation du laboratoire
└── screenshots/
    ├── root_detected.png    # Capture avant bypass
    └── bypass_success.png   # Capture après bypass
```

---

## Références documentaires

- [OWASP Mobile Security Testing Guide (MASTG)](https://owasp.org/www-project-mobile-security-testing-guide/)
- [Documentation officielle Frida](https://frida.re/docs/home/)
- [Dépôt GitHub Medusa — Ch0pin](https://github.com/Ch0pin/medusa)
- [Applications OWASP UnCrackable](https://github.com/OWASP/owasp-mastg/tree/master/Crackmes)

---

## Avertissement

> Ce laboratoire s'inscrit exclusivement dans un cadre **académique et de recherche en sécurité**.
> Toute application de ces techniques sur des systèmes tiers sans autorisation préalable est **contraire à la loi**.
> Les auteurs de ce document déclinent toute responsabilité pour un usage détourné de son contenu.
