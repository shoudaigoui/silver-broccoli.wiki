# Remarques préliminaires

L'objectif est de créer un langage assembleur qui soit facile à manipuler et à convertir en langage machine.

Le langage machine doit correspondre exactement aux spécifications de MIPS 1.

Les noms des instructions doivent être ceux qui sont donnés dans la documentation.

Il faudra être capable de charger le programme obtenu dans la ROM.


# Propositions

Je propose la spécification suivante, mais j'aimerais obtenir votre accord (ou désaccord) avant de commencer à travailler sur l'assembleur.

Les noms des commandes seront repris du jeu d'instructions donné.

Les opérations seront appelées de la forme suivante : _op arg1,arg2,..._ avec une instruction par ligne.

Les registres seront notés avec $, comme dans la documentation, et les constantes seront notées simplement par des entiers.

Les constantes peuvent également être passées sous la forme _0b\<binaire\>_.

Il faudra éventuellement ajouter, dans l'assembleur et dans le processeur lui-même, la gestion de l'affichage, mais il faudra demander plus de détails sur ceci pendant la séance d'aide au projet de la rentrée. (9 janvier)

Je propose également la convention suivante sur les extensions de fichiers :

_.mj_   - Fichiers MiniJazz

_.net_  - Net-lists

_.mips_ - Assembleur MIPS

_.rom_  - ROM à charger par notre processeur (généralement produite par l'assembleur)

_.ram_  - RAM à charger par notre processeur