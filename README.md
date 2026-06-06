# LAB : Bypass de la Détection de Root Android avec Objection

## 1. Introduction

Ce laboratoire a pour objectif de réaliser un bypass de la détection de root sur une application Android en utilisant l’outil **Objection**.
Objection est une interface en ligne de commande basée sur **Frida**, qui permet d’instrumenter dynamiquement une application Android pendant son exécution.

Dans ce lab, l’application utilisée est **RootBeer Sample**, une application qui teste plusieurs indicateurs de root sur un appareil Android.
Le but est de vérifier que l’application détecte d’abord le root, puis d’utiliser Objection pour désactiver cette détection et obtenir l’état **Not Rooted**.

Ce travail a été réalisé uniquement dans un cadre pédagogique, sur une application de test autorisée.

---

## 2. Objectifs du lab

Les objectifs principaux de ce lab sont :

* installer et vérifier l’outil Objection ;
* connecter un émulateur Android avec ADB ;
* vérifier que Frida peut voir les applications Android ;
* lancer Objection sur l’application cible ;
* exécuter la commande `android root disable` ;
* observer les hooks appliqués par Objection ;
* comparer l’état de l’application avant et après le bypass.

---

## 3. Environnement utilisé

| Élément           | Détail                         |
| ----------------- | ------------------------------ |
| Système           | Windows                        |
| Terminal          | PowerShell                     |
| Appareil          | Android Emulator               |
| Version Android   | Android 11                     |
| Outil principal   | Objection                      |
| Instrumentation   | Frida                          |
| Application cible | RootBeer Sample                |
| Package cible     | `com.scottyab.rootbeer.sample` |

---

## 4. Vérification d’Objection

J’ai commencé par vérifier que la commande Objection fonctionne correctement.

Commande utilisée :

```powershell
objection --help
```

Cette commande affiche l’aide générale de l’outil Objection, avec les options principales comme :

* `--gadget`
* `--serial`
* `--spawn`
* `--debug`
* `--help`

<img width="660" height="480" alt="image" src="https://github.com/user-attachments/assets/a3325fda-64e6-4582-9e43-d41082f9026d" />

Cette étape confirme qu’Objection est bien installé et accessible depuis PowerShell.

---

## 5. Vérification de la visibilité des applications Android

Ensuite, j’ai vérifié que Frida pouvait lister les applications présentes sur l’émulateur Android.

Commande utilisée :

```powershell
frida-ps -Uai
```

Dans la sortie, on peut voir plusieurs applications Android avec leurs identifiants, par exemple :

```text
com.android.chrome
com.google.android.googlequicksearchbox
com.scottyab.rootbeer.sample
```

<img width="653" height="358" alt="image" src="https://github.com/user-attachments/assets/39208785-5522-42b5-be20-ba495dc66d9f" />


Cette étape montre que la connexion entre le PC et l’émulateur Android fonctionne correctement.

---

## 6. État initial de l’application avant bypass

Avant d’utiliser Objection, j’ai lancé l’application **RootBeer Sample** normalement.

L’application affiche plusieurs tests liés à la détection de root :

* Root Management Apps
* Potentially Dangerous Apps
* Root Cloaking Apps
* TestKeys
* BusyBoxBinary
* SU Binary
* RW Paths
* Dangerous Props
* Root via native check
* Magisk specific checks

Avant le bypass, l’application affiche l’état :

```text
ROOTED
```

<img width="395" height="586" alt="image" src="https://github.com/user-attachments/assets/144e9aa7-ffbe-4adf-9b80-ccdd219c7689" />


Cette capture sert de preuve que l’application détecte bien le root avant l’instrumentation.

---

## 7. Lancement d’Objection sur l’application cible

J’ai ensuite lancé Objection en mode exploration sur le package de l’application RootBeer Sample.

Commande utilisée :

```powershell
objection -g com.scottyab.rootbeer.sample explore
```

Une fois dans la console Objection, l’invite suivante apparaît :

```text
com.scottyab.rootbeer.sample on (Android: 11) [usb] #
```

Cela confirme qu’Objection est correctement attaché à l’application cible.

---

## 8. Désactivation de la détection root

Dans la console Objection, j’ai exécuté la commande suivante :

```text
android root disable
```

Cette commande installe des hooks Frida permettant de modifier le comportement de l’application pendant son exécution.
<img width="667" height="240" alt="image" src="https://github.com/user-attachments/assets/b053d19e-d386-4192-a0c3-0b1c7275148f" />


Après l’exécution de la commande, Objection affiche un message indiquant l’enregistrement d’un job :

```text
(agent) Registering job ... Name: root-detection-disable
```

Cela indique que le module de désactivation de la détection root a été chargé.

---

## 9. Logs obtenus après le bypass

Après l’exécution de `android root disable`, Objection affiche plusieurs logs montrant que les méthodes de détection RootBeer ont été interceptées.

Exemples de logs observés :

```text
RootBeer->detectRootCloakingApps() check detected, marking as false.
RootBeer->detectTestKeys() check detected, marking as false.
RootBeer->checkForBinary() check detected, marking as false.
RootBeer->checkSuExists() check detected, marking as false.
RootBeer->checkForDangerousProps() check detected, marking as false.
RootBeerNative->checkForRoot() check detected, marking as 0.
```

<img width="670" height="212" alt="image" src="https://github.com/user-attachments/assets/a2f56889-23b5-4af3-8f42-d2f2cd2b94b9" />


Ces logs sont importants car ils prouvent que les méthodes responsables de la détection du root ont été modifiées pour retourner un résultat négatif.

---

## 10. Résultat après bypass

Après l’application des hooks Objection, j’ai relancé le test dans l’application RootBeer Sample.

L’application affiche maintenant :

```text
NOT ROOTED
```

<img width="415" height="572" alt="image" src="https://github.com/user-attachments/assets/52040452-0e91-4ed6-a183-b7fd366c7d15" />


Cela confirme que le bypass a fonctionné correctement.
Même si l’appareil ou l’émulateur possède des indicateurs de root, l’application ne les détecte plus grâce à l’instrumentation dynamique.

---

## 11. Explication technique

L’application RootBeer Sample utilise plusieurs méthodes pour détecter le root.
Par exemple, elle peut vérifier :

* la présence du binaire `su` ;
* la présence de BusyBox ;
* les propriétés système dangereuses ;
* les chemins système en lecture/écriture ;
* les applications de gestion root ;
* les checks natifs via une bibliothèque native.

La commande Objection :

```text
android root disable
```

installe des hooks qui interceptent ces vérifications.
Au lieu de laisser l’application obtenir le vrai résultat, Objection force certaines méthodes à retourner une valeur inoffensive.

Par exemple :

```text
checkSuExists() -> false
detectTestKeys() -> false
checkForDangerousProps() -> false
checkForRootNative() -> 0
```

Ainsi, l’application pense que l’environnement n’est pas rooté.

---

## 12. Analyse des résultats

Le bypass est validé par trois preuves principales :

1. Avant l’instrumentation, l’application affiche **ROOTED**.
2. Objection applique les hooks avec `android root disable`.
3. Après l’instrumentation, l’application affiche **NOT ROOTED**.

Les logs montrent aussi que plusieurs méthodes RootBeer ont été interceptées et forcées à retourner `false`.

Cela prouve que la détection de root côté application peut être contournée si elle repose uniquement sur des vérifications locales.

---

## 13. Captures utilisées dans le rapport

| Capture                           | Description                                         |
| --------------------------------- | --------------------------------------------------- |
| `01_objection_help.png`           | Vérification de l’installation d’Objection          |
| `02_frida_ps_apps.png`            | Liste des applications visibles avec Frida          |
| `03_rootbeer_rooted.png`          | État initial : application détectée comme rootée    |
| `04_objection_root_disable.png`   | Exécution de `android root disable`                 |
| `05_objection_rootbeer_hooks.png` | Logs des hooks RootBeer                             |
| `06_rootbeer_not_rooted.png`      | Résultat final : application affichant `NOT ROOTED` |

---

## 14. Problèmes rencontrés

Pendant ce lab, le point le plus important était de s’assurer que Frida et Objection étaient correctement connectés à l’émulateur Android.

Les vérifications utiles sont :

```powershell
adb devices
frida-ps -Uai
objection --help
```

Si Objection ne se connecte pas, il faut vérifier que :

* l’émulateur est bien détecté par ADB ;
* `frida-server` est lancé sur Android ;
* la version de Frida côté PC correspond à celle du serveur Android ;
* le package de l’application est correct.

---

## 15. Conclusion

Dans ce lab, j’ai réussi à contourner la détection de root de l’application RootBeer Sample en utilisant Objection.

L’application affichait d’abord **ROOTED**, ce qui prouve qu’elle détectait l’environnement rooté.
Après l’exécution de la commande :

```text
android root disable
```

Objection a intercepté plusieurs méthodes de détection RootBeer et les a forcées à retourner `false`.

Le résultat final est que l’application affiche **NOT ROOTED**, ce qui confirme la réussite du bypass.

Ce lab montre que les protections locales dans une application Android peuvent être contournées par instrumentation dynamique.
Pour une vraie application sensible, il est donc important de compléter la détection locale avec d’autres mécanismes comme la vérification côté serveur, l’intégrité de l’application, Play Integrity API et des contrôles anti-tampering.

---

## 16. Remarque éthique

Ce travail a été réalisé uniquement dans un environnement de test et dans un cadre pédagogique.
Les techniques présentées ne doivent pas être utilisées sur des applications ou appareils sans autorisation.
