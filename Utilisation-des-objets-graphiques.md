L’utilisation des objets graphiques dans le code va être présentée à travers un exemple de petite application.<br>
<br>
Ce guide est aussi présenté en vidéo (sous Visual Studio Entreprise 2019 mais les différences sont minimes) : <br>
<a href="https://youtu.be/wkzXQGQiZHA?si=WTiuFsSqiUEIQAIc"> https://youtu.be/wkzXQGQiZHA?si=WTiuFsSqiUEIQAIc</a><br>
<br>
L'application obtenue à la fin de ce guide est récupérable dans le dépôt suivant : <br>
<a href="https://github.com/CNED-SLAM/Films"> https://github.com/CNED-SLAM/Films</a>


<h1>1. Construire l’interface</h1>
L’application commence par la construction de l’interface. <br>
Nous n’allons aborder ici que la construction d’une interface graphique fixe, pour une application de bureau s’exécutant sur un ordinateur. <br>
Les interfaces responsives s’adaptant aux types de supports (télé, ordinateur, tablette, smartphone) seront abordées dans d’autres cours (développement de sites web et d’applications mobiles). <br>
<br>
Visual Studio apporte une aide pour positionner correctement les objets graphiques les uns par rapport aux autres. Dès que vous déplacez un objet graphique dans la fenêtre, des traits apparaissent pour signaler les distances et alignements par rapport aux autres objets. <br>
<br>
Commencez par créer l'interface graphique comme présentée ci-dessous : <br>

![img1](https://github.com/user-attachments/assets/17a67de5-a159-4f20-8612-afa53a5678a1)

— txtTitre : TextBox (en haut) <br>
— lstTitres : ListBox (au centre) <br>
— lblTitre : Label (en bas) <br>
— btnAjouter : Button<br>
— btnSupprimer : Button<br>
— btnVider : Button<br>

Lors de l’ajout de chaque objet graphique, n’oubliez pas de préciser son nom (sauf pour les labels informatifs). <br>
<br>
Le but de l’application est de saisir des titres qui vont s’ajouter dans la liste. Il est possible de supprimer un titre de la liste et de vider la liste. Lorsqu’un titre est ajouté ou sélectionné dans la liste, il apparait dans le label de rappel du bas de la fenêtre. De plus, les titres sont ajoutés en majuscule.


<h1>2. Gérer les événements</h1>
Une fois les objets graphiques placés et dans l’interface et configurés, il faut gérer les événements liés à ces objets.

<h2>2A. Créer une procédure événementielle</h2>
Voici les différentes méthodes pour créer automatiquement une procédure événementielle liée à un objet graphique.

<h3>Solution 1</h3>
Double clic sur un objet graphique : la procédure événementielle de l’événement par défaut est créée dans le code.
Exemple : double clic sur le bouton btnAjouter.

<pre><code>private void btnAjouter_Click(object sender, EventArgs e)
{
}
</code></pre>

Son nom est automatiquement généré, construit à partir du nom de l'objet graphique, suivi de "_" et enfin du nom de l'événement.<br>
<br>
<strong>Attention :<br>
Ne faites pas de copier/coller des procédures événementielles : elles ne se déclencheraient pas. Il faut qu'elles soient automatiquement générées.</strong>

<h3>Solution 2</h3>
Sélection d’un objet graphique puis double clic sur l’événement voulu, dans la liste des événements : la procédure événementielle de l’événement sélectionné est créée dans le code. <br>
Exemple : sélection de txtTitre et, dans la liste des événements, double clic sur KeyPress. <br>

![img2](https://github.com/user-attachments/assets/4e874acd-c117-4687-b737-be5d10acb468)

<pre><code>private void txtTitre_KeyPress(object sender, KeyPressEventArgs e)
{
}
</code></pre>

<h3>Solution 3</h3>
Sélection d’un objet graphique puis, dans la liste des événements, saisie d’un nom de procédure événementielle et validation : la procédure événementielle de l’événement sélectionné, avec le nom donné, est créée dans le code.
Exemple : sélection de lblTitre et, dans la liste des événements, à côté de l’événement Click, saisie de "LblTitreClic" et validation. <br>

![img3](https://github.com/user-attachments/assets/c619ae4c-54fb-4bb8-9f4a-96431a946478)

<pre><code>private void lblTitreClic(object sender, EventArgs e)
{
}
</code></pre>

Remarque : cette dernière solution est à éviter, excepté si vous devez respecter un nommage des procédures événementielles imposé par une charte.

<h2>2B. Comprendre le fonctionnement d’une procédure événementielle</h2>
Une procédure événementielle est liée à un événement. Lors de sa création, en plus de la procédure créée dans le code, celle-ci est aussi rattachée à un événement et à un objet, dans le code du "Designer".<br>
Exemple : <br>
Lors de la création de la procédure événementielle sur le clic du bouton btnAjouter, voici ce qui est ajoutédans le "Designer" :
<pre><code>this.btnAjouter.Click += new System.EventHandler(this.btnAjouter_Click);
</code></pre>
<br>
Cela signifie que sur le clic du bouton btAjouter, une écoute (EventHandler) est mise en place et, lorsque l’événement se produit, la procédure, dont le nom est mis en paramètre, est exécutée.

<h2>2C. Supprimer proprement une procédure événementielle</h2>
Pour supprimer une procédure événementielle, voici les étapes à suivre, dans cet ordre : <br>
— Sans l’effacer totalement, videz le contenu de la procédure événementielle et enregistrer. <br>
— Allez dans la liste des événements et supprimez le nom de la procédure puis enregistrer. <br>
<br>
Normalement la procédure a été effacée et elle n’apparait plus dans le code du "Designer".

<h2>2D. Gérer les erreurs si l’interface ne s’affiche plus</h2>
Il arrive qu’une erreur de manipulation soit faite, souvent justement en tentant de supprimer une procédure événementielle, et la fenêtre "Design" n’est plus accessible. Vous obtenez à la place, une fenêtre d'erreur : <br>

![img4](https://github.com/user-attachments/assets/eb760c22-5e99-4bb7-b11d-1e4ea4e55e95)

Cela signifie qu’il y a incompatibilité entre le contenu du code du "Designer" et le contenu du code de la fenêtre.
Rappelez-vous que ce sont deux "partial Class" donc en réalité c’est une même classe séparée en deux. <br>
Cette erreur se produit par exemple si vous supprimez directement une procédure événementielle dans le code de la fenêtre au lieu de passer par la liste des événements. <br>

Comment réparer l’erreur ? <br>
C’est le seul cas où il faut intervenir dans le code du "Designer" AVEC PRUDENCE, car n’oubliez pas que ce code est généré automatiquement par rapport à l’interface. <br>
Dans le code du "Designer", repérez la ligne qui comporte une erreur : normalement c’est la ligne correspondant à l’ajout de l’événement, sur l’objet concerné. Par exemple : <br>
<pre><code>this.lblTitre.Click += new System.EventHandler(this.LblTitreClic);
</code></pre>
Supprimez cette ligne et enregistrez. <br>
De retour dans la fenêtre, elle devrait à nouveau s’afficher.


<h1>3. Manipuler les objets graphiques dans le code</h1>
Vous allez découvrir la manipulation des objets graphiques dans le code, à travers la construction de cette petite application. <br>
Commençons par gérer le code de chaque événement :

<h3>Chargement (Load) de frmFilms</h3>
(Cette procédure événementielle s'obtient en double cliquant sur une zone vide de la fenêtre) <br>
Effacer le label qui affiche le titre sélectionné. <br>
Mettre le focus sur la zone de texte pour la saisie d’un titre.
<pre><code>private void frmFilms_Load(object sender, EventArgs e)
{
    lblTitre.Text = "";
    txtTitre.Focus();
}
</code></pre>

<h3>Clic (Click) sur btnAjouter</h3>
Mettre en majuscule le titre saisi dans la zone de texte et le récupérer dans une variable locale. <br>
Si le titre n’est pas vide, l’ajouter à la liste et vider la zone de texte. <br>
Dans tous les cas, remettre le focus sur la zone de texte pour la prochaine saisie.
<pre><code>private void btnAjouter_Click(object sender, EventArgs e)
{
    string titre = txtTitre.Text.ToUpper();
    if (!titre.Equals(""))
    {
        lstTitres.Items.Add(titre);
        txtTitre.Text = "";
    }
    txtTitre.Focus();
}
</code></pre>

<h3>Touche appuyée (KeyPress) sur txtTitre</h3>
Si la touche est la touche "entrée" (validation) marquant la fin de saisie du titre, appeler la procédure événementielle btnAjouter.
<pre><code>private void txtTitre_KeyPress(object sender, KeyPressEventArgs e)
{
    if(e.KeyChar == (char)Keys.Enter)
    {
        btnAjouter_Click(null, null);
    }
}
</code></pre>

<h3>Clic (Click) sur btnSupprimer</h3>
Si une ligne est sélectionnée dans la liste, la supprimer et vider le label, sinon afficher un message demandant de sélectionner une ligne. <br>
Dans tous les cas, remettre le focus sur la zone de texte pour la prochaine saisie.
<pre><code>private void btnSupprimer_Click(object sender, EventArgs e)
{
    if(lstTitres.SelectedIndex != -1)
    {
        lstTitres.Items.RemoveAt(lstTitres.SelectedIndex);
        lblTitre.Text = "";
    }
    else
    {
        MessageBox.Show("Sélectionnez une ligne");
    }
    txtTitre.Focus();
}
</code></pre>

<h3>Clic (Click) sur btnVider</h3>
Après demande de confirmation, vider la liste et vider le label. <br>
Dans tous les cas, remettre le focus sur la zone de texte pour la prochaine saisie.
<pre><code>private void btnVider_Click(object sender, EventArgs e)
{
    if (MessageBox.Show("Vider la Liste ?", "Confirmation", MessageBoxButtons.OKCancel) == DialogResult.OK)
    {
        btnSupprimer.Enabled = false;
        lstTitres.Items.Clear();
    }
    txtTitre.Focus();
}
</code></pre>

<h3>Changement de ligne (SelectedIndexChanged) sur lstTitre</h3>
Si une ligne est sélectionnée (normalement oui), copier le titre correspondant dans le label. <br>
Dans tous les cas, remettre le focus sur la zone de texte pour la prochaine saisie.
<pre><code>private void lstTitres_SelectedIndexChanged(object sender, EventArgs e)
{
    if (lstTitres.SelectedIndex != -1)
    {
        lblTitre.Text = lstTitres.SelectedItem.ToString();
    }
    txtTitre.Focus();
}
</code></pre>


<h1>4. Limiter les accès aux objets graphiques</h1>
Il est possible de rendre un objet graphique inaccessible. Cela peut permettre d’éviter certains tests et rend l’interface plus parlante pour l’utilisateur : il voit qu’il ne peut pas accéder à l’objet. <br>
Par exemple, on aimerait que le bouton qui permet de supprimer une ligne dans la liste, ne soit accessible que si une ligne est effectivement sélectionnée. Il faut donc repérer les événements qui aboutissent à l’absence de sélection de lignes dans la liste ou, au contraire, à la sélection d’une ligne. <br>
<br>
Au chargement du formulaire : la liste étant vide, le bouton de suppression doit être inactif.
<pre><code>btnSupprimer.Enabled = false;
</code></pre>
Après la suppression d’une ligne : il n’y a plus de ligne sélectionnée donc le bouton de suppression doit être inactif.
<pre><code>btnSupprimer.Enabled = false;
</code></pre>
Après avoir vidé la liste : il n’y a plus de ligne sélectionnée donc le bouton de suppression doit être inactif.
<pre><code>btnSupprimer.Enabled = false;
</code></pre>
Lors de la sélection d’une ligne : une ligne étant sélectionnée, le bouton de suppression doit devenir actif.
<pre><code>btnSupprimer.Enabled = true;
</code></pre>


<h1>5. Optimiser le code avec des modules classiques</h1>
Les optimisations possibles avec des procédures et fonctions classiques, sont tout à fait possibles en programmation événementielle. <br>
Vous pouvez créer des procédures pour éviter des répétitions de code, des fonctions pour créer des outils. <br>
<br>
Ici, la reposition du focus sur la zone de texte se fait plusieurs fois. Créer une procédure événementielle juste pour une ligne de code ne parait pas logique. Pourtant, on peut imaginer d’autres lignes de code qui pourraient s’y ajouter. <br>
D’ailleurs ici, il est logique que la zone de texte soit aussi systématiquement vidée avant de repositionner le focus dessus.

<h3>Générer automatiquement une méthode</h3>
Il est possible de créer automatiquement une procédure non événementielle à partir de ligne(s) de code sélectionnée(s). Voici le mode opératoire : <br>
<br>
— Sélectionnez le code qui doit être isolé, donc transféré dans une procédure non événementielle : dans notre exemple, sélectionnez la ligne de code correspondant à la position du focus sur la zone de texte.
<pre><code>txtTitre.Focus();
</code></pre>
— Faites un clic droit sur la sélection et, dans le menu qui s’affiche, sélectionnez "Actions rapides et refactorisations…".<br>
— Dans le nouveau menu, sélectionnez "Extraire une méthode".<br>
— le code sélectionné a été remplacé par l'appel de 'NewMethod' avec directement la possibilité de changer le nom : saisissez "GestionZoneDeSaisie' puis validez. <br>
<br>
Une méthode portant ce nom a été créée, contenant le code qui avait été préalablement sélectionné et qui a été remplacé par l'appel de cette méthode.

<h3>Utiliser la méthode créée</h3>
Il est possible maintenant d'appeler cette méthode partout où se trouve le code qui permet de remettre le focus sur la zone de texte. <br>
<br>
Logiquement, lorsque le focus est replacé sur la zone de saisie, celle-ci doit être préalablement vidée.
Dans la nouvelle méthode, ajoutez la ligne de code suivante :
<pre><code>txtTitre.Text = "";
</code></pre>
Maintenant la méthode contient 2 lignes de code. <br>
<br>
Dans le reste du code, enlevez les lignes qui vident la zone de texte (attention, n’enlevez pas les lignes qui vides le label). <br>
A priori, ce n’est que sur le clic de btnAjouter.