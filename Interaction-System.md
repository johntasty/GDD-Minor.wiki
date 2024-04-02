# Interaction System Help File

This file should help get you started when using the interaction system.

There are currently a number scripts/prefabs you can use to help make life a little easier:

1. [Interactable](#interactable)
    - [Using the Interactable script](#using-the-interactable-script)
2. [TriggerObject](#triggerobject)
    - [Using the TriggerObject script](#using-the-triggerobject-script)
3. [ProcedurallyAnimatableObject](#procedurallyanimatableobject)
    - [Using the ProcedurallyAnimatableObject script](#using-the-procedurallyanimatableobject-script)
4. [InteractionRaycast](#interactionraycast)
    - [Using the InteractionRaycast class](#using-the-interactionraycast-class)
5. [InteractionCamera](#interactioncamera)
    - [Using the Interactive-Camera object](#using-the-interactive-camera)
6. [FootStepDecal](#footstepDecal)
    - [Using the Foot-Steps decal](#using-the-foot-step-decal)
7. [LoreBookInteractable](#lorebookinteractable)
    - [Using the lore books](#using-the-lore-books)
---

## Interactable

The `Interactable` script can be attached to a game object when you want to make something happen when a player looks at it, and pressed the interact action. When you attach this script to an object as a component, it will provide you with three events:

- On Interact Event - Called when the player pressed the interact key when looking at the object.
- On Hover Event - Called when the player looks at the object.
- On UnHover Event - Called when the player looks away from the object

These events are [UnityEvents](https://docs.unity3d.com/Manual/UnityEvents.html). These events can trigger essentially anything on a Unity game object, or even call *public* methods & fields on a script attached to a game object.

---

### Using the Interactable script

Let's make a cube that disappears when you interact with it. It will also show an outline when the player looks at it.

To get started, add the `Interactable` script to any game object you want to make interactable. In this case, I have created a simple cube by right-clicking in the scene tree -> 3D object -> Cube.
Now you should see the three events mentioned earlier.

To make the object disappear when the player interacts with it, click the plus icon on the `On Interact Event`. Now, drag the cube from the scene tree into the object container that just now got created. Next, we can use the dropdown on the right to select `GameObject -> SetActive (bool)`. Underneath it there should now be a checkbox which we can use to indicate the new value. However, because we want this new value to be false, we will leave it unchecked.

For the hover/unhover outline, I have imported an asset called [Quick Outline](https://assetstore.unity.com/packages/tools/particles-effects/quick-outline-115488), and attached that to the same cube to which we added the `Interactable` script. I've also set the script to disabled so that the outline does not show by default. Now we can simply do the same thing we did for the `On Interact Event`. Click the plus. Drag the cube (or the script component) into the object container. Then select `Outline -> bool enabled` in the dropdown. For the Hover event, we will check the box to enable it. For the UnHover event, we will leave it unchecked.

If everything went correctly, it should look something like this: <br>
![interactableExample](https://github.com/johntasty/GDD-Minor/assets/33959438/02c137f7-a1ef-40cb-ab61-135e3003d329)

---

## TriggerObject

The `TriggerObject` can trigger events when a player walks through a certain area. When you attach this script to an object as a component, it will provide you with three events:

- On Enter Trigger - Called when an object enters the area.
- While Inside Trigger - Called ***repeatedly*** when an object is inside the area.
- On Exit Trigger - Called when an object leaves the area.

These events are also [UnityEvents](https://docs.unity3d.com/Manual/UnityEvents.html).

---

### Using the TriggerObject script

Begin by creating an empty game object by right-clicking in the scene tree, then hit `Create Empty`. Name your object accordingly, then add a collider component (any shape should work).
Place the collider in the correct spot and shape it as need be. You can check the option `Is Trigger`, but if you forget, the `TriggerObject` script will enable it for you.
Next, add the `TriggerObject` script as a component. You should now see the three events mentioned earlier.
At the top you will see a 'Tag Filter Array', click on the + to add the Things that should be able to interact with this object.
Above each type of trigger a there is a checkmark to enable or disable the functionality. Tick the ones that you want untick the ones you don't.

On how to use these events, please refer to [Using the Interactable script](#using-the-interactable-script).

---

## ProcedurallyAnimatableObject

The `ProcedurallyAnimatableObject` class should help with moving and rotating objects. It gives couple of settings you can use to make objects move:

- Pivot Object - This object will be used as the pivot point. If left empty, the object the script is attached to will be used as the pivot.
- Duration Seconds - The amount of time in seconds the animation will take.
- Animate Position - If checked, the position of the object will be animated.
  - Target Position - The position that the object will move to.
  - Position Curve - The curve that the animation will follow. Can be used for smoothing the animation.
- Animate Rotation - If checked, the rotation of the object will be animated.
  - Target Rotation - The position that the object will rotate to.
  - Rotation Curve - The curve that the animation will follow. Can be used for smoothing the animation.

***NOTE:*** The pivot object is the object that will actually have its transform modified. This means that if the script is attached to ObjectA, but ObjectB is set as the pivot point, it is ObjectB that will be moved/rotated.

---

### Using the ProcedurallyAnimatableObject script

Let's make a simple door that opens when the player interacts with it. Start by adding a cube by right-clicking the scene tree, and clicking `3D Object -> Cube`. I have named mine `DoorObject`. Now, shape the cube by modifying the scale to `X: 0.1, Y: 2, Z: 1`.

Next, we will be adding the `Interactable` script as a component, as well as the `ProcedurallyAnimatableObject` script. If you don't want the player to be able to directly interact with it, but rather trigger the animation via different means (such as another script) do not add the `Interactable script`.

If you now rotate the `DoorObject` around the Y-Axis, you will see that the door rotates around the center of the object, which is not exactly how doors work! This means we will need to create a pivot point. Create a new empty object by right-clicking the scene tree, then pressing `Create Empty`. I have named mine `DoorPivot`. Next, we're going to add the `DoorObject` as a child of the `DoorPivot` by dragging the `DoorObject` onto the `DoorPivot`. It should look like this:<br>
![doorExample1](https://github.com/johntasty/GDD-Minor/assets/33959438/7add777d-9b85-4f1a-bd23-c1d3e6df922d)


Select the `DoorObject`. Reset the position and rotation of the `DoorObject` back to all zeros. Then, position your `DoorObject` so that the edge lines up with the position of the `DoorPivot` like this:<br>
![doorPivotExample1](https://github.com/johntasty/GDD-Minor/assets/33959438/e3f45578-a727-4485-8d8d-65c52b7df4db)
![doorPivotExample2](https://github.com/johntasty/GDD-Minor/assets/33959438/3b3fcda7-9960-42f4-bb04-b4a1a3f6d759)
In the screenshots you can see that the `DoorPivot` now determines the location and rotation in the world.

Next, select the `DoorObject` and find the `Pivot Object` field in the inspector. Drag the `DoorPivot` gameobject you created into this field. Now we're going to enable the `Animate Rotation` checkbox. You should now see two more fields pop up. In `Target Rotation`, we'll enter the rotation we want to rotate to ***relative to the parent of the pivot object***. In this case, we'll set the Y rotation to 90 degrees. We can also set the `Rotation Curve` to introcude a smoothing factor. If you click on the box below it, you can select a preset, or create your own curve.

Lastly, head to the `Interactable` component. Add an event to the `On Interact Event` and select the `DoorObject` as the target. On the dropdown, select `ProcedurallyAnimatableObject -> StartAnimation()`.

Now your door should rotate when the player interacts with it!

The inspector should look something like this:<br>
![doorExample2](https://github.com/johntasty/GDD-Minor/assets/33959438/c2019500-8810-4757-8a09-65e8989fef4c)

---

## InteractionRaycast

The `InteractionRaycast` class can be instantiated in the player. It's sole purpose is to detect whether the player is looking at interactable objects.

---

### Using the InteractionRaycast class

To get started, navigate to the main player script. In this script we only need to add a couple of lines:

```C#
public class PlayerController : MonoBehaviour
{
    // Make sure there is access to the camera
    public Camera playerCamera;

    // Next, we'll define the maximum distance the player can interact.
    public float maxInteractionDistance = 3f;

    //Set up what layers the interactable objects are in
    public LayerMask interactableLayers;
    // Last new field will be the InteractionRaycast itself.
    private InteractionRaycast _interactionRaycast;

    private IObjectInteractable interactable = null;

    void Start()
    {
        // In the start method, we'll initalize the raycast. Ray will only interact with the checked layers
        _interactionRaycast = new(playerCamera, maxInteractionDistance, interactableLayers);
    }

    void Update()
    {
        // In the Update (or FixedUpdate) we check if we're interacting with something
        // First we call the Cast method on the raycast.
        // Using the cast method also manages the hovering of objects. This is why we don't
        // first check if the player is pressing the interact action.
        interactable = _interactionRaycast.Cast();
        // Then, we check if the raycast found an object we can interact with. If the player
        // is also pressing the interact button (in this case the 'E' button) we will call the `Interact()` method.
        if (interactable != null && Input.GetKeyDown(KeyCode.E))
            interactable.Interact();
    }
}
```

Now, the player can interact with any object using the [Interactable](#interactable) component script!

---
##  InteractionCamera

The `Interactive Camera` object can be placed on any object that needs to be viewed closely or to shift the players camera. 

---
### Using the Interactive Camera

Grab the LooAtTarget prefab and drop it in the scene, unpack the prefab completely, set up the virtual camera inside the prefab on where to look, 
the lens size etc. Drag your object ones you are done and turn it into a prefab, name it accordingly to what is looking at or its use. 
The prefab uses the trigger object interaction, a different interaction can be used from the interaction system above.

---
## FootStepDecal

The `Decal_Prefab` object can be found in Navy/Prefabs. 

---
### Using the Foot-step-Decal

Drag and drop in the scene the Decal_Prefab object. Make sure the z axis of the object is pointing to the point where you want the foot-step,
 or any kind of drawing. Drag the object to intersect with the point in which you want it to appear. 
The material of the prefab has an exposed texture, drag the type of texture you want to appear in there, 
Scale controls the size of the texture that appears, Offset controls the position away from the center. 
Spam the decal as many times as you like. Create new materials for different textures by right clicking on the footprint graph and creating 
a new material.

---
## LoreBookInteractable

This prefab can be found in `Navy/NavyPrefabs/Books`.<br>
It can display text when interacted with. The camera will pan towards the book, which will then display the text. It supports having multiple pages.

---
### Using the lore books

Instance the `LoreBookInteractable` prefab into the scene, and position how you want it. By default, the positve Z direction is upright for the text.<br>
Next, you can change a couple things:
- Font Color: Changes the color of the text in the book. Default white.
- Page Background Color: Changes the color of the panel behind the text. Useful for areas where the text might not be too readable otherwise. Default transparent.
- Fade In/Out Duration: These two settings control how long it takes for the text to fade in or out when starting or stopping the interaction.

Last, but most important, the pages. This is a list of strings. Simply click the `+` icon to add a page. Here you can add in your text. With default text settings, it's recommended to keep it to a maximum of about 250 words, or 1400 characters. This allows for about 4 blank lines too. **Note:** Each page you add in the inspector will cover _both the left AND right_ side of the book. This is considered ONE page: <br>
<img width=500 src="https://github.com/johntasty/GDD-Minor/assets/33959438/fed49185-7fc9-4498-815e-cbfe621ee6a3"/>

The player can then use the buttons to navigate through the pages.

If you really want to change the settings of the text properly, like font size, alignment, etc. Fold open the _**instanced**_ prefab, do not modify the prefab itself, as that will override it for all other books too. Find `BookUICanvas/Pages/Left/Content` and `BookUICanvas/Pages/Right/Content`. I would recommend selecting both `Content` objects, so you only have to modify the settings once. Then you can change any setting you want, except for one property: `Overflow`. Do **NOT** change this property, as it will break the two column setup. Keep in mind, the text and color will get overridden with whatever you have entered on the main book's game object.

---