---
code: M04-S2
partie: I
module: M04
titre: Instructions et connaissances du projet
type: autonomie
outil: Claude Chat (Projets)
appareil: smartphone
duree: {seance: 45, devoir: 30}
prerequis: [M02-S1, M03-S1, M03-S2, M04-S1]
echafaudage: 1
acces_defaut: programme
jalon: J2
livrable: Projet configuré pour le client pilote
competences:
  - code: M04-S2-C1
    jalon: J2-C1
    savoir_faire: Vous rédigez une fiche client avec les seules informations confirmées par votre client pilote et vous la déposez dans les connaissances du projet.
    preuve: Votre livrable contient la capture des connaissances du projet avec la fiche client.
    reussi_si: La fiche tient sur une page, chaque prix et chaque contact a sa source, et elle ne contient aucune donnée rouge.
  - code: M04-S2-C2
    jalon: J2-C1
    savoir_faire: Vous écrivez les instructions du projet avec le rôle, le ton, le format et les interdits.
    preuve: Votre livrable contient le texte des instructions du projet.
    reussi_si: Les instructions ont quatre parties, dont la règle « aucune information absente de la fiche client ».
  - code: M04-S2-C3
    jalon: J2-C1
    savoir_faire: Vous testez le projet avec une question à laquelle seule la fiche client peut répondre.
    preuve: Votre livrable contient la capture de la question et de la réponse de Claude.
    reussi_si: La réponse donne l'information juste de la fiche, sans que vous l'ayez recollée, et Claude dit « je ne sais pas » pour une information absente.
glossaire: [Instructions du projet, Connaissances du projet, Fiche client]
index: [Projet Claude, Instructions du projet, Connaissances du projet, Fiche client, Données rouges, Vérification]
videos: {tutoriel: false, vitrine: false, shorts: 0, signature: false}
verifie: "2026-12-20"
version: "1.0"
captures: null
status: relecture
---

# M04-S2 · Instructions et connaissances du projet

## Ce que vous saurez faire

| Vous savez… | Vous le prouvez… | C'est réussi si… |
|---|---|---|
| Vous rédigez une fiche client avec les seules informations confirmées par votre client pilote et vous la déposez dans les connaissances du projet. | Votre livrable contient la capture des connaissances du projet avec la fiche client. | La fiche tient sur une page, chaque prix et chaque contact a sa source, et elle ne contient aucune donnée rouge. |
| Vous écrivez les instructions du projet avec le rôle, le ton, le format et les interdits. | Votre livrable contient le texte des instructions du projet. | Les instructions ont quatre parties, dont la règle « aucune information absente de la fiche client ». |
| Vous testez le projet avec une question à laquelle seule la fiche client peut répondre. | Votre livrable contient la capture de la question et de la réponse de Claude. | La réponse donne l'information juste de la fiche, sans que vous l'ayez recollée, et Claude dit « je ne sais pas » pour une information absente. |

Ces trois compétences comptent pour le jalon **J2 · Praticien productif** (J2-C1 : organiser le travail d'un client dans un projet Claude).

## Pourquoi c'est utile

Un projet Claude vide oublie tout. Un projet bien configuré connaît votre client : son offre, ses prix confirmés, ses contacts, ses règles. Chaque flyer, chaque page, chaque message part alors des bonnes informations, sans que vous les recolliez.

C'est aussi votre meilleure protection : quand la fiche client est dans le projet, vous pouvez demander à Claude de ne rien inventer en dehors d'elle.

Durée : 45 minutes, seul, plus 30 minutes de test. Appareil : téléphone ou tablette.

## Avant de commencer

- [ ] Vous avez un **projet Claude** pour votre client pilote. Pas encore ? Dans Claude, ouvrez **Projets**, puis **Nouveau projet**, et nommez-le « Assistant de [client pilote] » (fiche-outil 09).
- [ ] Vous avez sous la main les **informations confirmées** de votre client : offre, prix qu'il vous a donnés, contacts, horaires, adresse ou quartier.
- [ ] Votre **charte des données** est prête (fiche-outil 08) : vous savez ce qui est rouge.

## Ce que vous réutilisez

| Geste déjà appris | Séance | Où il sert aujourd'hui |
|---|---|---|
| La fiche contexte avec le blocage (fiche-outil 03) | M02-S1 | Base de la fiche client |
| Vérifier une information à la source (fiche-outil 06) | M03-S1 | Chaque prix et contact a sa source |
| Les feux des données (fiche-outil 08) | M03-S2 | Aucune donnée rouge dans le projet |
| Le projet Claude du client (fiche-outil 09) | M04-S1 | Le projet que vous configurez aujourd'hui |

## Je vous montre

Un pressing de quartier a un projet « Assistant du pressing ». Sa fiche client tient en une page :

::: prompt
FICHE CLIENT · Pressing du quartier (version du [jour], confirmée par le gérant)
Offre : lavage, repassage, retouches simples, livraison à domicile dans le quartier.
Prix confirmés : chemise, pantalon, costume (prix donnés par le gérant, liste du [jour]).
Contact : numéro WhatsApp du pressing. Horaires : du lundi au samedi.
Public : familles, employés de bureau.
Règles : pas de photo de client, pas de promesse de délai sous 24 heures.
Blocage : les clients ne savent pas que le pressing livre.
:::

Et ses instructions :

::: prompt
Rôle : tu es l'assistant de communication du pressing.
Ton : chaleureux, simple, professionnel. Phrases courtes.
Format : réponses courtes ; pour un visuel, une seule idée et une seule action.
Interdits : n'utilise aucune information absente de la fiche client. Si une information manque, réponds « je ne sais pas, à demander au gérant ».
:::

## Vous faites avec appui

**Étape 1 : écrire la fiche client.** Dans une note de votre téléphone, recopiez le modèle ci-dessus et remplissez-le avec les informations de votre client. À côté de chaque prix ou contact, notez la source : « donné par … le … ».

**Étape 2 : contrôler les feux.** Relisez la fiche avec votre charte : aucun nom d'élève, de patient, aucun salaire, aucune pièce d'identité. Ce qui est rouge sort de la fiche.

**Étape 3 : déposer la fiche.** Ouvrez le projet, **Connaissances du projet** (en anglais : *Project knowledge*), **+**, puis ajoutez la fiche en texte ou en fichier.

![Étape 3 : la fiche client dans les connaissances du projet](captures/etape-3.png)

**Étape 4 : écrire les instructions.** Dans le projet, ouvrez **Instructions** et collez vos quatre parties : rôle, ton, format, interdits. Gardez la règle « aucune information absente de la fiche client ».

**Étape 5 : tester.** Ouvrez une conversation dans le projet. Posez deux questions :

1. Une question dont la réponse est dans la fiche (par exemple : « Quels sont les horaires ? »).
2. Une question dont la réponse n'y est pas (par exemple : « Combien coûte un tapis ? »).

Claude doit répondre juste à la première et dire « je ne sais pas » à la seconde. Faites une capture des deux.

Vérifiez votre projet :

- [ ] La fiche client tient sur une page
- [ ] Chaque prix et chaque contact a sa source
- [ ] Aucune donnée rouge dans le projet
- [ ] Les instructions ont rôle, ton, format, interdits
- [ ] Le test donne une réponse juste et un « je ne sais pas »

::: coup-de-pouce
1. **Indice.** Claude invente encore ? Vérifiez que la règle « aucune information absente de la fiche client » est bien dans les instructions, et que vous testez **dans** le projet.
2. **Solution partielle.** Demandez dans le projet : « Pose-moi une question à la fois pour remplir la fiche client de [client] : offre, prix confirmés, contacts, horaires, public, règles, blocage. N'invente rien. »
3. **Solution complète.** Reprenez la fiche et les instructions du pressing (Je vous montre) et changez seulement le nom, l'offre, les prix confirmés, les contacts et les règles.
:::

## Vous faites seul

Dans le projet configuré, demandez un premier produit pour votre client (un message de bienvenue, une réponse type, un flyer). Contrôlez que chaque information vient de la fiche.

Piste Défi : ajoutez à la fiche un tableau des questions les plus fréquentes de vos clients et testez trois de ces questions.

## Cas fil rouge

Rodrigue, gérant d'un pressing au quartier Bastos, colle chaque fois ses prix dans la conversation et Claude se trompe une fois sur deux. Il écrit une fiche client d'une page, chaque prix avec « donné par Rodrigue, liste affichée au comptoir ». Il la dépose dans le projet et ajoute la règle « aucune information absente de la fiche ». Test : « Combien coûte un tapis ? » Claude répond : « Je ne sais pas, à demander au gérant. » Rodrigue ajoute le prix du tapis à la fiche, et le problème ne revient plus.

## Erreurs fréquentes

- **Tester en dehors du projet.** Une conversation hors du projet ne voit ni la fiche ni les instructions.
- **Mettre des données rouges dans le projet.** Noms d'élèves, dossiers de patients, salaires restent dans la structure.
- **Oublier la source.** Un prix sans source est un prix à vérifier.
- **Ne pas mettre à jour.** Un prix change ? Corrigez la fiche, sinon chaque produit reprend l'ancien.

## Vérifiez vos acquis

Cochez seulement ce que vous venez de faire vous-même, sans aide.

- [ ] Votre fiche client est dans les connaissances du projet, avec ses sources, sans donnée rouge. Sinon : étapes 1 à 3.
- [ ] Vos instructions ont quatre parties, dont la règle « aucune information absente ». Sinon : étape 4.
- [ ] Votre test montre une réponse juste et un « je ne sais pas ». Sinon : étape 5.
- [ ] Quiz S06-2 : au moins 3 bonnes réponses sur 4.

## Votre livrable

Un document nommé **S06-2_Prenom**, dans votre portfolio. Chaque élément prouve une compétence :

1. **Fiche client :** la capture des connaissances du projet avec la fiche client.
2. **Instructions :** le texte des quatre parties.
3. **Test :** les captures des deux questions et des deux réponses.

Et dans votre **Dossier client pilote**, la page 7 complétée.

### Comment votre livrable est évalué

| Niveau | Ce que montre votre livrable |
|---|---|
| 1 · Découverte | Le projet existe, mais la fiche, les instructions ou le test manquent. |
| 2 · Application guidée | Fiche avec sources, instructions en quatre parties, test réussi. |
| 3 · Autonomie | Niveau 2, et un premier produit du client est fait dans le projet, sans information inventée. |
| 4 · Transfert | Niveau 3, et la fiche contient les questions fréquentes, testées avec succès. |

## Kit NotebookLM

Ajoutez cette fiche à votre notebook « Parcours Claude Pro ». Les sources et consignes de la semaine se trouvent dans le dossier « 03 · Réviser avec NotebookLM ».

## Mots-clés

Projet Claude · Instructions du projet · Connaissances du projet · Fiche client · Données rouges · Vérification

---

Une formation OKOHO Consulting GmbH · Formateur : Dr. Bertrand Toumi
Claude est une marque d'Anthropic. Le Parcours Claude Pro est une formation indépendante proposée par OKOHO Consulting GmbH, sans partenariat avec Anthropic. Reproduction et diffusion interdites sans autorisation écrite d'OKOHO Consulting GmbH.
Version 1.0 · Fonctions vérifiées le 20.12.2026 (support.claude.com) · Captures d'écran réalisées le — · © 2026 OKOHO Consulting GmbH
