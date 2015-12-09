# Tutorials:

## Adding a sound to an GameObject in Unity

## Exporting a NewAtlantis_OBJECT
In a Unity3D project (which includes the NewAtlantis_SDK):
- Create an GameObject using standard Unity components, standard NA scripts from the [NewAtlantis_SDK](https://github.com/jonlab/NewAtlantis)
- Include everything in a single parent GameObject (create empty and put all in except light, cameras …)
- Give a proper name to the Parent GameObject
- Create a prefab with the Parent GameObject (drag and drop in the Asset tab)
- Right click / Export a Na_AssetBundle dans Dossier Bundles (this menu item will only appear if the NewAtlantis_SDK is installed)
- If not already created; create an empty folder within your unity3D project project/Bundles (next to the Assets folder)
This folder will gather all your Na_AssetBundles and will make them visible from the viewer to upload them to the platform.

Na_object optimisation:
* Check that your NA_OBJECT does never weigh more than 7Mo and preferably less, for the smallest OBJECTS will work best.
* Convert .wav files in mp3 (192kbs is a good quality sound mp3)
* Set the roll offs and max distance of all audio sources preferably to the limits or surrounding of the OBJECTS, unless you want your OBJECT to be heard far away.
* Reduce the size of your textures to 256pix
* add Cartel to present your work (see Cartel description)
* add Activate/deactivate, start and stop all sounds







! pas de camera et pas de light (surtout pas directional)
## Importing it into a NewAtlantis SPACE

## Sharing and playing with guests


# Examples:
Playing a sound on collision

Triggering a sound on entering a zone

Using reverberation

Mixing loops
