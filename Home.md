# Exercices de troubleshooting DHCP
* Auteur : Espion_Charles
* Date : 11/11/2026
* Usage IAGs :+1: 

## 1. Bug report
Le bug s'est produit sûr des machines de type Linux.

Le bug s'est produit à la suite de modification au niveau du server DHCP.

Le bug est que les machines ne peuvent plus se connecter à internet, alors qu'elles le devraient.

## 2. Collecte de symptômes
La première commande effectuée est la commande ip a sur les différentes machines (direction, atelier, dhcp et resolver). Cette commande montre que les différentes machines ont soit des ip dans le range du dhcp (direction et atelier : [192.168.0.10 ; 192.168.0.100]) soit on leurs ip respectives (dhcp : 192.168.0.1 et resolver : 192.168.0.2).

La seconde commande effectuée est la commande netstat -r sur les machines prédemment citée. L'output de cette commande nous montre que la default-gateway est bien au niveau de l'interface du routeur (192.168.0.254).

La troisième commande utilisée est ping <ip_address> au niveau des différentes machines. Toutes les machines peuvent ping les un les autres et internet. Mais une erreur se produit lorsque un nom de domaine est inscrit. L'erreur est de type "ping: www.google.com: temporary failure in name resolution"

La quatrième command utilisée est dig qui elle montre un élément non attendu. DIG est une DNS lookup utility, et son output dans ce cas-ci est la suivante ";; communication error to 192.168.0.1#53: connection refused". Cet output montre que l'IP adresse du DNS n'est pas la bonne, étant donné qu'elle indique 192.168.0.1 au lieu de 192.168.0.2.
<img width="685" height="210" alt="image" src="https://github.com/user-attachments/assets/09deae9b-d0ea-46d3-9343-f9e9206fe95d" />


## Identification et description du problème
Les connectivité entre les machines est correcte comme le montre les commandes "ip a", "netstat -r" et "ping". Internet est aussi pingable, mais pas lorsqu'un nom de domaine est entré, indiquant une erreur dans la résolution du nom.
Le problème devient apparent lorsque la commande dig est utilisée : une erreur s'affiche expliquant que la communication a été refusé, avec l'ip adresse du server dhcp.

L'hypothèse la plus probable est que l'IP adresse du DNS dans le fichier de configuration du dhcp a été mal encodée et qu'il faut la corrigé.

## 4. Proposition de solution
La solution serait de vérifier le fichier de configuration du dhcp et il montre bien dans ce cas-ci que l'ip adresse du dns n'est pas la bonne. Il faut la changer.
En la changeant, on voit bien qu'il n'y a plus d'erreur avec dig.