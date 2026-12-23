# Meal Memory

**An iOS app that ends "what should we make?"** Save the dishes you love in one recipe bank, plan the week from it, and share the plan with your household.

> **Status:** in development and in use at home. Not on the App Store yet.

## Why we built this

Most of us know how to cook plenty of dishes. We just can't remember them when we're tired, busy or halfway through a meeting. So we fall back on the same three or four meals, or go back and forth over messages about what to make.

Most recipe apps try to help you discover something new. Our problem was different: remembering what we already love, at the moment we have to decide.

The recipes we wanted to try were no easier to find. They were scattered across Instagram saves, YouTube videos, Pinterest pins and browser tabs.

Meal Memory puts them all in one place, so you decide once and stop wondering every night.

## Who it's for

Couples, families and housemates who cook for themselves and want one shared answer to what's for dinner.

## How it works

1. **Build your recipe bank.** Paste a link from a recipe site or social media, or add a dish yourself.
2. **Plan the week.** Choose from your own recipes for breakfast, lunch, dinner and dessert.
3. **Share it.** Everyone in the household sees the same plan, updated live on their own phone.
4. **Shop and cook.** The week's ingredients become one grocery list.

If nothing is planned, tell **What can I cook?** what's in your fridge. It ranks your own recipes by how many ingredients you already have and shows what's missing.

## Importing recipes

| Source | Status |
|---|---|
| Recipe websites and blogs | Working |
| Pinterest | Working |
| Instagram | Working, when the recipe is in the caption |
| YouTube | Shorts work. Regular videos need a YouTube API key. The recipe must be in the description or on a linked page |
| TikTok | Not supported yet, because TikTok blocks automated reading of its pages |

Many recipe sites publish their recipes in a structured format, which the app reads directly without AI. For everything else, Claude turns the caption or page text into ingredients and steps.

## How we check the AI

An AI import can be partly right: the correct dish, but two ingredients missing. A pass/fail test hides that, so imports are graded against an answer key for the ingredients found and the order of the steps.

The tests also include posts with no recipe, where the right answer is to return nothing. A missed recipe is a small annoyance, but an invented one ends up in your recipe bank.

More in the [eval guide](docs/reference-evals.md).

## Built with

- **App:** SwiftUI, iOS 16+
- **Backend:** Supabase (Postgres, sign-in, storage, live sync and Edge Functions)
- **AI:** Claude Haiku, for recipes that aren't in a structured format

## Learn more

- [Getting started](docs/tutorial-getting-started.md)
- [Architecture](docs/explanation-architecture.md)
- [All documentation](docs/README.md)
- [Website](https://trippinwithpuneet.github.io/meal-memory/)
