This page will serve as temporary guidance for modification of Post Processing at runtime. This is all subject to change as the Post Processing stack is still in a beta phase.

Changing the asset at runtime is one way of doing it and it will work fine, but it's not optimal as it will permanently alter the original asset.

Another way would be to keep an internal copy of the asset and modify it instead (so that the profile asset becomes the "default" state, or "initial state").

Here's a simple pulsating vignette effect using this technique:

```
using UnityEngine;
using UnityEngine.PostProcessing;

[RequireComponent(typeof(PostProcessingBehaviour))]
public class AnimationDemo : MonoBehaviour
{
    PostProcessingProfile m_Profile;

    void OnEnable()
    {
        var behaviour = GetComponent<PostProcessingBehaviour>();

        if (behaviour.profile == null)
        {
            enabled = false;
            return;
        }

        m_Profile = Instantiate(behaviour.profile);
        behaviour.profile = m_Profile;
    }

    void Update()
    {
        var vignette = m_Profile.vignette.settings;
        vignette.smoothness = Mathf.Abs(Mathf.Sin(Time.realtimeSinceStartup) * 0.99f) + 0.01f;
        m_Profile.vignette.settings = vignette;
    }
}
```

If you need more complex setups you'll probably want the internal profile copy to be handled by a manager. For an example of this you can see/use Keijiro's [Post Processing Utilities](https://github.com/keijiro/PostProcessingUtilities).