Ce guide est aussi présenté en vidéo :<br>
<a href="https://youtu.be/euZqLEU2F_E?si=PN6LvAAMNdGIcsH_"> https://youtu.be/euZqLEU2F_E?si=PN6LvAAMNdGIcsH_</a><br>
<br>
Le but de ce guide est de montrer la différence entre la programmation séquentielle (procédurale en mode console) et la programmation événementielle, dans un environnement graphique. <br>
Pour cela, voici une même petite application déclinée dans les deux modes de programmation. <br>
Le but de l'application et de permettre à l'utilisation de choisir entre l'addition et la multiplication pour 2 valeurs saisies, et de pouvoir faire ces opérations plusieurs fois.


<h1>1. Approche séquentielle</h1>
Dans la version procédurale en mode console, le programme affiche un menu qui offre à l'utilisateur la possibilité de faire la somme ou la multiplication de 2 nombres. Le programme va boucler sur ces choix jusqu'à ce que l'utilisateur décide d'arrêter (3e choix du menu). <br>
<br>
Récupérez le projet concerné dans le dépôt suivant : <br>
<a href="https://github.com/CNED-SLAM/Operations"> https://github.com/CNED-SLAM/Operations</a>

<h2>1A. Code de l'application</h2>
<pre><code>static void Main(string[] args)
{
    // déclarations
    int choix = 1;
    float nb1 = 0, nb2 = 0;

    // boucle sur les choix du menu
    while (choix != 0)
    {
        // affichage du menu
        Console.WriteLine("Ajouter 2 nombres ............... 1");
        Console.WriteLine("Multiplier 2 nombres ............ 2");
        Console.WriteLine("Quitter ......................... 0");
        Console.Write("Votre choix :                     ");
        choix = int.Parse(Console.ReadLine());

        // saisie des nombres si "quitter" n'est pas choisi
        if (choix == 1 || choix == 2)
        {
            Console.Write("Saisir le 1er nombre = ");
            nb1 = float.Parse(Console.ReadLine());
            Console.Write("Saisir le 2ème nombre = ");
            nb2 = float.Parse(Console.ReadLine());
        }

        // traitement des choix du menu
        if (choix == 1)
        {
            Console.WriteLine(nb1 + " + " + nb2 + " = " + (nb1 + nb2));
        }
        else
        {
            if(choix == 2)
            {
                Console.WriteLine(nb1 + " x " + nb2 + " = " + (nb1 * nb2));
            }
        }
    }
}
</code></pre>

<h2>1B. Exécution</h2>
Au démarrage, le menu s'affiche. L'utilisateur n'a pas d'autre choix que de choisir en premier l'opération qu'il veut faire. <br>
Une fois l'opération choisie, l'utilisateur n'a pas d'autre choix que de saisir 2 nombres pour réaliser le calcul. <br>
Après la saisie du second nombre, l'opération avec le résultat s'affichent et le menu apparaît à nouveau, pour permettre un nouveau calcul. <br>
L'ordre d'exécution est donc prédéfini et les possibilités de l'utilisateur sont restreintes.


<h1>2. Approche événementielle</h1>
Dans une application de bureau, avec une programmation événementielle, l'approche est totalement différente. <br>
Reprenons donc le même exemple. <br>
<br>
Récupérez le projet concerné dans le dépôt suivant : <br>
<a href="https://github.com/CNED-SLAM/OperationsWindows"> https://github.com/CNED-SLAM/OperationsWindows</a>

<h2>2A. L'interface</h2>
Voici l'interface proposée : <br>

![img1](https://github.com/user-attachments/assets/6c40258a-d46f-480e-aeb6-06c10110d69d)

Elle est constituée de : <br>
— 3 zones de texte (2 pour saisir les 2 nombres,1 pour afficher le résultat) <br>
— 1 label pour afficher le signe de l'opération ('+' ou 'x') <br>
— 4 boutons ('+' pour additionner, 'x' pour multiplier, 'le dessin d'une gomme' pour vider les zones, 'le dessin d'un bouton d'arrêt' pour fermer l'application<br>
<br>
L'application fait la même chose que la précédente, mais autrement. <br>
L'utilisateur est maître de l'ordre d'exécution : il peut décider de saisir 2 nombres, puis de cliquer sur l'opération voulue, éventuellement de cliquer sur la seconde opération sans modifier les 2 nombres ou en n'en modifiant qu'un seul, etc. bref, c'est lui qui choisit à quel moment doit s'exécuter une commande, en fonction des objets graphiques qu'il va solliciter. <br>
De plus, l'aspect visuel est nettement plus attractif et intuitif : l'opération est "posée" pour être plus claire (la ligne permet de bien voir la séparation entre la saisie des nombres et l'affichage du résultat), les dessins (signes d'opérations) sont plus parlants que le texte. <br>
<br>
Voici plus en détail les caractéristiques des objets graphiques : <br>

![img2](https://github.com/user-attachments/assets/df8ed8fc-2621-47a7-8af5-e639f34ad8ba)

Un nom (name) a été donné à chaque objet graphique pour pouvoir les utiliser dans le code. <br>
— txtValeur1 (TextBox) : propriété TextAlign : Right<br>
— txtValeur2 (TextBox) : (idem txtValeur1) <br>
— txtResultat (TextBox) : (idem txtValeur1) <br>
— lblOperation (Label) : propriété Font : Size : 16<br>
— btnAjouter (Button) : propriétés Font : Size : 20 ; Font : Bold : True<br>
— btnMultiplier (Button) : (idem btnAjouter) <br>
— btnEffacer (Button) : propriété Image : image fournie de la gomme ou image de votre choix redimensionnée<br>
— btnQuitter (Button) : (idem btnEffacer avec une autre image) <br>
<br>
En l'état, l'application peut déjà être testée : les boutons ne sont pas encore actifs mais il est déjà possible de saisir des valeurs dans les zones de saisie.

<h2>2B. Le code événementiel</h2>
Voici le code de chaque événement :

<h3>Clic sur btnEffacer</h3>
Vider les 3 zones de texte et le label de l'opération.
<pre><code>private void btnEffacer_Click(object sender, EventArgs e)
{
    txtValeur1.Text = "";
    txtValeur2.Text = "";
    txtResultat.Text = "";
    lblOperation.Text = "";
}
</code></pre>

<h3>Clic sur btnQuitter</h3>
Quitter l'application.
<pre><code>private void btnQuitter_Click(object sender, EventArgs e)
{
    Application.Exit();
}
</code></pre>

<h3>Clic sur btnAjouter</h3>
Afficher le signe "+" dans le label de l'opération. <br>
Faire la somme des 2 valeurs saisies (si c'est possible) et la transférer dans txtResultat.
<pre><code>private void btnAjouter_Click_1(object sender, EventArgs e)
{
    try
    {
        txtResultat.Text = (float.Parse(txtValeur1.Text) + float.Parse(txtValeur2.Text)).ToString();
        lblOperation.Text = "+";
    }
    catch { };
}
</code></pre>

<h3>Clic sur btnMultiplier</h3>
Afficher le signe "x" dans le label de l'opération. <br>
Faire la multiplication des 2 valeurs saisies (si c'est possible) et la transférer dans txtResultat.
<pre><code>private void btnMultiplier_Click(object sender, EventArgs e)
{
    try
    {
        txtResultat.Text = (float.Parse(txtValeur1.Text) * float.Parse(txtValeur2.Text)).ToString();
        lblOperation.Text = "x";
    }
    catch { };
}
</code></pre>

<h3>Changement de texte dans txtValeur1</h3>
Vider l'affichage du résultat et le label de l'opération.
<pre><code>private void txtValeur1_TextChanged(object sender, EventArgs e)
{
    txtResultat.Text = "";
    lblOperation.Text = "";
}
</code></pre>

<h3>Changement de texte dans txtValeur2</h3>
Vider l'affichage du résultat et le label de l'opération.
<pre><code>private void txtValeur2_TextChanged(object sender, EventArgs e)
{
    txtResultat.Text = "";
    lblOperation.Text = "";
}
</code></pre>

<h2>2C. Le code non événementiel</h2>
Il est possible de créer des modules non événementiels, comme dans la programmation procédurale classique, pour optimiser le code. <br>
Par exemple, on remarque que le code est identique dans les 2 procédures événementielles sur le changement de texte dans txtValeur1 et txtValeur2. On peut alors créer un module isolé et l'appeler dans les deux procédures événementielles.

<h3>Isoler le code</h3>
Créer un module non événementiel :
<pre><code>private void AnnuleOperation()
{
    lblOperation.Text = "";
    txtResultat.Text = "";
}
</code></pre>

<h3>Appeler le module</h3>
Appeler le module dans les procédures événementielles (par exemple pour txtValeur1).
<pre><code>private void txtValeur1_TextChanged(object sender, EventArgs e)
{
    AnnuleOperation();
}
private void txtValeur2_TextChanged(object sender, EventArgs e)
{
    AnnuleOperation();
}
</code></pre>