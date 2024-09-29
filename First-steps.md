Starting with MapForge is easy, you need to follow these steps

# Installation

1. Installing unity hub

<details>
<summary>I don't have Unity HUB</summary>

1. Download unity hub from [link](https://public-cdn.cloud.unity3d.com/hub/prod/UnityHubSetup.exe)

2. Run ``UnityHubSetup.exe``, follow installation steps.
</details>

2. Installing unity editor

<details>
<summary>I don't have unity editor 2021.3.17 installed</summary>

1. Open ``Unity Hub``

2. If you are not logged in you need to create ``unity account``

3. Go to unity website [link](https://unity.com/releases/editor/whats-new/2021.3.17)

4. Press ``Install``, after seeing popup press ``Open unity hub``

5. When your unity hub opens and you will be seeing ``Install unity`` window then press ``Continue``
</details>

# First project

1. Open your ``unity hub``, press ``New Project``

![image](https://github.com/user-attachments/assets/b396391f-4a42-4cec-abc7-913a9a022066)

2. Select proper editor version on top to be ``2021.3.17``

![image](https://github.com/user-attachments/assets/c8047d6a-6a79-4adb-9262-ea1eb6dd8f2a)

3. Select ``3D Template``

![image](https://github.com/user-attachments/assets/0ba2acf0-d244-4e41-a47e-1cf7498fc264)

4. Set your project name and location of project

![image](https://github.com/user-attachments/assets/13902532-02f5-42ee-9852-e8f0ac326e94)

5. Press ``Create project`` in bottom right corner

![image](https://github.com/user-attachments/assets/34429bb0-b3ed-4745-8225-1fc68df1f65e)

6. When everything loads you should see ``default scene``

![image](https://github.com/user-attachments/assets/a4912000-ffdd-41dd-a0b7-9afaa83faaed)

# Importing MapForge package

1. Download latest ``MapForge.unitypackage`` from [releases](https://github.com/Killers0992/MapForge/releases/latest/download/MapForge.unitypackage)

2. Grab ``MapForge.unitypackage`` and drop into your project

![image](https://github.com/user-attachments/assets/251646f2-12cb-4a08-b63c-5e270712024a)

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

