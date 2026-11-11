# Exercices de troubleshooting DHCP
* Auteur : Espion_Charles
* Date : 11/11/2026
* Usage IAGs none
* _Une partie de ce travail a été fait par extrapolation à cause d'un soucis au niveau de GNS3. La connectivité à internet ne fonctionne donc pas, certains points sont donc extrapolé._

## 1. Bug report
Le bug s'est produit sûr des machines de type Linux.

Le bug s'est produit à la suite de modification au niveau du server DHCP.

Le bug est que les machines ne peuvent plus se connecter à internet, alors qu'elles le devraient.

Voici l'image du réseau :
<img width="889" height="572" alt="image" src="https://github.com/user-attachments/assets/a200232b-856a-4c12-af64-0c3fb98bfd59" />

## 2. Collecte de symptômes
La première commande effectuée est la commande ip a sur les différentes machines (direction, atelier, dhcp et resolver). Cette commande montre que les différentes machines ont soit des ip dans le range du dhcp (direction et atelier : [192.168.0.10 ; 192.168.0.100]) soit on leurs ip respectives (dhcp : 192.168.0.1 et resolver : 192.168.0.2).
<img width="821" height="270" alt="image" src="https://github.com/user-attachments/assets/c45caf37-3022-4de8-892b-0f812d8ebaf9" />
<img width="810" height="331" alt="image" src="https://github.com/user-attachments/assets/ef25b48a-217f-4d2f-845e-7af592bbb8a2" />
<img width="806" height="324" alt="image" src="https://github.com/user-attachments/assets/718fa504-314b-459d-a72f-63c3d04b20f4" />
La seconde commande effectuée est la commande netstat -r sur les machines prédemment citée. L'output de cette commande nous montre que la default-gateway est bien au niveau de l'interface du routeur (192.168.0.254).
<img width="806" height="110" alt="image" src="https://github.com/user-attachments/assets/361d4a50-6093-45d6-be4d-820fafda98bf" />

La troisième commande utilisée est ping <ip_address> au niveau des différentes machines. Toutes les machines peuvent ping les un les autres et internet. Mais une erreur se produit lorsque un nom de domaine est inscrit. L'erreur est de type "ping: www.google.com: temporary failure in name resolution"
<img width="603" height="43" alt="image" src="https://github.com/user-attachments/assets/5abbc9f9-e67b-4022-b1d8-907a794804e9" />

La quatrième command utilisée est dig qui elle montre un élément non attendu. DIG est une DNS lookup utility, et son output dans ce cas-ci est la suivante ";; communication error to 192.168.0.1#53: connection refused". Cet output montre que l'IP adresse du DNS n'est pas la bonne, étant donné qu'elle indique 192.168.0.1 au lieu de 192.168.0.2.
<img width="685" height="210" alt="image" src="https://github.com/user-attachments/assets/09deae9b-d0ea-46d3-9343-f9e9206fe95d" />


## 3. Identification et description du problème
Les connectivité entre les machines est correcte comme le montre les commandes "ip a", "netstat -r" et "ping". Internet est aussi pingable, mais pas lorsqu'un nom de domaine est entré, indiquant une erreur dans la résolution du nom.
Le problème devient apparent lorsque la commande dig est utilisée : une erreur s'affiche expliquant que la communication a été refusé, avec l'ip adresse du server dhcp.

L'hypothèse la plus probable est que l'IP adresse du DNS dans le fichier de configuration du dhcp a été mal encodée et qu'il faut la corrigé. Et étant donné qu'aucun autre service a été modifié, ça ne peut venir que du DHCP.

## 4. Proposition de solution
La solution serait de vérifier le fichier de configuration du dhcp et il montre bien dans ce cas-ci que l'ip adresse du dns n'est pas la bonne. Il faut la changer.
<img width="833" height="583" alt="image" src="https://github.com/user-attachments/assets/2db240e0-4e0b-46dc-8d14-9b6589d1cfff" />

En la changeant, on voit bien qu'il n'y a plus l'erreur avec dig.
<img width="757" height="435" alt="image" src="https://github.com/user-attachments/assets/444c97ea-c0c9-445e-ab13-1e0d42c35b96" />
