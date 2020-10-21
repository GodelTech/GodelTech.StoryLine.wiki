Scenario is composed of the following building blocks:
* Actions
* Action builders
* Expectations
* Expectation builders
## Actions
Action is defined by the following contract:
```c#
    public interface IAction
    {
        void Execute(IActor actor);
    }
```
This any logic which may be executed against the provided actor. This action may use or may not use artifacts which can be located in artifacts collection of actor. Typical action may also add one or many artifacts which can be results of action execution.
**NOTE**: It's recommended to put action execution results into actor's artifact collection. This approach allows further actions to be build using these artifacts.
## Action builders
Action build is class which provides convenient interface for action definition. In order to create action builder the following needs to be done:
* Artifact builder must have constructor without parameters.
* `IActionBuilder` contract must be implemented.
Contact is defined as follows:
```c#
    public interface IActionBuilder
    {
        IAction Build();
    }
```
It's recommended to implement action builders which perform configuration using fluent syntax. Here is example of `HttpRequest` action: 
```c#
    .Performs<HttpRequest>(x => x
        .Method("GET")
        .Url("/swagger/ui/index.html"))
```
**NOTE**: Configuration of action builder is optional. So the following syntax is also valid:
```
    .Performs<Action1>()
```
It could happen the action builder needs to use artifacts created on previous steps to create actions. To perform this kind of configuration overloaded methods `HasPerformed<TArtifactBuilder, TArtifact1, ...>` and `Performs<TArtifactBuilder, TArtifact,...)` can be used. It's allowed to use up to three artifacts to define action. Here is example of such configuration:
```c#
            Scenario.New()
                .Given()
                    .HasPerformed<CreateTransaction>()
                .When()
                    .Performs<HttpRequest, TransactionDocument>((x, t) => x
                        .Method("GET")
                        .Url($"/v1/transactions/{t.Id}"),
                        x => x.TransactionId = 123)
                .Then()
                    .Expects<HttpResponse>(x => x
                        .Status(HttpStatusCode.OK))
                .Run();
```
Action builder named `HttpRequest' uses artifact of type `TransactionDocument` which matches filter expression `x => x.TransactionId = 123`. Artifact search is performed against current actor.

**NOTE**: HasPerformed and Performs actions uses the same action builders and have the same purpose and semantics.

## Expectations
Expectations define conditions which are executed against artifacts of current actor. Contract of expectation is defined as follows:
```c#
    public interface IExpectation
    {
        void Validate(IActor actor);
    }
```
If expectation is not satisfied `ExpectationException` must be thrown by implementation of this interface.

**IMPORTANT**: Expectations must not modify collection of actor's artifacts.
## Expectation builders
Expectation builders are very similar to action builders. They have the same usage semantics and features. Expectation builder implementation must meet the following conditions:
* Class must have constructor without parameters
* Class must implement `IExpectationBuilder` interface.
`IExpectationBuilder` interface is defined as follows:
```c#
    public interface IExpectationBuilder
    {
        IExpectation Build();
    }
```
It's recommended to perform configuration of expectation builder using fluent syntax. 
The following features are supported by expectation builders:
* Execution of expectations against current actor
* Ability to use up to three artifacts to configure expectation builder
* Ability to apply filter for artifacts used to configure expectation
