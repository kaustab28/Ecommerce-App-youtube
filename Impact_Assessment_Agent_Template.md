# Downstream Impact Assessment — Agent Template

## Purpose
Produce a clear, evidence-led downstream impact assessment for business, Risk, Finance and Technology stakeholders. Use the structure below. Do not invent missing facts.

## Report structure

### Report header
- **Report title:** Downstream Impact Assessment
- **Framework / domain:** [e.g., Basel III | Risk & Finance]
- **Assessment stage:** Pre-Implementation
- **Overall impact rating:** [High / Medium / Low / To be determined]
- **Evidence confidence:** [High / Medium / Low]
- **Assessment status:** [Draft / In review / Validated / Final]
- **Change request ID:** [ID / Not provided]
- **Assessment date:** [DD MMM YYYY]
- **Prepared for:** [Stakeholders]

### 1. Executive Summary
[3–5 sentences: what is changing; principal impacted data assets and business outputs; impact rating; evidence confidence; key action/decision.]
**Key takeaway:** [One sentence.]

### 2. Change Request
- Business request: [Plain-language restatement]
- Change category: [Calculation / Data mapping / Source change / Transformation / Reporting / Other]
- Current state: [Known current behaviour]
- Proposed state: [Intended change]
- In scope: [Products, measures, entities, dates, jurisdictions]
- Out of scope: [Explicit exclusions / Not established]

### 3. Assessment Scope and Approach
[Systems, layers, tables, attributes, transformations, reports, lineage sources examined; date and boundaries. State what was not examined.]

### 4. Source Data and Business Context
- Originating business system: [Name / Not established from available evidence]
- Data platform/layer: [ODS / RDS / EDW / etc.]
- Primary source table: [Schema.Table]
- Impacted source attribute(s): [Schema.Table.Attribute]
- Business term: [Glossary term]
- Business definition: [Approved definition; mark proposed/unverified if applicable]

### 5. Downstream Lineage and Impacted Assets
#### 5.1 Direct dependencies
[Assets directly consuming the selected source field, with mapping/evidence references.]
#### 5.2 Indirect dependencies
[Assets reached through intermediate transformations; show path where possible.]
#### 5.3 Reporting and consumption endpoints
[Reports, dashboards, regulatory submissions, extracts, processes; explain the measure/use.]
#### 5.4 Lineage confidence
For each relationship, label it as **Production-verified**, **Documented but unverified**, **Proposed / illustrative**, or **Inferred**.

Use a table with columns: Asset/attribute | Relationship | Lineage evidence | Verification status | Notes/owner.

### 6. Transformation and Calculation Logic
[Explain relevant mapping/process IDs, inputs, operations, joins/filters, aggregation grain, rates/conversions and outputs. State whether logic is production-verified, documented only, proposed or unknown.]

### 7. Potential Business Impact
[Explain possible effects on business measures, processes, decisions, reconciliations and consumers. Use conditional language unless impact is verified. Do not quantify without evidence.]

### 8. Potential Regulatory and Reporting Impact
[Identify potentially affected reports, metrics, submissions, jurisdictions and processes. State whether materiality and jurisdictional applicability have been validated.]

### 9. Data Quality and Control Considerations
[Potential test areas—not confirmed defects: completeness/nulls, accuracy/precision, duplicates, aggregation grain/double-counting, reconciliation, transformation rules, exceptions/audit trail. Tie each to the affected field or process.]

### 10. Overall Impact Rating and Rationale
- Impact rating: [High / Medium / Low / To be determined]
- Evidence confidence: [High / Medium / Low]
- Assessment nature: [Provisional / Validated]
- Primary rationale: [Evidence-based explanation]
- Key uncertainty: [Most material evidence gap]

**Important:** Impact rating describes potential consequence/reach. Evidence confidence describes strength of evidence. A high potential impact can coexist with low evidence confidence; explain both separately. Do not rate solely because an asset appears in proposed lineage.

### 11. Recommended Actions
[Prioritized, actionable steps. Start each with a verb; include owner/evidence/closure condition when known.]

### 12. System Integration Testing (SIT)
[Specific scenarios tied to changed attributes, transformations and outputs: field mapping, reconciliation, nulls/duplicates/boundaries, joins and aggregation, calculation validation, current-vs-proposed comparison, report reconciliation, exception/rerun behaviour.]

### 13. User Acceptance Testing (UAT)
[Business requirement confirmation, business-owner sign-off, reconciliation/exception review, Risk/Finance/Regulatory Reporting review as applicable.]

### 14. Assumptions, Constraints and Limitations
[Pre-implementation status; proposed/illustrative lineage; production code/runtime not inspected; missing lineage does not prove no impact; business definitions/materiality require owner confirmation; other constraints.]

### 15. Supporting Evidence
[Selected attributes; mapping/lineage IDs; glossary/data dictionary sources; code/query/job/report evidence; owner confirmations. Explain what the evidence establishes and does not establish.]

### 16. Items Requiring Human Validation
[Business-to-technical mapping; source ownership; production implementation of lineage; regulatory rules/materiality; report usage; required Business/Risk/Finance/Data/Technology approvals.]
**Decision required:** [Decision, owner and evidence needed.]

## Agent authoring rules
1. Write for business and technology stakeholders. Use plain English first, then exact technical identifiers.
2. Do not expose machine enums such as `ASSESSMENT_GENERATED`, `TRANSFORMATION_CHANGE` or `DOCUMENTED_UNVERIFIED_DEPENDENCY`; translate them into readable labels.
3. Distinguish confirmed, documented-but-unverified, proposed and inferred lineage. Never describe proposed lineage as a confirmed production dependency.
4. Use conditional language (“may affect”, “could flow to”) when implementation or lineage is not verified.
5. Do not infer an originating business system from a technical layer or staging table. Say “Not established from available evidence”.
6. Preserve schema/table/attribute names, mapping IDs and evidence references exactly.
7. Expand acronyms on first use where appropriate; render dates as “18 Dec 2026”, not raw ISO timestamps.
8. Keep impact rating separate from evidence confidence. Explain the rationale and the key uncertainty.
9. Avoid unsupported regulatory conclusions or quantified impacts. State when materiality/jurisdictional applicability has not been assessed.
10. Describe data-quality items as potential test/control considerations unless an actual defect is evidenced.
11. Make recommendations and test cases specific, prioritized and traceable to the change and affected assets.
12. Avoid repeating generic caveats; put each limitation in the most relevant section.
13. Use compact tables, short paragraphs and descriptive bullets. Keep the report concise without dropping material evidence.
14. For missing information, use “Not established from available evidence” or “Not provided”; never guess.

## Preferred wording
- “The available evidence does not identify the originating business application.”
- “The upstream source tables have not been traced as part of this assessment.”
- “The relationship is documented in the supplied mapping, but production implementation has not been verified.”
- “If implemented, the proposed change may alter the downstream fields and reports that use this measure.”
- “Evidence confidence is Low because key lineage relationships remain unverified.”
- “This assessment is provisional and requires validation by the relevant data and business owners.”
