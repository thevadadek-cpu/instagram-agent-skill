# Les skills Instagram pour Claude

Quatorze skills Claude pour faire tourner un compte Instagram. Sans inscription, sans clé d'API, rien à connecter.

Les 13 skills `ig-*` sont une version française adaptée et maintenue par
**Thévada Dek**, d'après le projet original (licence MIT) de **Jake Schincariol** ([dépôt d'origine](https://github.com/Jakeschincariol/instagram-agent-skill)).

Un skill écrit tes Reels à partir de 26 formules de hooks et note le hook avant
que tu gâches une prise. Un autre va chercher les Reels qui marchent vraiment
dans ta niche et les classe selon à quel point chacun a dépassé les résultats
habituels de son compte. Un autre écrit ta légende et te montre exactement ce
que le fil affiche avant le « ... plus ». Un autre note ton profil sur 100 et
réécrit ce qui fait perdre des points. Un autre planifie ta semaine.

Et il y a l'humaniseur, qui rend tout le reste utilisable. Il retire d'un
brouillon les tirets cadratins, le vocabulaire « robot » et les caractères
invisibles, puis note ce qui reste sur cinq critères avant que tu le voies.

**Rien n'est publié sans ton accord.** Ces skills écrivent. C'est toi qui publies.

> Les skills répondent dans la langue de ta demande : écris-leur en français.
> Les messages des outils Python (notes, tableaux) restent en anglais.

## Installation

Colle ceci dans Claude :

```
https://github.com/thevadadek-cpu/instagram-agent-skill

Installe ce skill, puis vérifie que /ig-reel fonctionne.
```

Ou fais-le toi-même, dans Claude Code :

```bash
git clone https://github.com/thevadadek-cpu/instagram-agent-skill.git
cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/
```

Ou en plugin :

```
/plugin marketplace add thevadadek-cpu/instagram-agent-skill
/plugin install instagram-agent
```

Pour un seul projet plutôt que pour tout ton ordinateur : copie les mêmes
dossiers dans le dossier `.claude/skills/` de ton projet. Pas de Claude Code ?
Colle n'importe quel `SKILL.md` en haut d'une conversation et il fonctionne comme
un mode. Tu perds les cinq outils Python, qui font l'essentiel de `/ig-reel` et
`/ig-human`, mais le reste marche.

Ensuite, passe dix minutes sur `templates/voice.md` (ta fiche « ma voix »).
Copie-le dans `~/.claude/instagram/voice.md` et remplis-le, ou envoie à Claude
trois de tes propres Reels en disant « écris mon voice.md à partir de ces
vidéos ». Tous les skills lisent ce fichier. Il compte encore plus ici
qu'ailleurs, parce que tu dois dire les mots à voix haute.

## Les quatorze skills

| commande | ce qu'elle fait |
| --- | --- |
| `/ig-reel` | Une idée devient un Reel. Trois hooks tirés de [26 formules](skills/ig-reel/hooks.json), notés, puis le script, le texte à l'écran et un minutage plan par plan. |
| `/ig-viral` | Va chercher ce qui marche dans ta niche, classe chaque Reel selon combien de fois il dépasse la médiane de son compte, nomme la formule et écrit ton fichier d'inspiration. |
| `/ig-caption` | La légende, vérifiée. Te montre les 125 caractères que le fil affiche vraiment avant le clic. |
| `/ig-carousel` | Les carrousels. La couverture qui donne envie de glisser, le texte de chaque slide et les fichiers 1080 × 1350. |
| `/ig-story` | La séquence de Stories du jour, quel sticker sert à quoi, et le parcours vers les messages privés qui commence par un geste de leur part. |
| `/ig-profile` | Note ton profil sur 100 avec une [grille en 12 points](skills/ig-profile/rubric.json), puis le réécrit en commençant par le plus urgent. |
| `/ig-plan` | La semaine. Quoi publier, sous quel format, quand, et les 10 comptes avec qui interagir. |
| `/ig-human` | L'humaniseur. Deux scripts qui tournent vraiment. Voir plus bas. |
| `/ig-comment` | Des commentaires sur les publications des autres. Neuf types, choisis selon ce qu'est vraiment la publication. Jamais « 🔥🔥🔥 ». |
| `/ig-reply` | Les commentaires sous ta propre publication. Les trie en mot-clé / prospect / fond / question / soutien / bruit, puis répond dans cet ordre. |
| `/ig-dm` | L'envoi après un mot-clé, le premier message, la proposition de collaboration et les deux relances. Deux. |
| `/ig-repurpose` | Une vidéo, un podcast ou une newsletter devient une semaine de Reels et de carrousels qui tiennent chacun seuls. |
| `/ig-audit` | Le bilan de ce que tu as déjà publié. Classe selon le dépassement de la médiane et les partages par personne touchée, pas les vues. |
| `/correcteur-de-hooks` | Note un hook sur 100, dit ce qui coince et le réécrit en 5 versions à partir d'une banque de près de 1 200 gabarits classés par performance. Affiche le résultat dans une page. [Détails](skills/correcteur-de-hooks/README.md). |

## Les cinq outils qui tournent vraiment

Aucune dépendance, pas d'accès internet, rien n'est envoyé. Ils tournent sur
ton ordinateur, sur ton texte.

### Les hooks

```bash
python3 hookscore.py hooks.txt              # rank your options
python3 beats.py script.txt --target 30     # time it before you shoot it
```

```
HOOK RANKING
==============================================================================
->  85.6 STRONG  Nobody tells you that your first 30 reels are supposed to f...
        weakest: SPECIFICITY (75)
    81.4 STRONG  I lost $18,000 because of one missing contract.
        weakest: ADDRESS (70)
    54.4 OK      Stop scrolling if you want to grow on Instagram in 2026 🔥
        weakest: STAKES (70)
        dealbreaker: Opens with "stop scrolling". Asking for attention proves
                     you have not earned it.
     9.6 WEAK    Hey guys, today I wanted to talk about content strategy
        weakest: FRONTLOAD (0)
        dealbreaker: Greeting. Nobody came to the feed to be greeted.
```

`beats.py` estime le temps nécessaire pour dire chaque phrase, les empile en
minutage et signale les quatre choses qui tuent un Reel au montage : un hook qui
dépasse trois secondes, un plan assez long pour que la personne parte, une suite
de phrases sans rien de concret, et pas de boucle vers la première phrase.

```
BEAT SHEET  ·  73 words  ·  ~26.6s at 165 wpm  ·  target 30.0s
========================================================================
  0:00.0   2.9s  HOOK    I lost $18,000 because of one missing contract.
  0:02.9  14.6s  MID     Here is the exact clause I now put in every single...
                         ^ 14.6s on one beat
  0:17.4   2.9s          Section 4. Payment on delivery, not on approval.
  0:20.4   2.9s          Approval is a feeling. Delivery is a date.
  0:23.3   3.3s  CTA     That one word change is worth $18,000 to me.
------------------------------------------------------------------------
  - Beat 2 runs past 4s. Either split the line or change what is on screen
    inside it. A static frame is where people leave.
  - Loops: the last beat repeats "$18,000" from the hook. Second watches are
    free reach.
  - 3.5s under target. Either add 9 words or shoot it short. Short is usually
    right.
```

### La légende

```bash
python3 caption.py caption.txt --keywords "client contracts,freelance pricing"
```

Instagram affiche environ 125 caractères de légende dans le fil et cache le
reste derrière un clic. Presque toutes les légendes qui échouent échouent là.
La première chose affichée est donc cette fenêtre, dans un cadre, telle qu'un
inconnu qui fait défiler la lit :

```
  WHAT THE FEED SHOWS
  +------------------------------------------------------+
  | I lost $18,000 because of one missing clause in a    |
  | contract, and the worst part is that I had read the  |
  | thing twice before I si                              |
  +-------------------------------------------- ... more +

  PASS  LENGTH            389 / 2200 characters
  WARN  FIRST LINE        133 characters, so it gets cut at 125 mid-thought
  PASS  HOOK IS CONCRETE  2 numbers or names in the visible window
  PASS  HASHTAGS          3 tags: #freelance #contracts #agencyowner
  PASS  ONE ASK           one call to action: comment a keyword
  WARN  SEARCH TERMS      1/2 present. Missing: client contracts
```

L'outil applique la limite actuelle de hashtags, qui est de **cinq par
publication**, pas trente. Instagram l'a réduite le 18 décembre 2025.

### L'humaniseur

```bash
python3 humanize.py draft.txt --report      # clean it, show every change
python3 detect.py draft.txt                  # score it, five checks
python3 detect.py before.txt after.txt       # prove the delta
```

**Ce qui est retiré automatiquement :**

- **Les caractères invisibles.** Espaces et liaisons de largeur nulle, traits
  d'union conditionnels, marques d'ordre d'octets, caractères d'étiquette
  Unicode, séparateurs invisibles, espaces insécables. Ton clavier ne les tape
  pas. Ils survivent au copier-coller et sont invisibles dans tous tes éditeurs.
- **La typographie.** Tiret cadratin en virgule, tiret demi-cadratin en trait
  d'union, guillemets courbes en droits, points de suspension en trois points.
- **Le lexique.** 154 mots et expressions toutes faites avec leur remplacement.
  La dernière partie est propre à Instagram (« stop scrolling », « follow for
  more », « l'algorithme adore »…). Le lexique est en anglais : il est dans
  [`slop.json`](skills/ig-human/slop.json) et il est fait pour être modifié,
  par exemple pour y ajouter les tics du français.

**Ce qui est signalé plutôt que corrigé :** « ce n'est pas juste X, c'est Y »,
les listes de trois, le préambule de vidéo, les listes à emojis, trois mots
criés à la suite, les murs de hashtags, les « abonne-toi » réflexes, des
phrases toutes de la même longueur. Changer la forme d'une phrase demande du
jugement : ces passages te reviennent pour être réécrits au lieu d'être abîmés
par une règle automatique.

Sur une légende écrite pour être la pire possible :

```
  BURSTINESS    ###################.....  78.4
  SPECIFICITY   #############...........  53.6    3.4 concrete markers per 100 words
  SLOP DENSITY  ........................   0.0    20 stock terms, 23.0 per 100 words
  FINGERPRINT   ################........  68.7    1 em dash
  VOICE         #################.......  70.0    9 structural tells
  ------------------------------------------------------------
  HUMAN SCORE   ########................  32.5   FLAGGED
```

Après `humanize.py`, sans avoir encore réécrit les structures signalées :

```
  HUMAN SCORE   ###################.....  79.7   PASS    (+47.2)
```

### Le fichier d'inspiration

```bash
python3 swipe.py captured.tsv --out ~/.claude/instagram/swipe.md
```

Les vues brutes ne prouvent rien. Un compte de 2 000 000 d'abonnés qui fait
400 000 vues a eu un mardi calme. Un compte de 4 000 abonnés qui fait 400 000
vues a trouvé quelque chose. `swipe.py` classe selon combien de fois un Reel
dépasse la médiane de son propre compte, nomme la formule du hook, et montre ce
qui sépare le meilleur tiers du moins bon.

```
SWIPE FILE  ·  4 reels  ·  4 accounts  ·  baseline: account median
==============================================================================
    60.0x  hook  57  #9  The Steal              @c                 180,000
           "steal this four line follow up it took me two years"
    37.5x  hook  86  #3  Nobody Tells You       @a                 412,000
           "nobody tells you that your first 30 reels are supposed to flop"
     1.3x  hook  13  -   unclassified           @b               1,200,000
           "in this video I am going to show you my morning routine"
```

## Ce que Jake a vraiment mesuré

Jake Schincariol n'a pas voulu publier un noteur de hooks sur une simple
impression : il l'a testé sur **74 vrais hooks de vidéos courtes** (les trois
premières secondes des sous-titres automatiques des 8 meilleures et des 8 moins
bonnes vidéos de cinq chaînes, de 931 à 550 000 vues). Ce sont des YouTube
Shorts et pas des Reels, car Instagram ne donne pas les vues sans se connecter
au compte de quelqu'un d'autre. C'est une vraie limite, dite ici clairement.

**Trois résultats, dont deux dérangeants :**

**1. Il repère bien les mauvais hooks.** Sur dix hooks écrits exprès mal, AUC
0,83, et neuf sur dix sont notés sous la médiane du corpus réel. Si ton hook
commence par une salutation, un préambule ou rien de concret, il te le dit.

**2. Il ne choisit pas les gagnants.** Pour distinguer les succès d'un bon
créateur de ses échecs : **AUC 0,56, alors que 0,50 c'est pile ou face.** Sur
les cinq critères, seul le critère « précis » fait vraiment la différence.

Le bon usage est donc : élimine les hooks visiblement faibles avant de tourner,
puis fie-toi à ta propre courbe de rétention. Aucun outil qui lit du texte ne
peut dire lequel de deux hooks corrects va percer : ça dépend de ton visage, de
ton montage, du son et de à qui Instagram montre la vidéo.

**3. Le classement des formules était cassé, et c'est le test qui l'a montré.**
Les règles de `hooks.json` ne reconnaissaient que 8 % des vrais hooks. Après
réécriture sur de vraies phrases parlées, 49 %. Sur le reste, l'outil
s'abstient, et c'est normal : beaucoup de vidéos courtes n'ont pas de formule de
hook du tout.

## Les limites, en toute honnêteté

**Ces skills ne publient pas sur Instagram.** Publier automatiquement demande une
application développeur Meta, une page liée, un jeton et une validation, ce
qu'un skill ne peut pas te fournir. Le reste (robots qui publient, commentent,
s'abonnent ou envoient des messages) passe par l'automatisation du navigateur ou
des outils tiers, ce qui viole les
[conditions d'utilisation d'Instagram](https://help.instagram.com/581066165581870)
et fait bloquer des comptes. Chaque skill se termine donc par un bloc prêt à
copier, et c'est toi qui publies.

Seule exception : les réponses automatiques aux mots-clés en messages privés,
qu'Instagram autorise via ses propres outils et ses partenaires agréés, et qui
ne se déclenchent qu'après un commentaire. `/ig-dm` explique où est la limite.

**`/ig-viral` lit, il n'aspire pas.** Dix comptes, une douzaine de Reels
chacun, à vitesse humaine, dans ton propre navigateur. Il ne demande jamais ton
mot de passe et ne se connecte jamais à ta place.

**Les cinq critères de détection sont des règles locales, pas des détecteurs.**
Ce ne sont pas GPTZero, Originality, Copyleaks, Winston ou Turnitin, ils ne les
appellent pas et ne peuvent pas promettre leurs verdicts. Personne ne peut
honnêtement te vendre de l'« indétectable ».

**Le nettoyage des caractères invisibles est réel et limité.** Il retire les
caractères de largeur nulle qui restent dans un texte généré. Ce n'est pas une
promesse de contourner un tatouage numérique cryptographique.

**Rien n'est inventé.** Aucun chiffre, client ou résultat inventé sous ton nom.
Si un brouillon a besoin d'un chiffre que tu n'as pas donné, il revient avec
`{{ton chiffre}}` et un signalement, à chaque fois.

**Les règles d'Instagram changent.** La limite de hashtags est passée de 30 à 5
en décembre 2025. Si quelque chose ici contredit ce que fait Instagram au moment
où tu lis, c'est Instagram qui a raison.

## Les fichiers

```
skills/ig-reel/hooks.json          26 formules de hooks : gabarit, exemple, texte écran,
                                   à quoi il sert, comment on le rate, règle de repérage
skills/ig-reel/hookscore.py        la note du hook sur cinq critères
skills/ig-reel/beats.py            du script au minutage plan par plan
skills/ig-caption/caption.py       l'aperçu de la coupure et la vérification de la légende
skills/ig-human/slop.json          le lexique : 154 termes, 18 classes invisibles, 16 tics
skills/ig-human/humanize.py        les trois passes de nettoyage
skills/ig-human/detect.py          les cinq critères de détection
skills/ig-viral/swipe.py           classement des Reels et des formules
skills/ig-profile/rubric.json      la grille de profil sur 100
templates/voice.md                 ta fiche « ma voix ». À remplir en premier.
```

## Crédits

Adaptation française et maintenance : **Thévada Dek**
([github.com/thevadadek-cpu](https://github.com/thevadadek-cpu)).

Projet original : **Jake Schincariol**, [opusjake.ai](https://opusjake.ai),
[dépôt d'origine](https://github.com/Jakeschincariol/instagram-agent-skill).
Même idée pour LinkedIn, du même auteur :
[linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill).

## Licence

MIT, voir le fichier [LICENSE](LICENSE) (Copyright (c) 2026 Jake Schincariol).
Tu peux le reprendre, le modifier et le diffuser, à condition de garder ce
fichier de licence et la mention de copyright.

Le dossier `skills/correcteur-de-hooks/` ne vient pas du projet de Jake
Schincariol : c'est un skill de Thévada Dek, adapté avec l'accord de Louise
Mourey.
