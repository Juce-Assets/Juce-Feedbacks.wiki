#### [Home](https://github.com/Juce-Assets/Juce-Feedbacks/wiki/Home) >> [Usage guide](https://github.com/Juce-Assets/Juce-Feedbacks/wiki/Usage-guide) >> Creating new feedbacks

## Creating new feedbacks

Creating new feedbacks is very easy if you know what you are doing. In this section, you will learn all the necessary steps!

### Setup

To start, you need to create a new class that inherits from Feedback. For the feedback to be shown by the FeedbacksPlayer, you will need to add the FeedbackIdentifier attribute, where the first value is the name of the feedback, and the second one is the category. 

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide20.png)

Next you will need to override the following functions:

- GetFeedbackErrors: allows the feedback to show error information on the editor, about something that is not properly set up. This error will be shown then as red text error under the feedback. Return true if there is an error and set the message error on the out string errors.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide23.png)

- GetFeedbackTargetInfo: gets information about the target of the feedback. Normally this is the name of the GameObject, but it can be whatever you want. This text is going to be shown beside the name of the feedback.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide24.png)

- GetFeedbackInfo: allows for showing important preview information about the feedback, that is going to be shown on the editor when the feedback is collapsed. For every property that you want to show, you need to add a new entry on the ref List<string> infoList, so it's properly formatted.

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide33.png)

- OnExecute: function that is actually called when the feedback starts. We will see more information about this in the following sections.

### Variables

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide21.png)

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide22.png)


![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide25.png)

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide26.png)

![](https://github.com/Juce-Assets/Juce-Feedbacks/blob/develop/Misc/UserGuide/UserGuide27.png)
