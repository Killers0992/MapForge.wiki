# Animations
If you want to create animations which can animate prefabs you need to use ``Animator`` inside unity editor

Example animates color of primitives

1. Add ``Animator`` by clicking on empty gameobject and clicking on ``Add Component`` -> Find Animator and add

( you will be able to animate anything which is child of that gameobject )

![image](https://github.com/user-attachments/assets/3d39af57-0eae-4738-b629-74f641564013)

2. Create ``Animator Controller``.asset by right-clicking on empty space in ``Project`` window, ``Create`` -> ``Animator Controller``

![image](https://github.com/user-attachments/assets/2e680162-35fa-4166-b5ac-37ee6c80df6c)

3. Grab created animator controller and assign it in ``Animator`` component

![image](https://github.com/user-attachments/assets/a88b1646-0383-47cd-88ca-9e34d404a624)

4. Open [animation window](https://docs.unity3d.com/Manual/animeditor-UsingAnimationEditor.html) by going to ``Window`` > ``Animation`` or by pressing CTRL+6

![image](https://github.com/user-attachments/assets/90cc3de7-d755-409e-aae5-23b201fcd6ea)

5. Click on object which contains your ``Animator`` component.

6. Press ``Create`` to create your first animation

![image](https://github.com/user-attachments/assets/ab121c2d-141e-477c-82f7-8c0ae6598b5d)

7. Click on object which you want to animate, for example Main Primitive color

![image](https://github.com/user-attachments/assets/25a216ec-5f51-4766-a451-d7c2140c3f08)

8. Press record button in Animation window

![image](https://github.com/user-attachments/assets/852df32f-0c7a-4959-87a2-48c2e7f50bb6)

9. On first keyframe you want to have default color, go to your Primitive component and right-click on Color and press ``Add key``

![image](https://github.com/user-attachments/assets/fc587ebe-a669-427f-8b0f-6c081f22d73b)

10. If you want to transition from default color to for example red in 5 seconds you need to go 5 seconds in Animation tab by just pressing on line which shows time

( by scrolling you can change time increments in timeline window soo you will be able to easily get to 5s keyframe )

![image](https://github.com/user-attachments/assets/6cb2eda8-f62b-4a25-8254-0d88016633ee)

11. Now on your primitive change color which you want to have after 5 seconds

![image](https://github.com/user-attachments/assets/57e03744-92be-4bc0-9aaf-adf9b393f126)

12. Your timeline should add new key including primitive color

![image](https://github.com/user-attachments/assets/aae552b0-de07-473b-81fd-b988138f0f5c)

13. Stop record mode in ``Animation`` window

![image](https://github.com/user-attachments/assets/42c22fd2-8e31-4f8f-9a6c-ac4dc466022f)

14. Open your ``Animator controller.asset`` by double clicking

![image](https://github.com/user-attachments/assets/b324b509-1bfa-4830-9a14-1189ddb8c5a7)

15. Your animation should be already here now what you want todo to make in this example animation loop.

![image](https://github.com/user-attachments/assets/f8b58e2e-6daf-4d41-b6b3-9e27245c0699)

16. Click on your animation and make sure Loop time is enabled

![image](https://github.com/user-attachments/assets/e1044ffb-9239-40f2-a860-d01cef39888f)

![image](https://github.com/user-attachments/assets/0b7099fa-ff70-4673-8a1d-34e9e4fdcd9f)

17. Now if you want to test this animation enter playmode or make new build of prefab.

![image](https://github.com/user-attachments/assets/086d3e56-1be1-481d-92e0-8acc3519234e)

For advanced tutorials how to use animations or animators you need to search for some youtube videos.

# API

If you want to use API of MapForge you need to reference ``MapForge.API.dll`` which you can get from [here](https://github.com/Killers0992/MapForge/releases/latest/download/MapForge.API.dll)

1 - Loading your bundle.
```cs
using MapForge.API;
using MapForge.API.Models;

if (!MapForgeAPI.TryLoadBundle("bundleName", out BundleInfo bundle))
{
    // Add some logging when bundle can't be loaded.
    return;
}

// Your code
```

You can skip loading bundle if you know when bundle is already loaded by using this code.

```cs
using MapForge.API;
using MapForge.API.Models;

if (!MapForgeAPI.TryGetBundle(bundleName, out BundleInfo bundle))
{
    // Add some logging when specific bundle can't be found
    return;
}

// Your code
```

3 - Spawning prefab
```cs
string prefab = "myPrefab";

if (!bundle.ContainsPrefab(prefab))
{
    // Add some logging when bundle don't have your prefab.
    return;
}

PrefabInfo prefab = bundle.CreatePrefab(prefab);

Vector3 pos = new Vector3(0f, 0f, 0f);

// Prefab will be spawned at position 0, 0, 0 including default rotation and scale.
prefab.Spawn(pos, Vector3.zero, Vector3.one);
```

4 - Entire Example
```cs
string bundleName = "myBundle";
string prefabName = "myPrefab";

if (!MapForgeAPI.TryLoadBundle(bundleName, out BundleInfo bundle))
{
    // Bundle can't be found in folder MapForge/Bundles
    return;
}

if (!bundle.ContainsPrefab(prefabName))
{
    // Bundle don't have your prefab.
    return;
}

Vector3 pos = new Vector3(0f, 0f, 0f);

PrefabInfo prefab = bundle.CreatePrefab(prefabName);

// Bundle will be spawned at 0, 0, 0 position.
prefab.Spawn(pos, Vector3.zero, Vector3.one);
```


