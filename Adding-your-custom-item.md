To add your item to the spawn menu, first you have to use the `Add()` method like so:
# First way
### 
`public Dictionary<string, GameObject> TESTMOD;` 
### 
`TESTMOD = new Dictionary<string, GameObject>();`\
`TESTMOD.Add("bikebar",GameObject.Find("bikebar"));`\
`MscSpawnMenu.Add("bikebar", GameObject.Find("bikebar"),MscSpawnMenu.Categories.Other);`
# Second way
`MscSpawnMenu.Add("bikebar", GameObject.Find("bikebar"),MscSpawnMenu.Categories.Other);`
