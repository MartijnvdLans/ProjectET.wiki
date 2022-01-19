In VR zijn er verschllende manieren om te bewegen. zo heb je teleporteren en lopen met de joystick. Ik ga proberen doormiddel van een tutorial beide er in te verwerken.

## Code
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

Als je nu bij de componenten kijkt zie je "**Input Source**" staan. verander deze naar Left Hand