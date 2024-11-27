Il est possible de créer des objets graphiques directement dans le code.<br>
Cela peut être intéressant dans plusieurs situations : groupes d’objets similaires dont la création directe et la gestion seraient fastidieuses, objets dont la création dépend d’informations non connues avant l’exécution…<br>
<br>
Ce guide est aussi présenté en vidéo (sous Visual Studio Entreprise 2019 mais cela ne change rien) : <br>
<a href="https://youtu.be/3RayCDFo_pI?si=Mk1gAf8Wm68ES58X"> https://youtu.be/3RayCDFo_pI?si=Mk1gAf8Wm68ES58X</a>


<h1>1. Les objets isolés nommés</h1>
Il est parfois nécessaire de créer un objet dans le code, par exemple dans le cas où certains objets ne doivent exister que suite à des demandes lors de l'exécution de l'application.

<h3>Déclarer et créer</h3>
Avant tout, l’objet doit être déclaré en haut de la classe, en précisant son type, puis il doit être créé avec "new" pour réserver l’espace mémoire nécessaire. Cette seconde étape concerne tous les objets, graphiques ou non, car ce sont des variables complexes. La création peut être faite dans un module.

<pre><code>// déclaration du bouton
Button btnUnique;
// création du bouton
btnUnique = new Button();
</code></pre>

<h3>Intégrer dans une zone d’affichage</h3>
Pour que l’objet soit visible, il faut l’intégrer soit directement dans le formulaire, soit dans un conteneur (un groupe de contrôles, un panel…). Ce code et les codes suivant peuvent être placés dans n'importe quelle méthode mais doivent s'exécuter avant l'utilisation de l'objet.

<pre><code>// ajout du bouton dans la zone d'affichage
Controls.Add(btnUnique);
</code></pre>

<h3>Gérer la taille et la position</h3>
Par défaut l’objet aura une taille standard et sera positionné dans le coin haut gauche de son conteneur. Il est possible de modifier ces caractéristiques.

<pre><code>// position et dimension
btnUnique.Location = new Point(12, 12);
btnUnique.Size = new Size(75, 23);
</code></pre>

<h3>Manipuler l’objet</h3>
Comme n’importe quel objet graphique créé directement dans l’interface, il est possible de manipuler l’objet dans le code : gérer les propriétés et les méthodes.

<pre><code>// exemples de modification de propriétés de l'objet dans le code
btnUnique.TabIndex = 2;
btnUnique.Text = "Unique";
</code></pre>

<h3>Créer des écouteurs sur les événements</h3>
Contrairement aux objets graphiques créés directement dans l’interface, où les écouteurs d’événements sont générés automatiquement dans le code du Designer (comme on l'a vu dans un guide précédent), il faut ici écrire le code directement dans la classe de travail du formulaire. N’oubliez pas que les 2 classes sont "partielles" et qu'en réalité elles ne représentent qu’une seule classe.

<pre><code>// écouteur sur l'événement clic
btnUnique.Click += new EventHandler(btnUnique_Click);
</code></pre>

<h3>Créer les procédures événementielles</h3>
Une fois l’écouteur créé, il est ensuite possible d’écrire la procédure événementielle correspondante. Il faut bien sûr l'écrire soi-même, en respectant la syntaxe officielle, en particulier au niveau des paramètres, car elle n'est pas générée automatiquement mais doit respecter un formalisme précis.

<pre><code>private void btnUnique_Click(object sender, EventArgs e)
{
    txtMessage.Text = "Coucou";
}
</code></pre>


<h1>2. Les objets groupés non nommés</h1>
Il est parfois utile de manipuler un groupe d'objets de type identique, sans vouloir donner un nom à chaque objet.
Par exemple, imaginons que l'on veuille créer 26 boutons radio pour sélectionner une lettre de l'alphabet. Chaque bouton radio aura une lettre au niveau du texte, allant de "A" à "Z". <br>
Bien sûr il n'est pas question de créer 26 objets avec des noms différents. <br>
<br>
Cette fois, les objets ne sont pas nommés et seront repérés par rapport au groupe dans lequel ils se trouvent. Comme il est tout de même obligatoire de donner un nom au moment de la création, le même nom sera utilisé pour tous les objets, créés dans une même boucle. C'est un peu comme si on manipulait un tableau d'objets. <br>
<br>
Comme le montre l’exemple ci-dessous, tout est fait dans la boucle : déclaration, création, ajout dans le groupe, positionnement et taille, paramétrage et ajout d’écoute d’événement.

<h3>Déclarer, créer et configurer</h3>
Voici un exemple de module qui va générer plusieurs boutons radios, insérés dans un groupe, et comportant comme texte, les 10 premières lettres de l’alphabet (pour que ce soit plus court que 26 lettres).

<pre><code>private void CreerPlusieursObjets()
{
    for (int k = 0 ; k < 10 ; k++)
    {
        // déclaration et création d'un bouton radio
        RadioButton btr = new RadioButton();
        // ajout du bouton radio dans le groupe
        grbChoix.Controls.Add(btr);
        // position
        btr.Location = new Point(10, 19 + 23*k);
        // texte
        btr.Text = ((char)('A' + k)).ToString();
        // écouteur sur l'événement clic
        btr.Click += new EventHandler(btr_Click);
    }
}
</code></pre>

<h3>Créer la procédure événementielle</h3>
La procédure événementielle est unique pour tous les objets précédemment créés. <br>
Pour récupérer des caractéristiques d’un objet en particulier, il faut utiliser le paramètre sender qui contient l’objet.

<pre><code>private void btr_Click(object sender, EventArgs e)
{
    // récupération de l'objet concerné par le clic
    RadioButton cbrLettre = (RadioButton)sender;
    // Affiche la lettre dans la zone de texte
    txtMessage.Text = cbrLettre.Text;
}
</code></pre>

En dehors de la boucle, il sera toujours possible d’accéder à l’objet en connaissant son numéro d’ordre dans le groupe. Il est même possible d’avoir une autre approche de création, suivant les besoins. Par exemple, on peut décider d’ajouter un objet au groupe, à chaque clic sur un bouton. Dans tous les cas, le groupe fonctionne un peu comme un tableau.