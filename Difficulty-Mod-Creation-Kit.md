## Creating your own Difficulty Mod

1. Install the uProject - https://github.com/narknon/OnePieceOdysseyModding/wiki/uProject-Installation

2. Download the kit (excel files)(ignore my typo). https://www.nexusmods.com/onepieceodyssey/mods/3?tab=files 

![image](https://user-images.githubusercontent.com/73571427/213315039-fd7c9268-9774-4719-919e-129017ea5a44.png)


3. Open the uProject.

4. Create a folder under Content named "Datatable".

![image](https://user-images.githubusercontent.com/73571427/213314429-3f995476-279b-44dd-baa4-ab32710b2775.png)

5. Open both DT_Enemy.csv and DT_EnemyCode.xlsx from the creation kit download.

6. In the DT_EnemyCode file, edit the values on the VariablesEDITTHIS sheet to your liking.

![image](https://user-images.githubusercontent.com/73571427/213314751-4091bd39-03bf-41f4-bec1-33986b278828.png)


7. Go the the CalculatedValuesCOPYTHIS sheet and press CTRL+A then CTRL+C to copy the table. 

8. In the DT_Enemy.csv file, select all with CTRL+A then paste over everything with CTRL+V.

9. Save the table and be sure to close it.

10. Go back to the uProject and drag and drop the DT_Enemy.csv file from windows Explorer into the UE content browser where you created the Datatable folder.

11. In the new screen that pops up, select KizokTableEnemyParam, then hit OK.

![image](https://user-images.githubusercontent.com/73571427/213315351-0e115a7b-76ff-409d-9c97-44508beb723a.png)


12. The table should now show in unreal.

![image](https://user-images.githubusercontent.com/73571427/213315533-b58445fe-8aa5-43dd-b276-3fdd111af0a6.png)


13. Go to File->Save All; then File->Cook Content for Windows

![image](https://user-images.githubusercontent.com/73571427/213315702-f061d4ff-4ea5-425f-8249-99c976240433.png)

14. Wait for it to say "Cooking Complete".

15. Find your new uasset and uexp files under OnePieceOdysseyModding\Saved\Cooked\WindowsNoEditor\odyssey\Content\Datatable.

16. Package them to the folder structure zModName_P\odyssey\Content\Datatable using any unreal pak creation tool.  See, for example, https://youtu.be/9K0c-lZHByo?t=448.









