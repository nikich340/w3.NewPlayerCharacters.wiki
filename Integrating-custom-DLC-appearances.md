**1.** It is assumed, that your custom apperance is under custom DLC path.
If your mod just replaces vanilla model/entity, it will be simply used when user select the corresponding vanilla apperance.

**2.** Your custom entities should directly contain drawable components (CMeshComponent etc).
Entities which include another entities as appearances will not work (invisible).

**3.** If your entity _contains coloring entries_, you should give unic name to all colorized components.
I suggest you to use <modname> as unic prefix for component name.
Here is the list of all vanilla component names (you should not repeat any of them): [https://github.com/nikich340/w3.NewPlayerCharacters/blob/dev/_scripts/AllVanillaComponentNames.json](https://github.com/nikich340/w3.NewPlayerCharacters/blob/dev/_scripts/AllVanillaComponentNames.json)
If you don't have colorized components, you may ignore this requirement about naming.

**4.** Custom head entities should have CItemEntity class for mimic anims to work.
Also there should be 8 `toxic_<xxx>_<xxx>` effects inside head entity to correctly react on player intoxication.
For every effect make sure to change `h_<..>` component name (if you have changed it in CMeshComponent - not needed), and Diffuse, Ambient, Normal texture paths to new ones.
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/bd075725-ddfc-4380-a4aa-c77935268eae)
![image](https://github.com/nikich340/w3.NewPlayerCharacters/assets/11496531/8b43627e-efdf-4e5e-a9e4-745acd2a18d0)

