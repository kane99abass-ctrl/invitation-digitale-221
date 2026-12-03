# Démo · Invitation Digitale

Site de démonstration pour présenter l'offre aux futurs clients et illustrer les vidéos.
Couple **fictif** : Ousmane Sow & Khadija Diallo, samedi 15 mai 2027, Dakar (mosquée de la Divinité à Ouakam, puis salle aux Almadies).

Tout se règle dans le bloc `CONFIG`, en bas de `public/index.html`.

## Ce qui est propre à la démo
- Badge « Démo · Invitation Digitale » en haut, section **Créer la mienne** en bas.
- Formulaire de présence : affiche « merci » mais **n'enregistre rien** (`rsvpEndpoint` vide).
- Liste des invités : code **0000**, avec des invités fictifs.
- Cadeau et contact : numéro factice `+221 70 000 00 00`, avec l'avertissement « n'envoyez pas d'argent ».

## À compléter
1. **Photo du couple** : `public/photo-maries.jpg` (photo libre de droits ou générée par IA, jamais un vrai couple sans son accord).
2. **WhatsApp de l'entreprise** : `demo.whatsapp` (ex. `"221770000000"`). Le bouton « Je veux mon invitation » apparaît alors, avec un message déjà rempli.

## Mise en ligne
Même méthode que le site Ba & Ly : nouveau dépôt GitHub privé `invitation-digitale-demo`, puis Netlify > Add new project > Import from GitHub. Pensez à désactiver la protection d'accès (Visitor access) dans Netlify.
