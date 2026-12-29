# Simple Jupyter notebook test

## Purpose

A Jupyter notebook, which will be run in Google Colab, will be created to test the ability to create a very basic application as laid out in CLAUDE.md.

This notebook will have a simple interface, such as Gradio or similar, which will front the application. The frontend will prompt the user to describe their ingredients or desired recipe outcome. There will then be the LLM calls to create or acquire the recipe, including all aspects of that process as laid out in CLAUDE.md

## Notes

As this is also a learning exercise, simplicity should be favored at first.

## Technical Decisions

The decision as to which LLM to use to create the recipe, and which LLM used to check it, will be left to you.
You'll first create a brief planning document laying out these choices.

## Answers to Questions

1. Don't worry about the dietary knowledge yet. The idea is simply to test the creation of recipes from a given list of ingredients.
2. 'Acquire the recipe' means get the LLM to generate it. No need to search just yet.
3. I have OpenRouter, OpenAI, Anthropic API keys.
4. No cost limit. We can use the best model available to us.
5. The notebook should be simple, prompting the user to list their ingredients and/or to describe what they'd like to make.
6. Let's create a folder called 'docs' for any further planning documentation. Move this file into it as well once created.
