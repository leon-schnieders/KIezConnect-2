# System Design Concept Template

## Overview

This template describes the overall technical system architecture of a digital solution at the system level. It provides a high-level view of the system's structure, components, and their interactions before diving into detailed element designs.

The System Design Concept is intended for both digital designers and developers, providing a comprehensive understanding of how the technical system works while remaining accessible to non-technical stakeholders.

## System Goals

This section describes the goals that the technical system shall achieve as part of the digital solution. System goals detail the vision of the digital solution in a way that technical people understand what the system shall do.

Create a subheading for each goal and obey the following template.

### SG-[No] - Name

Create an ID starting with SG (System Goal) followed by a dash and a number. Define a human readable name for the system goal.

**Description**

Add a brief textual description of the goal. Explain what the system should achieve and why this is important. Focus on the "what" and "why" at the system level, not the "how" (which is covered in system scenarios and element designs).

**Rationale** (optional)

If this system goal supports a higher-level vision or value proposition from the Solution Design Concept, reference it here. This helps maintain traceability from business vision down to technical goals.

**Success Criteria** (optional)

Describe measurable or observable criteria that indicate when this goal is achieved. Be specific where possible. Success criteria help validate that the implementation actually achieves the intended goal.

**Guidelines for Success Criteria:**

**Use quantitative (measurable) criteria when:**

- Time-based goals can be measured (speed, duration, response time)
- Volume-based goals exist (number of users, transactions, data items)
- Quality goals have metrics (success rate, error rate, uptime)
- Efficiency goals can be tracked (steps required, resources used)

**Use qualitative criteria when:**

- User experience goals are subjective (intuitive, easy to use)
- Capability goals are binary (system can do X)
- Integration goals describe connectivity (integrates with system Y)
- Completeness goals describe coverage (all data types supported)

**Note**: To find which system scenarios, software elements, and technical functions implement this goal, search for references to this goal ID (SG-[No]) throughout the System Design Concept and related Element Design Concepts.

---

## System Architecture

This section describes the overall architecture of the technical system, including all elements and their relationships.

### Architecture Overview

**Purpose**: Provide a high-level description of the system architecture, its key principles, and design decisions.

**Architecture Style**: [e.g., Client-Server, Three-Tier, Microservices, Event-Driven, Layered]

**Key Architecture Principles**:

- [List 3-7 fundamental architectural decisions or principles]
- [e.g., Separation of concerns between mobile client and backend]
- [e.g., External authentication delegated to institutional system]
- [e.g., Payment processing outsourced to certified PCI-compliant gateway]
- [e.g., Data stored centrally in backend, cached on mobile clients]

### Architecture Diagram

[Placeholder for architecture diagram]

**The architecture diagram should visualize:**

- All user types (UT), software elements (SE), hardware elements (HE), and partner elements (PE)
- Primary interactions and data flows between elements (shown with arrows)
- System boundaries (what's internal vs. external/partner)
- Major groupings or layers (e.g., client tier, application tier, data tier)

**Recommended notation:**

- Rectangles: Software Elements
- Cylinders: Databases
- Stick figures: User Types
- Dashed rectangles: Partner Elements
- Cloud shapes: Cloud Infrastructure (Hardware Elements)
- Device icons: Physical devices (Hardware Elements)
- Arrows: Primary data flow / interactions
- Dashed lines: System boundaries

**Note**: The diagram should provide a clear overview of the system structure. Detailed interaction flows are described in System Scenarios.

---

### System Elements

List all elements that comprise the system, organized by type.

#### User Types

User types represent the human users who interact with the system. Describe their role and primary goals.

Create a subheading for each user type and obey the following template.

**UT-[No] - Name**

Create an ID starting with UT followed by a dash and a number. Define a human readable name for the user type.

**Description**: Brief description of this user type, their role, and characteristics (1-2 sentences)

**Primary Goals**: What they want to achieve with the system (3-5 bullets)

**Interacts With**: Which software elements they directly use (SE-IDs)

**Business Stakeholder** (optional)

For traceability to Solution Design, you may reference which Value Creation Architecture customer or organization element this user type represents. This is particularly helpful for maintaining alignment between business stakeholders and technical user modeling.

Examples:

- "Represents VCA-01 (Students) from Solution Design"
- "Represents VCA-02 (Cafeteria Staff - Kitchen Workers)"

---

#### Software Elements

Software elements represent applications, services, and systems that are part of this solution and will be developed, configured, or customized as part of the project.

Create a subheading for each software element and obey the following template.

**SE-[No] - Name**

Create an ID starting with SE followed by a dash and a number. Define a human readable name for the software element.

**Type**: Category of software element

- Mobile Application (iOS/Android native app)
- Web Application (browser-based application)
- Backend Service (API server, application server)
- Database (relational database, NoSQL database, cache)
- Desktop Application (installed desktop software)
- Other (specify)

**Description**: Brief description of what this software element is and what it does (2-3 sentences)

**Key Responsibilities**: Main functions and capabilities of this element (3-7 bullets)

- Focus on what the element does, not how it does it
- Responsibilities should be distinct from other elements
- Use action verbs (manages, provides, processes, stores, displays)

**Interacts With**: Other elements this software element communicates with

- Software Elements: SE-IDs
- Hardware Elements: HE-IDs (where it runs)
- Partner Elements: PE-IDs (external systems it calls)
- User Types: UT-IDs (who uses it directly)

**Value Creation Element** (optional)

For traceability to Solution Design, you may reference which Value Creation Architecture element this software element implements or contributes to. This is particularly helpful for complex solutions where the mapping between business capabilities and technical elements is not obvious.

Examples:

- "Implements VCA-04 (The System)"
- "Part of VCA-05 (Student Portal) alongside SE-02"
- "Contributes to VCA-07 (Campus Services Hub)"

**Element Design**: Reference to detailed Element Design Concept document (if available)

- Format: "See [Element Name] Element Design Concept"
- Or: "Element Design Concept to be created"

---

#### Hardware Elements

Hardware elements represent the physical devices and infrastructure required to run the software elements. This provides a tangible understanding of the system's physical presence.

Create a subheading for each hardware element and obey the following template.

**HE-[No] - Name**

Create an ID starting with HE followed by a dash and a number. Define a human readable name for the hardware element.

**Description**

Describe what this hardware is, its purpose, and key characteristics. Provide enough detail for readers to understand the physical reality of the system.

**Include in Description:**

- What the hardware is (device type, infrastructure type)
- What software elements run on it (reference SE-IDs)
- Procurement status: whether hardware must be acquired, is assumed to exist, or is a managed service
- Location (if relevant for understanding the system)
- Key requirements or characteristics (OS versions, connectivity, form factor, quantities)
- Who owns/manages the hardware (users, institution, cloud provider)

**Guidelines for Description Content:**

**Procurement Status** - Always clarify:

- **Procurement required**: "Requires procurement of...", "System requires acquisition of..."
- **Assumed existing**: "Uses existing...", "Students/staff use their own...", "No procurement required"
- **Managed service**: "Provided by cloud service provider...", "Managed by..."

Examples:

- "Personal devices owned by students. No procurement required."
- "Requires procurement of 5 tablets with 10-inch touchscreens."
- "Cloud infrastructure provided by AWS as a managed service."
- "Uses existing institutional desktop computers."

**Location Information** - Include when:

- Hardware is fixed in specific locations ("Kitchen area", "Pickup counters", "Management office")
- Location affects system design ("EU data center for GDPR compliance")
- Multiple locations require clarification ("2-3 tablets per counter, 4-6 total")
- Omit for portable user devices unless location matters

**Technical Characteristics** - Include when:

- Minimum requirements exist (OS versions, connectivity requirements)
- Form factor matters (screen size, mounting method)
- Quantities are relevant (number of devices needed)
- Keep high-level; detailed technical specifications belong in System Realization Concept

Examples:

- "iOS 14+ or Android 8+"
- "10-12 inch touchscreen with camera for scanning"
- "Requires WiFi or cellular connectivity"
- Avoid: "2.4GHz quad-core processor, 4GB RAM" (too detailed for System Design)

**Runs**: Which software elements run on this hardware element (SE-IDs)

Format: SE-[No] ([SE Name]), SE-[No] ([SE Name])

---

#### Partner Elements

Partner elements are external systems, services, or platforms that the solution integrates with but does not own or control. Examples include payment gateways, authentication systems, cloud services, and third-party APIs.

Create a subheading for each partner element and obey the following template.

**PE-[No] - Name**

Create an ID starting with PE followed by a dash and a number. Define a human readable name for the partner element.

**Provider**: Who provides this element (company, organization, or system name)

**Description**: Brief description of what this partner element is and what capability it provides to the solution (2-3 sentences). Include type information if relevant (e.g., "External SaaS service", "Institutional system", "Cloud platform service").

**Used By**: Which software elements in this system integrate with this partner (SE-IDs)

**Note**: Technical integration details (API specifications, authentication methods, data exchange formats, error handling, retry strategies) are documented in the Technical Interfaces (Outbound) sections of the calling elements' Element Design Concepts.

---

## System Scenarios

System scenarios describe essential end-to-end flows that show how the system as a whole achieves its goals. System scenarios focus on which elements interact with each other, providing a clear understanding of system-wide processes.

For each system goal, at least one scenario should be described that demonstrates how the system achieves that goal.

Create a subheading for each system scenario and obey the following template.

### SSc-[No] - Name

Create an ID starting with SSc (System Scenario) followed by a dash and a number. Define a human readable name that describes the end-to-end flow.

**Goal**: Which system goal this scenario achieves (SG-ID and Name)

**Realizes Business Process** (optional)

If this system scenario realizes a business process, reference it here. This shows which business-level process this technical scenario implements.

Example: "Realizes BP-01 (Meal Ordering)"

**Actors**: User types and partner elements involved in this scenario

- User Types: UT-IDs
- Partner Elements: PE-IDs (if they play an active role in the scenario)

**Scenario Flow**:

Describe the scenario as a numbered sequence of interactions between elements. Each step should clearly identify:

- Which element performs the action (use element IDs)
- What action is performed
- Which other element(s) are affected

**Guidelines for Scenario Steps:**

**Element References**: Always use element IDs for clarity

- Good: "Student Mobile App (SE-01) sends order to Backend Server (SE-02)"
- Avoid: "The app sends the order to the server"

**Action Focus**: Describe what happens, not implementation details

- Good: "SE-02 validates order and processes payment via Payment Gateway (PE-01)"
- Avoid: "SE-02 calls TF-15 which validates order fields and then calls TO-04"

**Lightweight Data References**: Keep data mentions minimal and high-level

- Good: "SE-01 sends order to SE-02"
- Acceptable: "SE-01 sends order (meals, pickup time) to SE-02"
- Avoid: "SE-01 sends mealIds (array), pickupTime (datetime), pickupLocation (string), paymentMethodId (string) to SE-02"

**Partner Element Interactions**: Explicitly show when partner elements are involved

- Good: "SE-02 processes payment via Payment Gateway (PE-01)"
- Good: "Payment Gateway (PE-01) confirms payment to SE-02"

**Referencing Use Cases:**

For simple scenarios, reference use cases at the end using the "Realized through Use Cases" field.

For complex scenarios where the relationship between scenario steps and use cases is not obvious, reference use cases inline within the flow steps:

- Example: "SE-02 processes payment via PE-01 (realizes UC-07 main flow, steps 3-5)"

**Note**: Detailed data structures, protocols, and error handling are documented in Element Design Concepts (Technical Interfaces and Technical Functions). System Scenarios focus on the overall flow and element interactions.

**Level of Detail**: Not every system scenario needs the same level of elaboration. For complex cross-element flows where the interplay between elements is non-obvious, a detailed step-by-step flow is appropriate. For simpler scenarios that primarily illustrate a straightforward path through one or two elements, a concise narrative description is sufficient. Let the complexity of the scenario guide the format -- differentiated depth is intentional, not inconsistency.

**Realized through Use Cases** (optional)

For simple scenarios, list which use cases participate in this scenario. For complex scenarios where use case participation is referenced inline in the scenario flow, omit this field.

Example: "UC-02, UC-03, UC-06, UC-07, UC-08"

**Alternative Flows** (if significant):

Describe major alternative paths through the system, such as:

- Error scenarios that affect the overall flow
- Alternative user choices that lead to different element interactions
- Failure scenarios involving partner elements

Keep alternative flows high-level. Detailed error handling belongs in Element Design Concepts.

---

## Quality Requirements

This section lists the quality requirements (non-functional requirements) that apply to the system as a whole. System-level quality requirements define how well the entire system performs, not individual elements.

Create a subheading for each quality requirement and obey the following template.

### SQR-[No] - Name

Create an ID starting with SQR (System Quality Requirement) followed by a dash and a number. Define a human readable name for the quality requirement.

**Category**

Specify the category of this quality requirement. Use one of the following standard categories:

- **Performance**: Response times, throughput, resource usage across the system
- **Scalability**: Ability of the system to handle growing workload
- **Availability**: System uptime, reliability, fault tolerance
- **Security**: Authentication, authorization, data protection, encryption at system level
- **Usability**: Ease of use, learnability, accessibility of user-facing elements
- **Maintainability**: System-wide code quality, documentation, testability
- **Compatibility**: Platform support, browser support, integration compatibility
- **Data Integrity**: Data consistency, accuracy, validation across system
- **Compliance**: Regulatory requirements, standards adherence

**Description**

Add a brief textual description of the quality requirement. Explain what aspect of system-wide quality is being specified and why it matters. Provide context on the importance of this requirement.

**Applies To**

List the system elements that this requirement primarily affects. Reference only the most relevant elements at the system level.

Format:

- Software Elements: SE-[No], SE-[No]
- Hardware Elements: HE-[No], HE-[No]
- Partner Elements: PE-[No], PE-[No]
- User Types: UT-[No] (if user experience is affected)
- Overall system architecture (if requirement applies broadly)

**Acceptance Criteria**

Define specific acceptance criteria for this requirement. Acceptance criteria should be clear, testable, and unambiguous.

**Guidelines for Acceptance Criteria:**

**Use quantitative (measurable) criteria when:**

- Performance metrics can be measured (response time, throughput, latency)
- Availability can be tracked (uptime percentage, MTBF, MTTR)
- Scalability can be tested (number of concurrent users, requests per second)
- Security can be verified objectively (encryption strength, password rules)
- Compliance with numerical standards (WCAG 2.1 Level AA)
- Resource usage can be measured (memory, CPU, bandwidth, storage)

**Use qualitative criteria when:**

- Subjective assessment is required (user satisfaction, ease of use)
- Binary compliance is needed (supports feature X: yes/no)
- Standards without numerical metrics apply (follows design pattern Y)
- Best practices are required (code follows style guide)
- Capability requirements (system can do X under conditions Y)

**Format:**

- For quantitative: Include specific numbers, percentages, time values, or ranges
- For qualitative: Use clear pass/fail conditions, compliance statements, or capability descriptions

**Examples of quantitative criteria:**

- "End-to-end order placement completes within 30 seconds for 95% of orders"
- "System supports 1000 concurrent users without performance degradation"
- "System maintains 99.5% uptime during operating hours (6 AM - 8 PM weekdays)"
- "All network communication uses TLS 1.2 or higher"

**Examples of qualitative criteria:**

- "All user interfaces follow platform-specific design guidelines"
- "System gracefully degrades when partner services are unavailable"
- "Critical system functions have automated integration tests"
- "All sensitive data encrypted at rest and in transit"

**Relationship to Business/Element Levels** (optional)

**Supports Business Quality Requirement**: If this system requirement helps achieve a business-level quality goal, reference it here.

Example: "Supports BQR-01 (Customer Satisfaction ≥ 85%)"

**Implemented by Element Quality Requirements**: If specific element quality requirements are critical for achieving this system requirement, you may list them here.

Example: "Implemented by QR-05 (Mobile App), QR-12 (Backend Server)"

**Note**: Some system quality requirements come from external sources (regulations, standards, platform constraints) and may not have a corresponding business quality requirement. Similarly, not all element quality requirements need to be listed here - only those critical to achieving this system requirement.

---

## Constraints

This section lists constraints that limit design and implementation choices for the system as a whole. Constraints are non-negotiable requirements that come from external sources such as laws, regulations, standards, existing infrastructure, or business decisions.

Create a subheading for each constraint and obey the following template.

### SC-[No] - Name

Create an ID starting with SC (System Constraint) followed by a dash and a number. Define a human readable name for the constraint.

**Category**

Specify the category of this constraint:

- **Legal/Regulatory**: Laws, regulations, compliance requirements (e.g., GDPR, HIPAA, PCI DSS)
- **Technical**: Technology choices, platform limitations, existing infrastructure
- **Business**: Budget, timeline, organizational policies
- **Integration**: Requirements from partner systems or institutional systems
- **Standards**: Industry standards, company standards that must be followed

**Description**

Add a brief textual description of the constraint. Explain what the constraint requires or restricts and why it exists. Provide context on the origin and importance of this constraint.

**Source** (optional)

Reference the source of this constraint where relevant:

- Legal: Specific law or regulation with reference or URL
- Standard: Specific standard document with reference (e.g., "ISO 27001:2013", "WCAG 2.1 Level AA")
- Business: Business decision, policy document, or budget approval
- Technical: Existing infrastructure, architectural decision, or platform requirement
- Integration: Partner system requirement or institutional policy

**Applies To**

List which system elements are affected by this constraint. Reference only the most relevant elements.

Format:

- Software Elements: SE-[No], SE-[No]
- Hardware Elements: HE-[No], HE-[No]
- Partner Elements: PE-[No], PE-[No]
- Overall system architecture

**Acceptance Criteria**

Define specific acceptance criteria that demonstrate compliance with this constraint. Acceptance criteria should make it clear what must be done to satisfy the constraint.

**Guidelines for Acceptance Criteria:**

**Use quantitative (measurable) criteria when:**

- Technical specifications have concrete numbers (minimum versions, maximum sizes, specific ports)
- Performance constraints can be measured (bandwidth limits, storage limits, timeout requirements)
- Compliance has numerical requirements (data retention periods, response times)
- Budget constraints have specific amounts or limits
- Timeline constraints have specific dates or durations

**Use qualitative criteria when:**

- Compliance is binary (follows standard X: yes/no, uses protocol Y: yes/no)
- Technology choices are specified (must use platform/framework/language Z)
- Legal requirements need specific implementations (privacy policy must exist, consent must be obtained)
- Integration requirements specify protocols, interfaces, or data formats
- Architectural decisions mandate specific patterns or structures

**Format:**

- For quantitative: Include specific numbers, versions, dates, amounts, or limits
- For qualitative: Use clear compliance statements, technology specifications, or implementation requirements

**Examples of quantitative criteria:**

- "All user-facing applications support iOS 14+ and Android 8+"
- "Personal data retention limited to 24 months maximum"
- "Project completion deadline: August 1, 2025"
- "Total system development budget not to exceed $150,000"

**Examples of qualitative criteria:**

- "All personal data handling complies with GDPR Articles 5-11"
- "System uses institutional SAML 2.0 authentication system exclusively"
- "All code stored in approved institutional GitHub organization"
- "Payment processing uses PCI DSS compliant gateway only"

**Relationship to Business/Element Levels** (optional)

**Derives from Business Constraint**: If this system constraint implements a business-level constraint, reference it here.

Example: "Derives from BC-03 (GDPR Compliance)"

**Implemented by Element Constraints**: If specific element constraints are needed to satisfy this system constraint, you may list them here.

Example: "Implemented by C-12 (Database), C-15 (Mobile App)"

**Note**: Many system constraints come from external sources (technology platforms, standards, regulations) and may not have corresponding business constraints. This is normal and expected.

---

## Notes

**Relationship to Other Documents:**

- **Solution Design Concept**: Provides business context, value proposition, information architecture, and business processes that this System Design implements
- **Element Design Concepts**: Provide detailed specifications for each software element (SE) including technical interfaces, use cases, technical functions, entities, and element-specific quality requirements
- **System Realization Concept**: Provides detailed deployment architecture, infrastructure specifications, integration configurations, and technical implementation details

**Document Evolution:**

- System Design Concept is created early in the design phase to establish overall system architecture
- As element designs are developed, references to detailed Element Design Concepts are added
- System Goals, Quality Requirements, and Constraints may be refined as implementation details emerge
- Architecture Diagram should be kept up-to-date as system architecture evolves

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | YYYY-MM-DD | [Name] | Initial draft |

---

## Appendix

Use this section for supplementary material that supports but does not belong in the main document body. Typical content includes: extended design rationale, records of discarded alternatives, results from technical spikes or prototypes, and input from domain experts or external reviews.

**Note on handover**: When this document is transferred to the development team and migrated to a wiki or similar tool, each artifact gets its own version history in the target system. The Document Control table above becomes obsolete at that point and does not need to be maintained further.