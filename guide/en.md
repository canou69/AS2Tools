[Français](fr.md) · **English** · [Deutsch](de.md) · [Русский](ru.md) · [Українська](uk.md)

# AS2Tools: repairing a mod, step by step

This guide covers the main window and its icons, then walks through repairing an old Men of War mod so that it works in Assault Squad 2. The example is Pegasus Bridge.

## The main window

![AS2Tools: repairing a mod, step by step](images/en/1-carte.png)

1. **Working mod**: the mod you are repairing.
2. Read and edit the `mod.info` file (the mod’s name and description).
3. What the mod contains: maps, missions, files.
4. Details of the selected item.
5. **Refresh**: read the mod’s files again.
6. **Last error**: explain the last time the game or editor crashed.
7. **Settings…**: AS2Tools settings.
8. **New mod…**: create an empty mod.

## The icons

| | | |
|:-:|:-:|---|
| **A** | <picture><img src="icones/E890.png" width="24" alt=""></picture> | **Open map** or **Open mission**: read its contents and fix its anomalies. |
| **B** | <picture><img src="icones/E768.png" width="24" alt=""></picture> | **Test in GEM**: start GEM, the game’s editor, and copy the map’s path. In GEM, open the map with F2, then the mission with F3. |
| **C** | <picture><img src="icones/E73E.png" width="24" alt=""></picture> | **Verify in GEM**: check that the right map is open. First type `v_dumpDialogsToFile` in the GEM console. |
| **D** | <picture><img src="icones/E71B.png" width="24" alt=""></picture> | **Copy path** of the map or mission. |
| **E** | <picture><img src="icones/E8C8.png" width="24" alt=""></picture> | **Copy map** or **Copy mission**. |
| **F** | <picture><img src="icones/E74D.png" width="24" alt=""></picture> | **Delete map** or **Delete mission**: it goes to the mod’s recycle bin. |
|  | <picture><img src="icones/E72E.png" width="24" alt=""></picture> | Read-only: the item belongs to the game and cannot be changed. |
|  | <picture><img src="icones/E767.png" width="24" alt=""></picture> | **Play**: listen to a sound. |
|  | <picture><img src="icones/E89A.png" width="24" alt=""></picture> | **Compare with base**: see the mod’s image next to the game’s. |
|  | <picture><img src="icones/E70F.png" width="24" alt=""></picture> | Edit or replace the item next to it. |
|  | <picture><img src="icones/E72C.png" width="24" alt=""></picture> | Run the mission diagnostics again. |

## Repairing a mod

> [!IMPORTANT]
> Before you start, make a copy of your mod’s folder.

### 1. Open the mission

Choose your mod under **Working mod**, click **Missions**, then click the eye next to the mission you want to repair.

### 2. Read the anomalies

![AS2Tools: repairing a mod, step by step](images/en/2-mission.png)

1. Everything the mission uses that is missing from Assault Squad 2.
2. Anomalies are sorted by priority. Start with the first and click a name shown in blue.
3. After making your fixes, use this button to run the checks again.

### 3. Replace what is missing

If the list is too small, enlarge the window or drag the dividers between the panes.

![AS2Tools: repairing a mod, step by step](images/en/3-remplacer.png)

1. Choose a replacement. ✓: it is suitable. ✕: it lacks what is shown in brackets.
2. Compare the original and the replacement in 3D.
3. **Replace everywhere**: make the change throughout the mission.
4. **Use the original**: copy the original item from another Men of War game installed on your PC. This feature is experimental.
5. **Whole Men of War series**: also look for a replacement in the other games.

### 4. Check or undo

![AS2Tools: repairing a mod, step by step](images/en/4-fait.png)

1. What has just been changed. The original files are kept in the mod’s recycle bin.
2. **Undo the last change**: go back.

### 5. Lighten inventories

Open **Units** and select a soldier.

![AS2Tools: repairing a mod, step by step](images/en/5-inventaire.png)

1. Click an item. Hold Shift or Ctrl to select several, then remove them with **Delete**.
2. **Copies**: how many items of this type the soldier carries.
3. **Apply to**: this soldier only, or every soldier of the same type.
4. **Save**: write the change to the mission.

### 6. Try the mission

Click **Test in GEM**. If the mission was already open in GEM, reload it.

If the game crashes, go back to AS2Tools and click **Last error**. It explains the cause and, when possible, **Open and fix** takes you straight to the faulty item.
