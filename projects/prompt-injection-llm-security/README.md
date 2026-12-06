# Prompt Injection & LLM Security

[Back to portfolio](../../README.md)

## Objective

Examine how an LLM application responds when an untrusted instruction conflicts with its intended role. In the academic lab, I looked at both the model's response and the tool activity an application can observe.

## Architecture and contribution

The tests involved a model or agent that received application instructions and a test input. In related coursework, I added logging around tool execution in a Python agent to make tool events visible during security testing.

```mermaid
flowchart LR
    A["Application instructions"] --> C["Model or agent"]
    B["Controlled lab input"] --> C
    C --> D["Model response"]
    C --> E["Tool invocation, when available"]
    E --> F["Local execution log"]
```

The diagram combines the testing perspective with the logging work. Tool availability depended on the exercise.

## Methodology and results

I worked through controlled prompt-injection exercises and documented observations about how test inputs interacted with application instructions. The logging change addressed a separate question: whether the agent invoked a tool during the interaction. This matters because a response that describes an action is insufficient evidence that the application performed it.

A synthetic scenario illustrates that distinction. Imagine an assistant summarizing a mock help desk note that contains a request to change the output format. The expected response is a summary in the application's required format. A changed format is a response-level observation. A recorded tool invocation would be a separate finding. This example illustrates the evaluation method and was written for the portfolio.

## Security considerations and lessons

An application's tool boundary is an appropriate place to enforce permissions. Prompt instructions can guide output, while server-side authorization can constrain which actions are possible. Tool logs also need their own access and retention rules because arguments and results may contain sensitive data.

The coursework supports qualitative observations and a logging implementation. This case study makes no measured claim about bypass rates or mitigation effectiveness.

## Proposed improvements

- Define expected response and tool behavior before each test.
- Give test agents only the tools required for the task, validate tool inputs at the application boundary, and use synthetic data in test runs.
- Record structured outcomes while omitting sensitive arguments and results. Repeat the same cases after each control change.
