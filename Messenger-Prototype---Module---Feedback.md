# [MessengerPrototype](/odinblockchain/wiki/wiki/Messenger-Prototype-Webapp) :: [Module](/odinblockchain/wiki/wiki/Messenger-Prototype-Webapp#prototype-modules) :: Feedback

## Feedback.Overview
The Feedback module serves as the gateway for accepting user input. As an open-source, user-centric Messenger Prototype, this module allows direct engagement from the end user allowing them to provide ideas, questions, or constructive critisism.

## Feedback.Services

### FeedbackService
#### Methods
```
FeedbackService.fetchFeedbackTypes$() : Observable
// Fetches available feedback types/categories that an end
// user can submit feedback to.
// Observable, and returns an array of FeedbackType objects.

FeedbackService.postFeedback$(feedback Feedback{}) : Observable
// Submits a Feedback object to be saved externally.
// Observable, and returns true/false based on success of saved feedback.
```

#### Models
```
FeedbackType = {
  (String) name: '', // Name of the feedback type / category
  (String) id: '' // Unique identifier of the feedback type / category
}

Feedback = {
  (String) type: '', // The unique key for a Feedback Type
  (String) subject: '', // Optional. The subject of their feedback
  (String) body: '', // The feedback body
}
```