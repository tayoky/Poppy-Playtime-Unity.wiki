Custom hand is divide into too part : hand settigs and hand API

# Hand settings 
when you create an hand you have to add the Hand componant :   
|parameter|decription|
|---------|----------|
|Can Fire| is false you can shoot the hand |
|Can Grab |if can grab object if false the hand can still grab special grab|
|Can Pull| if the hand can pull object with rigidbody|
|Sepcial Grab|list of tag the hand can grab object with tag that is here|
|Script| custom script ,just put your custom script on the hand and put here (Custom hand script have to use the hand api)|
# hand API
the hand api is very simple in your script you can use every Unity function (e.g. FixedUpdate) but you have four new functions   
## functions
|function|description|
|--------|-----------|
|OnFire|call every time you shoot the hand ,if CanFire is false call evry time you press the mouse button|
|OnGrab|call every time you grab on object (take an Transform parameter of the object)|
|OnRetract|call when you finsish retract|
|Pull|call every *Fixed* frame of pulling |

## exemple
because human learn more easily with exemple this is an exemple
```
using system;
using UnityEngine;
pulbic class DemoHand : MonoBehaviour 
{
    // the on grab function
    public void OnGrab(Transform grabed_obj)
    {
        Debug.log("you have grab object : " + grabed_obj.name);
    }
}
```
this script log on the console the object you grab