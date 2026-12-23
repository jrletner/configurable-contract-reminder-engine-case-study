# Configurable Contract Reminder Engine

![Configurable Contract Reminder Engine: five configurable reminder stages and lifecycle closure](assets/banner.svg)

> **Define the rules. Automate the execution.** A configuration-driven automation engine for multi-stage contract reminders, customizable email templates, input validation, operational controls, and lifecycle transitions.

![Power Apps](https://img.shields.io/badge/Power_Apps-742774) ![Power Automate](https://img.shields.io/badge/Power_Automate-2563EB) ![SharePoint](https://img.shields.io/badge/SharePoint-0D9488) ![Power Fx](https://img.shields.io/badge/Power_Fx-6D28D9) ![Solution Architecture](https://img.shields.io/badge/Solution_Architecture-475569)

> [!NOTE]
> This is a written case study of engineering work, not a deployable application. The diagrams, sample configuration, and design illustrations are generalized. No private source code, document contents, internal identifiers, credentials, or organization-specific operational data are included. Proposed extensions are identified separately from implemented features. No claims of production deployment or measured performance are made.

## The problem

When records remain incomplete, business processes often require multiple scheduled follow-up communications. Hardcoding reminder intervals, message content, and resolution conditions in individual workflow actions can make routine changes dependent on developers. It also makes it harder to provide business users with a safe, consistent way to administer the process.

I designed a configurable reminder engine to separate administration and business configuration from workflow execution. The objective was to make routine reminder settings maintainable while preserving control over eligibility, validation, and automated lifecycle transitions.

## What I built

- A Power Apps administration interface for managing a five-stage reminder sequence.
- Individually configurable reminder intervals, subjects, and HTML email bodies.
- A predefined set of dynamic placeholders that personalize messages using record metadata.
- Configuration validation to prevent invalid intervals, unsupported placeholders, mismatched delimiters, and empty hyperlink labels.
- A centralized automation control, or breaker box, which determines whether the workflow should run.
- Scheduled evaluation of eligible records in a SharePoint document library.
- Automatic closure of unresolved eligible records five days after the final reminder interval.

## System architecture

The design separates administrative responsibilities, configuration storage, operational records, and workflow execution. The following diagram represents the generalized components and data flow.

```mermaid
flowchart TD
    A[Administrator] --> B[Power Apps administration]
    B --> C[Configuration validation]
    C --> D[(Reminder settings)]
    E[Scheduled trigger] --> F[Power Automate engine]
    G[(Automation control list)] --> F
    D --> F
    H[(SharePoint document library)] --> F
    F --> I[Eligibility and timing checks]
    I --> J[Reminder stage evaluation]
    J --> K[Dynamic template processing]
    K --> L[Email delivery]
    I --> M[Lifecycle evaluation]
    M --> H
```

| Component | Responsibility |
| --- | --- |
| Power Apps | Administrative interface and configuration validation |
| Power Fx | Validation logic, business rules, and user feedback |
| SharePoint lists | Reminder settings and workflow controls |
| SharePoint document library | Operational records and document metadata |
| Power Automate | Scheduled processing, email generation, and lifecycle updates |
| Microsoft 365 | Email delivery |
| HTML | Structured and formatted email templates |

## Configurable administration

The configuration contains five reminder stages. Each has a defined interval, a subject, a message body, and a link label when applicable. Instead of creating a new flow for each routine content change, the administrator edits the settings through the application.

![Illustrative reminder configuration dashboard showing five stages, validation and closure with synthetic example timing](assets/reminder-configuration.svg)

*Conceptual illustration using synthetic settings. This is not a product screenshot or a reproduction of the deployed interface.*

The design deliberately keeps the number of stages fixed. The interval and content of each stage are configurable, while arbitrary-length reminder programs are an opportunity for future work rather than a completed capability.

## Time-based execution

Eligible records are evaluated using the configured reminder intervals and their elapsed age. The five-day closure period is defined in relation to the last configured reminder interval, not a hardcoded absolute record age.

The following example uses synthetic values of 7, 14, 21, 28, and 35 days; actual intervals are configurable.

```mermaid
flowchart LR
    A[Day 0: Record created] --> B[Day 7: Reminder 1]
    B --> C[Day 14: Reminder 2]
    C --> D[Day 21: Reminder 3]
    D --> E[Day 28: Reminder 4]
    E --> F[Day 35: Reminder 5]
    F --> G[Day 40: Closure eligibility]
```

This is an illustrative schedule, not a record of actual executions or a guarantee of exact delivery times. Records must continue to meet eligibility requirements. Production behavior should also account for delays, retries, and missed schedules.

## Dynamic email template engine

A key decision was to allow administrators to customize communication text without modifying workflow actions. Each template may refer to approved placeholders, which the workflow resolves against metadata for the record being processed.

Examples of supported information categories include resource and submitter details, project information, record dates, elapsed time, document metadata, and direct record links.

### Illustrative template

```text
Subject: Action required: {{ProjectName}}

Hello {{SubmitterName}},

This record has been open for {{DaysSinceCreated}} days.
Please review the associated record and provide the outstanding information.
```

### Resolved output (synthetic data)

```text
Subject: Action required: Project Atlas

Hello Jordan Smith,

This record has been open for 14 days.
Please review the associated record and provide the outstanding information.
```

```mermaid
flowchart LR
    A[Configured subject and HTML body] --> C[Template processing]
    B[Record metadata] --> C
    C --> D[Resolve supported placeholders]
    D --> E[Formatted subject and body]
    E --> F[Email delivery]
```

This reduces the need to maintain separate hardcoded message actions and provides a consistent approach for personalization. The workflow uses a defined vocabulary rather than interpreting arbitrary instructions embedded in a template.

## Configuration validation

Administrators need flexibility, but invalid configuration values can lead to unintended results. I implemented input validation at the administrative interface to identify known configuration errors before saving.

| Validation | Purpose |
| --- | --- |
| Required fields | Prevent incomplete configurations |
| Ascending reminder intervals | Ensure the configured sequence progresses in the intended order |
| Placeholder allowlist | Reject unsupported dynamic tokens |
| Matching placeholder delimiters | Detect malformed placeholder syntax |
| Non-empty hyperlink label | Ensure configured hyperlinks have meaningful display text |

```mermaid
flowchart TD
    A[Administrator submits settings] --> B{Required fields complete?}
    B -->|No| X[Display validation error]
    B -->|Yes| C{Intervals ascending?}
    C -->|No| X
    C -->|Yes| D{Placeholder syntax valid?}
    D -->|No| X
    D -->|Yes| E{Placeholders supported?}
    E -->|No| X
    E -->|Yes| F{Link label valid?}
    F -->|No| X
    F -->|Yes| G[Save configuration]
    X --> H[Correct settings]
    H --> A
```

Frontend validation improves the configuration experience but is not a substitute for access controls or defensive execution checks. A future extension would validate configuration again at the workflow boundary, including when values are changed outside the interface.

## The breaker box pattern

I implemented a centralized automation control that I refer to as a **breaker box**. The workflow reads the relevant configuration record before proceeding with its business logic. If the breaker is off, the flow terminates successfully without executing the reminder process.

```mermaid
flowchart TD
    A[Scheduled trigger] --> B[Read breaker configuration]
    B --> C{Breaker enabled?}
    C -->|No| D[Terminate successfully]
    C -->|Yes| E[Retrieve eligible records]
    E --> F[Execute reminder logic]
```

This gives authorized administrators an operational control without requiring them to disable the underlying automation or make a code change. It separates an operational switch from the workflow deployment lifecycle. It does not replace authentication, authorization, or other platform-level security controls.

## Automated lifecycle management

The reminder process has a defined endpoint. The engine evaluates whether records remain eligible for processing. When a record still meets the conditions and reaches the closure point five days after the final reminder interval, the workflow updates its status to closed and records the corresponding end date.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> ReminderProcessing: Eligible record
    ReminderProcessing --> ReminderProcessing: Further reminder due
    Active --> NoLongerEligible: Eligibility changes
    ReminderProcessing --> NoLongerEligible: Eligibility changes
    ReminderProcessing --> Closed: Closure threshold reached and still eligible
    NoLongerEligible --> [*]
    Closed --> [*]
```

These are conceptual lifecycle states; they do not assert that every illustrated state is stored as a distinct field value. The key design is the separation of record eligibility, reminder timing, and the final closure rule.

## Notable engineering decisions

| Decision | Rationale |
| --- | --- |
| Configuration instead of hardcoding | Reduce developer involvement in routine schedule and message changes |
| Separate configuration and execution | Let settings evolve independently of the workflow implementation |
| Fixed five-stage sequence | Match the defined requirement while keeping administration predictable |
| Shared template processing | Apply consistent personalization across reminder stages |
| Placeholder allowlist | Constrain template variables to supported metadata |
| Frontend validation | Prevent common configuration errors before saving |
| Centralized breaker control | Enable an operational pause without editing workflow logic |
| Metadata-driven eligibility | Use structured record properties to determine whether work is needed |
| Explicit lifecycle closure | Give unresolved records a defined resolution point |

## Challenges and lessons learned

### Configuration introduces complexity

Configurability reduces the need to edit automation logic, but it also means administrators can supply values that do not make sense together. **Lesson:** provide meaningful controls, validation, and user feedback as part of the system, not as an afterthought.

### Dynamic content requires safeguards

Editable HTML email content introduces the potential for invalid placeholders and broken links. **Lesson:** treat templates as structured configuration, with an agreed vocabulary and syntax rules.

### Automation needs operational controls

Changing an automation's execution state should not require changing its underlying logic. **Lesson:** design operational switches and explicit early-exit paths. Preserve platform permissions and authorization as separate concerns.

### Time-based workflows require clear boundaries

Eligibility, reminder timing, and automated closure must be considered together. **Lesson:** define the lifecycle and boundary cases before implementing individual steps. Be explicit about the handling of missed runs, failures, and retries rather than assuming that a scheduled trigger is proof of delivery.

### Maintainability is an architectural requirement

A workflow is easier to support when changes to messages and schedules do not require changes to its execution logic. **Lesson:** separate what an administrator needs to configure from what a developer needs to maintain.

## Implementation status

| Capability | Status |
| --- | --- |
| Power Apps administrative interface | Implemented |
| Five configurable reminder stages | Implemented |
| Configurable email subjects and HTML bodies | Implemented |
| Dynamic placeholder replacement | Implemented |
| Ascending interval and placeholder validation | Implemented |
| Centralized breaker control | Implemented |
| Metadata-driven eligibility | Implemented |
| Automatic record closure | Implemented |
| Configurable number of stages | Proposed extension |
| Dedicated execution monitoring dashboard | Proposed extension |
| Dedicated duplicate-delivery prevention and retry safeguards | Proposed extension |
| Workflow-boundary configuration validation | Proposed extension |
| Automated regression testing framework | Proposed extension |

Implementation here refers to the engineering work described, not a claim of production deployment, comprehensive automated test coverage, or measured business results.

## Technology and skills demonstrated

- **Enterprise application development:** Power Apps, Power Fx, SharePoint Online, and Microsoft 365.
- **Workflow architecture:** Power Automate, scheduled execution, lifecycle transitions, and data-driven processing.
- **Configuration-driven design:** separation of settings and execution, reusable patterns, and administrator-facing controls.
- **Template engineering:** dynamic variables, HTML email generation, personalization, and hyperlink handling.
- **Data modeling:** structured document metadata, configuration lists, eligible-record filtering, and date-based rules.
- **Governance and maintainability:** validation, centralized enable/disable controls, documented responsibilities, and incremental enhancement planning.
- **Consulting and technical communication:** requirements discovery, translating business rules into system behavior, and making implementation decisions understandable to administrators.

## Future enhancements

The architectural pattern could be extended toward a more general-purpose workflow engine. I would consider a variable-length sequence, reusable notification programs, explicit execution history, duplicate-delivery prevention, controlled retries, versioned settings, and automated tests for eligibility and timing boundaries. These are development directions, not completed features.

## Related work

- [Intelligent Data Classification Engine](https://github.com/jrletner/intelligent-data-classification-case-study): hybrid classification, confidence scoring, and human validation.
- [Agentic Harness Engineering](https://github.com/jrletner/agentic-harness-engineering-case-study): structured AI-assisted engineering workflows and context management.
- [AI Code Coach](https://github.com/jrletner/ai-code-coach-case-study): instruction-driven agent design and evidence-based learning.

## The takeaway

The value of this project is not simply that it sends automated reminders. It demonstrates how a traditionally hardcoded business process can be transformed into a configurable, governed, and maintainable system.

## About the author

**Joe Letner** | Software Developer · Technology Consultant · AI Solutions Engineer · Educator

[GitHub](https://github.com/jrletner) · [LinkedIn](https://www.linkedin.com/in/joe-letner-4a37ba99/)
