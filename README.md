# OpenClaw Autonomous Research Agent

This project demonstrates an autonomous research agent built using OpenClaw.

The agent researches a founder or CEO by using web search, gathering information from multiple sources, maintaining session memory, and generating a structured research report.

## Assignment

Build an OpenClaw-based autonomous internet exploration agent that researches a founder or CEO.

## What the Agent Does

The agent follows this workflow:

1. Takes the founder/CEO name as input.
2. Uses web search to gather information from multiple sources.
3. Extracts important facts and insights.
4. Maintains context using OpenClaw session memory.
5. Generates a structured report.

## Tech Stack

- OpenClaw
- OpenRouter as LLM provider
- Tavily Search
- OpenClaw session-memory hook

## Example Task

```txt
Research Jensen Huang, CEO of NVIDIA.
Use web search, gather multiple sources, and generate a structured report.