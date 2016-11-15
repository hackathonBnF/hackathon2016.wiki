#Table des matière
##Contexte

J'ai un document pour lequel je souhaite exploiter la table des matière (ie le [service de pagination](https://github.com/hackathonBnF/hackathon2016/wiki/SERVICE-VISU-PAGINATION) à renvoyer la balise suivante : hasToc=true pour faire des liens directement vers la page du document associée à une entrée dans la table des matières.

* Verbe Toc : http://gallica.bnf.fr/services/Toc
Un seul paramètre est obligatoire, il s’agit de l’ark de l’identifiant numérique du document.
Ce service renvoie la tables des matières

2 cas peuvent alors se présenter.
*Soit la numérisation est ancienne : dans ce cas une flux html est renvoyé
exemple :http://gallica.bnf.fr/services/Toc?ark=bpt6k83037p

        <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"    "http://www.w3.org/TR/xhtml1/DTD/xhtml1- transitional.dtd">
        <html xmlns="http://www.w3.org/1999/xhtml">  
	<head>    
	<link href="../styles/styleTdmImage.css" rel="stylesheet" type="text/css" title="styleTdm" />    
	<meta http-equiv="Content-Type" content="text/html" />    <title>0083037.htm</title>    
	<script language="JavaScript" src="../javascript/scriptTdmImage.js" > </script>  
	</head>  
	<body>    
	<div class="Titre2" style="text-align: center">      TABLE ALPHAB&Eacute;TIQUE    </div>    
	<div class="Titre4" style="text-align: center">      DES MATI&Egrave;RES    </div>    
	<div class="Texte" style="font-size: 80%">      ABBEVILLE. Naud&eacute; y meurt, <a href="javascript:allerA('0083037', '140')">108</a>. = <a href="javascript:allerA('0083037', '143')">111</a>.    </div>
        <div class="Texte" style="font-size: 80%">      ACAD&Eacute;MIE fond&eacute;e par Mazarin. Comment devait &ecirc;tre organis&eacute;e, ...

dans ce cas il faut parser le code source du flux et récupérer les informations contenus dans les éléments de ce type  