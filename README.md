# Access OS

A directory might list a therapist as in network while the office says it accepts only a different plan from the same insurer. Access OS helps people decide which offices to call by comparing directory listings with recent reports for their plan.

## How to read a result

- Check that the plan matches. An office can accept one plan and decline another.
- Look at when people contacted the office. Recent reports carry more weight.
- Look for disagreement. Conflicting accounts lower confidence, and missing evidence leaves the answer open.

A listing alone cannot confirm whether an office will accept a new patient or offer an appointment. Verify coverage with the office and insurer before booking.

## Design decisions

The Next.js and TypeScript application keeps a provider’s identity separate from reports about a particular plan. That distinction lets the same office have different evidence for different plans. People reporting a call should leave out names, diagnoses and other sensitive details.

This repository contains the [MIT-licensed case study](LICENSE). The production code and scoring implementation are private.
