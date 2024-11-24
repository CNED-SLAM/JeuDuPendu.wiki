Ce guide est aussi présenté en vidéo (sous Visual Studio Entreprise 2019 mais les différences sont minimes) :<br>
<a href="https://youtu.be/xBmwCrtqazU?si=HEKWmCWc0oSt5kbC"> https://youtu.be/xBmwCrtqazU?si=HEKWmCWc0oSt5kbC </a>


<h1>1. Créer un projet de type application de bureau</h1>
Lancez Visual Studio.<br>
Dans la fenêtre de démarrage, cliquez sur "Créer un projet".<br>
Dans la fenêtre "Créer un projet", partie droite, au niveau des combos de recherche, sélectionnez "C#", "Toutes les plateformes" et "Bureau".<br>
Dans la liste qui apparait, cliquez sur : "Application Windows Forms (.NET Framework)". Il est possible que ce soit le second choix proposé. Attention, prenez bien celui qui se termine par "(.NET Framework)" car cela permet de créer un projet. Celui qui se nomme juste "Application Windows Forms" permet juste de créer un modèle (c'est à chaque fois marqué en dessous).<br>
Cliquez sur "Suivant".<br>
Dans la fenêtre "Configurer votre nouveau projet", donnez un nom au projet (par exemple "TestAppliBureau"), choisissez l'emplacement (dans votre dossier où vous stockez vos projets Visual Studio), laissez la sélection du Framework par défaut (normalement le 4.8) et cliquez sur "Créer".


<h1>2. Découvrir les objets graphiques</h1>
A partir de là, le projet s'ouvre et vous obtenez au centre une représentation graphique d'une fenêtre, correspondant à un fichier C# un peu particulier car il permet de créer ce genre de fenêtre avec la possibilité d'y ajouter des objets graphiques. Ce n'est donc plus une application de type "console".<br>
<br>
Remarquez les différentes parties :<br>
— Au centre : la zone de visualisation de l'interface.<br>
— A gauche : la liste des objets graphiques qui peuvent être utilisés pour construire l'interface. Si vous ne la voyez pas, affichez-la avec menu "Affichage > boite à outils". De plus, il est plus pratique qu'elle soit en permanence visible : pour cela, cliquez sur l'icône sous forme de punaise, à droite de la croix, dans la zone d'entête du titre "Boite à outils".<br>
— A droite en haut : l'explorateur de solutions que vous connaissez déjà.<br>
— A droite en bas : la liste des propriétés de l'objet graphique sélectionné (actuellement, c'est la fenêtre complète qui est sélectionnée). Si vous ne la voyez pas, affichez-la avec le menu "Affichage > Fenêtre de propriétés".

<h2>2A. Catégories d'objets</h2>
A gauche, les objets graphiques sont regroupés par catégories qui peuvent s'ouvrir et se fermer avec la petite flèche triangulaire.<br>
Voici une visualisation de la quasi majorité des catégories fermées, et leur rôle :<br>
— Tous les Windows Forms : tous les objets graphiques.<br>
— Contrôles communs : objets graphiques simples, directement "contrôlables" (bouton, zone de texte…).<br>
— Conteneurs : objets graphiques pouvant contenir d'autres objets graphiques.<br>
— Menus et barres d'outils : objets graphiques regroupant des commandes (sous forme de menus ou barres d'outils).<br>
— Données : objets d'accès à des données (par exemples une base de données).<br>
— Composants : objets permettant des opérations spécifiques (par exemple Timer qui permet de déclencher du code à intervalle régulier).<br>
— Impression : objets graphiques liés à l'impression (par exemple une boite de dialogue pour choisir une imprimante).<br>
— Boites de dialogue : objets graphiques permettant la sélection ou l'enregistrement de fichiers, la création d'une couleur, le choix d'une police d'écriture.

<h2>2B. Sélection et positionnement d'un objet</h2>
Il existe plusieurs méthodes pour mettre un objet graphique dans la fenêtre :<br>
— Double cliquer sur l'objet graphique (il aura une taille par défaut et sa position sera le coin haut gauche, ou décalé si un objet est déjà présent).<br>
— Sélectionner l'objet graphique et le faire glisser dans la fenêtre pour choisir sa position (en revanche il aura la taille par défaut).<br>
— Cliquer une fois sur l'objet puis cliquer à l'endroit voulu dans la fenêtre, en gardant le clic enfoncé, et "ouvrir" l'objet directement le dimensionner.<br>
<br>
Une fois l'objet posé, il est possible de le déplacer simplement en le sélectionnant et en le déplaçant avec la souris ou les flèches.<br>
De même, il est possible de changer sa taille en sélectionnant l'objet puis en cliquant sur un des 8 petits carrés blancs qui l'entourent et en faisant glisser le carré.

<h2>2C. Accès aux propriétés et événements</h2>
Chaque objet graphique possède des propriétés et des événements.<br>
Il suffit de sélectionner l'objet pour voir, en bas à droite, la liste des propriétés.<br>
4 petits icônes permettent de changer le tri (les 2 de gauche pour un tri alphabétique ou par catégorie) et de basculer entre "propriétés" et "événements" (les 2 icônes suivants).

<h3>Propriétés</h3>
Les propriétés décrivent l'objet graphique.<br>
Elles concernent son apparence, son comportement, sa disposition, etc.<br>
La plupart des propriétés se retrouvent dans tous les types d'objets graphiques (position, taille, accessibilité…), certaines se retrouvent uniquement dans certains types d'objets (texte…) et enfin certaines sont spécifiques à un type d'objet.<br>
<br>
Exemple :<br>
La propriété Text, pour un objet de type Button, permet de spécifier le texte qui doit s'afficher sur le bouton.

<h3>Événements</h3>
Les événements représentent les possibilités d'interactions sur un objet graphique. Ils peuvent être activés afin de permettre l'exécution automatique d'une procédure événementielle.<br>
<br>
Exemple :<br>
L'événement Click, sur un objet de type Button, permet l'exécution de la procédure événementielle associée au bouton concerné, dès que l'utilisateur clique sur ce bouton.

<h2>2D. Nom d'un objet graphique</h2>
Chaque objet graphique créé doit posséder un nom unique qui permet de l'utiliser dans le code.<br>
Dans la liste des propriétés, ce nom se trouve dans la catégorie Design, avec l'étiquette "(name)". Si vous optez pour le tri alphabétique, elle se retrouve tout en haut. Les parenthèses sont essentiellement là pour signaler que ce n'est en fait pas une propriété de l'objet : c'est directement son nom. Cela permet aussi de la positionner tout en haut du tri alphabétique.<br>
<br>
Lors de la création de l'objet graphique, un nom par défaut est donné. Il est constitué du nom du type de l'objet, suivi d'un numéro séquentiel. Il est recommandé de le changer lorsque l'objet doit être utilisé dans le code.<br>
<br>
Classiquement, les règles de nommage suivantes sont alors appliquées :<br>
— camelCase ;<br>
— les 3 premières lettres représentent le type de l'objet ;<br>
— les lettres suivantes son nom explicite.<br>
<br>
Exemple :<br>
btnEnregistrer pour un objet graphique de type Button et qui permet d'enregistrer.

<h2>2E. Présentation de quelques objets</h2>
Pour voir à quoi ressemble chaque objet, positionnez-les dans la fenêtre :<br>
— Button : bouton de commande permettant d'exécuter une procédure événementielle.<br>
— CheckBox : case à cocher permettant de sélectionner ou non une information.<br>
— CheckedListBox : liste de cases à cocher.<br>
— ComboBox : liste d'informations dont une seule est visible à la fois.<br>
— DateTimePicker : sélection d'une date avec un calendrier.<br>
— Label : texte simple<br>
— LinkLabel : texte avec lien hypertexte.<br>
— ListBox : liste d'informations dont plusieurs lignes sont visibles et une ou plusieurs lignes peuvent être sélectionnées.<br>
— NumericUpDown : sélection d'un entier dans une plage de valeurs.<br>
— PictureBox : image.<br>
— RadioButton : bouton radio permettant la sélection ou non (généralement regroupé avec d'autres boutons radios, sachant qu'un seul peut être sélectionné à la fois).<br>
— TextBox : zone de saisie de texte.<br>
— GroupBox (dans la catégorie "Conteneurs") : conteneur d'objets. Attention, quand on veut regrouper des objets dans un conteneur, il faut d'abord créer le conteneur puis créer les objets à l'intérieur. <br>
— MenuStrip (dans la catégorie "Menus et barres d'outils") : menu pouvant contenir des entrées de premier niveau et plusieurs niveaux de sous-entrées. Chaque entrée peut déclencher l'exécution d'une procédure événementielle.
