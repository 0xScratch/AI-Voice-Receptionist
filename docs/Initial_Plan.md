# AI Voice Receptionist — Initial Product & Technology Notes

## Product direction

Build an AI-powered voice receptionist that helps businesses handle customer inquiries and appointment bookings through natural voice conversations.

Businesses should eventually be able to provide their business information, services, prices, operating hours and calendar access.

The receptionist uses this information to answer customer questions and perform supported tasks.

## Product decisions still open

- Whether the product will be offered as a self-service application or a managed service.
- Whether the initial implementation will target one business or multiple businesses.
- Whether businesses will configure their own receptionist or we will configure it for them.
- What dashboard and configuration features will be necessary.

These decisions will be revisited as the prototype develops.

## Important product consideration

The application should eventually consider multilingual conversations, particularly English, Hindi and Hinglish, given the intended Indian business context.

## Initial technology exploration

**LiveKit Agents**
- Preferred candidate for the initial voice-agent experiment.
- Provides a developer framework for real-time AI voice agents.
- Supports integration with external AI, STT and TTS providers.

**Voice.ai**
- Potential voice-generation provider.
- Offers text-to-speech, voice cloning and voice-agent capabilities.
- Will be evaluated if its capabilities are useful to our requirements.

**Pipecat**
- Alternative real-time AI framework.
- Not included in the initial experiment.

## Initial technical experiment

Build a basic voice assistant using the LiveKit Agents Python SDK.

Objectives:
1. Understand the agent framework.
2. Get a working voice conversation.
3. Understand speech recognition, language models and voice generation.
4. Experiment with agent instructions.
5. Understand how tools can connect the agent to external application functionality.

No business integrations or appointment booking in this experiment.

## Guiding principle

Use existing frameworks and services where appropriate, while developing our own application logic, integrations, reliability mechanisms and product functionality.
