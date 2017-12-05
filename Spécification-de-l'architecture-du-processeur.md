# Simulateur net-list

On choisira quel simulateur on utilisera quand on aura eu des retours de Timothy.

# Architecture du microprocesseur

On s'est mis d'accord pour faire une architecture qui est la forme d'une MIPS.

On se basera sur la version MIPS 1 pour coder notre micro-processeur.

Est-ce qu'on choisit de faire un micro-processeur compatible MIPS ? Ou faire une MIPS avec des modifications qui nous semblent intelligentes ?

On pourrait rajouter des opérations qui nous semblent intéressantes (Subi : soustraction immédiate...)

On devra sûrement aussi coder une petite partie qui fait du graphique (carte graphique).
Qui servira en fait juste à afficher les chiffres de l'heure qui défile et des dates qui défilent.

Ce que nous devons choisir :

* Choix de la taille des mots, raison : 32 bits (sinon après c'est trop pour ce qu'on veut en faire et 16 bits c'est trop peu pour contenir des instructions intéressantes).

* Mémoire (taille, indexation) : contient le programme, peut être la partie graphique et les mots clés des différents calendriers.

* Caches ? Pour quelles parties du programme ? Taille ? : Il nous faudra des caches ou registres spéciaux pour retenir les secondes, les minutes, les heures, les jours (de la semaine, numero), les mois (de même), les années.

# Modifications de la MIPS dans notre projet

On pourrait rajouter une opération Subi, des opérations modulo 24,60 aussi.

On pourrait réserver certains registres pour garder en mémoire très proche les heures, date ect...

# Programme de montre digital

A faire plus tard

Il nous faut deux modes : un mode de défilement le plus rapide possible et un mode de défilement normal.

# Fonctionnalité en plus

On voudrait coder des calendriers un peu spéciaux : calendriers républicain, grégorien, musulman, maya, égyptien, romain...

Cette fonctionnalité va nous demander d'optimiser les opérations modulo