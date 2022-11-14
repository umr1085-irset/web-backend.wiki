## Irset viewer web backend
Le genomics viewer est composé d’une partie back (django + base sql) qui permet de gérer les données et d’une partie front (en react Js) qui permet de gérer le fonctionnement de l’interface. C’est le même back qui permet d’alimenter les trois différents fronts correspondants aux applications HuDeCA, RGV et Uncover.

## Source code

Le code source de l’application se trouve sur le github de l’umr 1085 : 
·	Back : https://github.com/umr1085-irset/web-backend
·	Front : https://github.com/umr1085-irset/web-front 

Pour le back, il y a une branche master correspondant à ce qui est en production et une branche develop qui permet de gérer les développpements en cours (cette branche est mergée avec la master lors des mises en prod). Pour le front, il y a une branche master et une branche dev par viewer (hudeca/dev et hudeca/master, RGV/dev et RGV/master, Uncover/dev et Uncover/master)

![image](https://user-images.githubusercontent.com/6310987/201718293-bc8c5bda-58e8-43ef-a64d-bc34c34f56e2.png)

Exemple : faire : git clone lien-git-a-copier  (exemple : git clone https://github.com/umr1085-irset/web-front.git)

## A propos du backend

Le backend est un fork du [cookiecutter-django](https://github.com/cookiecutter/cookiecutter-django)
Pour plus dinformation sur son utilisation vous pouvez vous référer à la [documentation](https://cookiecutter-django.readthedocs.io/en/latest/)
