Om te beginnen moet je in je assets map een object toevoegen genaamd **'animator'**. Noem deze right hand animator. open nu **Window > Animation > Animator**

Klik vervolgens op de + en voeg 2x een float toe. Noem ze **grip** en **trigger**. 

Dubbel klik nu op de blend tree en verander de blend type naar **2D Freeform Cartesian** en zet de eerste paramater op **Grip** en de tweede op **Trigger**.

<img src="https://github.com/MartijnvdLans/ProjectET/blob/main/Animation-1.png?raw=true">

De Motion list is nu empty. Om dit te verander klikken we op de + en voegen we een 4 motionfields toe. Zet ze op de volgende posities:

None (Motion) 0 0

None (Motion) 0 1

None (Motion) 1 0

None (Motion) 1 1

Als je nu in de oculus hands folder > Animations kijkt zie je een aantal objecten. Voeg de icoonjes met de driehoek toe aan de Motions.

r_hand_default_anim 0 0

r_hand_pinch_anim 0 1

r_hand_fist_anim 1 0

r_hand_fist_anim 1 1


<img src="https://github.com/MartijnvdLans/ProjectET/blob/main/Animation-2.png?raw=true" WIDTH="500px">

Herhaal deze stappen voor de linker hand.

### Script

Voeg vervolgens een nieuw script toe aan de assets en aan beide handmodellen in je project.

```c#

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;

public class HandPresence : MonoBehaviour
{
	public bool showController = false;
	public InputDeviceCharacteristics controllerCharacteristics;
	public List<GameObject> controllerPrefabs;
	public GameObject handModelPrefab;

	private InputDevice targetDevice;
	private GameObject spawnedController;
	private GameObject spawnedHandModel;
	private Animator handAnimator;

	// Start is called before the first frame update
	void Start()
	{
		TryInitialize();
	}

	void TryInitialize()
	{
		List<InputDevice> devices = new List<InputDevice>();

		InputDevices.GetDevicesWithCharacteristics(controllerCharacteristics, devices);

		foreach (var item in devices)
		{
			Debug.Log(item.name + item.characteristics);
		}

		if (devices.Count > 0)
		{
			targetDevice = devices[0];
			GameObject prefab = controllerPrefabs.Find(controller => controller.name == targetDevice.name);
			if (prefab)
			{
				spawnedController = Instantiate(prefab, transform);
			}
			else
			{
				Debug.LogError("Error");
				spawnedController = Instantiate(controllerPrefabs[0], transform);
			}

			spawnedHandModel = Instantiate(handModelPrefab, transform);
			handAnimator = spawnedHandModel.GetComponent<Animator>();
		}
	}
	void UpdateHandAnimation()
	{
		if (targetDevice.TryGetFeatureValue(CommonUsages.trigger, out float triggerValue))
		{
			handAnimator.SetFloat("Trigger", triggerValue);
		}
		else
		{
			handAnimator.SetFloat("Trigger", 0);
		}
		if (targetDevice.TryGetFeatureValue(CommonUsages.grip, out float gripValue))
		{
			handAnimator.SetFloat("Grip", gripValue);
		}
		else
		{
			handAnimator.SetFloat("Grip", 0);
		}
	}

	// Update is called once per frame
	void Update()
	{
		if (!targetDevice.isValid)
		{
			TryInitialize();
		}
		else
		{
			if (showController)
			{
				spawnedHandModel.SetActive(false);
				spawnedController.SetActive(true);
			}
			else
			{
				spawnedHandModel.SetActive(true);
				spawnedController.SetActive(false);
				UpdateHandAnimation();
			}
		}
	}
}

```

Dit script zorgt er ook meteen voor dat je handen tevoorschijn komen als de handen van Oculus Hands.
