# Tutorials:

## Adding a sound to an GameObject in Unity

## Exporting a NewAtlantis_OBJECT
In a Unity3D project (which includes the NewAtlantis_SDK):
- Create an GameObject using standard Unity components, standard NA scripts from the [NewAtlantis_SDK](https://github.com/jonlab/NewAtlantis)
- Include everything in a single parent GameObject (create empty and put all in except light, cameras …)
- Give a proper name to the Parent GameObject
- Create a prefab with the Parent GameObject (drag and drop in the Asset tab)

Composants de mise en forme et d’optimisation:
*  add Cartel
*  add Activate/deactivate, start and stop all sounds

! pas de camera et pas de light (surtout pas directional)

	Right click / Export a Na AssetBundle dans Dossier Bundles
!!! Dossier projet lambda/Bundles (à coté du dossier Assets)

Verifier poids du fichier .unity3D > 7Mo

Console / Open editor Log (voir ce qui prend de la place en mémoire)
* Convertir les fichier .wav en .mp3 (192 Mbs)

## Importing it into a NewAtlantis SPACE

## Sharing and playing with guests


# Examples:
Playing a sound on collision

Triggering a sound on entering a zone

Using reverberation

Mixing loops
