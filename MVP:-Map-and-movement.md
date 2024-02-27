First MVP will be the player map, displaying the various features


The tiles need the values Height(int {-256,256}), waterLevel(int {0,256}), Climate(int {0,8})

Fertility is calculated by waterLevel*(climate-(height/25+2)) Value is drawn by #trees
Any tiles where waterlevel > height is under water and should be painted HEX:aacfeb.



Height is displayed using colours: 
![image](https://user-images.githubusercontent.com/22809820/235360555-637fbf19-ee5f-4606-bd14-4c08ee092bce.png)


Height is displayed in the following colours (HEX - tileheight):
fffefe - 221-256
f9e7e7 - 206-220
f4cfcf - 191-205
efb7b7 - 176-190
eb9e9e - 161-175
e98484 - 146-160
e76b6b - 131-145
e65454 - 116-130
e6574d - 101-115
e77150 - 91-100
ea8f56 - 81-90
eeb05d - 71-80
f4d466 - 61-70
fdf970 - 51-60
e6ff70 - 41-50
caff6f - 31-40
b4ff6f - 21-30
aaff6f - 11-20
aaffa0 - 1-10

Temperature range is also identified using colour, with white for arctic - Blue for tundra - light blue for temperate - green for dedicious - ochre for mediteranean - Yellowish for dessert/Scrubland - Jungle 