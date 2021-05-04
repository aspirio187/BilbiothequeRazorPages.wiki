# Configuration de l'application avant le lancement

## Étape 1

* Une fois que le projet a été *tiré* sur la machine, il faut l'ouvrir avec VisualStudio, dans les onglets du haut, il faut cliquer sur Affichage

<details> 
<summary><b>Screen</b></summary>
<a href="https://ibb.co/Yyp4DpS"><img src="https://i.ibb.co/SdRDQRg/etape-1.png" alt="etape-1" border="0"></a>
</details>

* Il faut ensuite descendre jusqu'au menu Autres fenêtres, et dans ce *sous-menu*, il faut sélectionner <b>Console du Gestionnaire du package</b>. Une fenêtre doit apparaitre *en bas* de VisualStudio, elle doit contenir 2, 3 lignes de textes d'informations principalement et la dernière ligne doit ressembler à ça 
```console 
PM> 
```
<details> 
<summary><b>Ouverture de la console du Gestionnaire de package</b></summary>
<a href="https://ibb.co/jJH3hNN"><img src="https://i.ibb.co/BnwTLpp/etape-2.png" alt="etape-2" border="0"></a>
</details>

<details> 
<summary><b>Console Gestionnaire de package</b></summary>
<b>Sur le screen suivant, des commandes apparaissent déjà dans le <i>PM</i>. Il ne faut pas retaper ces lignes, on fera ça juste après !</b>
<a href="https://ibb.co/b510vcP"><img src="https://i.ibb.co/whykQ5R/etape-3.png" alt="etape-3" border="0"></a>
</details>

## Étape 2

* Maintenant que le *PM* est ouvert, il faut avoir bien installé Microsoft SQL Server au préalable sinon ça ne fonctionnera pas. Si c'est fait alors on peut taper la commande suivant appuyer sur <b>Enter</b>
```console
PM>add-migration InitialMigration
```
*(Veillez à bien juste copier la commande et pas toute la ligne)*

<details> 
<summary><b>Première commande</b></summary>
<a href="https://ibb.co/FsS0B5P"><img src="https://i.ibb.co/k3R9h4d/etape-4.png" alt="etape-4" border="0"></a>
</details>

* On laisse Entity Framework génerer le code pour nous

<details> 
<summary><b>Traitement de la commande</b></summary>
<a href="https://ibb.co/239RGM9"><img src="https://i.ibb.co/hF6r3d6/etape-5.png" alt="etape-5" border="0"></a>
</details>

* Une fois terminé, une nouvelle *Class* va s'ouvrir avec plein de code. C'est en gros toutes les tables et les colonnes avec leurs contraintes, paramètres, etc. Bref, pour en savoir davantage => [Entity Framework Core PMC Commands](https://www.entityframeworktutorial.net/code-first/code-based-migration-in-code-first.aspx)

<details> 
<summary><b>Première Migration</b></summary>
<a href="https://ibb.co/597N0QS"><img src="https://i.ibb.co/kydR7Lw/etape-6.png" alt="etape-6" border="0"></a>
</details>

## Etape 3

* Maintenant que la première migration a été crée, on peut parcourir le code et voir si toutes les tables sont crées selon nos envies, ou on peut juste taper la commande suivante et mettre à jour, dans notre cas plutôt créer la base de donnée et comme pour la migration, on laisse Entity Framework faire le travail
```console
PM>update-database
```
<details> 
<summary><b>Création de la base de donnée</b></summary>
<a href="https://ibb.co/qd4hSpw"><img src="https://i.ibb.co/mGYdj47/Etape-7.png" alt="Etape-7" border="0"></a>
</details>

<details> 
<summary><b>Traitement de la commande</b></summary>
<a href="https://ibb.co/zsgKm1K"><img src="https://i.ibb.co/JnTXcNX/etape-8.png" alt="etape-8" border="0"></a>
</details>

## Etape Finale

* Voilà, la base de donnée est maintenant normalement crée, on peut vérifier ça via le programme SSMS (SQL Server Management Studio). Dans <b>(localdb)\MSSQLLocalDB => Base de données</b>. On doit voir dans la liste Bibliotheque-PDWEB.
   * Si c'est le cas. Bravo ! On peut passer à la suite
   * Si ce n'est pas la cas, il faut refaire les procédures dans l'ordre en respectant bien les commandes

<details> 
<summary><b>SSMS</b></summary>
<a href="https://ibb.co/9Hy3SL6"><img src="https://i.ibb.co/fdrGL5f/etape-9.png" alt="etape-9" border="0"></a>
</details>

<details> 
<summary><b>Base de donnée</b></summary>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/K2Wwfkt/etape-10.png" alt="etape-10" border="0"></a>
</details>

<details> 
<summary><b>Tables</b></summary>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/XbrXkJp/etape-11.png" alt="etape-11" border="0"></a>
</details>