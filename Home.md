# **Mentor**

-   -  **Mentor (Μέντωρ)** : MCU de contrôle et sécurité du P.A., se connecte à Alexandrie (mais pas à Alexi2C). Mentor est chargé de contrôler la tension, température, courant, puissance directe et réfléchie, ventilation de l'amplificateur de puissance. C'est un développement de ON7EQ. Format 5x10cm

  *N.B. : Le pcb Mentor a été dessiné il y a près de 10 ans. Depuis, Kjell Karlsen LA2NI et Laurence Barker G8NJJ, ont développé une chaine d'amplification utilisant des transistors de puissance LDMoS, chaîne qui bien sur, possède sa propre  ["protection board"](https://github.com/F6ITU/K_PA_Protec)*
   

[![](https://wiki.electrolab.fr/images/thumb/7/70/Mentor_axono_tof.JPG/300px-Mentor_axono_tof.JPG)](https://wiki.electrolab.fr/File:Mentor_axono_tof.JPG)

[![](https://wiki.electrolab.fr/skins/common/images/magnify-clip.png)](https://wiki.electrolab.fr/File:Mentor_axono_tof.JPG "Enlarge")

carte prototype Mentor

[![](https://wiki.electrolab.fr/images/thumb/3/3f/Mentor_run_small.jpg/800px-Mentor_run_small.jpg)](https://wiki.electrolab.fr/File:Mentor_run_small.jpg)

[![](https://wiki.electrolab.fr/skins/common/images/magnify-clip.png)](https://wiki.electrolab.fr/File:Mentor_run_small.jpg "Enlarge")

Mentor, carte contrôleur d'ampli à transistors MOS de puissance, lors des tests fonctionnels

  

**Schéma**  

[![](https://wiki.electrolab.fr/images/thumb/6/6f/Mentor_schem.PNG/600px-Mentor_schem.PNG)](https://wiki.electrolab.fr/File:Mentor_schem.PNG)

[![](https://wiki.electrolab.fr/skins/common/images/magnify-clip.png)](https://wiki.electrolab.fr/File:Mentor_schem.PNG "Enlarge")

Cliquez sur le document pour l'agrandir

  

  
**Principe de fonctionnement**

Mentor est le fruit du travail d’ON7EQ. La description complète du circuit est disponible [[http://www.qsl.net/on7eq/projects/arduino_sspa.htm](http://www.qsl.net/on7eq/projects/arduino_sspa.htm)  sur sa page QSL.net ]

Le code originel est disponible  [sur ce même site](http://www.qsl.net/on7eq/arduino_sketch/SSPA_V08.pde), et une version modifiée par John Melton G0ORX est régulièrement mise à jour dans la section « download » d’Apache Labs, sous la dénomination  [8000DLE FRONT PANEL LCD Firmware](https://apache-labs.com/instant-downloads.html)

   Il existe deux versions de la carte Mentor : 
   - La V2.0 est destinée aux utilisateurs de SDR série OpenHPSDR version "open" ou "Apache Labs"
   - La V3.0 est à usage général, plus particulièrement adaptée aux utilisateurs de carte de contrôle W6PQL. Cette version ajoute la mesure et le contrôle
     des rails 12 et 24V qui ne sont pas nécessaires dans la version "Hermes et dérivés" 

De manière lapidaire, une série de capteurs situés l'amplificateur linéaire lui-même (température, courant, tension...-ou toute autre extension, telle que la  [carte de contrôle de W6PQL](http://www.w6pql.com/amplifier_control_board.htm)  - mesure la tension et courant d’alimentation, la puissance du signal HF direct et réfléchi ainsi que la température de n’importe quel amplificateur de puissance. Ces informations se présentent sous la forme de tensions variables selon l’état de la mesure, situées entre 0 et 5V (0 et 3V pour ce qui concerne la mesure de puissance).

Le travail de Mentor consiste principalement à mesurer ces tensions et vérifier qu’elles restent dans les limites des points de consigne définis par l’utilisateur -quelques notions de lecture et de modification de code Arduino sont donc nécessaires pour « customiser » le programme. En cas de dépassement d’une cote d’alerte, le relais de contrôle du « push to talk » (signal « TX_RX_RLY » provenant du connecteur J4 d’Alexandrie et allant vers l’amplificateur) s’ouvre immédiatement et interdit toute émission par coupure de la tension de Bias, afin de protéger les transistors du final.

Les données mesurées -Temp., REFL, FWD, U et I- sont affichées sur un LCD 4 lignes 40 caractère, vendu notamment par  [Artronic, en Pologne](http://www.artronic.com.pl/o_produkcie.php?id=1088?), ou par  [Kamami](http://kamami.com/lcd-4x40/179238-lcd-ac-4004b-biw-wb-e6.html).

Une feuille de caractéristiques de cet afficheur, difficile à trouver sur Internet, est précieusement  [conservée par ON7EQ sur son site](http://www.qsl.net/on7eq/pdf/4x40_lcd_display_datasheet.pdf)

  
Mais revenons à la carte Mentor. Les tensions FWD et REFL sont également récupérées sur le connecteur J4 d’Alexandrie (qui ne sert que d'intermédiaire passif avec le coupleur moyenne puissance Thémis) ou d'une carte coupleur plus conséquente située dans le boitier du SSPA, pour être réexpédiées vers les sorties 7 et 9 de J1/Alexandrie. Ainsi, la carte principale (Hermes, Angelia, Orion…)pourra prendre en compte la valeur de la puissance et du ROS et permettre au logiciel client -PowerSDR, LinHPSDR, Metis- d’afficher les valeurs en question sur cette interface.

Le ventilateur du P.A. est directement contrôlé en PWM par le port D5 de l’Arduino, tamponné par un FET N Accessoirement, un buzzer est excité lorsque l’un des niveaux d’alarme est dépassé.

  
**BOM**

La BOM est disponible  [au format CSV](https://github.com/F6ITU/Mentor/blob/master/Mentor.csv)

  
**Github/Gerber**

[https://github.com/F6ITU/Mentor](https://github.com/F6ITU/Mentor)

**Réalisation**

Le temps de montage estimé est d’environ une petite heure.

 Trois erreurs entachent le masque de soie de la première version (pcb bleu) de cette carte
 - Les fils d'alimentation 12 V sont inversés... l'inscription 12V est en face du contact GND et l'inscription GND en face du picot 12 V (connecteur J1)
 - Les sortie vers l'afficheur DB4 et DB5 sont interverties (croiser les fils conduisant vers l'afficheur)
 - TOUTES les inscriptions de J2 sont à intervertir, du bas vers le haut. En partant coté relais, les contacts doivent être étiquetés comme suit : 
   TX/RX Status/TXRX_rly/+12V/Gnd/REFL/FWD

Ces erreurs sont corrigées sur la version V2.0 du pcb. Comme il ne s'agit que de hiatus purement esthétiques, cela n'affecte pas le fonctionnement de Mentor.

Des composants passifs standard peuvent convenir, à l'exception des ferrites découplées protégeant les entrées de l'Arduino, lesquelles ne sont pas courantes dans un atelier radioamateur. Mais des perles ferrites conventionnelles peuvent convenir.

Il est vivement conseillé de souder en priorité tous les passifs de petite taille avant d’installer les connecteurs de raccordement ou le support de l’Arduino. Ceci est particulièrement important pour ce qui concerne les ferrites découplées NFM41PC204F1H3L et les composants situés sous l’Arduino.

**Astuce de montage** : L'afficheur 4x40 n'étant pas particulièrement économique, nous ne saurions conseiller de prendre toutes les mesures nécessaires pour 
éliminer tout risque d'inversion de polarité.

Deux méthode pour y parvenir.

- Soit l'on utilise un connecteur IDC 2x9 mâle et femelle avec détrompeur 
 (mais la finesse des câbles plats pour IDC s'accorde mal avec les contacts à sertir 
 des connecteurs kk coté Arduino)
- Soit l'on soude une double rangée de brochez HE10 sur l'afficheur, le connecteur coté câble 
 utilisant une prise Dupont avec contacts femelles carrés à sertir, et l'on profite que 
 la broche 16 de l'afficheur soit inutilisée pour en faire un détrompeur.

**Programmation :**

Une fois le code original récupéré et adapté à la configuration matérielle de chacun, ne pas oublier de copier la bibliothèque de fonction de l'afficheur dans le répertoire "libraries" de l'IDE Arduino.

Le source n'appelle pas de commentaires particuliers.

[![](https://wiki.electrolab.fr/images/thumb/5/51/Mentor_boot_small.jpg/800px-Mentor_boot_small.jpg)](https://wiki.electrolab.fr/File:Mentor_boot_small.jpg)

[![](https://wiki.electrolab.fr/skins/common/images/magnify-clip.png)](https://wiki.electrolab.fr/File:Mentor_boot_small.jpg "Enlarge")

Sur ce modèle, une plaque métallique de blindage (pcb simple face) a été vissé derrière l'afficheur, afin de limiter les rayonnements indésirables de l'afficheur, et surtout supporter la carte Mentor de manière à raccourcir la longueur de la nappe de raccordement entre le LCD et le microcontroleur.

  

**Intégration :**

Lorsque l'amplificateur est logé dans le même coffret que le SDR et l'ensemble Alexiares, la carte "Capteurs" Télémaque (ou son équivalent) est connectée sur J4 de Mentor, et un câble relie Alexandrie à Mentor via J2 (gestion de la commutation émission/réception et récupération des tensions du coupleur HF)

Lorsque l'amplificateur est extérieur au boitier contenant le SDR et l'ensemble de filtrage, la situation est un peu plus compliquée.

-   La liaison entre la carte Themis et J2 d'Alexandrie doit être supprimée, un autre câble doit relier J2 et un connecteur extérieur "accessoires" (le mieux étant la prise dB25 reliée également à J6 qui permet de commuter les filtres de l'amplificateur externe)
-   le câble coaxial sortant de Themis (PS_Out) et bouclant sur PS_Feedback -récupération du signal d'émission par le circuit de prédistorsion "pure signal"- doit également être supprimé
-   Mentor et Télémaque et un coupleur Thémis de puissance sont logés dans le boitier de l'amplificateur.
-   Télémaque est relié à Mentor via J4
-   J2 doit, d'une part, recevoir les tensions du coupleur Thémis de puissance situé en sortie de SSPA, et d'autre part aboutir au connecteur "accessoire" provenant de l'extérieur. J2 peut ainsi recevoir la commande d'alternat TX/RX et émettre vers Alexandrie les tensions FWD et REFL.

  

**Utilisations annexes**

Mentor n'est pas nécessairement lié à l'ensemble Alexiares/Alexandrie. Il peut être intégré dans tout projet d'amplificateur de puissance à transistor. Il est compatible avec la carte de contrôle SSPA de W6PQL. Avec une carte capteur telle que Telemaque, elle peut également superviser un ampli EB104.RU.

