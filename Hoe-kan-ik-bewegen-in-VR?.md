In VR zijn er verschllende manieren om te bewegen. zo heb je teleporteren en lopen met de joystick. Ik ga proberen doormiddel van een tutorial beide er in te verwerken.

## Stap 1: Lopen
Om te beginnen moet je een script toevoegen door middel van add component in de "VR Rig". Vervolgens moet je de volgende code toevoegen:

```c

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR; // add this line
using UnityEngine.XR.Interaction.Toolkit; // add this line

public class ContinuousMovement : MonoBehaviour
{
    public XRNode inputSource; // add this line

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
       
    }
}

```

Als je nu bij de componenten kijkt zie je "**Input Source**" staan. verander deze naar Left Hand. Dit doe je om aan te geven dat je met je linker joystick wilt gaan lopen, zoals gebruikelijk is in VR.

Volg nu de volgende code toe:

```c
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.Interaction.Toolkit;

public class ContinuousMovement : MonoBehaviour
{
    public float speed = 1; // ADD THIS LINE
    public XRNode inputSource;
    private Vector2 inputAxis; // ADD THIS LINE
    private CharacterController character; // ADD THIS LINE

    // Start is called before the first frame update
    void Start()
    {
        character = GetComponent<CharacterController>(); // ADD THIS LINE
    }

    // Update is called once per frame
    void Update()
    {
        InputDevice device = InputDevices.GetDeviceAtXRNode(inputSource); // ADD THS LINE
        device.TryGetFeatureValue(CommonUsages.primary2DAxis, out inputAxis); // ADD THIS LINE
    }

//ADD THIS BLOCK
    private void FixedUpdate()
    {
        Vector3 direction = new Vector3(inputAxis.x, 0, inputAxis.y);

        character.Move(direction * Time.fixedDeltaTime * speed);
    }
}

```

Vervolgens ga je terug naar Unity en voeg je de component "**Character Controller" toe. Optioneel voor kleine verbetering in de speelstijl zet je **center** op **0, 1, 0** en **Radius** op **0.15**

Het is nu mogelijk om te lopen met je linker joystick!

## Stap 2: Teleporteren / Draaien