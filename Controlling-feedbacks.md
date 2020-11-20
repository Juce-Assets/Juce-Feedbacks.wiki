#### [Home](https://github.com/Juce-Assets/Juce-Feedbacks/wiki/Home) >> [Usage guide](https://github.com/Juce-Assets/Juce-Feedbacks/wiki/Usage-guide) >> Controlling feedbacks

## Controlling feedbacks

### Playing:

You have two principal ways of playing a FeedbacksPlayer. The first of them is setting the component to Execute On Awake. If the setting is toggled, it will play at the moment the component is spawned.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide12.png)

The other way (and the most common) is doing it through script.

You just need to get a reference of the FeedbacksPlayer, and then call Play();

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide13.png)

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide14.png)

You can also call `Kill()`, to automatically stop the execution, or `Complete()`, to automatically reach the final state.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide15.png)

### Knowing when finished

To know if a FeedbacksPlayer has finished playing, you have two ways:

- Using a System.Action, that you pass at the Play method

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide16.png)

- Or using Task, so you can await.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide17.png)

### Extra control:

Once it's playing, you can:
- Kill the feedback, so it instantly stops playing.
- Complete the feedback, so it instantly reaches its final state.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide15.png) 

### [Next section](https://github.com/Juce-Assets/Juce-Feedbacks/wiki/Modifying-values-through-scripting)
