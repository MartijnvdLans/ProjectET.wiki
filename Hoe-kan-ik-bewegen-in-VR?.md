In VR zijn er verschllende manieren om te bewegen. zo heb je teleporteren en lopen met de joystick. Ik ga proberen doormiddel van een tutorial beide er in te verwerken.

## Stap 1: Lopen
Om te beginnen moet je een script toevoegen door middel van add component in de "VR Rig". Vervolgens moet je de volgende code toevoegen:

```c#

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

```c#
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

Het is nu mogelijk om te lopen met je linker joystick! Het enige probleem nu is dat je maar 1 richting op loopt. Altijd naar voren vanaf het eerste punt dat je ziet, maar als je je hoofomdraaid wordt naar voren naar achteren. Om dit op te lossen komt er een nieuw stukje code bij:

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.Interaction.Toolkit;

public class ContinuousMovement : MonoBehaviour
{
    public float speed = 1;
    public XRNode inputSource;

    private XRRig rig; // ADD THIS LINE
    private Vector2 inputAxis;
    private CharacterController character;

    // Start is called before the first frame update
    void Start()
    {
        character = GetComponent<CharacterController>();
        rig = GetComponent<XRRig>(); // ADD THIS LINE
    }

    // Update is called once per frame
    void Update()
    {
        InputDevice device = InputDevices.GetDeviceAtXRNode(inputSource);
        device.TryGetFeatureValue(CommonUsages.primary2DAxis, out inputAxis);
    }

    private void FixedUpdate()
    {
        Quaternion headYaw = Quaternion.Euler(0, rig.cameraGameObject.transform.eulerAngles.y, 0);  // ADD THIS LINE
        Vector3 direction = headYaw * new Vector3(inputAxis.x, 0, inputAxis.y);

        character.Move(direction * Time.fixedDeltaTime * speed);
    }
}

```

## Stap 2: Zwaartekracht toevoegen

In de vorige stap hebben we gezien hoe we moeten lopen. Het enige probleem nu is dat wanneer we hoog staan, we niet meer omlaag gaan. Hiervoor moeten we zwaartekracht toevoegen. Dit kan met het volgende stukje code:

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.Interaction.Toolkit;

public class ContinuousMovement : MonoBehaviour
{
    public float speed = 1;
    public XRNode inputSource;
    public float gravity = -9.81f; // ADD THIS LINE
    public LayerMask groundLayer; // ADD THIS LINE
    private float fallingSpeed; // ADD THIS LINE
    private XRRig rig;
    private Vector2 inputAxis;
    private CharacterController character;

    // Start is called before the first frame update
    void Start()
    {
        character = GetComponent<CharacterController>();
        rig = GetComponent<XRRig>();
    }

    // Update is called once per frame
    void Update()
    {
        InputDevice device = InputDevices.GetDeviceAtXRNode(inputSource);
        device.TryGetFeatureValue(CommonUsages.primary2DAxis, out inputAxis);
    }

    private void FixedUpdate()
    {
        Quaternion headYaw = Quaternion.Euler(0, rig.cameraGameObject.transform.eulerAngles.y, 0);
        Vector3 direction = headYaw * new Vector3(inputAxis.x, 0, inputAxis.y);

        character.Move(direction * Time.fixedDeltaTime * speed);

//ADD THIS BLOCK
        bool isGrounded = CheckIfGrounded();
        if (isGrounded)
            fallingSpeed = 0;
        else
            fallingSpeed += gravity * Time.fixedDeltaTime;

        character.Move(Vector3.up * fallingSpeed * Time.fixedDeltaTime);
// TILL THIS
    }

// ADD THIS BLOCK
    bool CheckIfGrounded()
    {
        Vector3 rayStart = transform.TransformPoint(character.center);
        float rayLenght = character.center.y + 0.01f;
        bool hasHit = Physics.SphereCast(rayStart, character.radius, Vector3.down, out RaycastHit hitInfo, rayLenght, groundLayer);
        return hasHit;
    }
}

```

## Stap 3: Character mee laten volgen

Het probleem waar we nu tegen op lopen is dat we wel bewegen, maar de character niet mee beweegt. Hierdoor kunnen problemen ontstaan met interactie met de objecten. Wederom moet er een stukje code bij om dit op te lossen.

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using UnityEngine.XR.Interaction.Toolkit;

public class ContinuousMovement : MonoBehaviour
{
    public float speed = 1;
    public XRNode inputSource;
    public float gravity = -9.81f;
    public LayerMask groundLayer;
    public float additionalHeight = 0.2f; // ADD THIS LINE

    private float fallingSpeed;
    private XRRig rig;
    private Vector2 inputAxis;
    private CharacterController character;

    // Start is called before the first frame update
    void Start()
    {
        character = GetComponent<CharacterController>();
        rig = GetComponent<XRRig>();
    }

    // Update is called once per frame
    void Update()
    {
        CapsuleFollowHeadset(); // ADD THIS LINE

        InputDevice device = InputDevices.GetDeviceAtXRNode(inputSource);
        device.TryGetFeatureValue(CommonUsages.primary2DAxis, out inputAxis);
    }

    private void FixedUpdate()
    {
        Quaternion headYaw = Quaternion.Euler(0, rig.cameraGameObject.transform.eulerAngles.y, 0);
        Vector3 direction = headYaw * new Vector3(inputAxis.x, 0, inputAxis.y);

        character.Move(direction * Time.fixedDeltaTime * speed);

        bool isGrounded = CheckIfGrounded();
        if (isGrounded)
            fallingSpeed = 0;
        else
            fallingSpeed += gravity * Time.fixedDeltaTime;

        character.Move(Vector3.up * fallingSpeed * Time.fixedDeltaTime);
    }

// ADD THIS BLOCK
    void CapsuleFollowHeadset()
    {
        character.height = rig.cameraInRigSpaceHeight + additionalHeight;
        Vector3 capsuleCenter = transform.InverseTransformPoint(rig.cameraGameObject.transform.position);
        character.center = new Vector3(capsuleCenter.x, character.height / 2 + character.skinWidth, capsuleCenter.z);
    }
// TILL HERE
    bool CheckIfGrounded()
    {
        Vector3 rayStart = transform.TransformPoint(character.center);
        float rayLenght = character.center.y + 0.01f;
        bool hasHit = Physics.SphereCast(rayStart, character.radius, Vector3.down, out RaycastHit hitInfo, rayLenght, groundLayer);
        return hasHit;
    }
}

```

## Stap 4: Draaien (en Teleporteren)
Nu dat je camera, lopen, zwaartekracht en character goed staan zit er nog maar 1 ding op. Zorgen dat je character kan (teleporten en) draaien met de rechter joystick. Gelukkig is dit enorm makkelijk, omdat Unity dit mee heeft geleverd in de XR Rig

Om te draaien moeten we een component toevoegen aan de VR Rig, namelijk Snap Turn Provider (Device-Based). Bij controllers moet **size** op **1** en **Element 0** op **Right Controller**. **Activation Timeout** Moet op **0.2** Om sneller te kunnen daaien.

<img src="https://github.com/MartijnvdLans/ProjectET/blob/main/Movement-1.png?raw=true" WIDTH="300px">

## Problemen

Op een gegeven moment toen alles werkte paste ik wat dingen aan. Toen ik dit had gedaan liep ik opeens 50 meter in the lucht. Na het zoeken wat het probleem was zag ik dat ik mijn plane had gescaled naar 50, waardoor alles in lengte, breete en hoogte dus ook veranderde.