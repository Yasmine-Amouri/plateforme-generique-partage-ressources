# Plateforme générique de partage de ressources

Projet de conception logicielle d’une plateforme réutilisable pour le partage et la réservation de ressources : vélos, trottinettes, salles ou matériel. Le rapport couvre l’étude des besoins, l’analyse, la conception détaillée et l’architecture.

## Idée générale

La plateforme distingue trois parties :

- **Un noyau commun**, indépendant des domaines, qui porte les mécanismes partagés comme les ressources, les réservations, les règles et la facturation.
- **Une configuration**, propre à chaque organisation, qui définit notamment les types de ressources, leurs états et leurs règles.
- **Des points d’extension**, qui permettent d’intégrer des services ou comportements spécifiques — par exemple un prestataire de paiement ou un canal de notification — sans modifier le noyau.

La conception est étudiée pour la mobilité urbaine partagée et la réservation de salles universitaires. Le modèle est pensé pour accueillir d’autres domaines par configuration ou extension.

## Démarche et conception

Le rapport part des besoins et des cas d’utilisation, puis sépare les éléments communs, configurables et extensibles. Il présente le modèle du domaine, le métamodèle de configuration, les séquences système et détaillées, ainsi que les architectures en composants et en déploiement.

La conception détaillée s’appuie sur les principes **SOLID** et justifie les design patterns retenus : **Factory Method**, **Facade**, **Composite**, **Adapter**, **Observer**, **Strategy**, **Chain of Responsibility** et **State**. Ils structurent notamment la création des ressources, l’évaluation des règles, les validations de réservation, les changements d’état et l’intégration de services externes.

## Structure du dépôt

- `Rapport_Final.pdf` : rapport complet et justifications de conception.
- `diagrammes_cas_utilisation/` : cas d’utilisation.
- `diagrammes_classes/` : modèle et conception détaillée des classes.
- `diagramme_paquetages/` : découpage entre noyau commun, configuration et extensions.
- `diagrammes_sequence/` : séquences système et collaborations détaillées.
- `diagrammes_composants/` : organisation des composants.
- `diagramme_deploiement/` : nœuds et artefacts de déploiement.

Les diagrammes sont réalisés en PlantUML (`.puml`).
