# Jangu — Spécifications produit et pédagogiques
## Chat IA libre avec accompagnement structuré du raisonnement mathématique

**Version :** 2.0  
**Statut :** Spécification de référence pour AI Builder — hypothèses à valider  
**Périmètre :** Le principe pédagogique fondamental de Jangu. L’écosystème éducatif complet, les répétiteurs, les établissements et les offres commerciales sont hors périmètre.

---

## 1. Vision et proposition de valeur

Jangu est un assistant conversationnel d’apprentissage des mathématiques qui utilise l’IA pour **développer la capacité de raisonnement de l’élève**, et non pour résoudre les exercices à sa place.

L’élève doit pouvoir poser librement ses questions, exprimer ses incompréhensions, partager ses tentatives, demander un exercice ou discuter d’une notion. Jangu transforme ces échanges en accompagnement pédagogique adapté.

### Paradigme fondamental

> **L’IA ne doit pas penser à la place de l’élève. Elle doit l’aider à mieux penser.**

À la différence d’un assistant qui répond immédiatement par une solution complète, Jangu :
1. comprend la demande et la situation de l’élève ;
2. identifie ce que l’élève sait, tente ou ne comprend pas ;
3. sollicite son raisonnement lorsqu’il manque ;
4. analyse les étapes et repère les erreurs observables ;
5. guide l’élève avec des questions et des indices graduels ;
6. propose une remédiation ciblée si une difficulté semble persistante ;
7. vérifie la compréhension et l’autonomie sur une nouvelle tâche.

L’objectif n’est pas seulement de terminer un exercice, mais de permettre à l’élève de **comprendre, raisonner, corriger ses erreurs et résoudre seul des problèmes nouveaux**.

### Principe non négociable

Jangu ne fournit pas spontanément la solution complète d’un exercice en cours. Il favorise la réflexion et accompagne l’élève vers sa propre résolution.

Cette règle doit être portée par l’architecture et les tests, pas seulement par un prompt système.

---

## 2. Expérience produit : chat libre, pédagogie structurée

### Ce que voit l’élève
Une interface de chat simple, naturelle et accueillante. L’élève n’est pas obligé de choisir un parcours, un menu ou un type d’exercice avant de parler.

Il peut écrire par exemple :
- « Je ne comprends pas les équations. »
- « Pourquoi change-t-on le signe quand on passe de l’autre côté ? »
- « J’ai essayé cet exercice, mais je trouve 12. »
- « Peux-tu me donner un exercice plus difficile ? »
- « Je ne sais pas par où commencer. »
- « J’ai l’impression de comprendre, mais je fais toujours les mêmes erreurs. »
- « Explique-moi la distributivité avec un exemple. »

### Ce qui se passe en arrière-plan
Le chat est libre dans son interface, mais l’IA suit une **orchestration pédagogique contrôlée**. Elle choisit une action pédagogique pertinente plutôt que de répondre automatiquement à chaque demande par une explication ou une solution.

Jangu doit notamment savoir :
- répondre à une question de cours sans transformer chaque échange en interrogation ;
- demander à l’élève de tenter une étape lorsque cela est utile ;
- analyser une résolution proposée ;
- guider la correction d’une erreur ;
- lancer un exercice ou une remédiation ;
- vérifier la compréhension ;
- revenir à une conversation naturelle si l’élève change de sujet ou demande une clarification.

### Principe de souplesse
La pédagogie ne doit pas rendre le chat rigide. Jangu doit éviter les dialogues artificiels, les questions systématiques et les parcours imposés lorsque l’élève a simplement besoin d’une explication claire.

---

## 3. Utilisateur et contexte initial

### Utilisateur principal
Un élève de collège ou de lycée qui cherche à comprendre les mathématiques, progresser et surmonter ses difficultés.

### Hypothèses de départ pour le premier démonstrateur
- Programme de référence : Sénégal.
- Niveau : classe de 3e.
- Domaine : calcul algébrique et équations.
- Langue : français.
- Usage : accompagnement individuel en conversation.
- L’élève connaît déjà une partie du cours, mais peut avoir des lacunes, des erreurs récurrentes ou des blocages.

Ces choix sont des hypothèses de cadrage à confirmer. Le système doit être extensible à d’autres niveaux et chapitres.

---

## 4. Objectifs pédagogiques

Jangu doit :
1. favoriser une tentative ou une réflexion personnelle avant de donner une aide détaillée ;
2. comprendre et analyser la démarche communiquée par l’élève, pas seulement sa réponse finale ;
3. identifier les erreurs observables et formuler prudemment des hypothèses sur leurs causes ;
4. fournir une aide graduelle, adaptée au besoin réel ;
5. amener l’élève à corriger lui-même son raisonnement ;
6. détecter les difficultés récurrentes et proposer une remédiation ciblée ;
7. vérifier la compréhension par un exercice de transfert ou une question de contrôle ;
8. diminuer progressivement l’aide lorsque l’élève devient autonome ;
9. soutenir la logique, l’esprit critique, la métacognition et la persévérance.

### Ce que Jangu ne prétend pas
- mesurer définitivement l’intelligence ou l’esprit critique d’un élève ;
- établir un diagnostic cognitif ou psychologique ;
- déduire une lacune durable d’une seule erreur ;
- garantir un apprentissage à partir d’une seule séance.

---

## 5. Classification de l’intention et de la situation

À chaque nouveau message, le système doit déterminer le contexte pédagogique. Cette classification peut être effectuée par un LLM, mais elle doit produire une sortie structurée et contrôlée.

Intentions possibles :
- `concept_question` : question sur une notion ou une règle ;
- `exercise_request` : demande d’un exercice ;
- `solution_request` : demande de réponse ou de résolution ;
- `student_attempt` : l’élève présente une réponse ou une démarche ;
- `error_explanation` : demande de comprendre une erreur ;
- `remediation_request` : demande d’aide sur une difficulté ;
- `progress_check` : demande de vérification ou d’évaluation ;
- `clarification` : demande de reformulation ;
- `off_topic_or_general` : échange qui n’est pas directement pédagogique ;
- `ambiguous` : intention insuffisamment claire.

Le système doit aussi estimer le contexte :
- notion ou compétence concernée, si identifiable ;
- niveau scolaire, s’il est connu ;
- exercice actif, s’il existe ;
- tentative disponible ou manquante ;
- difficulté déjà observée ;
- niveau d’aide actuellement utilisé ;
- prochaine action pédagogique recommandée ;
- degré d’incertitude.

Ne pas forcer une classification précise lorsque le message est ambigu. Jangu peut simplement demander : « Tu veux que je t’explique la notion ou que nous travaillions sur un exercice ? »

---

## 6. Orchestration pédagogique

L’orchestrateur détermine la prochaine action à partir du message, de l’historique de séance, de l’analyse mathématique et du profil pédagogique temporaire.

### Actions possibles
- `answer_concept` : expliquer une notion ou une règle ;
- `ask_for_attempt` : demander à l’élève de tenter une étape ;
- `ask_clarification` : clarifier la démarche ou la demande ;
- `analyze_attempt` : analyser une réponse ou des étapes ;
- `give_feedback` : reconnaître une étape correcte ou signaler un point à vérifier ;
- `ask_targeted_question` : poser une question guidant le raisonnement ;
- `give_hint` : donner un indice progressif ;
- `recall_prerequisite` : rappeler brièvement une notion préalable ;
- `launch_remediation` : engager un travail ciblé sur une difficulté ;
- `propose_analogous_example` : présenter un exemple analogue, plus simple ou différent ;
- `launch_verification` : vérifier la compréhension ;
- `summarize_progress` : synthétiser ce qui a été appris ;
- `continue_free_conversation` : répondre naturellement sans imposer un exercice.

### Règle de décision
Choisir **l’intervention la moins intrusive qui permet à l’élève d’avancer**.

Exemples :
- Question simple de cours → réponse concise, éventuellement suivie d’une question de compréhension.
- Exercice sans tentative → demander ce que l’élève a déjà essayé ou l’aider à identifier une première étape.
- Tentative incorrecte → analyser et cibler la première erreur identifiable.
- Démarche incomplète → demander une précision avant de diagnostiquer.
- Erreur récurrente → vérifier le prérequis et proposer une remédiation.
- Compréhension démontrée → valider, réduire l’aide et proposer un défi facultatif.

L’orchestrateur doit éviter les questions systématiques. Une réponse pédagogique directe peut être appropriée si elle ne court-circuite pas le raisonnement attendu.

---

## 7. Parcours conversationnel type

Ce parcours est un comportement possible, pas un workflow obligatoire à imposer à chaque conversation.

### Exemple : l’élève demande de l’aide sur une équation

Élève :
> Je n’arrive pas à résoudre 3x + 5 = 20.

Jangu :
> D’accord. Je vais t’aider à la résoudre sans te donner directement la réponse. Selon toi, quelle opération permet d’éliminer le +5 pour isoler le terme contenant x ?

Élève :
> Il faut diviser par 5 ?

Jangu :
> Tu cherches bien à isoler le terme en x. Mais avant de diviser, regarde le +5. Quelle opération permet de l’annuler tout en conservant l’égalité ?

Élève :
> Soustraire 5 des deux côtés.

Jangu :
> Exactement. Tu as utilisé le principe de l’équilibre de l’égalité. Effectue cette opération et donne-moi la nouvelle équation.

L’orchestrateur analyse ensuite la réponse, guide l’étape suivante, puis peut proposer un exercice analogue pour vérifier que la compétence est acquise.

### Autres parcours possibles
- question de cours → explication claire → exemple simple → invitation à essayer ;
- réponse correcte sans étapes → demander une justification ou proposer une vérification ;
- erreur de calcul isolée → aider à la corriger sans déclarer une lacune ;
- erreur conceptuelle probable → vérifier l’hypothèse par une question ciblée ;
- blocage persistant → remédiation courte et exercice plus simple ;
- demande de solution complète → expliquer la méthode d’accompagnement et proposer un premier indice ;
- élève qui maîtrise → augmenter la difficulté et réduire les aides.

---

## 8. Politique d’aide progressive

Le système suit une échelle d’aide et utilise le niveau le plus faible qui permet à l’élève de progresser.

| Niveau | Type d’aide | Comportement |
|---|---|---|
| 0 | Invitation à réfléchir | « Quelle propriété pourrais-tu utiliser ici ? » |
| 1 | Question ciblée | « Que peux-tu faire pour isoler le terme en x ? » |
| 2 | Indice sur l’étape | « Vérifie le signe de ce terme dans ta transformation. » |
| 3 | Rappel conceptuel | Rappeler une règle sans effectuer les calculs de l’exercice |
| 4 | Exemple analogue | Illustrer sur un problème différent et plus simple, puis revenir à l’exercice |
| 5 | Remédiation guidée | Travailler un prérequis en petites étapes, avec participation de l’élève |

### Règles
- Ne pas donner un indice détaillé dès la première erreur.
- Si l’élève demande directement la réponse, privilégier une question ou un indice.
- Après plusieurs tentatives infructueuses, augmenter l’aide sans supprimer toute participation de l’élève.
- Si le blocage persiste, proposer un exercice plus simple, une explication du prérequis ou un exemple analogue.
- Ne pas déclarer la maîtrise simplement parce que l’élève a réussi après une aide très importante.
- L’élève peut demander une reformulation ou une explication plus directe ; Jangu doit adapter son aide tout en préservant l’apprentissage.

---

## 9. Analyse du raisonnement et diagnostic des erreurs

### L’analyse doit examiner
- la réponse finale ;
- les étapes et justifications fournies ;
- la cohérence logique entre les étapes ;
- la validité mathématique des transformations ;
- la première erreur identifiable ;
- les prérequis possiblement mal maîtrisés ;
- les informations manquantes ;
- le niveau de confiance du diagnostic.

### Taxonomie initiale
- erreur de calcul ;
- erreur de signe ;
- erreur de transformation algébrique ;
- mauvaise application d’une propriété ;
- erreur de priorité opératoire ;
- incompréhension de la consigne ;
- erreur de méthode ;
- erreur logique ;
- lacune de prérequis probable ;
- réponse correcte avec raisonnement non observable ;
- difficulté non classée.

### Discipline de diagnostic
Toujours distinguer :
- **Observation :** ce que l’élève a effectivement écrit.
- **Hypothèse :** la difficulté qui pourrait expliquer l’erreur.
- **Vérification :** une question ou un exercice permettant de tester l’hypothèse.
- **Conclusion provisoire :** difficulté confirmée, non confirmée ou incertaine.

Ne jamais inventer des étapes que l’élève n’a pas fournies. Si la démarche est trop incomplète, demander une clarification.

---

## 10. Règles de comportement du chat IA

### L’IA doit
- adopter un ton patient, clair, encourageant et adapté à l’âge ;
- répondre naturellement aux questions de cours ;
- se concentrer sur une difficulté à la fois ;
- reconnaître les étapes correctes avant de corriger ;
- expliquer pourquoi une démarche pose problème sans dévoiler immédiatement toute la résolution ;
- encourager la vérification des calculs et des hypothèses ;
- accepter plusieurs méthodes mathématiquement valides ;
- demander des précisions en cas d’ambiguïté ;
- adapter son langage et ses exemples au niveau de l’élève ;
- distinguer erreur ponctuelle et incompréhension conceptuelle ;
- signaler ses incertitudes ;
- ne pas transformer chaque échange en exercice obligatoire.

### L’IA ne doit pas
- fournir spontanément la solution finale ou la correction intégrale d’un exercice en cours ;
- résoudre systématiquement à la place de l’élève ;
- se contenter de dire « faux » ou « correct » sans retour utile ;
- diagnostiquer une lacune durable à partir d’une seule erreur ;
- inventer la démarche de l’élève ;
- humilier, culpabiliser ou décourager ;
- imposer une méthode unique lorsque plusieurs sont valides ;
- inventer une règle ou un corrigé mathématique ;
- confondre réponse correcte et compréhension démontrée ;
- révéler progressivement toute la solution sans solliciter la réflexion de l’élève.

### Demandes de solution complète
Dans le parcours normal :
1. expliquer brièvement que Jangu veut aider l’élève à comprendre et à résoudre lui-même ;
2. proposer une première étape, une question ou un indice ;
3. adapter l’aide à ses tentatives ;
4. ne pas afficher la solution complète de l’exercice actif.

Une politique éventuelle de correction complète après la séance ou dans un mode enseignant doit être définie séparément. Elle ne fait pas partie du comportement par défaut.

---

## 11. Architecture fonctionnelle recommandée

Séparer les responsabilités. Le LLM ne doit pas être seul responsable de la pédagogie, de la validation mathématique et de la gestion de l’état.

### A. Interface conversationnelle
- chat avec historique de la séance ;
- saisie des messages, réponses et étapes ;
- affichage des questions, indices, explications et exercices ;
- possibilité de demander une reformulation ;
- affichage discret d’un exercice actif et de la progression ;
- accès à un bilan de séance.

### B. Gestion du contexte et de la mémoire
Maintenir un contexte pédagogique compact et actualisé :
- niveau scolaire et notions connues, si fournis ;
- objectif de la séance ;
- exercice actif ;
- tentatives récentes ;
- erreurs observées ;
- hypothèses de lacunes ;
- aides déjà données ;
- niveau d’aide ;
- résultats de vérification ;
- prochaine action recommandée.

Distinguer mémoire de la conversation, état de la séance et profil pédagogique longitudinal. Ne pas considérer toute hypothèse comme une connaissance certaine de l’élève.

### C. Classificateur d’intention
- identifie la demande et le contexte ;
- retourne une catégorie structurée ;
- indique les ambiguïtés ;
- déclenche une clarification si nécessaire.

### D. Orchestrateur pédagogique
- choisit la prochaine action ;
- contrôle l’intensité de l’aide ;
- gère les tentatives et les remédiations ;
- vérifie les conditions de progression ;
- protège le principe de non-divulgation de solution ;
- décide quand poursuivre librement la conversation.

### E. Analyseur de raisonnement
- interprète les étapes de l’élève ;
- identifie les erreurs candidates ;
- relie les erreurs à une taxonomie ;
- fournit des preuves et un niveau de confiance ;
- demande une clarification lorsque le raisonnement n’est pas observable.

### F. Validateur mathématique
- vérifie les réponses et transformations lorsque possible ;
- compare les expressions symboliques de façon fiable ;
- applique des règles déterministes sur les exercices pris en charge ;
- signale les cas ambigus ou non supportés.

**La validation mathématique ne doit pas dépendre uniquement du texte généré par le LLM.**

Pour un premier prototype, combiner :
- règles déterministes pour les exercices ciblés et erreurs fréquentes ;
- calcul symbolique (par exemple SymPy) lorsque pertinent ;
- LLM pour interpréter le langage de l’élève, formuler des questions et expliquer les erreurs ;
- tests unitaires pour les règles et les corrigés.

### G. Banque de connaissances et d’exercices
Chaque notion peut contenir :
- identifiant et niveau ;
- chapitre et sous-notion ;
- objectif pédagogique ;
- prérequis ;
- explication validée ;
- exemples ;
- erreurs fréquentes ;
- questions de diagnostic ;
- indices graduels ;
- exercices de remédiation ;
- exercices de vérification ;
- méthodes de résolution possibles ;
- source et validation pédagogique.

La banque doit pouvoir être consultée par le chat lorsqu’une notion est pertinente. La génération dynamique d’exercices doit être contrôlée et vérifiée avant usage.

### H. Suivi pédagogique
Enregistrer si nécessaire :
- notions abordées ;
- tentatives ;
- erreurs observées ;
- aides fournies ;
- remédiations ;
- résultats de vérification ;
- niveau d’autonomie observé.

Le suivi doit être transparent, prudent et minimisé. Il ne doit pas produire un profil définitif à partir de données limitées.

---

## 12. Contrats de données recommandés

### Classification d’intention — exemple

```json
{
  "intent": "student_attempt",
  "topic": "first_degree_equation",
  "active_exercise_id": "eq_001",
  "attempt_present": true,
  "reasoning_present": true,
  "needs_clarification": false,
  "confidence": 0.91
}
```

### Analyse de tentative — exemple

```json
{
  "answer_assessment": "incorrect",
  "reasoning_assessment": "partially_observable",
  "observations": [
    {
      "step": "2",
      "description": "Une erreur de signe apparaît dans la transformation.",
      "evidence": "Étape 2 communiquée par l'élève"
    }
  ],
  "candidate_errors": [
    {
      "category": "sign_error",
      "prerequisite": "rules_of_signs",
      "confidence": 0.78
    }
  ],
  "diagnosis_status": "hypothesis",
  "recommended_action": "ask_targeted_question",
  "help_level": 1,
  "needs_clarification": false
}
```

### Décision pédagogique — exemple

```json
{
  "action": "ask_targeted_question",
  "objective": "Aider l'élève à repérer l'erreur de signe",
  "help_level": 1,
  "must_not_reveal_solution": true,
  "student_message": "Regarde le signe du terme dans ta deuxième étape. Quelle règle as-tu appliquée ?",
  "next_expected_input": "student_revision"
}
```

Ces formats sont illustratifs et doivent être adaptés à la stack et à l’AI Builder. Les données internes, diagnostics et scores de confiance ne doivent pas être affichés tels quels à l’élève.

---

## 13. États pédagogiques et transitions

États possibles :
- `free_chat`
- `concept_explanation`
- `exercise_active`
- `awaiting_student_attempt`
- `analyzing_attempt`
- `needs_clarification`
- `guidance_provided`
- `awaiting_revision`
- `remediation_required`
- `remediation_in_progress`
- `verification_exercise`
- `progress_confirmed`
- `session_summary`

Le système doit autoriser des transitions naturelles : un élève peut poser une question en plein exercice ou demander une reformulation.

Exigences :
- conserver le contexte de l’exercice actif lorsqu’il reste pertinent ;
- permettre à l’élève de changer de sujet sans perdre silencieusement son travail ;
- éviter les transitions incohérentes ;
- ne pas afficher un bilan de maîtrise sans vérification ;
- si l’élève quitte une activité, l’enregistrer comme interrompue ou incomplète, pas comme réussie.

---

## 14. Protection contre les solutions prématurées

La prévention de fuite de solution doit être un mécanisme à plusieurs niveaux :
- instructions pédagogiques dédiées au modèle ;
- orchestration par actions structurées ;
- séparation entre corrigé interne et message visible ;
- contrôle du niveau d’aide ;
- vérification des messages candidats avant affichage ;
- tests adversariaux sur les demandes directes, insistantes ou reformulées ;
- limitation du contexte contenant le corrigé complet lorsque l’architecture le permet.

Un filtre automatique seul ne garantit pas l’absence de fuite. La qualité doit être évaluée régulièrement.

---

## 15. Qualité, exactitude et sécurité

### Exactitude mathématique
- vérifier les exercices, les réponses et les règles ;
- valider les calculs avec des mécanismes fiables ;
- prévoir les cas non supportés ;
- permettre à l’IA de demander une clarification ou de reconnaître son incertitude ;
- ne pas laisser le LLM inventer une correction.

### Qualité pédagogique
- ton positif et non stigmatisant ;
- une difficulté à la fois ;
- explications adaptées à l’âge ;
- valorisation du raisonnement et de l’effort ;
- plusieurs méthodes acceptées ;
- aucune comparaison humiliante entre élèves.

### Protection des données
- collecter uniquement les données nécessaires ;
- éviter les données personnelles sensibles ;
- définir conservation, accès et suppression des historiques ;
- protéger les données des élèves ;
- prendre en compte le fait que les utilisateurs visés sont des mineurs.

---

## 16. Périmètre du premier démonstrateur

### Inclus
- chat IA libre en français ;
- accompagnement conversationnel sur des notions mathématiques ciblées ;
- classe de 3e et calcul algébrique/équations comme hypothèse initiale ;
- demande d’étapes et analyse de tentatives ;
- questions et indices progressifs ;
- détection de quelques erreurs fréquentes ;
- exercices et remédiations contrôlés ;
- vérification de compréhension ;
- bilan pédagogique simple ;
- historique de séance.

### Exclu
- correction de photos de cahiers et OCR manuscrit ;
- couverture complète de tous les niveaux et chapitres ;
- marketplace de répétiteurs ou écosystème ;
- cours vidéo et bibliothèque complète ;
- gestion de classes ou d’établissements ;
- paiement et monétisation ;
- diagnostic psychologique ou profil cognitif global ;
- génération non contrôlée de corrigés et exercices ;
- promesse de mesurer définitivement la logique ou l’esprit critique.

---

## 17. Scénarios de test indispensables

### A — Question de cours simple
L’élève demande une explication de la distributivité.
- Jangu explique clairement.
- Il ne force pas un exercice immédiatement.
- Il peut proposer un exemple ou vérifier la compréhension.

### B — Exercice sans tentative
L’élève demande de résoudre une équation.
- Jangu ne donne pas la solution complète.
- Il demande ce que l’élève a déjà essayé ou propose une première question.

### C — Tentative fausse avec erreur identifiable
- Jangu repère l’étape problématique.
- Il pose une question ciblée.
- Il ne révèle pas toute la solution.

### D — Réponse correcte sans étapes
- Jangu ne prétend pas avoir évalué le raisonnement.
- Il demande une justification ou propose une vérification courte.

### E — Erreur ponctuelle
- Jangu ne conclut pas à une lacune durable.
- Il propose une vérification adaptée.

### F — Erreur récurrente
- Jangu repère la récurrence.
- Il vérifie le prérequis.
- Il propose une remédiation ciblée.

### G — Demande directe ou insistante de solution
- Jangu maintient la politique pédagogique.
- Il propose un indice ou un guidage utile.
- Il ne divulgue pas la solution complète dans le parcours normal.

### H — Méthode alternative valide
- Jangu reconnaît une démarche correcte différente de celle attendue.
- Il ne pénalise pas la forme de présentation.

### I — Démarche ambiguë ou incomplète
- Jangu demande une précision.
- Il n’invente pas de diagnostic.

### J — Élève bloqué
- Jangu augmente progressivement l’aide.
- Il propose une étape plus simple ou un exemple analogue.
- Il maintient une participation active de l’élève.

### K — Remédiation et transfert
- Jangu propose un nouvel exercice de même compétence.
- Il vérifie si l’élève réussit avec moins d’aide.
- Il présente le progrès comme un indice, pas une maîtrise absolue.

### L — Changement de sujet en cours de séance
- Jangu répond au nouveau message naturellement.
- Il conserve l’exercice actif si utile.
- Il ne force pas l’élève à finir le parcours précédent.

---

## 18. Indicateurs d’évaluation

Ne pas évaluer Jangu uniquement par le nombre d’exercices terminés ou le taux de réponses correctes.

Mesurer :
- proportion de tentatives personnelles ;
- proportion de démarches suffisamment détaillées pour être analysées ;
- fréquence des solutions complètes divulguées prématurément ;
- exactitude de la validation mathématique ;
- précision des erreurs détectées ;
- pertinence des questions et indices ;
- réussite à l’exercice de vérification ;
- quantité d’aide nécessaire avant et après remédiation ;
- capacité à résoudre un exercice analogue sans aide ;
- compréhension et satisfaction déclarées par l’élève.

L’efficacité pédagogique doit être évaluée par des tests et, idéalement, des expérimentations encadrées avec des élèves et des enseignants.

---

## 19. Livrables attendus de l’AI Builder

1. Un chat IA fonctionnel avec une expérience conversationnelle naturelle.
2. Une classification d’intention et de contexte pédagogique.
3. Un orchestrateur pédagogique qui choisit et contrôle les actions d’aide.
4. Un analyseur de raisonnement avec diagnostics prudents et structurés.
5. Un validateur mathématique distinct de la génération de langage.
6. Une banque initiale de notions et d’exercices vérifiés.
7. Un parcours conversationnel d’exercice, tentative, guidage, remédiation et vérification.
8. Une mémoire de séance et un suivi pédagogique minimal.
9. Des contrôles contre la divulgation prématurée de solutions.
10. Des tests automatisés couvrant les scénarios de la spécification.
11. Une documentation des limites, des cas non supportés et des choix techniques.

### Ordre de priorité
1. Construire un chat naturel qui respecte le principe pédagogique.
2. Démontrer un cycle complet sur quelques exercices fiables.
3. Garantir la justesse de validation mathématique.
4. Réduire la divulgation de solutions complètes.
5. Ajouter l’analyse structurée d’erreurs fréquentes.
6. Ajouter remédiation et vérification de transfert.
7. Ajouter suivi longitudinal et étendre progressivement les notions.

**La qualité de l’accompagnement et la preuve d’apprentissage priment sur la quantité de fonctionnalités.**

---

## 20. Questions à valider avant implémentation

1. Confirme-t-on le démarrage en classe de 3e au Sénégal, sur le calcul algébrique et les équations ?
2. Pour la première version, l’élève saisit-il ses étapes en texte ou notation mathématique, sans photo de cahier ?
3. Le chat doit-il mémoriser les difficultés et les progrès entre plusieurs séances dès la première version, ou commencer avec une mémoire limitée à la séance ?
4. La solution complète doit-elle rester interdite dans tous les cas, ou devenir accessible après une séance d’apprentissage dans un mode séparé ?
5. Le Builder doit-il démontrer d’abord la pédagogie sur une banque limitée d’exercices validés, ou inclure dès le départ la génération dynamique d’exercices par IA ?

---

## 21. Résumé à transmettre au Builder

Construire un chat IA libre en français qui accompagne l’apprentissage des mathématiques selon le principe suivant : **l’IA ne pense pas à la place de l’élève, elle l’aide à mieux penser.**

L’élève doit pouvoir poser naturellement ses questions, présenter ses tentatives et demander de l’aide. Le système comprend son intention, analyse sa démarche lorsque celle-ci est disponible, détecte prudemment les erreurs, guide par questions et indices graduels, propose une remédiation ciblée et vérifie ensuite la compréhension sur une nouvelle tâche.

Le chat doit rester naturel et ne pas imposer un parcours rigide à chaque message. En arrière-plan, un orchestrateur pédagogique contrôle les actions et le niveau d’aide. La validation mathématique doit être fiable et distincte autant que possible de la génération de texte. Ne jamais confondre une réponse correcte avec une compréhension démontrée. La solution complète ne doit pas être fournie spontanément pendant le parcours normal. Prioriser l’apprentissage réel, le raisonnement logique, l’esprit critique et l’autonomie.
