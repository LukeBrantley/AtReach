# Future considerations

These are ideas to evaluate in later iterations, not additions to the agreed prototype scope.

## Salesforce connector or API

Explore connecting AtReach to Salesforce to reduce duplicate entry and support the attribution team's existing operational workflow. Confirm which records and actions should be read, created, or synchronized, the direction of synchronization, and which system owns case status, outreach history, and follow-up. No integration or synchronization rules are approved yet.

## Member mailings for PCP change forms

Explore an API or connector that sends members a request to complete and submit the payer-specific change-of-PCP form, with the completed form returned to the appropriate payer. Capture the mailing and form/submission status so staff can distinguish sending a request from payer-recognized resolution. Confirm whether “mail” means postal mail, email, or both, and confirm the return/submission route before implementation.

**Policy assumption to validate:** Repeat mailings may need to be at least 30 days apart. This is an idea from the user, not an approved ACO or payer rule. Determine the applicable member/payer scope, which send event starts the interval, and how prior mailings are tracked across systems before enforcing a frequency rule. No mailings or connector setup are authorized by recording this idea.

## Current insurance and plan information with card images

Explore ingesting and storing current member insurance/plan details and supporting images of insurance cards. Preserve the relevant payer relationship, source, capture date, and effective dates; a card image alone should not be presented as verified active coverage. Confirm the approved storage/access/retention approach and how new images replace or supplement older evidence before real-member use.

## Utilization trends for outreach context

Explore additional utilization context to help the coordinator prepare for and guide the member conversation, beyond the current last-known visit dates and 24-month counts. Candidate views include primary care visits over time, in-network versus OON patterns, provider changes, and other relevant utilization summaries. Confirm which measures help staff, which data sources support them, and how lookback windows, completeness, and freshness are displayed. These trends would inform the conversation, not replace member confirmation or automatically change attribution.

## Outreach attempt thresholds

The MVP displays recorded outreach counts and history without enforcing a minimum or maximum attempt count for manual closure. Evaluate a proposed maximum-outreach or outreach-to-close rule later using operational feedback and the ACO's approved practices. No three-attempt rule is approved for the prototype.

## Clinical-only attribution mismatches with zero qualifying claims

The user explicitly retained the zero-claims exclusion for the MVP, including cases like Taylor where clinical records support an OON PCP relationship. Keep two outreach priority tiers; incomplete-evidence cases such as Casey remain in Needs review rather than a third outreach tier.

In a later iteration, evaluate whether verified clinical evidence justifies outreach when qualifying claims are zero. Assess case volume, confirmed mismatches, coordinator time per case, and documented resolution rates before changing eligibility or priority. Validate clinical encounter definitions, observation completeness, and claims-lag handling with the source owner. Retain these records under the agreed retention policy so the population can be evaluated; this does not authorize real-data ingestion or new pilot analytics work now.

## OON PCP confirmation when attribution sources agree

**Scenario:** The member remains under ACO financial risk, but payer attribution and the ACO model both identify the same outside-network provider. Agreement between provider fields alone does not establish that ACO risk accountability or the outside-network care issue has been resolved.

**Proposed future capability:** Explicitly identify these cases and help the ACO attribution coordinator/outreacher confirm the member's actual PCP and guide the member through communicating that information to the payer using the appropriate payer process.

The model's selection is evidence for review; the member must confirm their actual PCP and preference. Preserve the distinction between member confirmation, communication to the payer, and payer-recognized changes. Communication alone does not prove an attribution update or release of ACO financial accountability.

Before implementation, validate case-identification rules, payer-specific procedures, required evidence, and closure criteria with the attribution team and contracting. The README already describes supporting members who prefer outside-network care; this idea adds explicit identification and guidance for the source-agreement scenario. It does not authorize portal submission automation. The current prototype includes prioritized OON and in-network attribution mismatches; this future idea concerns agreement on the same OON provider, rather than a mismatch.
