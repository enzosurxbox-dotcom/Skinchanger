SKIN CHANGER - Forge 1.12.2
===========================
UTILISATION
 1. Mets tes skins .png (64x64 ou 64x32) dans  .minecraft/customskins/
    (un nom finissant par _slim.png utilise le modèle à bras fins "Alex")
 2. En jeu, appuie sur K (touche modifiable dans Options > Contrôles).
 3. Clique sur un skin : il est appliqué immédiatement.
 Le dernier skin choisi est restauré à la prochaine connexion.

COMPILER
 1. Télécharge le MDK Forge 1.12.2 (14.23.5.2860) sur files.minecraftforge.net
 2. Remplace son dossier src/ et son build.gradle par ceux de ce projet
 3. Java 8 (JDK) requis, puis :   gradlew setupDecompWorkspace   puis   gradlew build
 4. Le .jar est dans build/libs/
