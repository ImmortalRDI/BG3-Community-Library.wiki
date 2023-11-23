## **Effects**
Alright! You still with me? Good. Hope you didn't give up because we've finally reached the meat and potatoes where it all starts. Before we begin, however

![Explosions?!](https://i.imgur.com/l59NIZK.png)

This is where things are going to start to get really fun. Of course, this is also where it can get a little overwhelming. Remember that thing I said about **Patience**? Here's where you'll start to need it. However, that's why I'm here, to bore you to tears with my bad jokes and monotone guide. Let's do this.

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
><h2><ins><bold>NOTICE</bold></ins></h2>
***
At this point you can choose to either simply use the UUID you found and put it in your own Effect spot, or you can dig deeper. If you chose **Dig Deeper**, Continuie reading:
***
><h1>Warning!!!</h1>
***
**Make sure you have <ins><bold>INDEXED</bold></ins> the files before proceeding.**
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

Now we've finally come to the point where we are going to talk about [**MultiEffectInfos**](#multieffectinfos). Brace yourselves, this is going to be a completely regular, non-fear inducing ride.

#### **File Structure**<!-- omit from toc -->
Before we move on, let's discuss File Structure for the status or spell you want to make shinier. For the next step, you'll want to save your new file as a <b>.txt</b> in the folder shown below. You can name this file whatever you want, as long as it is saved as a <b>.txt</b>.

![SpellFileStructure](https://i.imgur.com/DSwDgvN.png)
