**1.** It is assumed, that your custom apperance is under custom DLC path.
If your mod just replaces vanilla model/entity, it will be simply used when user select the corresponding vanilla apperance.

**2.** Your custom entities should directly contain drawable components (CMeshComponent etc).
Entities which include another entities as appearances will not work (invisible).

**3.** If your entity _contains coloring entries_, you should give unic name to all colorized components.
I suggest you to use <modname> as unic prefix for component name.
Here is the list of [all vanilla component names](https://github.com/nikich340/w3.NewPlayerCharacters/blob/dev/_scripts/AllVanillaComponentNames.json) (you should not repeat any of them). If you don't have colorized components, you may ignore this requirement about components naming.

**4.** Custom _head entities_ should have CItemEntity class for mimic anims to work. Also, the name of the head entity should be unic too (`<modid>_h_01_wa__<actor name>.w2ent`, for example).
Also there should be 8 `toxic_<xxx>_<xxx>` effects inside head entity to correctly react on player intoxication. You can start with [this Orianna's head entity](https://github.com/nikich340/w3.NewPlayerCharacters/blob/dev/additional.dlc.post-cook/data/entities/heads/dlc_main/nr_h_01_wa__oriana.w2ent), which already meet all the requirements.  

For every effect make sure to change `h_<..>` component name (if you have changed it in CMeshComponent - not needed), and Diffuse, Ambient, Normal texture paths to new ones.
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/bd075725-ddfc-4380-a4aa-c77935268eae)
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/8b43627e-efdf-4e5e-a9e4-745acd2a18d0)

**5.** To let CPC mod know about your entities they should be described in json format. Here is the [example json](https://github.com/nikich340/w3.NewPlayerCharacters/blob/dev/_scripts/DLCCustom/dlcBsbahFringilla.json), which I made myself for [Bsbah's Fringilla Upgrade](https://www.nexusmods.com/witcher3/mods/9092). Here is the description of its params:
* **dlc_id** - id from your reddlc file (must be unic), used to check if dlc is installed
* **dlc_name_key** - localizedNameKey from your reddlc file, used to show localized dlc name
* **dlc_name_str** - english name of your dlc, used to show dlc name if it is not installed
* **dlc_author_nickname** - your nickname
* **dlc_link** - the link to let user know where to get your dlc, for example `nexusmods.com/witcher3/mods/<...>`
* **dlc_appearance_templates** - describes every apperance template in the following form:
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/3d710780-c369-4808-8a15-e1033e5c8f88)

    * where **rig** = `male`/`female`/`any`

    * where **slot** = `ENR_GSlotHead`/`ENR_RSlotHair`/`ENR_RSlotBody`/`ENR_RSlotTorso`/`ENR_RSlotArms`/`ENR_RSlotGloves`/`ENR_RSlotDress`/`ENR_RSlotLegs`/`ENR_RSlotShoes`/`ENR_RSlotMisc`.  Use the slot which matches best for the template, for example, usually `b_<...>` templates are body (all parts merged), and `t_<...>` are torso (upper body part etc. If your entity includes several parts, for example: gloves (hands) part and legs (then it's probably named as `ag_<...>`) then you with the bigger thing - `ENR_RSlotArms`. The meaning of slots is that there can be only one entity in a slot, except misc (used for items `i_<...>`). So, if user equip some entity with `ENR_RSlotLegs` slot, it will automatically remove old entity equipped in `ENR_RSlotLegs`.

    _optional params:_ 
    * **name_key** is `localisation_key_name` from your xml item defintion, if you have it. 
    * **equip_variant** is to indicate that this is the 2nd, 3rd variant of the same model, for example, when you have `t_01_cyberpunk_meshes.w2ent` and `t_01b_cyberpunk_meshes.w2ent`. There's no need to set equip_variant = 1.
    * **coloring** defines coloring entries for your template. You define only componentName (which must be unic - see step 3) and their color shifts in form: `[hue1, saturation1, luminance1, hue2, saturation2, luminance2]`. You can define only one coloring variant for component name per template. If you want to have more, you must copy this entity and rename it's colorized components (again, step 3). I understand that it's not convinient at all, but it's the only way to make colorized entities to work correctly on player entity (yes, all vanilla entities were replicated and their components were renamed for every coloring by me).

* **dlc_male_appearance_sets** / **dlc_female_appearance_sets** are optional, but defines ready-to-use appearance set, what is the most interesting for users. Here you are free to combine your custom and vanilla entities. Example:
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/b8593d98-cfb3-427f-bbf8-0c714270ea55)

    First, there is a set name which will be visible to user in setup scene. For every set all the entities are described just as a list, except the head - it must be defined with slot, to be recognized by script. The head here is processed vanilla fringilla head to match requirements from step 4. How to find this path? [Here is a special file](https://github.com/nikich340/w3.NewPlayerCharacters/blob/dev/_scripts/WKIT_rename_heads.txt) with vanilla paths pointing to CPC path. So, vanilla `characters/models/secondary_npc/fringilla/h_01_wa__fringilla.w2ent` matches the `dlc/dlcnewreplacers/data/entities/heads/vanilla_main/nr_h_01_wa__fringilla.w2ent` which must be used.

    You can also define _armor appearance set_, which doesn't change player's current head and hair (so you don't need to include head and hair entities in the list). To do this, simply add special `ARMOR_` prefix to the set name. If your armor set contains some helmet/hood and you need to remove player's hair but leave the head, use `ARMOR_NOHAIR_` prefix.
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/25da8ab3-7ce9-47b4-a141-59d0a9dfb00d)

**6.** After you are done, validate your json file ([here](https://jsonlint.com/) for example) and send it to me. On next CPC update I will include this json in building process and your custom dlc appearances will become available for users.

**P.S.** There is no way to include something in CPC setup scene and data entity without bothering me, so please don't hestitate to bother me with your jsons or questions :)