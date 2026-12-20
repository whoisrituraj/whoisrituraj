# SwoshsVPN · From first connection to paid subscription

[**Rituraj Srivastava**](https://github.com/whoisrituraj) · Mobile subscriptions · US, UK and Canada

A trial can start before a customer knows whether the VPN works on their device. That made one question central to my work on subscriptions. **How many people actually connected before they had to decide whether to pay?**

I owned the customer journey from acquisition through onboarding, trial, renewal and retention. I ran A/B tests on onboarding, trial offers and paywalls across approximately **80,000 installs**. The app reached **2.4 million lifetime downloads**. That figure describes the scale of the product, separate from the test population.

## The first connection

The app shows three distinct steps. A customer picks a location, waits for the connection, then sees the active session and elapsed time. For activation, the important moment is when the app confirms the connection. Tapping the power button only tells me someone tried.

<p align="center">
<img src="swosh-locations.png" width="30%" alt="SwoshsVPN server picker with locations and favorites"> &nbsp;
<img src="swosh-connecting.jpg" width="30%" alt="Connecting state with a callout about the product’s zero-log policy"> &nbsp;
<img src="swosh-connected.jpg" width="30%" alt="Connected session with elapsed time and selected location">
</p>

### Returning to the app

Light mode changes how the session looks. Auto-connect, the kill switch and split tunneling change how the VPN behaves. That distinction matters when interpreting repeat use. A customer who enables auto-connect can use the VPN every day without opening the app every day.

<p align="center">
<img src="swosh-light.jpg" width="30%" alt="Active SwoshsVPN connection in light mode"> &nbsp;
<img src="swosh-controls.png" width="30%" alt="VPN settings showing auto-connect, kill switch and split tunneling">
</p>

*SwoshsVPN promotional images. The screens illustrate the product experience. The results below cover the broader subscription work.*

## What moved

![First successful connection increased from 60% to 85%. Trial-to-paid conversion increased from 18% to 24%. Both charts use the same 0–100% scale.](subscription-outcomes.svg)

| Measure | Starting rate | Ending rate | Change |
| --- | ---: | ---: | ---: |
| First successful connection | 60% | 85% | +25 percentage points |
| Trial users who became paying subscribers | 18% | 24% | +6 percentage points |

The two rates answer different questions. Trial conversion rose by a third relative to its starting point. At a constant 1,000 trial starts, that difference represents 60 additional paying subscribers. This is an illustration, not a count of subscribers acquired.

These are product-level results across the work. The figures do not isolate the effect of a specific paywall or establish that the connection improvement caused the conversion increase.

## The decision I’d defend

**Keep first connection in the subscription review.** A more prominent offer can increase trial starts while leaving someone unable to use the product. A smoother connection can also help people who never intend to subscribe. Either metric on its own can point the team toward the wrong next sprint.

Here’s how I would use those signals to set priorities now.

| What the team sees | First question | What I’d prioritize |
| --- | --- | --- |
| Trial starts rise while successful connections fall | Are new trial users getting stuck at permissions or server selection? | Trace the failure by device and app version before scaling the offer. |
| Connections improve while conversion stays flat | Do customers understand the price and when billing begins? | Test a clearer offer with the same price and trial length. |
| Conversion rises while first renewal falls | Does the offer attract customers who get lasting value? | Compare renewal, cancellations and refunds before increasing acquisition spend. |

## Experiment brief · A clearer trial decision

**Hypothesis.** Showing the renewal date and recurring price together at the decision point will help customers choose a plan they intend to keep.

- **Design.** Randomly assign eligible new users to the existing offer or the clearer version. Keep the underlying terms and required disclosures identical. Keep each user in the same group on return visits.
- **Primary measure.** Compare first renewals per eligible user once both groups have had the same opportunity to renew. Counting everyone assigned protects against a change in who starts the trial.
- **Diagnostics.** Inspect first connection, trial starts and paid conversion separately. Check country and platform differences before recommending a wider rollout.
- **Decision rule.** Agree on the minimum worthwhile lift and acceptable refund and cancellation rates before launch. Expand only if the renewal gain clears that threshold and the customer safeguards hold.

This is a proposed follow-up experiment. It illustrates how I would make a rollout decision with the team.

[Back to my portfolio](https://github.com/whoisrituraj) · [Marketplace growth at EGARAGI](https://github.com/whoisrituraj/egaragi) · [Building Parivar Mitra](https://github.com/whoisrituraj/parivar-mitra-android)
