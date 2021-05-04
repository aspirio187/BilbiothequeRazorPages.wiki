# Création du compte Admin

Une fois que l'application a été configurée et que la base de donnée est prête, il nous faudra d'abord créer un compte *Admin*, ensuite on créera automatiquement tous les nouveaux comptes en tant que *Client*

# Code

Si aucune modification n'a été apportée dans le code, alors Il suffit d'ouvrir la solution avec Visual Studio, dans l'explorateur de solutions, se rendre dans le dossier 
<br>
Areas -> Identity -> Pages -> Account
<br>
Il faut ensuite appuyer sur la petite flèche à gauche du fichier <b>Register.cshtml</b>, on devrait voir apparaitre maintenant le fichier <b>Register.cshtml.cs</b> et on double clique sur celui-ci.

<details>
<summary><b>Fichiers Register.cshtml.cs</b></summary>
<a href="https://ibb.co/HFPyPgx"><img src="https://i.ibb.co/Ssmgmvd/etape-1.png" alt="etape-1" border="0"></a>
</details>

Défilez maintenant jusqu'à la méthode OnPostAsync à la ligne 87
```csharp
public async Task<IActionResult> OnPostAsync(string returnUrl = null)
{
   ...
}
```
A partir de la ligne 114 dans la méthode, il y a les explications pour comment créer un compte administrateur, et comment créer un compte client.

### La manière actuelle est temporaire jusqu'à ce que je trouve comment rendre ça plus efficace