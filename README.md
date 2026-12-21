# Sofiane Kotni

**Diagnostiqueur immobilier et créateur de [DUBSAR](https://dubsar.ai/fr/), une brique logicielle de gouvernance des agents IA.**

Un agent prépare un e-mail. Je le valide. Le lendemain, un collègue reprend le dossier. Comment peut-il retrouver le destinataire, le texte que j’ai approuvé et la réponse du service d’envoi ?

Cette question m’est venue en travaillant avec plusieurs agents IA. Je développe DUBSAR pour qu’une équipe puisse reprendre une mission et vérifier une action sans avoir à relire toute la conversation.

## Deux parcours testés sur machine virtuelle

- **GitHub.** À partir d’une note, l’agent prépare un ticket. Une personne en valide le contenu et un service distinct le crée. Le reçu permet de retrouver le ticket.
- **Gmail.** Une personne valide le destinataire, l’objet et le texte du message. Un tiers peut ensuite consulter le reçu et télécharger une preuve signée. L’API Gmail confirme qu’elle a accepté la demande. Pour savoir si le message est arrivé dans la boîte du destinataire, il faut une autre preuve.

J’ai également testé le refus et l’expiration d’une demande. Dans les deux cas, aucun e-mail n’a été envoyé.

DUBSAR est en développement. Je travaille sur la **continuité cryptographique**. L’objectif est de garder un lien vérifiable entre le contenu approuvé, la requête exécutée et le résultat que le service externe permet de constater.

## Exemples et documentation

- [Deux skills appliqués à une copropriété](https://github.com/kotnisofiane-bit/kotnisofiane-bit/tree/main/agent-skills) — dans ce cas fictif, un syndic risque de relancer un prestataire qui a déjà transmis son rapport. Les exemples montrent ce qu’il faut vérifier avant l’envoi.
- [Architecture et état du projet](https://github.com/kotnisofiane-bit/DUBSAR) — les rôles de l’agent, du logiciel et du responsable humain.
- [Contrats et exemples de validation](https://github.com/kotnisofiane-bit/dubsar-contracts-reference) — comment lier une autorisation à un contenu précis.

## In English

I work in property diagnostics and build DUBSAR, an independent software project for AI agent governance. My GitHub and Gmail tests explore how someone outside the original conversation can check what was approved and what the external service confirmed. [Project overview](https://dubsar.ai/en/)

[Parcours](https://dubsar.ai/fr/sofiane-kotni/) · [LinkedIn](https://www.linkedin.com/in/sofiane-kotni/) · [Malt](https://www.malt.fr/profile/sofianekotni) · [Contact](mailto:kotni.sofiane@dubsar.ai)

**Publication** — [Digital Trust](https://dubsar.ai/fr/digital-trust/) · [Page auteur Amazon](https://www.amazon.fr/stores/Sofiane-KOTNI/author/B0H6NBHZTC)
