# 📱 Madili Market - Application de Marché Hyperlocal (P2P)

**Rôle :** Développeur Full-Stack (Créateur unique)
**Statut actuel :** Publié et disponible en production 
🔗 [Télécharger Madili Market sur le Google Play Store](https://play.google.com/store/apps/details?id=com.madilimarket.app)

## 🎯 À propos du projet
Madili Market est une plateforme mobile de commerce pair-à-pair conçue pour connecter les utilisateurs au sein de leur communauté locale. L'application intègre des modèles de monétisation avancés et des fonctionnalités de géolocalisation pour faciliter les échanges de proximité et la diffusion d'annonces ciblées.

## 🛠️ Stack Technique
*   **Frontend Mobile :** React Native, React
*   **Backend & Serveur :** Node.js
*   **Base de données & Authentification :** Firebase
*   **Fonctionnalités clés :** Géolocalisation, gestion des profils utilisateurs, système de messagerie/annonces.

## 🚀 Défis Techniques Relevés

### 📍 Implémentation du système de filtrage hyperlocal
*   **Le contexte :** Dans une plateforme d'échanges pair-à-pair, la pertinence de l'expérience utilisateur repose sur la proximité. Il est crucial que les acheteurs voient en priorité les articles disponibles dans leur voisinage immédiat.
*   **La solution (React Native / Firebase) :** Intégration optimisée de l'API de géolocalisation pour capturer les coordonnées de manière fluide. Structuration des collections Firebase pour permettre des requêtes spatiales complexes et calculer instantanément le rayon de distance entre l'acheteur et le vendeur. Le flux d'annonces s'actualise dynamiquement et sans latence.

## 🌍 Scalabilité et Stratégie de Lancement (Proof of Concept)
*   **Application en production :** L'application est officiellement lancée et disponible publiquement en téléchargement. L'acquisition d'utilisateurs et le déploiement initial sont actuellement concentrés sur le marché du **Burundi**. Pour visualiser le flux dynamique de produits en temps réel, les recruteurs et utilisateurs situés en Europe peuvent définir leur zone de recherche sur le Burundi afin d'y découvrir une communauté active.
*   **Architecture évolutive :** Le backend (Node.js) a été structuré dès le premier jour pour supporter une croissance internationale. Le système de filtrage hyperlocal est agnostique et l'application est techniquement prête à être déployée et utilisée partout en Europe et dans le monde.
