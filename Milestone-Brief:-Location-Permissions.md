_See [Location Permissions Milestone #16](https://github.com/revelry-foundation/nightingale/milestone/16)_

## Problem Statement

Our current Proof of Concept mobile app requests location permissions immediately upon launching the app, even with the recent onboarding flow work completed as part of [#58](https://github.com/revelry-foundation/nightingale/issues/58).

This is a poor user experience and will likely result in app abandonment at a high frequency.

## Resources

Here's a [very detailed article from the Nielsen group](https://www.nngroup.com/articles/permission-requests/) re: UX / design considerations for permission requests. Please read it for full context if this is a new concept.

## Goals

1. Create an onboarding flow that does not require immediately granting location permissions.
2. Include a "double-opt-in" whenever prompting permissions (let the app ask educate the user and as for their consent; only fire the OS permission dialogue if the user taps the corresponding CTA)
3. For users that choose to skip permissions during onboarding, create opportunities within the main view(s) of the app for the user to reconsider and ultimately grant the necessary permissions.
4. For users that might trigger the OS permissions dialogue and deny the permissions, figure out if those permissions can be re-prompted using a similar approach to 3).