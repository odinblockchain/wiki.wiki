### :// Feedback

#### Feedback.Overview
The **Feedback** module serves as the gateway for accepting user input. As an open-source, user-centric Messenger Prototype, this module allows direct engagement from the end user allowing them to provide ideas, questions, or constructive critisism.

#### Feedback.Services
<details>
  <summary>FeedbackService</summary>
  
  ##### `(Observable) fetchFeedbackTypes$()`
  Fetches available feedback types/categories that an end user can submit feedback to. Returns an array of FeedbackType objects. This can be observed by the caller to act upon the result.

  ##### `(Observable) postFeedback$(feedback Feedback{})`
  Submits a Feedback object to be saved externally.

  ```
  Feedback = {
    (String) type: '', // The unique key for a Feedback Type
    (String) subject: '', // Optional. The subject of their feedback
    (String) body: '', // The feedback body
  }
  
  FeedbackType = {
    (String) name: '', // Name of the feedback type / category
    (String) id: '' // Unique identifier of the feedback type / category
  }
  ```

</details>