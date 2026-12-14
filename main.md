***Introduction cybersecurite – Tryhackme-**

La cybersécurité est une course constante entre les hackers à chapeau
blanc et les hackers de chapeau noir. Au fur et à mesure que les menaces
dans le monde cyber évoluent, la nécessité de services plus spécialisés
qui permettent aux entreprises de se préparer à de véritables attaques
le mieux possible.

Alors que les engagements de sécurité conventionnels comme les
évaluations de vulnérabilité et les tests de pénétration pourraient
fournir une excellente vue d’ensemble de la posture de sécurité
technique d’une entreprise, ils pourraient négliger certains autres
aspects qu’un véritable attaquant peut exploiter. En ce sens, nous
pourrions dire que les tests de pénétration conventionnels sont bons
pour montrer les vulnérabilités afin que vous puissiez prendre des
mesures proactives, mais que vous pourriez ne pas vous apprendre à
réagir à une attaque réelle en cours par un adversaire motivé.

**Évaluations de vulnérabilité**

C’est la forme la plus simple d’évaluation de la sécurité, et son
objectif principal est d’identifier autant de vulnérabilités dans le
plus grand nombre possible de systèmes du réseau. À cette fin, des
concessions peuvent être faites pour atteindre cet objectif
efficacement. Par exemple, la machine de l'attaquant peut être autorisée
sur les solutions de sécurité disponibles pour éviter d'interférer avec
le processus de découverte de vulnérabilité. Cela a du sens puisque
l’objectif est de regarder chaque hôte sur le réseau et d’évaluer sa
posture de sécurité individuellement tout en fournissant le plus
d’informations à l’entreprise sur l’endroit où concentrer ses efforts de
remédiation.

Pour résumer, un Évaluation de la vulnérabilité se concentre sur la
numérisation des hôtes pour détecter les vulnérabilités en tant
qu'entités individuelles afin que les lacunes de sécurité puissent être
**identifiées** et que des mesures de sécurité efficaces puissent être
déployées pour **protéger** le réseau de manière prioritaire. La plupart
du travail peut être effectué avec des outils automatisés et effectué
par des opérateurs sans nécessiter beaucoup de connaissances techniques.

Par exemple, si vous exécutiez une évaluation de vulnérabilité sur un
réseau, vous essayeriez normalement de scanner autant d'hôtes que
possible, mais n'essaieriez pas du tout d'exploiter les vulnérabilités:

<img src="./media/image1.png" style="width:7.1375in;height:1.9375in" />

**Tests de pénétration**

En plus de scanner chaque hôte pour détecter les vulnérabilités, nous
devons souvent comprendre comment elles affectent notre réseau dans son
ensemble. Les tests de pénétration ajoutent aux évaluations de
vulnérabilité en permettant au pentester d'explorer l'impact d'un
attaquant sur l'ensemble du réseau en faisant des étapes supplémentaires
qui incluent:

- Essayez **d'exploiter** les vulnérabilités trouvées sur chaque
  système. C'est important car parfois une vulnérabilité peut exister
  dans un système, mais les contrôles compensatoires en place empêchent
  effectivement son exploitation. Il nous permet également de tester si
  nous pouvons utiliser les vulnérabilités détectées pour compromettre
  un hôte donné.

- Effectuer des tâches **post-exploitation** sur n'importe quel hôte
  compromis, ce qui nous permet de trouver si nous pouvons en extraire
  des informations utiles ou si nous pourrions les utiliser pour pivoter
  vers d'autres hôtes qui n'étaient pas auparavant accessibles de
  l'endroit où nous nous trouvons.

Les tests de pénétration peuvent commencer par rechercher des
vulnérabilités tout comme une évaluation régulière de la vulnérabilité,
mais fournir de plus amples informations sur la façon dont un attaquant
peut enchaîner les vulnérabilités pour atteindre des objectifs
spécifiques. Bien qu’il se concentre sur **l’identification** des
vulnérabilités et l’établissement de mesures pour **protéger** le
réseau, il considère également le réseau comme un écosystème entier et
comment un attaquant pourrait tirer profit des interactions entre ses
composants.

Si nous devions effectuer un test de pénétration en utilisant le même
exemple de réseau qu'auparavant, en plus de scanner tous les hôtes du
réseau pour détecter les vulnérabilités, nous essayerions de confirmer
si elles peuvent être exploitées afin de montrer l'impact qu'un
attaquant pourrait avoir sur le réseau:

<img src="./media/image2.png" style="width:7.1375in;height:3.10347in" />

En analysant comment un attaquant pourrait se déplacer autour de notre
réseau, nous obtenons également un aperçu de base sur les éventuelles
contournements de mesure de sécurité et notre capacité **à** détecter un
acteur de menace réel dans une certaine mesure, limité parce que la
portée d'un test de pénétration est généralement étendue et les testeurs
de pénétration ne se soucient pas beaucoup d'être bruyants ou de générer
beaucoup d'alertes sur les dispositifs de sécurité, car les contraintes
de temps sur de tels projets nous obligent souvent à vérifier le réseau
en peu de temps.

 

**Menaces persistantes avancées et pourquoi le test régulier ne suffit
pas**

Bien que les engagements de sécurité conventionnels que nous avons
mentionnés couvrent la découverte de la plupart des vulnérabilités
techniques, il existe des limites à de tels processus et la mesure dans
laquelle ils peuvent préparer efficacement une entreprise contre un
véritable attaquant. Ces limitations comprennent:

<img src="./media/image3.png" style="width:7.1375in;height:2.10833in" />

En conséquence, certains aspects des tests de pénétration peuvent
différer considérablement d'une attaque réelle, comme:

- **Les tests de pénétration sont bruyants:** Habituellement, les
  pentesters ne feront pas beaucoup d'efforts pour essayer de passer
  inaperçus. Contrairement aux vrais attaquants, ils ne se soucient pas
  d'être faciles à détecter, car ils ont été contractés pour trouver
  autant de vulnérabilités qu'ils peuvent dans le plus d'hôtes possible.

- **Les vecteurs d'attaque non techniques peuvent être négligés:**
  Attaques basées sur Ingénierie sociale ou les intrusions physiques ne
  sont généralement pas incluses dans ce qui est testé.

- **Relaxation des mécanismes de sécurité:** Tout en effectuant un test
  **de** pénétration régulier, certains mécanismes **de** sécurité
  peuvent être temporairement désactivés ou détendus pour l'équipe de
  pentesting en faveur de l'efficacité. Bien que cela puisse sembler
  contre-intuitif, il est essentiel de se rappeler que les pentesters
  ont un temps limité pour vérifier le réseau. Par conséquent, on
  souhaite généralement ne pas perdre leur temps à chercher des moyens
  exotiques de contourner IDS/IPS, WAF, tromperie d'intrusion ou autres
  mesures de sécurité, mais plutôt se concentrer sur l'examen de
  l'infrastructure technologique essentielle pour les vulnérabilités.

D'autre part, les vrais attaquants ne suivront pas un code éthique et
sont pour la plupart sans restriction dans leurs actions. De nos jours,
les acteurs les plus importants de la menace sont connus sous le nom
**de Advanced Persistent Threats (APT**), qui sont des groupes
d'agresseurs hautement qualifiés, généralement parrainés par des nations
ou des groupes criminels organisés. Ils ciblent principalement les
infrastructures essentielles, les organisations financières et les
institutions gouvernementales. Ils sont qualifiés de persistants car les
opérations de ces groupes peuvent rester indétectables sur des réseaux
compromis pendant de longues périodes.

Si une entreprise est concernée par un APT, serait-elle prête à réagir
efficacement? Pourraient-ils détecter les méthodes utilisées pour
obtenir et maintenir l'accès sur leurs réseaux si l'attaquant est là
depuis plusieurs mois? Et si l'accès initial était obtenu parce que John
à la comptabilité a ouvert une pièce jointe suspecte? Et si un exploit
zero-day était impliqué ? Les tests de pénétration précédents nous
préparent-ils à cela?

Pour fournir une approche plus réaliste de la sécurité, des engagements
d'équipe rouge sont nés.

**Engagement de Red Team**

Pour suivre les menaces émergentes, les engagements de l'équipe rouge
ont été conçus pour passer des tests de pénétration réguliers à un
processus qui nous permet de voir clairement les capacités de notre
équipe défensive à **détecter** et à **répondre** à un acteur de la
menace réelle. Ils ne remplacent pas les tests de pénétration
traditionnels, mais les complètent en se concentrant sur la détection et
la réponse plutôt que sur la prévention.

L'équipe rouge est un terme emprunté à l'armée. Dans les exercices
militaires, un groupe prendrait le rôle d'une équipe rouge pour simuler
des techniques d'attaque pour tester les capacités de réaction d'une
équipe de défense, généralement connue sous le nom de **équipe bleue**,
contre les stratégies adverses connues. Traduits dans le monde de la
cybersécurité, les engagements d'équipe rouge consistent à imiter les
**tactiques, techniques et procédures (TTP)** d'un acteur de menace réel
**afin** que nous puissions mesurer la façon dont notre équipe bleue y
répond et, en fin de compte, améliorer tous les contrôles de sécurité en
place.

Chaque engagement de l'équipe rouge commencera par définir des objectifs
clairs, souvent référencés comme **des joyaux** de **la couronne** ou
des **drapeaux**, allant de la compromission d'un hôte critique donné au
vol de certaines informations sensibles de la cible. Habituellement,
l'équipe bleue ne sera pas informée de tels exercices pour éviter
d'introduire des biais dans son analyse. L'équipe rouge fera tout ce
qu'elle peut pour atteindre les objectifs tout en restant indétectable
et en évitant tous les mécanismes de sécurité existants comme les
pare-feu, antivirus, , et d'autres. Remarquez comment sur un engagement
d'équipe rouge, tous les hôtes sur un réseau ne seront pas vérifiés pour
les vulnérabilités. Un véritable attaquant n'aurait besoin que d'un seul
chemin vers son objectif et n'est pas intéressé à effectuer des scans
bruyants que l'équipe bleue pourrait détecter.

En prenant le même réseau qu'auparavant, sur un engagement d'équipe
rouge où l'objectif est de compromettre le serveur intranet, nous
prévoyons un moyen d'atteindre notre objectif tout en interagissant le
moins possible avec d'autres hôtes. Pendant ce temps, la capacité de
l'équipe bleue à détecter et à répondre en conséquence à l'attaque peut
être évaluée:

<img src="./media/image4.png" style="width:7.1375in;height:4.34444in" />

Il est important de noter que l'objectif final de tels exercices ne
devrait jamais être pour l'équipe rouge de "battre" l'équipe bleue, mais
plutôt de simuler suffisamment de TTP pour que l'équipe bleue apprenne à
réagir à une menace réelle en cours de manière adéquate. Si nécessaire,
ils pourraient modifier ou ajouter des contrôles de sécurité qui aident
à améliorer leurs capacités de détection.

**\**

**Engagement d'équipe rouge**

Les engagements de l'équipe rouge améliorent également les tests de
pénétration réguliers en considérant plusieurs surfaces d'attaque:

- **Infrastructure technique:** Comme dans un test de pénétration
  régulier, une équipe rouge tentera de découvrir les vulnérabilités
  techniques, avec un accent beaucoup plus élevé sur la furtivité et
  l'évasion.

- **Ingénierie sociale:** Cibler les gens à travers phishing campagnes,
  appels téléphoniques ou médias sociaux pour les inciter à révéler des
  informations qui devraient être privées.

- **Intrusion physique:** Utilisation de techniques telles que le
  slickpicking, le clonage RFID, l'exploitation des faiblesses dans les
  dispositifs de contrôle d'accès électronique pour accéder à des zones
  restreintes d'installations.

Selon les ressources disponibles, l'exercice de l'équipe rouge peut être
exécuté de plusieurs manières:

- **Engagement complet:** Simulez le flux de travail complet d'un
  attaquant, du compromis initial jusqu'à ce que les objectifs finaux
  soient atteints.

- **Assumed Breach:** Commencez par supposer que l'attaquant a déjà pris
  le contrôle de certains actifs, et essayez d'atteindre les objectifs à
  partir de là. Par exemple, l'équipe rouge pourrait avoir accès aux
  informations d'identification de certains utilisateurs ou même à un
  poste de travail dans le réseau interne.

- **Exercice sur table:** Une simulation sur la table où les scénarios
  sont discutés entre les équipes rouges et bleues pour évaluer comment
  elles réagiraient théoriquement à certaines menaces. Idéal pour les
  situations où faire des simulations en direct peut être compliqué.

- Il y a plusieurs facteurs et personnes impliquées dans un engagement
  d'équipe rouge. Chacun aura son état d’esprit et sa méthodologie pour
  s’approcher du personnel d’engagement; cependant, chaque engagement
  peut être divisé en trois équipes ou cellules. Vous trouverez
  ci-dessous un bref tableau illustrant chacune des équipes et une brève
  explication de leurs responsabilités.

| **Équipe** | **Définition** |
|----|----|
| Cellule Rouge | Une cellule rouge est la composante qui constitue la partie offensive d'un engagement d'équipe rouge qui simule les réponses stratégiques et tactiques d'une cible donnée. |
| Cellule bleue | La cellule bleue est le côté opposé du rouge. Il comprend tous les composants qui défendent un réseau cible. La cellule bleue est généralement composée de équipe bleue membres, défenseurs, personnel interne et gestion d'une organisation. |
| Cellule blanche | Sert d'arbitre entre les activités de globules rouges et les réponses des cellules bleues lors d'un engagement. Contrôle l'environnement/réseau d'engagement. Surveille l'adhésion à la ROE. Coordonner les activités nécessaires pour atteindre les objectifs d’engagement. Corréle les activités de globules rouges avec des actions défensives. S’assure que l’engagement est effectué sans parti pris de part et d’autre. |

- Les définitions proviennent de
  [<u>redteam.guide</u>](https://redteam.guide/docs/definitions).

- Ces équipes ou cellules peuvent être décomposées plus loin dans une
  hiérarchie d’engagement.

- <img src="./media/image5.png"
  style="width:6.51894in;height:2.63472in" />

- Puisqu'il s'agit d'une salle axée sur l'équipe rouge, nous nous
  concentrerons sur les responsabilités de la cellule rouge. Vous
  trouverez ci-dessous un tableau décrivant les rôles et les
  responsabilités des membres de l’équipe rouge.

| **Rôle** | **But** |
|----|----|
| Chef d'équipe rouge | Planifie et organise des engagements à un niveau élevé – délégués, responsables adjoints et missions d’engagement des opérateurs. |
| Chef adjoint de l'équipe rouge | Aide l'équipe à superviser les opérations d'engagement et les opérateurs. Peut également aider à rédiger des plans de mission et de la documentation si nécessaire. |
| Opérateur d'équipe rouge | Exécute les missions déléguées par les chefs d'équipe. Interpréter et analyser les plans d’engagement à partir des chefs d’équipe. |

- Comme pour la plupart des fonctions d’équipe rouge, chaque équipe et
  chaque entreprise auront sa propre structure et ses propres rôles pour
  chaque membre de l’équipe. Le tableau ci-dessus n'agit qu'à titre
  d'exemple des responsabilités typiques de chaque rôle.

**Structure de l’engagement**

Une fonction centrale de l'équipe rouge est l'émulation adverse. Bien
qu'il ne soit pas obligatoire, il est couramment utilisé pour évaluer ce
qu'un véritable adversaire ferait dans un environnement en utilisant
leurs outils et leurs méthodologies. L’équipe rouge peut utiliser
diverses chaînes de cybertuer pour résumer et évaluer les étapes et les
procédures d’un engagement.

L’équipe bleue couramment, les cyber-tueries sont des chaînes pour
cartographier les comportements et briser un mouvement adverse. L'équipe
rouge peut adapter cette idée pour cartographier les TTP adverses (**T**
actics, **T** echniques **et P** procédures) aux composants d'un
engagement.

De nombreux organismes de réglementation et de normalisation ont libéré
leur chaîne de Kill Chain . Chaque chaîne de destruction suit à peu près
la même structure, certains allant plus en profondeur ou définissant des
objectifs différemment. Vous trouverez ci-dessous une petite liste de
chaînes de Kill Chain standard.

- [<u>Chaîne de Lockheed Martin Cyber
  Kill</u>](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)

- [<u>Chaîne de meurtres unifiée</u>](https://unifiedkillchain.com/)

- [<u>Chaîne de cyber-tuerie de
  Varonis</u>](https://www.varonis.com/blog/cyber-kill-chain/)

- [<u>Cycle d'attaque Active
  Directory</u>](https://github.com/infosecn1nja/AD-Attack-Defense)

- [<u>MITRE Cadre ATT&CK</u>](https://attack.mitre.org/)

nous allons généralement référencer la "Lockheed Martin Cyber Kill
Chain". C'est une chaîne de destruction plus standardisée que d'autres
et est très couramment utilisée parmi les équipes rouges et bleues.

La chaîne Lockheed Martin kill se concentre sur un périmètre ou une
brèche externe. Contrairement à d'autres chaînes de destruction, il ne
fournit pas une rupture en profondeur du mouvement interne. Vous pouvez
considérer cette chaîne de destruction comme un résumé de tous les
comportements et opérations présents.

<img src="./media/image6.png" style="width:7.1375in;height:3.48194in" />

Les composants de la chaîne de destruction sont décomposés dans le
tableau ci-dessous.

<table>
<colgroup>
<col style="width: 19%" />
<col style="width: 46%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>Technique</strong></p></th>
<th style="text-align: center;"><p><strong>But</strong></p></th>
<th style="text-align: center;"><p><strong>Exemples</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Reconnaissance</p></td>
<td><p>Obtenir des informations sur la cible</p></td>
<td><p>Récolter des courriels, OSINT</p></td>
</tr>
<tr>
<td><p>L'armement</p>
<p><strong>Weaponization</strong></p></td>
<td><p>Combinez l'objectif avec un exploit. Il en résulte généralement
une charge utile livrable.</p></td>
<td><p>Exploit avec porte dérobée, document de bureau
malveillant</p></td>
</tr>
<tr>
<td><p>Livraison</p></td>
<td><p>Comment la fonction militarisée sera-t-elle livrée à la
cible</p></td>
<td><p>Email, web, USB</p></td>
</tr>
<tr>
<td><p>Exploitation</p></td>
<td><p>Exploitez le système de la cible pour exécuter le code</p></td>
<td><p>MS17-010, Zero-Logon, etc.</p></td>
</tr>
<tr>
<td><p>Installation</p></td>
<td><p>Installer un malware ou un autre outillage</p></td>
<td><p>Mimikatz, Rubeus, etc.</p></td>
</tr>
<tr>
<td><p>Commande et contrôle</p></td>
<td><p>Contrôler l'actif compromis à partir d'un contrôleur central
distant</p></td>
<td><p>Empire, Cobalt Strike, etc.</p></td>
</tr>
<tr>
<td><p>Actions sur les objectifs</p></td>
<td><p>Tous les objectifs de fin: ransomware, exfiltration de données,
etc.</p></td>
<td><p>Conti, LockBit2.0, etc.</p></td>
</tr>
</tbody>
</table>
