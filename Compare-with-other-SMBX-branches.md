
***

**THIS PAGE IS A WIP DRAFT**

***


**TheXTech** - is the independent branch of the SMBX Engine with its own unique features, own advantages, and own disadvantages. This page should explain all differences between TheXTech compared to other SMBX branches.

## Super Mario Bros. X 1.3
The first implementation of the SMBX engine. It was made with Visual Basic 6. TheXTech is the directive port made from it with rewriting all code into C++ using cross-platform libraries and methods. All new updates made on TheXTech were are extending the functionality and stabilizing. So, TheXTech is a direct continuation of the SMBX 1.3 branch with its own path.

## Super Mario Bros. X2
The extension mod over SMBX 1.3 was made as an attempt to resolve the fragmentation around LunaLua and additions, making the organized and united project, founded by Horikawa Otane in 2016'th year. Generally, it's a big hack over the original SMBX executable taken from SMBX 1.3 package, using the DLL Injection method and direct address assembly hacks.

## Super Mario Bros. X By 38A
SMBX-38A - The alternative SMBX Engine implementation made by Chinese developer 5438A38A and released in 2015th year. It's a fully different implementation made from scratch and it has different everything: physics, most of the workflow logic, and functionality.

## Functionality comparison
This table lists features were available at every branch of SMBX:

| Feature                     | SMBX 1.3   | SMBX-38A  |    SMBX-X2    | TheXTech | Moondust Engine |
|-----------------------------|------------|-----------|---------------|----------|-----------------|
|                             | First SMBX |   Chinese | LunaLua Hack  | C++ Port |  Generic engine |
|     **General features**    |            |           |               |          |                 |
| Mixer X sound library       |      -     |     +     |       +       |     +    |        +        |
| PNG custom graphics         |      -     |     +     |       +       |     +    |        +        |
| PGE-X Level File (LVLX)     |      -     |     -     |       +       |     +    |        +        |
| PGE-X World File (WLDX)     |      -     |     -     |       -       |     +    |        +        |
| music.ini                   |      -     |     -     |       +       |     +    |        +        |
| sounds.ini                  |      -     |     -     |       +       |     +    |        +        |
| Player calibration INI      |      -     |     -     |       +       |     +    |        +        |
| Scripting support           |      -     | TeaScript | Lua, Autocode |     -    |       Lua       |
|      **Level features**     |            |           |               |          |                 |
| More than 21 section        |      -     |     -     |       -       |     +    |        +        |
| Vertical section wrap       |      -     |     +     |       +       |     +    |        +        |
| Portal warps                |      -     |     +     |       +       |     +    |        +        |
| Cannon pipes                |      -     |     +     |       ?       |     +    |        +        |
| Two-way warps               |      -     |     +     |       +       |     +    |        +        |
| BGO Z-Layer/Offset          |      -     |     -     |   Partially*  |     +    |        +        |
| Warp on-enter event         |      -     |     +     |       -       |     +    |        +        |
| Warp custom stars message   |      -     |     +     |       -       |     +    |        +        |
| Multiple checkpoints        |      -     |     +     |      +**      |     +    |        +        |
|      World map features     |            |           |               |          |                 |
| Custom music for boxes      |      -     |     +     |       -       |     +    |        +        |
| Custom directory for maps   |      -     |     -     |       -       |     +    |        +        |
| World map layers and events |      -     |     +     |       -       |     -    |        -        |