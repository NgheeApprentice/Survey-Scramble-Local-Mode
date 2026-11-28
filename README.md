## So, you're hungry for some more Survey Scramble content, I see?
This mod aims to provide all news ways to interact with list and category content in The Jackbox Survey Scramble; through accessing more categories than typically viable, creating your own locally-based trivia lists, or even looking back at old historic content. So what does this mod have to offer?

# Local Mode
An all new separate mode accessible on the main menu screen! Simply choose that mode for play to access a completely separate content pool featuring new categories with locally-based list content!
### Featuring nine new categories:
- NgheeApprentice's Jackbox "Tierlist"
- Bible Books by Word Count (NIV) / Books of the Bible (Speed alternative)
- Bee Movie Words
- Survey Scramble Answers
- Popular Subreddits
- Common Passwords
- 2-Letter Scrabble Words
- Steam Tags
- The Alphabet (list for testing purposes)
### But remember, Local Mode is a proof-of-concept! We need *you* to create some content!
Look, making good content for this mode is a lot of work, especially if you make it a manual endeavour. That's why there isn't a lot of content here on release. But that's where I pass the torch onto you! I should hopefully have made it relatively accessible to mod in custom content of your own, and I hope to create the space for you guys in the community to create custom lists for this mode and keeps its legacy alive. Again, it's a lot of work to make a list for this game, but I hope that you can find some inspiration. "So how do I make my own content for this mode?" Stick around to find out (or figure it out on your own, I'm not your dad).

# Restored Betas of Dares and Dash
Remember when Dares had a more varied scoring system and when Dash featured nothing but a black screen and some poorly drawn horses? Now, you can finally resivit these beta versions of Dares and Dash whenever you want! In the lobby, these are named 'BetterOrWorse' and 'HorseRace' respectively. Oh, and one more thing. This old version of Dash? I've made it actually playable! Now you can truly experience what peak horse gameplay has to offer!

These beta game modes are compatible with Local Mode, as with every other game mode. These beta game modes are accessible if you have a valid `"betaFormatsKey"` in your jbg.config.jet, and if, in the same file, the new parameter `"addLaunchBetaFormats"` is set to `"true"`.

## "So what else is new?"
Why, some new settings of course to customise your gameplay with list content in the *vanilla* game! (not Local Mode)

# Settings
All of these new settings can be found under the new 'Modifications' tab in the settings menu. All of the settings below are 'toggles.'
|Setting|Description|
|-|-|
|Lenient Category Pool|Allows play of all categories with online data as of 18/10/25, the most recent list update. Works best with English locales.|
|Ignore Up-To-Date Content Priority|When enabled, the most-voted category for play will always be selected unless completely unplayable, regardless of the state of list data in each category.|
|Historic List Content|When playing on United States English, uses oldest known surviving list content from the demo. Limits total categories to 136.|
|True HorseRace Experience|Bugs the controller in the beta HorseRace game mode, ignoring all player input; accurate to behaviour on launch.|
|Remove Bounce from Lobby|Removes Bounce from the lobby carousel. Ideal for playing Tour or Pick For Me over livestream, or if you just don't like Bounce.|

As you can likely deduce, these first three settings have by far the most pronounced effect on the United States English locale (en-US). The effect the first two settings have on your game likely won't be very noticeable outside of the English locales, but still provide some benefits, and the Historic List Content setting is disabled on every other locale. However, on the English locales, the Lenient Category Pool setting will massively increase the amount of unique categories you can find in the voting segment for regular play.

As for the *True HorseRace Experience* setting, this was added purely for historic preservation. Realistically, you're not going to want this turned on in most scenarios, but it's there to bring a more *accurate* representation of the beta version of Dash. The *Remove Bounce from Lobby* setting was also added specifically for my livestreaming purposes, but can also serve to pacify all the Bounce haters when playing Tour or Pick For Me.



## Installing this mod
As with installing any mod, *it is strongly recommended that you backup any files you plan to replace and/or modify.*
All files in this mod start off in the game's main directory, `.\The Jackbox Survey Scramble\games\BigSurvey`. From there, if a file in this mod lives in a folder, particularly with the content files, follow the specified directories in this repository, and place them in their respective position in your game's main directory.
### Files to *replace*:
- `BigSurvey.swf`
- `Localization.json`
- `menu.jet`
- `settings.json`
- `.\content\manifest.jet`
- `.\swf\bigsurvey_menu.swf`
- `.\swf\bigsurvey_background.swf`
- `.\TalkshowExport\project\data\F_38077.swf`
- `.\TalkshowExport\project\data\F_38085.swf`
- `.\TalkshowExport\project\data\F_38205.swf`
- `.\TalkshowExport\project\data\start.swf`

*It is strongly recommended that you backup any files you plan to replace and/or modify.*

### Files to *add*:
- `.\content\en\BigSurveyListDemo.jet`
- `.\content\{locale}\BigSurveyListLocal.jet`
- `.\content\{locale}\BigSurveyQuestionLocal.jet`
- `.\swf\bigsurvey_horse_race_beta.swf`
- `.\TalkshowExport\project\data\F_3841800.swf`
- `.\TalkshowExport\project\data\F_3850300.swf`

The {locale} tag refer to the content locales you wish to play in. All the required files for the English locale (en) are provided. If you wish to play Local Mode in any additional locales, you will need to create versions of these files for these additional locales on your own. Feel free to copy the English files as a base and make your own changes from there if you wish.

### *jbg.config.jet* modification:
For the restored betas of Dares and Dash (BetterOrWorseBeta and HorseRaceBeta respectively) and the *Lenient Category Pool* setting to function properly, the following parameters need to be added to your jbg.config.jet file (stored in `.\The Jackbox Survey Scramble\games\BigSurvey`)
```
"addLaunchBetaFormats":"true",
"betterOrWorseBetaStartingNumRounds":"1",
"betterOrWorseBetaScoreRounding":"50",
"betterOrWorseBetaChooseTimerExtendedInSec":"40",
"betterOrWorseBetaTrappedReward":"2000",
"betterOrWorseBetaBoxOutBonus":"500",
"betterOrWorseBetaEdgeBuffer":"20",
"betterOrWorseBetaWorseScoreMultiplier":"0.5",
"betterOrWorseBetaEscapedReward":"2000",
"betterOrWorseBetaScoreMinMultiplier":"0.5",
"betterOrWorseBetaScoreMaxMultiplier":"2.0",
"betterOrWorseBetaChooseTimerInSec":"20",
"horseRaceBetaGuessTimerInSec":"15",
"horseRaceBetaGuessTimerExtendedInSec":"25",
"horseRaceBetaNumColumns":"12",
"nonLenientIdsde":["104805_de-DE","105457_de-DE","105480_de-DE","105497_de-DE","105498_de-DE","105525_de-DE","105526_de-DE","105527_de-DE","105528_de-DE","105529_de-DE","105530_de-DE","105531_de-DE","105532_de-DE","105533_de-DE","105534_de-DE","105535_de-DE","105536_de-DE","105555_de-DE","105556_de-DE","105557_de-DE","105558_de-DE","105559_de-DE","105560_de-DE","105561_de-DE","105562_de-DE","105563_de-DE","105564_de-DE","105565_de-DE","105566_de-DE","105567_de-DE","105568_de-DE","105569_de-DE","105570_de-DE","105571_de-DE","105572_de-DE","105573_de-DE","105574_de-DE","105575_de-DE","105576_de-DE","105577_de-DE","105578_de-DE","105579_de-DE","105580_de-DE","105581_de-DE","105582_de-DE","105583_de-DE","105584_de-DE","105585_de-DE","105586_de-DE","105587_de-DE","105588_de-DE","105589_de-DE","105590_de-DE","105591_de-DE","105592_de-DE","105593_de-DE","105594_de-DE","105595_de-DE","105596_de-DE","105597_de-DE","TR-104574_de-DE","TR-104982_de-DE","TR-105465_de-DE","TR-105471_de-DE","TR-105477_de-DE"],
"nonLenientIdsen-US":["105473","105475","105476","105477","105478","105479","105481","105483","105484","105485","105486","105501","105529","105530","105531","105532","105533","105534","105535","105536","105556","105558"],
"nonLenientIdsen-GB":["104570","104572","104573","104575","104578","104796","104797","104803","104912","104917","104919","104921","104923","104925","104926","104929","104930","104952","104965","105447","105448","105449","105454","105455","105457","105458","105460","105462","105463","105466","105467","105472","105473","105476","105478","105480","105481","105495","105496","105497","105529","105530","105531","105532","105533","105534","105535","105536","105556","105558","105561","105565","105597"],
"nonLenientIdsen-AU":["104569","104570","104571","104572","104573","104575","104792","104795","104796","104797","104799","104803","104816","104917","104919","104921","104923","104926","104929","104930","104939","104945","104951","104952","104961","104975","104976","104978","104988","104989","104990","105444","105447","105452","105455","105457","105458","105460","105461","105463","105466","105472","105473","105475","105478","105480","105481","105495","105529","105530","105531","105532","105533","105534","105535","105536","105556","105558","105561","105565","105597"],
"nonLenientIdses":["104575_es-ES","104578_es-ES","104792_es-ES","104793_es-ES","104803_es-ES","104805_es-ES","104809_es-ES","104810_es-ES","104816_es-ES","104817_es-ES","104912_es-ES","104926_es-ES","104955_es-ES","104956_es-ES","104959_es-ES","104989_es-ES","104993_es-ES","105444_es-ES","105447_es-ES","105457_es-ES","105458_es-ES","105461_es-ES","105473_es-ES","105480_es-ES","105497_es-ES","105498_es-ES","105525_es-ES","105526_es-ES","105527_es-ES","105528_es-ES","105529_es-ES","105530_es-ES","105531_es-ES","105532_es-ES","105533_es-ES","105534_es-ES","105535_es-ES","105536_es-ES","105555_es-ES","105556_es-ES","105557_es-ES","105558_es-ES","105559_es-ES","105560_es-ES","105561_es-ES","105562_es-ES","105563_es-ES","105564_es-ES","105565_es-ES","105566_es-ES","105567_es-ES","105568_es-ES","105569_es-ES","105570_es-ES","105571_es-ES","105572_es-ES","105573_es-ES","105574_es-ES","105575_es-ES","105576_es-ES","105577_es-ES","105578_es-ES","105579_es-ES","105580_es-ES","105581_es-ES","105582_es-ES","105583_es-ES","105584_es-ES","105585_es-ES","105586_es-ES","105587_es-ES","105588_es-ES","105589_es-ES","105590_es-ES","105591_es-ES","105592_es-ES","105593_es-ES","105594_es-ES","105595_es-ES","105596_es-ES","105597_es-ES","TR-104574_es-ES","TR-104982_es-ES","TR-105465_es-ES","TR-105471_es-ES","TR-105477_es-ES"],
"nonLenientIdses-XL":["104578_es-XL","104793_es-XL","104796_es-XL","104803_es-XL","104805_es-XL","104816_es-XL","104912_es-XL","104917_es-XL","104926_es-XL","104959_es-XL","104961_es-XL","104988_es-XL","104993_es-XL","105443_es-XL","105444_es-XL","105447_es-XL","105457_es-XL","105463_es-XL","105466_es-XL","105472_es-XL","105473_es-XL","105480_es-XL","105481_es-XL","105495_es-XL","105496_es-XL","105497_es-XL","105498_es-XL","105525_es-XL","105526_es-XL","105527_es-XL","105528_es-XL","105529_es-XL","105530_es-XL","105531_es-XL","105532_es-XL","105533_es-XL","105534_es-XL","105535_es-XL","105536_es-XL","105555_es-XL","105556_es-XL","105557_es-XL","105558_es-XL","105559_es-XL","105560_es-XL","105561_es-XL","105562_es-XL","105563_es-XL","105564_es-XL","105565_es-XL","105566_es-XL","105567_es-XL","105568_es-XL","105569_es-XL","105570_es-XL","105571_es-XL","105572_es-XL","105573_es-XL","105574_es-XL","105575_es-XL","105576_es-XL","105577_es-XL","105578_es-XL","105579_es-XL","105580_es-XL","105581_es-XL","105582_es-XL","105583_es-XL","105584_es-XL","105585_es-XL","105586_es-XL","105587_es-XL","105588_es-XL","105589_es-XL","105590_es-XL","105591_es-XL","105592_es-XL","105593_es-XL","105594_es-XL","105595_es-XL","105596_es-XL","105597_es-XL","TR-104574_es-XL","TR-104982_es-XL","TR-105465_es-XL","TR-105471_es-XL","TR-105477_es-XL"],
"nonLenientIdsfr":["104575_fr-FR","104578_fr-FR","104803_fr-FR","104805_fr-FR","104809_fr-FR","104810_fr-FR","104814_fr-FR","104817_fr-FR","104912_fr-FR","104926_fr-FR","104955_fr-FR","104961_fr-FR","104975_fr-FR","104988_fr-FR","104989_fr-FR","104993_fr-FR","104995_fr-FR","105447_fr-FR","105455_fr-FR","105457_fr-FR","105458_fr-FR","105461_fr-FR","105478_fr-FR","105479_fr-FR","105480_fr-FR","105497_fr-FR","105498_fr-FR","105525_fr-FR","105526_fr-FR","105527_fr-FR","105528_fr-FR","105529_fr-FR","105530_fr-FR","105531_fr-FR","105532_fr-FR","105533_fr-FR","105534_fr-FR","105535_fr-FR","105536_fr-FR","105555_fr-FR","105556_fr-FR","105557_fr-FR","105558_fr-FR","105559_fr-FR","105560_fr-FR","105561_fr-FR","105562_fr-FR","105563_fr-FR","105564_fr-FR","105565_fr-FR","105566_fr-FR","105567_fr-FR","105568_fr-FR","105569_fr-FR","105570_fr-FR","105571_fr-FR","105572_fr-FR","105573_fr-FR","105574_fr-FR","105575_fr-FR","105576_fr-FR","105577_fr-FR","105578_fr-FR","105579_fr-FR","105580_fr-FR","105581_fr-FR","105582_fr-FR","105583_fr-FR","105584_fr-FR","105585_fr-FR","105586_fr-FR","105587_fr-FR","105588_fr-FR","105589_fr-FR","105590_fr-FR","105591_fr-FR","105592_fr-FR","105593_fr-FR","105594_fr-FR","105595_fr-FR","105596_fr-FR","105597_fr-FR","TR-104574_fr-FR","TR-104982_fr-FR","TR-105465_fr-FR","TR-105471_fr-FR","TR-105477_fr-FR"],
"nonLenientIdsit":["104570_it-IT","104575_it-IT","104578_it-IT","104793_it-IT","104803_it-IT","104805_it-IT","104943_it-IT","104945_it-IT","104951_it-IT","104961_it-IT","104979_it-IT","104980_it-IT","104988_it-IT","104989_it-IT","104993_it-IT","104996_it-IT","104998_it-IT","105428_it-IT","105429_it-IT","105447_it-IT","105454_it-IT","105457_it-IT","105458_it-IT","105461_it-IT","105480_it-IT","105497_it-IT","105498_it-IT","105525_it-IT","105526_it-IT","105527_it-IT","105528_it-IT","105529_it-IT","105530_it-IT","105531_it-IT","105532_it-IT","105533_it-IT","105534_it-IT","105535_it-IT","105536_it-IT","105555_it-IT","105556_it-IT","105557_it-IT","105558_it-IT","105559_it-IT","105560_it-IT","105561_it-IT","105562_it-IT","105563_it-IT","105564_it-IT","105565_it-IT","105566_it-IT","105567_it-IT","105568_it-IT","105569_it-IT","105570_it-IT","105571_it-IT","105572_it-IT","105573_it-IT","105574_it-IT","105575_it-IT","105576_it-IT","105577_it-IT","105578_it-IT","105579_it-IT","105580_it-IT","105581_it-IT","105582_it-IT","105583_it-IT","105584_it-IT","105585_it-IT","105586_it-IT","105587_it-IT","105588_it-IT","105589_it-IT","105590_it-IT","105591_it-IT","105592_it-IT","105593_it-IT","105594_it-IT","105595_it-IT","105596_it-IT","105597_it-IT","TR-104574_it-IT","TR-104982_it-IT","TR-105465_it-IT","TR-105471_it-IT","TR-105477_it-IT"],
"nonLenientIdspt-BR":["104570_pt-BR","104578_pt-BR","104793_pt-BR","104796_pt-BR","104803_pt-BR","104805_pt-BR","104810_pt-BR","104816_pt-BR","104912_pt-BR","104956_pt-BR","104959_pt-BR","104961_pt-BR","104980_pt-BR","104993_pt-BR","104998_pt-BR","105443_pt-BR","105472_pt-BR","105473_pt-BR","105480_pt-BR","105497_pt-BR","105498_pt-BR","105525_pt-BR","105526_pt-BR","105527_pt-BR","105528_pt-BR","105529_pt-BR","105530_pt-BR","105531_pt-BR","105532_pt-BR","105533_pt-BR","105534_pt-BR","105535_pt-BR","105536_pt-BR","105555_pt-BR","105556_pt-BR","105557_pt-BR","105558_pt-BR","105559_pt-BR","105560_pt-BR","105561_pt-BR","105562_pt-BR","105563_pt-BR","105564_pt-BR","105565_pt-BR","105566_pt-BR","105567_pt-BR","105568_pt-BR","105569_pt-BR","105570_pt-BR","105571_pt-BR","105572_pt-BR","105573_pt-BR","105574_pt-BR","105575_pt-BR","105576_pt-BR","105577_pt-BR","105578_pt-BR","105579_pt-BR","105580_pt-BR","105581_pt-BR","105582_pt-BR","105583_pt-BR","105584_pt-BR","105585_pt-BR","105586_pt-BR","105587_pt-BR","105588_pt-BR","105589_pt-BR","105590_pt-BR","105591_pt-BR","105592_pt-BR","105593_pt-BR","105594_pt-BR","105595_pt-BR","105596_pt-BR","105597_pt-BR","TR-104574_pt-BR","TR-104982_pt-BR","TR-105465_pt-BR","TR-105471_pt-BR","TR-105477_pt-BR"]
```
`"addLaunchBetaFormats"` is an all new parameter that adds the beta versions of Dares and Dash into your roster in the lobby, provided you have a valid keyword as your `"betaFormatsKey"`.

When copying+pasting the above jbg.config.jet parameters into the bottom of your copy of jbg.config.jet, make sure it's formatted correctly. If you're not sure how, use a JSON validator. These can be found online.

If you don't actually know how to add beta game modes to your roster in the lobby, I'll teach you how below:

### How to add beta game modes to your lobby:
Adding beta game modes to your roster in the lobby requires the parameter `"betaFormatsKey"` to be placed in your jbg.config.jet. A valid `"betaFormatsKey"` is a String consisting of the term `showMeTheProgrammerArt` plus the result of the display name of whatever account your using to play The Jackbox Survey Scramble put through an SHA256 hash encoder. For Steam users, this display name will be your Steam *profile* name, but if you're not sure, it's the name that appears at the top left corner of the loading/splash screen after the intro video.

Put it through an SHA256 encoder (I use this one here on the default settings https://emn178.github.io/online-tools/sha256.html) and append the result to the end of the `showMeTheProgrammerArt` text.

For example, if your display name was HorceRacer2410, here's what your `"betaFormatsKey"` might look like:
```
"betaFormatsKey":"showMeTheProgrammerArt6440c634a39b3d258b4d88bee2ad3f978f4a739fe0ad8f254d8499a9a6abc524"
```
Add your collective result to your jbg.config.jet, and voila! You *should* have some beta game modes in your roster!

## And that's it! For general mod information, at least.
Have fun with your new Survey Scramble mod! May it enhance your Survey Scramble gameplay experience. **If you're here to *just play* the mod. Then you can finish reading here. If you want to learn how to create your own locally-based lists, but aren't condifent that you can figure it out on your own, feel free to keep reading. Here comes a quick crash-course on writing custom local content for The Jackbox Survey Scramble: Local Mode!**




# Creating your own categories for Local Mode:
First and foremost, you should know *where* exactly you should be creating content if you want to see it appear in Local Mode.
- ### Write *category metadata* in `BigSurveyQuestionLocal.jet`
- ### Write *list content* for specific categories in `BigSurveyListLocal.jet`

Nice! Now that we know where to edit, let's look at *what* to edit. Let's start off with the category-specific stuff:
## Creating content for `BigSurveyQuestionLocal.jet`
Now, the best way to learn how to create content is to study what's already there, but I'll help you out with some basic tags. Each category is stored in an object `{}`. It might look something like this:
```
{
   "id": "id-001",
   "x": false,
   "starterContent": true,
   "countrySpecific": false,
   "pickerTitle": "Short, but informative question title",
   "voteTitle": "Succinct essence of question",
   "question": "Here's the full-length question that provides context for gameplay!",
   "preventedModes": [
      "Bounce"
   ],
   "reframeQuestions": [
      "Example prompt 1 for ScrollSearch mode!",
      "Example prompt 2 for ScrollSearch mode!"
   ]
}
```
So what does all this do? Well, take a look at this table to find out:
|Tag|Type|Description|Acceptable values|Default value|
|-|-|-|-|-|
|`"id"`|String|Used for identification. Allows categories to be rolled randomly, and can be called via dev commands to force content. **This is important to fill out, and is strongly recommended that it is not identical to any other ID in the same file.**|Any viable json-friendly text in quotations `""` (e.g. `"Hello!"`)|None `""`|
|`"x"`|Boolean|Filters this content from play if 'Family Friendly' is enabled.|`true` or `false`|`false`|
|`"countrySpecific"`|Boolean|Filters this content from play if 'US-Centric Content Filter' is enabled.|`true` or `false`|`false`|
|`"starterContent"`|Boolean|Allows this content to be played within a device's first three games of The Jackbox Survey Scramble.|`true` or `false`|`false`|
|`"pickerTitle"`|String|Text that appears for a category during the voting segment. Try to keep this short.|Any viable json-friendly text in quotations `""`|None `""`|
|`"voteTitle"`|String|Text that appears when a category successfully wins a vote, and remains as a header for the game mode in play. Try to keep this extra-short.|Any viable json-friendly text in quotations `""`|None `""`|
|`"question"`|String|Text that provides the full question of a category. This appears shortly after a category wins a vote, and on your controller as well.|Any viable json-friendly text in quotations `""`|None `""`|
|`"preventedModes"`|Array|Any mode(s) listed here will not be viable for play with this specific category.|Any number of *viable* strings `""` followed by commas, braced inside sqaure brackets `[]` (e.g. `["HighLow","Speed"]`). Viable strings include: `"HighLow"` (Hilo), `"Speed"` (Speed), `"TicTacToe"` (Sqaures), `"Bounce"` (Bounce), `"BetterOrWorse"` (Dares), `"HorseRace"` (Dash), `"Pegs"` (Pegs), `"ScrollSearch"` (Scroll), `"BetterOrWorseBeta"` (BetterOrWorse), `"HorseRaceBeta"` (HorseRace)|None `[]` (not required)|
|`"reframeQuestions"`|Array|Any string of text listed here will be used as prompts for the beta 'Scroll' game mode.|Any number of strings `""` followed by commas, braced inside sqaure brackets `[]` (e.g. `["Entry 1","Entry 2"]`)|None `[]` (not required)|

Once you've decided on your tuneables, fill out these tags where needed, and boom! You should have some category framework! Keep in mind, code is *very* precise. If something doesn't load after you made some content, take a moment to check it. There may be some missing or misplaced punctuation somewhere. This goes for any content modding, including what's up next:

## Creating content for `BigSurveyListLocal.jet`
Now, this part of the process has less to know, sure. But this is likely where you'll be spending most of your time if you don't have any automation. Much like the categories, each list is stored in a object. This time, it'll look a bit more like this:
```
{
    "id":"id-001",
    "l":[
      {"a":["acceptablevalue1"],"d":"displayvalue1"},
      {"a":["acceptablevalue2"],"d":"displayvalue2"},
      {"a":["acceptablevalue3","anotheracceptablevalue3"],"d":"displayvalue3","x": true,"f":100}
    ]
}
```
Now, realistically speaking, your lists will be a *lot* longer than this, and it quite literally has to be. But hey, this is a tutorial. Let's take a look at what makes up a list:
|Tag|Type|Description|Acceptable values|Default value|
|-|-|-|-|-|
|`"id"`|String|Used for identification. **Make sure this value is the same as the id of the category you wish to attach this list data to.**|Any viable json-friendly text in quotations `""` (e.g. `"Hello!"`)|None `""`|
|`"l"`|Array|Contains all other required list data for gameplay. These store all answers in the order they'll be ranked in the game.|Any number of *viable* objects `{}` followed by commas, braced inside sqaure brackets `[]`|None `[]`|

Now, let's take a better look at this list data array, the `"l"` tag. What tags do a viable list entry require? Let's take a look.

## Creating a list entry for your list
A list entry uses the following tags to be used in-game:
|Tag|Type|Description|Acceptable values|Default value|
|-|-|-|-|-|
|`"a"`|Array|Acceptable values. Anything a player can submit to reveal this specific answer on the list. **Keep in mind, all submitted answers have spaces, capitals and punctuation removed. Make sure to account for this in any values you put here.**|Any number of strings `""` followed by commas, braced inside sqaure brackets `[]` (e.g. `["entry1","entry2"]`)|None `[]`|
|`"d"`|String|Display value. What you'll see on the list when this answer is revealed.|Any viable json-friendly text in quotations `""`|None `""`|
|`"x"`|Boolean|Filters this answer from play if 'Family Friendly' is enabled.|`true` or `false`|`false`|
|`"f"`|Integer|Used internally for vanilla lists on the server end by Jackbox; you'll see these in the vanilla lists. This has no effect on the game, and can be skipped.|Any viable non-decimal integer (e.g. `123`)|None `null`|

Once you create an answer object, place it somewhere in the `"l"` tag of your list content array that properly reflects its ranking on the overall list.

### Important things to keep in mind.
- **To link a category in `BigSurveyQuestionLocal.jet` to a list in `BigSurveyListLocal.jet`, make sure they both share the same value in the `"id"` tag.**
- **Answers in gameplay will be ranked based on their order of appearance in the `"l"` tag.** The `"f"` tag will do nothing to influence the rankings.
- Make sure your lists have a lot of answers! **On many game modes, a minimum of 15 viable answers in the `"l"` tag are required to play the category successfully**, and this may be higher for some others. Keep a **minumum of 15 answers**, but if you want your gameplay to run in the closest fashion to vanilla gameplay on each mode, try to aim for these milestones.

### Minimum no. of answers required to emulate vanilla gameplay:
- Hilo, Speed, Dares, BetterOrWorseBeta: At least 15 (non-negotiable)
- Squares: At least 71
- Bounce: At least 50
- Dash, HorseRaceBeta, Scroll: At least 100
- Pegs: Not sure, probably 1 tbh

Keep in mind, on the demo's release, many lists had less than eighty answers on certain locales. If a certain prompt doesn't make sense to have a whole bunch of answers, feel free to cut yourself some slack. Just make sure that you have at least 15 answers.

## Okay, NOW that's everything!
I hope you have fun with this mod, and I hope you can create some awesome new content for Local Mode! Thank you so much for your dedication; I look forward to seeing what you do with this mod. Have fun!
