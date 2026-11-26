# Exercice de troubleshooting DNS situation 1
* Auteur : Espion_Charles
* Date 26/11/2026
* Usage IAGS : none

## 1. Bug report
Le bug se produit sûr des machines de type Linux et sous des server aussi de type Linux.

Le bug est que les machines autres que le DNS ne peuvent pas ping des nom de domaines, mais elle peuvent bien ping les adresses ip correspondantes.

Voici le schéma du réseau : 
<img width="1064" height="803" alt="image" src="https://github.com/user-attachments/assets/97c750d0-1985-4226-bc77-2cabd8087ed1" />

## 2. Collecte de symptômes
La première commande effectuée est la command ping. Lors d'un ping d'adresse ip, aucun paquet n'est perdu. Résultat qui est attendu. Par contre, lors d'un ping de nom de domaine, un message d'erreur est affiché indiquant : "Temporary failure in name resolution". Ceci arrive sûr toutes les machines sauf le resolver.
<img width="760" height="291" alt="image" src="https://github.com/user-attachments/assets/13b030d7-4bf3-4741-a059-4244292cef15" />
<img width="830" height="487" alt="image" src="https://github.com/user-attachments/assets/408a53af-bd35-4301-af7e-511e81fd40fe" />
<img width="1005" height="457" alt="image" src="https://github.com/user-attachments/assets/79320fec-33e5-4950-823b-f1a37b8cf6da" />

La seconde commmande utilisée est netstat -ntlpu sûr le résolveur, afin de vérifier les ports utilisés. L'output de la commande montre que les ports sont corrects (port 53).
<img width="1400" height="401" alt="image" src="https://github.com/user-attachments/assets/1fdf4942-bebc-4bdc-bec9-56a80db4d84c" />

Wireshark fut aussi utilisé pour vérifier ce qu'un ping vers un nom domaine donnait, et l'output montre que la requète DNS fut refusé.
<img width="1694" height="450" alt="image" src="https://github.com/user-attachments/assets/4ab36fea-9424-41b4-82c8-802580dcba2d" />

La troisième commande utilisée est dig qui confirme que la récursion ne se fait pas.
<img width="1694" height="450" alt="image" src="https://github.com/user-attachments/assets/9a921cfa-7657-4c99-8843-8d53ce4453a0" />

## 3. Identification et description du problème
La connectivité des machine est correcte comme le montre la commande ping. Internet est aussi pingables, mais seulement via les adresses ip. Ceci montre un soucis au niveau résolution de nom.
La commande netsat -ntlpu montre que le résolveur a les bons port d'ouverts.
Cependant, la trace wireshark et la commande dig indique tout les deux que le résolveur refuse les requètes DNS des autres machines.

L'hypothèse la plus probable est que dans le fichier de configuration du DNS, la récursion n'est pas accepté pour les autres machines.

## 4. Proposition de solution
La solution serait de vérifier le fichier de configuration du DNS.
<img width="1401" height="844" alt="image" src="https://github.com/user-attachments/assets/aa961258-9d7a-4c17-9f05-a234c9baaf7c" />
Le fichier montre clairement le soucis : l'adresse réseau au niveau de la récursion ne correspont pas à l'adresse du réseau (192.168.1.0 au lieu de 192.168.0.0). Il faut donc corriger l'adresse réseau.
<img width="1399" height="847" alt="image" src="https://github.com/user-attachments/assets/e4abcf5b-3dc3-4e50-9167-872401c8dd06" />

En la changeant, les machines peuvent maintenant ping les noms de domaines.
<img width="995" height="294" alt="image" src="https://github.com/user-attachments/assets/a538ca5a-58ed-45f1-8121-04b700873fc3" />
