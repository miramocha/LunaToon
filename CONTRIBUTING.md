# Contributing

Thank you for contributing to LunaToon.

## Before you start

- Read the normative specs in [LunaToon-Specs](https://github.com/miramocha/LunaToon-Specs).
- Keep portable shading contracts in LunaToon-Specs; keep Unity shaders, C#, and
  packaging changes in this repository.
- Match Unity `6000.3.7f1` and URP `17.3.0` unless a change intentionally bumps those pins
  (update the [Unity host profile](https://github.com/miramocha/LunaToon-Specs/blob/main/implementations/lunatoon-unity.md)
  when pins change).

## Development

1. Open this project in Unity `6000.3.7f1`.
2. Prefer focused diffs: one feature or integration area per PR.
3. When behavior is meant to be portable, update or add the matching note in LunaToon-Specs
   and link it from the PR description.

## Pull requests

- Keep Unity implementation detail out of LunaToon-Specs unless it must be normative.
- If property names or shading semantics change, update the relevant feature spec (or open
  a specs PR) in the same change set when practical.
