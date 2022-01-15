# Initial setup
1. Install KK / KKP / KKS.
2. Optionally apply latest HF Patch, or update/install latest BepInEx 5.x, BepisPlugins, ModdingAPI and CheatTools for your game.
3. Install latest ADVEditor plugin.
# How to use ADVEditor
1. Start an ADV event (adventure event, basically when you talk to a girl and there’s a text box at the bottom that you click to proceed).
2. Press Shift+Pause to open ADVEditor. (You can change the hotkey in Plugin Settings, press F1 then “Plugin Settings” tab and search for “adv editor”).

You should see contents of the current ADV event in the middle window (the command list). The current text like should be highlighted in green – that’s the “cursor” that you can move freely by clicking the > buttons. Try progressing the dialog and changing the cursor position to see how it works. 

Be careful to not let it end the scene or you’ll have to start a new one (you can just use Small Talk). The contents of the command list will get overwritten when a new event starts, so be careful about that.

You can remove commands with the X button and add new commands from the left window. 

Adding new commands will add at the current cursor location. You might need to move the cursor one step back to put the new command where you want it.

When adding commands there are descriptions for the commonly used commands at the bottom (you might need to scroll down). You can write your own notes in these descriptions and they will be saved in BepInEx\config\CommandDescriptions.txt. Make sure to share this file so others can benefit from better descriptions as well!

The right window shows available variables and characters for use in commands.

You can copy and paste commands with the csv buttons. You can freely edit and store them in text files for later use.

You can drag bottom right corner of windows to resize them.

# What commands to use / how to make simple events
For the most part you want to use commands that start with Chara since they are made to target characters added to the ADV scene from the start (e.g. CharaLookEyes, CharaLookNeck).

The most important and basic command is **Text**. It takes the person talking and the text itself. Here are the most commonly used person variables (They are replaced based on what’s in the variables. You can also just type normal names.)
* Narrator = (empty)
* PlayerName = [P名]
* PlayerFullName = [P名前]
* HeroineName = [H名]
* HeroineFullName = [H名前]

You can use FontColor command to add color to custom person names.

To change expressions you can use **CharaLookEyes** and **CharaLookNeck** for changing where they look (it’s the same as in the character maker, look up/upleft/right/etc.); and **CharaExpression** for changing almost everything else about the face – the numbers are the same as in Studio (anim\Kinematics\Brows-Eyes-Mouth).

To change the pose of a character, use the **CharaMotion** command. Most useful poses start with the “Stand_” prefix. Those are more difficult to preview and try out – you need to use SB3U to look inside game files. How to do this:# Start SB3UtilityGUI.exe (should be somewhere in your game dir if it’s modded)
1. Drag \abdata\chara\oo_base.unity3d and abdata\adv\motion\controller\adv\00.unity3d into the SB3U window.
2. From 00_base.unity3d, double click p_cm_body_00. Once it opens, at the top choose the Mesh tab and select n_body_silhouette. It should appear in the preview screen on the right.
3. From 00.unity3d, double click cf_adv_00_00. Once it opens, at top right in Animator pathid dropdown select the body.
4. At the bottom in the clip list select one of the animations, it should appear in the preview now.
5. You can make the preview easier to see by turning off Normals and Bones in the Render menu at top right.
6. You can use names in the Name column with the CharaMotion command. (e.g. CharaMotion, 0, Stand_05_00).

You can see how the commands are implemented in game code by opening Assembly-CSharp.dll in dnSpy/ilSpy and checking CommandList.CommandGet (in KK) or CommandGenerator.Create (in KKS).

# Links / further reading
You can see some example custom scripts here (it’s in code form, but it’s basically identical to what’s shown in the command window) https://github.com/ManlyMarco/KK_PantyFairy/blob/ab5831efac4fff0b35863da008113cf02f02b7a3/src/KKS_PantyFairy/CustomEvents.cs

You can find more about custom events and how to start them from your own plugins here https://github.com/IllusionMods/IllusionModdingAPI/blob/21243dbb159cd64f029a16ed64e500f5535d1afa/src/KKSAPI/MainGame/EventApi.cs



