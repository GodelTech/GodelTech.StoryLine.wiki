Scenario consists of the following main constructs:
* **Given** block defines setup (e.g. preparation) actions which needs to happen.
* **When** block defines actions which perform actions to test.
* **Then** block defines expected outcome of test scenario.
* **Run** block define execution policy of scenario and invokes actions and expectations.
Here is example of REST service test scenario:
```c#
            Scenario.New()
                .Given()
                    .HasPerformed<CreateTransaction>()
                .When()
                    .Performs<HttpRequest, TransactionDocument>((x, t) => x
                        .Method("GET")
                        .Url($"/v1/transactions/{t.Id}"))
                .Then()
                    .Expects<HttpResponse>(x => x
                        .Status(HttpStatusCode.OK))
                .Run();
```
In this test scenario **Given** block specifies that transaction must be created before actions in **When** block are executed. **When** block defines HTTP GET request which needs to be executed against tested REST service. Generic method `Performs` accepts two type parameters. First parameter is action builder type and second parameter is artifact created on the one of previous steps (e.g. by `CreateTransaction` action). **Then** block defines expectations which verifies that HTTP status code 200 was returned by endpoint. **Run** executes actions and expectations once.