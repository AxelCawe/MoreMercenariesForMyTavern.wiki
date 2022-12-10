
***
# Customizing Spawn Pools
![image](https://user-images.githubusercontent.com/119555523/206728066-3a320bc9-959a-4980-805b-76aa78a12c42.png)

# Handling Errors
Error logs from this mod will be generated at

```Documents\Mount and Blade II Bannerlord\Configs\ModSettings\MoreMercenariesForMyTavern\error.txt```

# Adding more types of mercenaries to be spawned

Firstly, open up your file explorer and navigate to the following folder:

`
Documents\Mount and Blade II Bannerlord\Configs\ModSettings\MoreMercenariesForMyTavern
`

You may simply copy and paste the directory and paste the above code into the file directory path:

![image](https://user-images.githubusercontent.com/119555523/206725104-aabf98ab-c828-4b2a-9857-18e371e75c1a.png)

If the folder does not exist, ensure that you ran the game once with the mod loaded!

Once you opened the folder, you should be seeing a "Entities" folder.

![image](https://user-images.githubusercontent.com/119555523/206725399-104358d8-d57d-4f85-94b5-cb5a3608abd0.png)

Open up the folder and you should be seeing a MinorTroops.xml file

![image](https://user-images.githubusercontent.com/119555523/206725569-b495025f-5f2b-4640-afe2-4e88dbff1e12.png)

Proceed to copy and paste the "MinorTroops.xml" file and rename it to whatever you see fit! For this guide, I will be renaming it to "Tutorial.xml"

![image](https://user-images.githubusercontent.com/119555523/206725808-7a9cbb84-7cbd-4e49-bc6d-69196813f192.png)

Delete everything inside and replace it with the following:

```<?xml version="1.0"?>
<ArrayOfCustomMercenaryDataTypeDefinition xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <CustomMercenaryDataTypeDefinition>
        <TroopID>legion_of_the_betrayed_tier_1</TroopID>
        <IsGlobalSpawn>false</IsGlobalSpawn>
        <CultureSpawns>
            <string>empire</string>
        </CultureSpawns>
    </CustomMercenaryDataTypeDefinition>
</ArrayOfCustomMercenaryDataTypeDefinition>
```

What the above code does is that it adds "legion_of_the_betrayed_tier_1" which is the in-game troop "Hastati" into the spawning pool of the mod.

Now lets proceed to add "legion_of_the_betrayed_tier_2" which is the in-game troop "Principes".

```
  <CustomMercenaryDataTypeDefinition>
    <TroopID>legion_of_the_betrayed_tier_2</TroopID>
    <IsGlobalSpawn>false</IsGlobalSpawn>
    <CultureSpawns>
      <string>empire</string>
    </CultureSpawns>
  </CustomMercenaryDataTypeDefinition>
```

Add the above code such that it looks like this:

![image](https://user-images.githubusercontent.com/119555523/206726933-5148763a-11c5-4f06-b710-4e56b7b9630c.png)

And now you have added 2 troops into the spawn pool!

Note that finishing this tutorial will do nothing as the troops "legion_of_the_betrayed_tier_1" and "legion_of_the_betrayed_tier_2" are already in MinorTroops.xml !

You may delete the Tutorial.xml file or repurpose it to add your new troops!
***
