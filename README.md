SmartGuide : Système intelligent d’autoguidage pour personnes malvoyantes

Le projet SmartGuide un système intelligent embarqué capable d’assister en temps réel les personnes malvoyantes lors de leurs déplacements, en détectant les obstacles et en fournissant des instructions vocales adaptées.
Son est prototype basé sur la vision par ordinateur, intégrant un modèle de détection d’objets MobileNetV2 SSD FPN, déployé sur un Raspberry Pi et connecté à une caméra. Les objets détectés sont analysés afin d’estimer leur distance et de prioriser les obstacles critiques. Les informations sont ensuite converties en instructions audio grâce à un module de synthèse vocale (gTTS).
Ce projet m’a permis de mettre en œuvre l’ensemble du cycle de développement d’un système d’IA :
• préparation et traitement des données d’entraînement,
• utilisation et déploiement d’un modèle de deep learning pré-entraîné,
• évaluation des performances du modèle (jusqu’à 98,75 % de précision sur le jeu de test),
• intégration du modèle dans un système embarqué fonctionnel.

Ce travail m’a permis de développer des compétences concrètes en vision par ordinateur, deep learning, Python, déploiement de modèles et conception de systèmes intelligents appliqués à un cas réel à fort impact social.

Lien vers le mémoire complet :
https://github.com/honorinedjima/memoire_SmartGuide
Lien vers le code source :
https://github.com/honorinedjima/SmartGuide
