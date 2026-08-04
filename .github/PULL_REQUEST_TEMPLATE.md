<!-- A PR is where design conversations happen with concrete code to point
at (PROJECT.md → How we'll work). The diff explains what; this page explains
why. -->

## What

<!-- One or two sentences. Link the ticket: "Closes #N". -->

Closes #

## Decisions

<!-- Tickets deliberately leave design choices to the implementer. Record
here what you chose and why — read-state shape, what "due" means, error
formats, anything a reviewer or future reader would ask "why this way?"
about. Delete if the ticket left nothing open. -->

## How to verify

<!-- What a reviewer runs or clicks to see it working, beyond CI. -->

## Estimate check

<!-- The ticket carries an estimate. Record the actual. If they differ,
say which assumption broke — that's the point of estimating. -->

Estimated: · Actual:

## Checklist

- [ ] `make check` is green locally
- [ ] Tests document the new behavior (a bug fix ships with the input that exposed it)
- [ ] Acceptance criteria on the ticket are checked off
- [ ] New vocabulary is added to PROJECT.md in this PR, if any was introduced
- [ ] No secrets, tokens, or unredacted URLs in code or logs
