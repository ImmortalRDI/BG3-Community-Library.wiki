# **Visual Effects** <!-- omit from toc -->
Also known as VFX. You generally find these as UUIDS you attach to data nodes such as `"PrepareEffect"`, `"CastEffect"`, and so on. Now, these are all things created by Larian, but did you know, you can create your very own visual styles for your spells, statuses and much more? Now...before you go all

![Not Readin' Em](https://i.imgur.com/jgZhvkd.png)

Stay tuned to learn more!

***
# **Table of Contents** <!-- omit from toc -->
1. [**Introductions**](#introductions)
2. [**Getting Started**](#getting-started)
   1. [**Requirements**](#requirements)
   2. [**Baldur's Gate 3**](#baldurs-gate-3)
   3. [**BG3ModManager**](#bg3modmanager)
   4. [**lslib**](#lslib)
   5. [**BG3-Modders-Multitool**](#bg3-modders-multitool)
   6. [**VSCode**](#vscode)
   7. [**Notepad++**](#notepad)
   8. [**Something to Apply the Effect to**](#something-to-apply-the-effect-to)
   9. [**MultiEffectInfos**](#multieffectinfos)
   10. [**RootTemplate**](#roottemplate)
   11. [**merged**](#merged)
3. [**Effects**](#effects)
4. [**MultiEffectInfos**](#multieffectinfos-1)
5. [**Root Templates**](#root-templates)
6. [**Merged Files**](#merged-files)
7. [**LSFX Files**](#lsfx-files)
8. [**Hot Testing**](#hot-testing)
9. [**Advanced Tips**](#advanced-tips)
10. [**Useful Resources**](#useful-resources)
11. [**Summary**](#summary)


## **Introductions**
It's me, ***ImmortalRD***, the Coolest Custom VFX guy around! Ok, I'm only joking, but never-the-less, I am here today to teach you how to create your very own visual effects for your spells, statuses and more. In case you're worried I lack the qualifications to teach you jack, diddly OR squat, you can find some of my work as referenced:
- [**Whispers of the Divine - Aasimar Race**](https://www.nexusmods.com/baldursgate3/mods/4159/) by [**Tripsadin**](https://www.nexusmods.com/baldursgate3/users/121922323)

    Created Transformation Effects for Harbinger Wings spell
- [**Followers of Zerthimon - Githzerai**](https://www.nexusmods.com/baldursgate3/mods/3460) by [**KazSuhra**](https://www.nexusmods.com/baldursgate3/users/129454108)

    Created Effects for Psychic Lance Spell

- [**Mythical Power**](https://www.nexusmods.com/baldursgate3/mods/4095?tab=posts) by [**ImmortalRD**](https://www.nexusmods.com/users/1601537)

Now, hopefully, you are sufficiently convinced that I might be able to help guide you through this seemingly arduous task. Moving on to our next topic:

## **Getting Started**
Alright, let's get started with creating your very own visual effects? What? You're feeling overwhelmed by all of the things you might need, and so forth? Relax, take a deep breath. I got you. Just take a look below on what you'll need to get started making the best darned effects this side of the (Insert Location Here). Go check it out.
### **Requirements**
*   [**Baldur's Gate 3**](https://baldursgate3.game/) by [**Larian Studios**](https://larian.com/)
*   [**BG3ModManager**](https://github.com/LaughingLeader/BG3ModManager) by [**LaughingLeader**](https://github.com/LaughingLeader)
*   [**lslib**](https://github.com/Norbyte/lslib/releases) by [**Norbyte**](https://github.com/Norbyte)
*   [**BG3-Modders-Multitool**](https://github.com/ShinyHobo/BG3-Modders-Multitool) by [**ShinyHobo**](https://github.com/ShinyHobo)
*   [**VSCode**](https://code.visualstudio.com/), [**Notepad++**](https://notepad-plus-plus.org/) or any other text/code editor.
*   A spell, Status, Passive, Equipment, etc that you want to apply visual effects to.
*   A [**MultiEffectInfos**](#multieffectinfos) File AND/OR  A [**RootTemplate**](#root-templates) File
*   A [**_merged**](#merged-files) File
*   An [**lsfx**](#lsfx-files) File
*   <ins>**Patience**</ins>
*   <ins>**Imagination**</ins>
### [**Baldur's Gate 3**](https://baldursgate3.game/)
If you managed to find your way here on accident, this is a visual effects tutorial page for the game [**Baldur's Gate 3**](https://baldursgate3.game/) by [**Larian Studios**](https://larian.com/). So, without this masterpiece of a video game, none of this would even be possible, or matter.
### [**BG3ModManager**](https://github.com/LaughingLeader/BG3ModManager)
To begin any sort of modding, whether or creating mods or playing the game with them, you will need this handy dandy mod manager tool by [**LaughingLeader**](https://github.com/LaughingLeader). This fantastic tool helps organize your active and inactive mods all in the comfort of a single application.
### [**lslib**](https://github.com/Norbyte/lslib/releases)
This wonderful tool, created by [**Norbyte**](https://github.com/Norbyte), will be needed for a variety of things, from paking mods and  [**LSFX Files**](#lsfx-files), to [**Hot Testing**](#hot-testing). You will be using this tool a lot.
### [**BG3-Modders-Multitool**](https://github.com/ShinyHobo/BG3-Modders-Multitool)
This brilliant little doodaad is a must have for any modder on the go. Created by [**ShinyHobo**](ShinyHobo), it will allow you to accomplish a variety of tasks. Using  [**lslib**](https://github.com/Norbyte/lslib/releases) to handle functions, this allows you to pack your mod, search base game files, generate UUIDs and more.
### [**VSCode**](https://code.visualstudio.com/)
This is a text/code editor that you will need to get anything done. It is my preferred editor.
### [**Notepad++**](https://notepad-plus-plus.org/)
This is another option for code editing. It does mostly the same thing as [**VSCode**](https://code.visualstudio.com/), only with a different layout and color scheme. Pick one, or another of your choice.
### **Something to Apply the Effect to**
This can be anything from a spell, status, passive, weapon, armor or more. The possibilities are endless! Well, not really, but there are a lot of possibilities.
### [**MultiEffectInfos**](#multieffectinfos)
This is an .lsf file that contains a collection of effects, attached to different things for different reasons. All gathered together in a neat little package, that comes with a UUID. We'll get more into that later.
### [**RootTemplate**](#root-templates)
This is similar to a [**MultiEffectInfos**](#multieffectinfos) in that it can contain various Visual effects. However, there are some major differences that we will discuss momentarily.
### [**merged**](#merged-files)
This, quite simply, is the games reference point. It will tell your [**MultiEffectInfos**](#multieffectinfos), [**RootTemplate**](#root-templates) and other stuff where to look for the [**lsfx**](#lsfx-files). More on that after these messages from our Sponsors </Play_30Minute_Advertisement(PreperationH).>
>### [**.lsfx**](#lsfx-files)
This is the core. You will find all of the bits and pieces associated with a particular VFX File. I'll tell you why it's so important in a bit.
>### <ins>**Patience**</ins>
You're going to need this. One, because this can end up being time consuming. But also, you have to put up with my awful jokes if you want to get through the rest of this tutorial.

![BadTime](https://i.imgur.com/9mi8c0b.png)
>### <ins>**Imagination**</ins>
If you didn't really have this, you probably wouldn't have read this far in the first place, so congratulations, you're about ready to make some magic!
>### **Final Requirement Notes**
Alright, now that you know everything you need, we can finally move on to the next stage of my plan for world domi-...crap, wrong post. I mean let's get you on your way to making fun visual effects:
## **Effects**
Alright! You still with me? Good. Hope you didn't give up because we've finally reached the meat and potatoes where it all starts. Before we begin, however

![Explosions?!](https://i.imgur.com/l59NIZK.png)

This is where things are going to start to get really fun. Of course, this is also where it can get a little overwhelming. Remembner that thing I said about **Patience**? Here's where you'll start to need it. However, that's why I'm here, to bore you to tears with my bad jokes and monotone guide. Let's do this.

Alright, the first thing you're going to want is a spell, status, passive, or whatever it is you want to attach an effect to. The general idea is to find a spell or status with an effect you like, and get the UUID from the particular status you like. In the case of this tutorial, we'll use Black Hole as our visual effect:

```
new entry "Target_TAD_BlackHole"
type "SpellData"
data "SpellType" "Target"
using "Target_TADPOLE"
data "Cooldown" "OncePerShortRest"
data "SpellProperties" "Force(-6, TargetToEntity, Neutral, false, true);GROUND:ApplyStatus(SELF,TAD_BLACK_HOLE_AURA,100,5)"
data "TargetRadius" "18"
data "AreaRadius" "9"
data "SpellRoll" "not SavingThrow(Ability.Intelligence, SourceSpellDC())"
data "SpellSuccess" "ApplyStatus(TAD_BLACK_HOLE_SLOW,100,1)"
data "TargetConditions" "not Self() and not Ally()"
data "AoEConditions" "Character() and not Self() and Enemy()"
data "Icon" "TadpoleSuperPower_BlackHole"
data "DisplayName" "he71b1f23gc2bdg45f0g99c1g9f476ec396b6;2"
data "Description" "h3a37227bgeba3g476egbb82gfcbbfc2eca6e;7"
data "ExtraDescription" "hb90e7fe5g9771g40d3gbffcg91bcbcb61856;1"
data "TooltipAttackSave" "Intelligence"
data "TooltipStatusApply" "ApplyStatus(TAD_BLACK_HOLE_SLOW,100,1)"
data "CastSound" "Spell_Cast_Tadpole_BlackHole_L1to3"
data "TargetSound" "Spell_Impact_Tadpole_BlackHole_L1to3"
data "SpellAnimation" "f94542d9-a79c-478a-92de-573cead9260e,,;,,;24894b2d-ae8c-4bd3-8dab-d75a3c83c710,,;d5efa641-3b51-4824-a0bd-96ae047aeb19,,;bd339475-d2b5-46e8-8d0c-9f2ad6a91328,,;,,;7a28f440-1b0b-4a18-96a8-3767959b601a,,;,,;,,"
data "VerbalIntent" "Control"
data "HitAnimationType" "MagicalNonDamage"
data "SpellAnimationIntentType" "Peaceful"
data "TargetEffect" "becd29e0-0520-4842-b8d9-a1a46ac87ab9"
data "PositionEffect" "94280a3f-4d08-453d-be6a-1a3282d46db1"
data "Sheathing" "Sheathed"
```

Here we want the:

 `data "PositionEffect" "94280a3f-4d08-453d-be6a-1a3282d46db1"`
***
><h2><ins><bold><font color="Yellow">NOTICE</font></bold></ins></h2>
***
At this point you can choose to either simply use the UUID you found and put it in your own Effect spot, or you can dig deeper. If you chose **Dig Deeper**, Continuie reading:
***
><h1><font color="Red">Warning!!!</h1></font>
***
**Make sure you have <font color="Yellow"><ins><bold>INDEXED</bold></ins></font> the files before proceeding.**
***

From here, you would want to use [**BG3-Modders-Multitool**](https://github.com/ShinyHobo/BG3-Modders-Multitool) to index search the highlighted.



Again, we're using:

`data "PositionEffect" "94280a3f-4d08-453d-be6a-1a3282d46db1"`

With [**BG3-Modders-Multitool**](https://github.com/ShinyHobo/BG3-Modders-Multitool)  open, click the Search Index button.

![IndexSearch](https://i.imgur.com/O4xqbYm.png)

A new window will pop up, with a search bar and some other buttons. Insert the UUID we selected into the Search Bar, and Click Search Files. For now, leave the selection options at All.

![IndexSearch2](https://i.imgur.com/NdJ9yeI.png)

With this particular effect, our search will pull up 2 results. The spell we pulled from, and the [**MultiEffectInfos**](#multieffectinfos).

![ConvertOpen](https://i.imgur.com/yBVQ6gE.png)

## **MultiEffectInfos**
## **Root Templates**
## **Merged Files**
## **LSFX Files**
## **Hot Testing**
## **Advanced Tips**
## **Useful Resources**
## **Summary**