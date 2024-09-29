# First prefab

1. On left side you should have [hierarchy](https://docs.unity3d.com/Manual/Hierarchy.html) window

![image](https://github.com/user-attachments/assets/c1e9e0c1-6146-4628-8664-0b70bc53f137)

2. Right-click on empty space

![image](https://github.com/user-attachments/assets/bec58fa7-9226-41cc-8adc-61ff917f5355)

3. Go to ``MapForge`` -> ``Create prefab``

![image](https://github.com/user-attachments/assets/a59617eb-7bac-4cdc-b468-53bf3e2db180)

4. Click on created prefab in hierarchy.

5. Assign new bundle for this prefab or select existing one

``Every prefab can be bound to bundle which simply means bundle can have multiple prefabs.``

![image](https://github.com/user-attachments/assets/59ec6e99-82a7-40b2-afb9-acb3623b53b8)

6. Right-click on your prefab in hierarchy and spawn your first primitive by going to ``MapForge`` -> ``Spawnables`` -> ``Primitives`` -> ``Cube``

![image](https://github.com/user-attachments/assets/983eb924-e002-4b51-849f-5559a59a0c5d)

7. Customize your object by clicking on it and going to settings

![image](https://github.com/user-attachments/assets/f33334cb-1e3d-40ce-a8fa-32bcd8422fe7)

8. Create anything by using spawnable objects

![image](https://github.com/user-attachments/assets/73b3a017-9a5e-4f7a-9d11-e7edf98b9b83)

9. If you want to make build of this prefab click on your prefab in hierarchy.

10. Select output folder where files will be created

![image](https://github.com/user-attachments/assets/53571c6a-579f-44ab-999d-66b28a7d39cf)

11. Press ``Build``

![image](https://github.com/user-attachments/assets/1b5e82e7-5b9a-43c9-9310-0ddc79973b64)

12. Go to your output folder and grab file name ( without .manifest extension ) which matches your selected bundle name

![image](https://github.com/user-attachments/assets/f612a657-3be8-4750-b579-4d1986acf5f0)

![image](https://github.com/user-attachments/assets/8edfca5e-42ab-4399-a706-ebc33378364b)

13. Depending for which framework you installed ``MapForge`` plugin folder which stores bundles on server may have different path locations.

<details>
<summary>NW Plugin API</summary>

- Windows - ``%appdata%\SCP Secret Laboratory\PluginAPI\plugins\global or (Your Server Port)\MapForge\Bundles``

- Linux - ``.config\SCP Secret Laboratory\PluginAPI\plugins\global or (Your Server Port)\MapForge\Bundles``

</details>

<details>
<summary>Exiled</summary>

- Windows - ``%appdata%\EXILED\Plugins\MapForge\Bundles``

- Linux - ``.config\EXILED\Plugins\MapForge\Bundles``

</details>

14. Take your bundle and put in ``Bundles`` folder

15. On server in RemoteAdmin type command ``mapforge listbundles`` if server can see this file.

![image](https://github.com/user-attachments/assets/072b0181-9618-4b16-9dd3-003cfc07d2db)

16. Load bundle ``mapforge loadbundle test``

![image](https://github.com/user-attachments/assets/7663fdf7-8685-470c-bf6f-9a8053c66197)

17. Check available prefabs ``mapforge listprefabs test``

![image](https://github.com/user-attachments/assets/92415259-5cc7-46af-bbaf-2d3f91c45257)

18. Spawn prefab ``mapforge spawnprefab test prefab``

![image](https://github.com/user-attachments/assets/62b5fbda-6c02-4575-be72-95c54923f808)

![image](https://github.com/user-attachments/assets/b789a1fa-2072-4dcc-b8b3-743c6aaa0031)

# Commands
| Command  | Arguments | Description |
| ------------- | ------------- | ------------- |
| mapforge listBundles |   | Gets all bundles which are loaded or can be loaded. |
| mapforge loadBundle  | ``<bundleName>``  | Loads bundle. |
| mapforge listPrefabs | ``<bundleName>`` | Gets prefabs which can be spawned in bundle. |
| mapforge spawnPrefab | ``<bundleName>`` | Spawns prefab on current position of player. |
| mapforge spawnedPrefabs | ``<bundleName>`` | Gets spawned prefabs for specific bundle. |
| mapforge removePrefab | ``<bundleName>`` ``<id>`` | Removes spawned prefab by id. |
| mapforge removeAll | | Removes all spawned prefabs. |
