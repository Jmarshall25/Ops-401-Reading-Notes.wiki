# Cloud Security

1. Explain the levels of abstraction in AWS to someone without a technical background.

* Instance: Renting a car.
* Container: Greenhouse.
* Function: ChatGPT. (directness over a google search)
* Bare Metal: Building a tent

2. What are the control plane and data plane responsible for in container abstraction?

* The control plane is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. The data plane is responsible for providing capacity so that those containers can actually run and connect to a network.

3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

* Lambda falls under the function abstraction. What makes Lambda so special is its event-driven model. Not only can you invoke Lambda directly but you can trigger a Lambda function upon an event in another AWS service. 

[Cloud Security](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)