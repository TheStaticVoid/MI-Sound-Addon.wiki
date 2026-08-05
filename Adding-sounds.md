Sounds are loaded and used in the mod based on their RecipeType names. If you've added a new machine or multiblock, you've most likely already done this [here](https://github.com/AztechMC/Modern-Industrialization/blob/master/docs/ADDING_MACHINES.md#registering-a-recipe-type).

## Adding your sound
Sound files will be placed in the `kubejs/assets/mi_sound_addon/sounds` folder. If you do not have the `mi_sound_addon` and it's `sounds` subfolder, you will need to create them. Sound files must be placed within this `sounds` folder in a folder of their recipe type's namespace. If you're adding machines through MI, this will just be `modern_industrialization`, but if you're creating a mod and adding your own recipe types that are in a different namespace, you will have to make the folder corresponding to your namespace. For example, a custom machine added through MI's built-in methods will have its sound placed in the following directory `kubejs/assets/mi_sound_addon/sounds/modern_industrialization/your_recipe_type.ogg` Sound files must be in the `.ogg` file format. The name of the file in this location does not matter, as you will be defining the path to the resource in the next part, but it's recommended it matches the name of the machine you've added. The file name does need to be all lowercase however.

Additionally, in the `kubejs/assets/mi_sound_addon` directory, you will need to create a `sounds.json` file. THIS DOES NOT GO IN THE NAMESPACE FOLDER. It MUST go in the `mi_sound_addon` folder. The JSON must be of the corresponding format below:
```
{
  "your_namespace/your_custom_recipetype": {
    "category": "block",
    "sounds": [
      "mi_sound_addon:your_namespace/your_file_name"
    ]
  }
}
```
Please note that the path to your `.ogg` file does NOT include the extension and MUST be prefixed with `mi_sound_addon:your_namespace`.

Here is an example for a machine with the recipe type `coolinator` added through the default MI functionality:
```
{
  "modern_industrialization/coolinator": {
    "category": "block",
    "sounds": [
      "mi_sound_addon:modern_industrialization/coolinator"
    ]
  }
}
```

## Modifying duration and volume
By default, sounds are given a duration of `60 ticks` or `3 seconds`. However this time doesn't always match to your sound, to modify this, you can create a startup script in KubeJS using the `MISoundAddons.modifySounds` event. Here's an example of how to use that event in your startup script.
```
MISoundAddons.modifySounds(e => {
    e.modifyDuration("your_namespace:your_custom_recipetype", 20);
    e.modifyVolume("your_namespace:your_custom_recipetype", 0.75);
});
```

`modifyDuration` changes the duration in ticks, not seconds. (There are 20 ticks in 1 second). 

`modifyVolume` changes the volume of the sound, on a scale from `0.0 - 1.0`. (I think you can go above 1.0, but it can make the sound extremely loud, use with caution).

You can ommit the namespace part if the recipetype belongs to the `modern_industrialization` namespace.

## Adding custom generator sounds
If you add a custom generator through [MI's built in KubeJS implementation](https://github.com/AztechMC/Modern-Industrialization/blob/1.21.x/docs/ADDING_MACHINES.md#adding-a-single-block-generator), you can add a custom sound to it using the following startup script:
```
MISoundAddons.modifySounds(event => {
    event.registerGeneratorSound("your_namespace:your_generator_id", 20, 1.0);
});
```

Note that the parameters for this method are BlockId, SoundDuration, and SoundVolume. SoundDuration is in ticks (20 ticks per second). You will still need to add the sound as before for it to be recognized.