GAGGIOLI Thomas

ALGORITHME ET PROGRAMMATION
Rapport de projet
IVP1 – Sujet 2

	Ce rapport consiste à présenter ma démarche dans le cadre du projet de programmation. Au travers de ce projet, j’ai pu travailler le design d’algorithme, leur implémentation et l’utilisation d’outil de gestion de code informatique. 
	Ayant eu beaucoup de difficultés à utiliser les outils demandés comme GitHub, j’ai d’abord commencé à créer mon programme sur Google Colab en prévision de trouver un binôme.  Sans succès, j’ai finalement continué seul sur Colab. Le fait de travailler sur Mac ne m’a pas aidé non plus, j’ai trouvé peu d’informations sur l’utilisation de GitHub et certains mystères persistaient même pour les professeurs. Je n’ai pas réussi à utiliser desktop, à faire le lien entre desktop et GitHub… J’ai finalement extrait le ficher de Colab au format .py puis j’ai fait un copié-collé dans GitHub pour vous transmettre le fichier. 

	Lecture des données

Pour commencer le projet, on doit lire le fichier « EIVP_KM qui est au format csv. On utilise la bibliothèque Pandas. En travaillant sur Google Colab, je n’arrivais pas à lire les données en essayant d’importer le fichier depuis mon bureau. Cet échec fait partie des mystères du Mac. Même en testant des programmes d’autres camarades pour qui cette méthode fonctionnait, j’ai renoncé et suis passé par une autre méthode. Finalement, j’ai été chercher le fichier depuis mon Drive. La fonction drive que l’on importe de google.colab nous demande un mot de passe pour sécuriser l’accès au drive. Pour accéder à ce fichier dans mon drive, il faut décrire le « chemin » à suivre à travers les dossiers. Grace à la fonction read_csv de la bibliothèque pandas, alors on arrive à importer le fichier afin de l’utiliser et un extrait des valeurs s’affiche. 

	Données statistiques 

Pour calculer la moyenne des données, on utilise la fonction mean importée de pandas. Cette fonction permet de calculer les moyennes de toutes les colonnes du tableau. Les deux premières moyennes qui s’affichent ne nous intéressent pas, ce sont la moyenne des numéros des lignes et des numéros des jours. On obtient ensuite la moyenne du bruit, de la température, de l’humidité, de la luminosité et du taux de CO2.  La moyenne des données temporelles ne nous intéresse pas et est impossible à réaliser à cause du format. 
La fonction describe de la bibliothèque pandas permet de calculer l’ensemble des statistiques. On obtient ainsi la moyenne, l’écart-type, le 1er 2ème et 3ème quartile, le minimum et le maximum de toutes les séries de données. 
	
Calcul de l’indice humidex

L’indice humidex permet de mesurer la température ressentie par un humain. Pour cela, il prend en compte la température et l’humidité. Sa valeur n’est cependant pas une température ressentie mais un indice. Il s’exprime grâce à la formule suivante :
Humidex=T_air+0,555[6,11×e^5417,753(1/273,16-1/(273,15+T_rosée )) -10]

La température de rosée T_rosée s’exprime en fonction de la température et de l’humidité telle que :
T_rosée=(237,7×(17,27×T)/(237,7+T)+ln⁡(φ))/(17,27-(17,27×T)/(237,7+T)+ln⁡(φ))
avec φ l’humidité et T la température mesurée. 

Le code ne fait qu’appliquer ces formules à travers une boucle for afin de calculer tous les indices humidex pour toutes les températures et taux d’humidités relevés au cours du temps. 

	Recherche des corrélations

On va d’abord mettre les données sous forme de matrice pour les exploiter. De plus, afin de rechercher les corrélations, la matrice doit être centrée réduite pour homogénéiser les données qui n’ont pas toute la même unité.
Pour créer la matrice centrée réduite, nous allons parcourir toutes les colonnes de la matrice créée à partir du tableau de donnée. En parcourant les colonnes, l’algorithme calcule la moyenne et l’écart-type de chaque colonne. Grace à la double boucle for on peut parcourir les lignes dans chaque colonne afin de calculer la valeur centrée réduite. Centrer la variable consiste à soustraire son espérance à chacune de ses valeurs initiales en retrancher à chaque donnée la moyenne. La réduire consiste à diviser toutes ses valeurs par con écart-type. On obtient au final la matrice centrée réduite des données. 

Pour trouver les corrélations entre les relevés, nous allons créer une matrice de corrélation, ce qui va nous permettre d’évaluer la dépendance de plusieurs variables en même temps. 
Les deux premières boucles for servent à calculer la moyenne et l’écart type de chaque colonne. 
Pour calculer l’indice de corrélation, il faut tout d’abord calculer la covariance de deux valeurs. Grace à la double boucle for nous allons pouvoir calculer la covariance de la colonne 2 (bruit) avec la colonne 2 (bruit) puis de la colonne 2 avec la 3 (température), puis la 2 avec la 4… et ainsi de suite avec toutes les colonnes entre-elles. Dans le programme, la covariance s’exprime par S/n avec 
S=(X_(i,j)-X ̅ )×(Y_(i,j)-Y ̅), i et j respectivement le numéro de la ligne et de la colonne et n est le nombre de termes de la somme. On utilise cette formule pour calculer la covariance car nous avons affaire à un échantillons de données dont on ne connaît pas la loi. Le coefficient de corrélation s’exprime par la covariance divisée par l’écart-type des variables, d’où l’expression (S/n)/(∂_x×∂_y ) avec ∂ l’écart-type. 

On obtient la matrice de corrélation suivante (sans les légendes) :
	Bruit	Température	Humidité	Luminosité	Taux de CO_2
Bruit	 
Température	
Humidité	MANQUE IMAGE
Luminosité	
Taux de CO_2	


Lors de la réalisation de la matrice de corrélation, j’ai fait de nombreuses erreurs sur les indices. Comme les valeurs doivent être comprises entre -1 et 1, et que toutes les valeurs de la diagonale doivent être égales à 1, il était plus simple de se rendre compte qu’il y avait des erreurs dans le programme. Remplir ces conditions ne garantit cependant pas l’exactitude des résultats. C’est pour cela que nous allons les vérifier à l’aide d’une analyse graphique. 

	Graphique 

Le graphique va nous permettre de suivre et comparer l’évolution des données en fonction du temps. Ainsi, nous pourrons valider et confronter nos observations avec les résultats obtenus à travers la matrice de corrélation. 
Les erreurs lors de la réalisation de ce graphique étaient d’utiliser l’ensemble des valeurs de départ ce qui produisait un graphique illisible car certaines courbes étaient sans relief aux vues des différentes unités de chaque donnée. Pour remédier à ce problème, j’ai donc utilisé les valeurs centrées réduites sur une plage restreinte avec les 100 premiers relevés pour obtenir un graphique exploitable. On observe que le bruit et le taux de CO_2 suivent une évolution similaire, tout comme la luminosité et la température.
MANQUE IMAGE

	Conclusion

L’indice le plus élevé de la matrice de corrélation est de 0,534. Cela correspond à une corrélation entre le bruit et le taux de CO_2. Le graphique le confirme, les courbes du bruit et du taux de CO_2 évoluent de façon similaire. On observe aussi une évolution similaire des courbes de la température et de la luminosité. Cependant, la corrélation est très faible selon notre matrice. Cela peut s’expliquer par un décalage temporel malgré l’évolution similaire des deux courbes. Dans la réalité, on peut se douter que la luminosité est signe de présence dans la salle. Par un dégagement de chaleur, les personnes font alors augmenter la température. 

