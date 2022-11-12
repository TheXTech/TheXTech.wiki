# Memory emulator mapping reference
Since LunaScript inherited the memory commands and has a goal to allow old script made for original LunaDLL to work on TheXTech. Unlike original LunaDLL, there is only a part of the global variables is available for manipulation.

# Global memory
Absolute addresses of the SMBX binary global memory.
|  Mapped address | Internal field name | Data type | Description |
|:-------------:|:-------------------:|:---------:|--------------|
| 0x00B2504C     |  TakeScreen      | bool | Take a screenshot. Set this field to True. |
| 0x00B250D6     |  numLocked       | int32 | Number of locked doors. The number of additional BGOs added into the array together with locked doors. |
| 0x00B250E2     |  GamePaused      | bool | Read-only simulation of the `GamePaused` variable. Internally it's an enumeration. |
| 0x00B25134     |  LevelEditor     | bool | It's true when the built-in level editor is active. Can't be used by scripts. |
| 0x00B251E0     |  numStars        | int32 | The number of collected stars. |
| 0x00B25700     |  numWater        | int32 | Number of physical environment zones placed on the level. 
| 0x00B25724     |  StartLevel      | string | The next level to open after exiting current level. Can't be accessed through LunaScript. |
| 0x00B25728     |  NoMap           | bool | It's true when it's a hub-based episode without a world map. |
| 0x00B2572A     |  RestartLevel    | bool | If it's true, level will get restarted after player fails to play it. 
| 0x00B257A4     |  numTiles        | int32 | Number of terrain tiles placed on the world map. |
| 0x00B257A6     |  numScenes       | int32 | Number of sceneries placed on the world map. |
| 0x00B258E0     |  numWorldPaths   | int32 | Number of path cells placed on the world map. |
| 0x00B258E2     |  numWarps        | int32 | Number of warp entries placed on a current level. |
| 0x00B25956     |  numBlock        | int32 | Number of blocks placed on a current level. |
| 0x00B25958     |  numBackground   | int32 | Number of background objects placed on a current level.  |
| 0x00B2595A     |  numNPCs         | int32 | Total number of NPCs on a current level. |
| 0x00B2595E     |  numPlayers      | int32 | Number of playable characters walking on a current level. |
| 0x00B25960     |  numWorldLevels  | int32 | Number of level entrances placed on the world map. |
| 0x00B25980     |  numWorldMusic   | int32 | Number of music boxes placed on the world map. |
| 0x00B2C5A8     |  Coins         | int32 | Number of coins that player holds. |
| 0x00B2C5AC     |  Lives         | int32 | Amount of lives that player has. |
| 0x00B2C624     |  WorldName         | string | Name of episode. Can't be accessed through LunaScript. |
| 0x00B2C62C     |  PSwitchTime       | int32 | P-Switch timer |
| 0x00B2C62E     |  PSwitchStop       | int32 | Stop watch timer |
| 0x00B2C630     |  PSwitchPlayer     | int32 | Player array index who started the P-Switch mechanism. |
| 0x00B2C684     |  FrameSkip         | bool | When it's true, the frame-skipping mechanism will be enabled. |
| 0x00B2C87C     |  Physics.NPCPSwitch   | int32 | Duration of the P-Switch effect in 1/65 of seconds (the duration of one in-game frame). |
| 0x00B2C880     |  MenuCursor        | int32 | Currently selected main menu item at the main menu. |
| 0x00B2C882     |  MenuMode         | int32 | Current main menu mode identifier. |
| 0x00B2C894     |  BlocksSorted     | bool | Read-only simulation of the `BlocksSorted` variable. Always true. |
| 0x00B2C8B4     |  FreezeNPCs        | bool | When it's true, all NPC logic will be suspended. Used by a stopwatch effect. |
| 0x00B2C8C4     |  Cheater    | bool | This variable gets true when player types any cheat code. When it's true, a player is unable to save the game.|
| 0x00B2C8E4     |  Score         | int32 | The number of points earned by the player, is show in the HUD. |
| 0x00B2C906     |  maxStars         | int32 | Total stars available in the current episode. |
| 0x00B2D6BC     |  SharedCursor.X         | double | Mouse cursor position X. |
| 0x00B2D6C4     |  SharedCursor.Y         | double | Mouse cursor position Y. |
| 0x00B2D6CC     |  SharedCursor.Primary   | bool | Gets true when a left mouse button gets pressed down. |
| 0x00B2D6D0     |  MenuMouseRelease       | bool | Gets true for one frame after the mouse button got released. |
| 0x00B2D6D2     |  SharedCursor.Move      | bool | Gets true after the mouse got moved after the previous frame. |
| 0x00B2D710     |  numEvents         | int32 | Number of events added into the current level. |
| 0x00B2D734     |  noSound         | bool | It's true when the sound engine is disabled. |

# Location_t structure
This is a structure used to hold coordinates and speed values. Used multiple times below. All addresses are relative to the base address of the structure field location at the Player_t or NPC_t.

|  Mapped address | Internal field name | Data type | Description |
|:-------------:|:-------------------:|:---------:|--------------|
| 0x00     |  Location_t::X         | double | Position X |
| 0x08     |  Location_t::Y         | double | Position Y |
| 0x10     |  Location_t::Height         | double | Height of object |
| 0x18     |  Location_t::Width         | double | Width of object |
| 0x20     |  Location_t::SpeedX         | double | Speed X in pixels per 1/65 of the second. |
| 0x28     |  Location_t::SpeedY         | double | Speed Y in pixels per 1/65 of the second. |

# Controls_t structure
This is a structure used to hold the state of control. All addresses are relative to the base address of the structure field location at the Player_t.

|  Mapped address | Internal field name | Data type | Description |
|:-------------:|:-------------------:|:---------:|--------------|
| 0x00     |  Controls_t::Up         | bool | UP key is pressed. |
| 0x02     |  Controls_t::Down         | bool | DOWN key is pressed. |
| 0x04     |  Controls_t::Left         | bool | LEFT key is pressed. |
| 0x06     |  Controls_t::Right         | bool | RIGHT key is pressed. |
| 0x08     |  Controls_t::Jump         | bool | JUMP key is pressed. |
| 0x0A     |  Controls_t::AltJump         | bool | ALT-JUMP key is pressed. |
| 0x0C     |  Controls_t::Run         | bool | RUN key is pressed. |
| 0x0E     |  Controls_t::AltRun         | bool | ALT-RUN key is pressed. |
| 0x10     |  Controls_t::Drop         | bool | DROP key is pressed. |
| 0x12     |  Controls_t::Start         | bool | START key is pressed. |

# Player memory
Relative addresses of the Player_t structure used for playable characters.

|  Mapped address | Internal field name | Data type | Description |
|:-------------:|:-------------------:|:---------:|--------------|
| 0x00000000     |  Player_t::DoubleJump         | bool |  |
| 0x00000002     |  Player_t::FlySparks         | bool |  |
| 0x00000004     |  Player_t::Driving         | bool |  |
| 0x00000006     |  Player_t::Quicksand         | int32 |  |
| 0x00000008     |  Player_t::Bombs         | int32 |  |
| 0x0000000a     |  Player_t::Slippy         | bool |  |
| 0x0000000c     |  Player_t::Fairy         | bool |  |
| 0x0000000e     |  Player_t::FairyCD         | int32 |  |
| 0x00000010     |  Player_t::FairyTime         | int32 |  |
| 0x00000012     |  Player_t::HasKey         | bool |  |
| 0x00000014     |  Player_t::SwordPoke         | int32 |  |
| 0x00000016     |  Player_t::Hearts         | int32 |  |
| 0x00000018     |  Player_t::CanFloat         | bool |  |
| 0x0000001a     |  Player_t::FloatRelease         | bool |  |
| 0x0000001c     |  Player_t::FloatTime         | int32 |  |
| 0x00000020     |  Player_t::FloatSpeed         | float32 |  |
| 0x00000024     |  Player_t::FloatDir         | int32 |  |
| 0x00000026     |  Player_t::GrabTime         | int32 |  |
| 0x00000028     |  Player_t::GrabSpeed         | float32 |  |
| 0x0000002c     |  Player_t::VineNPC         | double |  |
| 0x00000034     |  Player_t::Wet         | int32 |  |
| 0x00000036     |  Player_t::WetFrame         | bool |  |
| 0x00000038     |  Player_t::SwimCount         | int32 |  |
| 0x0000003a     |  Player_t::NoGravity         | int32 |  |
| 0x0000003c     |  Player_t::Slide         | bool |  |
| 0x0000003e     |  Player_t::SlideKill         | bool |  |
| 0x00000040     |  Player_t::Vine         | int32 |  |
| 0x00000042     |  Player_t::NoShellKick         | int32 |  |
| 0x00000044     |  Player_t::ShellSurf         | bool |  |
| 0x00000046     |  Player_t::StateNPC         | int32 |  |
| 0x00000048     |  Player_t::Slope         | int32 |  |
| 0x0000004a     |  Player_t::Stoned         | bool |  |
| 0x0000004c     |  Player_t::StonedCD         | int32 |  |
| 0x0000004e     |  Player_t::StonedTime         | int32 |  |
| 0x00000050     |  Player_t::SpinJump         | bool |  |
| 0x00000052     |  Player_t::SpinFrame         | int32 |  |
| 0x00000054     |  Player_t::SpinFireDir         | int32 |  |
| 0x00000056     |  Player_t::Multiplier         | int32 |  |
| 0x00000058     |  Player_t::SlideCounter         | int32 |  |
| 0x0000005a     |  Player_t::ShowWarp         | int32 |  |
| 0x0000005c     |  Player_t::GroundPound         | bool |  |
| 0x0000005e     |  Player_t::GroundPound2         | bool |  |
| 0x00000060     |  Player_t::CanPound         | bool |  |
| 0x00000062     |  Player_t::ForceHold         | int32 |  |
| 0x00000064     |  Player_t::YoshiYellow         | bool |  |
| 0x00000066     |  Player_t::YoshiBlue         | bool |  |
| 0x00000068     |  Player_t::YoshiRed         | bool |  |
| 0x0000006a     |  Player_t::YoshiWingsFrame         | int32 |  |
| 0x0000006c     |  Player_t::YoshiWingsFrameCount         | int32 |  |
| 0x0000006e     |  Player_t::YoshiTX         | int32 |  |
| 0x00000070     |  Player_t::YoshiTY         | int32 |  |
| 0x00000072     |  Player_t::YoshiTFrame         | int32 |  |
| 0x00000074     |  Player_t::YoshiTFrameCount         | int32 |  |
| 0x00000076     |  Player_t::YoshiBX         | int32 |  |
| 0x00000078     |  Player_t::YoshiBY         | int32 |  |
| 0x0000007a     |  Player_t::YoshiBFrame         | int32 |  |
| 0x0000007c     |  Player_t::YoshiBFrameCount         | int32 |  |
| 0x000000с0     |  Player_t::YoshiTongue | [Location_t](#location_t-structure) | Begin of the YoshiTongue structure. Offset of Yoshi's tongue relative to player. See Location_t referrence above. You should add the Location_t address to 0x80 to get the valid address of this sub-structure's field. |
| 0x000000b0     |  Player_t::YoshiTongueX         | float32 |  |
| 0x000000b4     |  Player_t::YoshiTongueLength         | int32 |  |
| 0x000000b6     |  Player_t::YoshiTonugeBool         | bool |  |
| 0x000000b8     |  Player_t::YoshiNPC         | int32 |  |
| 0x000000ba     |  Player_t::YoshiPlayer         | int32 |  |
| 0x000000bc     |  Player_t::Dismount         | int32 |  |
| 0x000000be     |  Player_t::NoPlayerCol         | int32 |  |
| 0x000000с0     |  Player_t::Location | [Location_t](#location_t-structure) | Begin of the Location structure. Absolute position of player. See Location_t referrence above. You should add the Location_t address to 0xC0 to get the valid address of this sub-structure's field. |
| 0x000000f0     |  Player_t::Character         | int32 |  |
| 0x000000f2     |  Player_t::Controls | [Controls_t](#controls_t-structure) | Begin of the Controls structure. State of player's controls. See Controls_t referrence above. You should add the Location_t address to 0xF2 to get the valid address of this sub-structure's field. |
| 0x00000106     |  Player_t::Direction         | int32 |  |
| 0x00000108     |  Player_t::Mount         | int32 |  |
| 0x0000010a     |  Player_t::MountType         | int32 |  |
| 0x0000010c     |  Player_t::MountSpecial         | int32 |  |
| 0x0000010e     |  Player_t::MountOffsetY         | int32 |  |
| 0x00000110     |  Player_t::MountFrame         | int32 |  |
| 0x00000112     |  Player_t::State         | int32 |  |
| 0x00000114     |  Player_t::Frame         | int32 |  |
| 0x00000118     |  Player_t::FrameCount         | int32 |  |
| 0x0000011c     |  Player_t::Jump         | int32 |  |
| 0x0000011e     |  Player_t::CanJump         | bool |  |
| 0x00000120     |  Player_t::CanAltJump         | bool |  |
| 0x00000122     |  Player_t::Effect         | int32 |  |
| 0x00000124     |  Player_t::Effect2         | double |  |
| 0x0000012c     |  Player_t::DuckRelease         | bool |  |
| 0x0000012e     |  Player_t::Duck         | bool |  |
| 0x00000130     |  Player_t::DropRelease         | bool |  |
| 0x00000132     |  Player_t::StandUp         | bool |  |
| 0x00000134     |  Player_t::StandUp2         | bool |  |
| 0x00000136     |  Player_t::Bumped         | bool |  |
| 0x00000138     |  Player_t::Bumped2         | float32 |  |
| 0x0000013c     |  Player_t::Dead         | bool |  |
| 0x0000013e     |  Player_t::TimeToLive         | int32 |  |
| 0x00000140     |  Player_t::Immune         | int32 |  |
| 0x00000142     |  Player_t::Immune2         | bool |  |
| 0x00000144     |  Player_t::ForceHitSpot3     | bool |  |
| 0x00000146     |  Player_t::Pinched1         | int32 |  |
| 0x00000148     |  Player_t::Pinched2         | int32 |  |
| 0x0000014a     |  Player_t::Pinched3         | int32 |  |
| 0x0000014c     |  Player_t::Pinched4         | int32 |  |
| 0x0000014e     |  Player_t::NPCPinched         | int32 |  |
| 0x00000150     |  Player_t::m2Speed         | float32 |  |
| 0x00000154     |  Player_t::HoldingNPC         | int32 |  |
| 0x00000156     |  Player_t::CanGrabNPCs         | bool |  |
| 0x00000158     |  Player_t::HeldBonus         | int32 |  |
| 0x0000015a     |  Player_t::Section         | int32 |  |
| 0x0000015c     |  Player_t::WarpCD         | int32 |  |
| 0x0000015e     |  Player_t::Warp         | int32 |  |
| 0x00000160     |  Player_t::FireBallCD         | int32 |  |
| 0x00000162     |  Player_t::FireBallCD2         | int32 |  |
| 0x00000164     |  Player_t::TailCount         | int32 |  |
| 0x00000168     |  Player_t::RunCount         | float32 |  |
| 0x0000016c     |  Player_t::CanFly         | bool |  |
| 0x0000016e     |  Player_t::CanFly2         | bool |  |
| 0x00000170     |  Player_t::FlyCount         | int32 |  |
| 0x00000172     |  Player_t::RunRelease         | bool |  |
| 0x00000174     |  Player_t::JumpRelease         | bool |  |
| 0x00000176     |  Player_t::StandingOnNPC         | int32 |  |
| 0x00000178     |  Player_t::StandingOnTempNPC         | int32 |  |
| 0x0000017a     |  Player_t::UnStart         | bool |  |
| 0x0000017c     |  Player_t::mountBump         | float32 |  |
| 0x00000180     |  Player_t::SpeedFixY         | float32 |  |

# NPC memory
Relative addresses of the Player_t structure used for non-playable characters.

