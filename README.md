LAB 6 — Analyse statique d’un APK avec MobSF dans la VM Mobexler

1. Informations générales

Sujet : Analyse statique d’une application Android avec MobSF
Application analysée : app-release.apk
Analyste : maroua chemrari
Hash SHA-256 : fac61745dc9903786fb9ede62a962b399f7348f0bb6f099b332667591033b9c
Outil utilisé : MobSF (Mobile Security Framework) v4.0

2. Résumé exécutif

L’analyse statique de `app-release.apk` révèle un niveau de risque global allant de moyen à élevé.
Même si l’application est correctement signée en version v2, plusieurs constats relevés par MobSF suffisent à justifier des préoccupations.

En particulier, l’application demande des permissions sensibles liées au stockage. Dans les faits, cela peut lui permettre d’accéder à des ressources stockées sur l’appareil de l’utilisateur, ce qui augmente la surface d’exposition des données.

Par ailleurs, la présence d’un Receiver exporté signifie qu’un composant de l’application peut être déclenché par d’autres applications installées sur l’appareil. Si cet élément n’est pas suffisamment restreint, ces déclenchements peuvent ne pas être maîtrisés conformément aux attentes de sécurité.

3. Top 3 des vulnérabilités identifiées

Vulnérabilité 1 : Permissions excessives
Sévérité : Élevée

Preuve :
Les captures 3 et 4 montrent les permissions suivantes, classées comme dangereuses :

- READ_EXTERNAL_STORAGE
- WRITE_EXTERNAL_STORAGE
- READ_MEDIA_IMAGES

Description :
Ces permissions donnent à l’application la capacité de lire, modifier et accéder à des contenus présents sur l’appareil.
Si la gestion de fichiers, de médias ou de contenus de galerie n’est pas l’objectif principal de l’application, alors cette demande de privilèges apparaît trop large et ne suit pas le principe du moindre privilège.
Le résultat est une augmentation du risque d’exposition des données personnelles et/ou d’utilisation non conforme de ces données.

<img width="1403" height="364" alt="image" src="https://github.com/user-attachments/assets/6fc85152-e00a-4d1c-b474-dd98003d5b65" />

Vulnérabilité 2 : Composant exporté sans protection
Sévérité : Moyenne

Preuve :
La première capture indique la présence d’1 Exported Receiver.

Description :
Un Broadcast Receiver exporté peut être sollicité par d’autres applications installées sur le téléphone.
En l’absence de mécanismes de limitation (restrictions d’accès, contrôles renforcés côté réception, validation stricte des entrées), ce composant peut être influencé et déclencher des comportements non prévus.
Cela peut se traduire par l’envoi d’intentions malveillantes, le déclenchement d’actions internes inattendues ou une perturbation du fonctionnement normal.
Le risque principal concerne donc une communication inter-processus non autorisée.

<img width="1413" height="128" alt="image" src="https://github.com/user-attachments/assets/a84ce00e-4a3a-4f2b-afbd-7a9e3c785958" />

Vulnérabilité 3 : Utilisation d’API de cryptographie et de réseau
Sévérité : Moyenne (à confirmer)

Preuve :
La dernière capture montre l’utilisation de fonctionnalités liées à la cryptographie ainsi qu’aux sockets TCP.

Description :
<img width="1653" height="951" alt="image" src="https://github.com/user-attachments/assets/8dca2cb8-1a28-4ab1-b10b-847788b368b5" />

Le fait d’utiliser des mécanismes cryptographiques et des communications réseau ne constitue pas, à lui seul, une vulnérabilité.
Toutefois, ces fonctions doivent être correctement paramétrées et sécurisées.
Si l’application ne dispose pas d’une configuration réseau adaptée, par exemple `network_security_config.xml`, les échanges peuvent manquer de garanties de protection.
Dans ce contexte, l’application peut devenir plus exposée aux attaques de type Man-In-The-Middle (MITM), surtout lorsque les connexions réseau ne sont pas strictement sécurisées.


