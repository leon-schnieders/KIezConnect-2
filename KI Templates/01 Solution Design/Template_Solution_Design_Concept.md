# Solution Design Concept Template

## Overview

This template describes the structure of a solution design concept from the client's business perspective. The Solution Design Concept is primarily intended for digital designers, stakeholders, and clients, with secondary value for developers to understand the business context.

The template uses a layered approach where appropriate: Executive Summaries provide high-level overviews for stakeholders, while detailed specifications provide structure for designers and traceability to technical implementation.

---

## Vision

The vision describes the desired change that the digital solution shall achieve for the client.

### Executive Summary

Describe the vision in narrative form that inspires and engages stakeholders. A powerful format is the "Future Press Release" - write as if announcing the solution's successful implementation 1-2 years from now.

**Content Guidelines for the future press release:**

- Write from the perspective of achieved success (past tense or present perfect)
- Focus on business outcomes and stakeholder benefits
- Use concrete examples of how the solution changed daily work or operations
- Include perspectives from different stakeholders (customers, staff, management)
- Avoid technical details - focus on business impact
- Length: 1-2 pages

**Recommended Structure:**

- Opening: Main achievement and impact statement
- Quote from key stakeholder showing value realized
- 3-4 paragraphs on specific improvements and benefits
- Closing: Future outlook and next steps

### Business Goals

Business goals break down the vision into specific, measurable objectives that guide the solution design.

Create a subheading for each business goal and obey the following template.

#### BG-[No] - Name

Create an ID starting with BG (Business Goal) followed by a dash and a number. Define a human readable name for the business goal.

**Description**

Add a brief textual description of the goal (2-3 sentences). Explain what should be achieved and why this is important from a business perspective.

**Success Criteria** (optional)

Describe measurable or observable criteria that indicate when this goal is achieved. Be as specific as possible.

**Guidelines for Success Criteria:**

**Use quantitative (measurable) criteria when:**

- Business metrics can be measured (revenue, cost savings, time savings)
- Customer satisfaction can be tracked (survey scores, NPS, retention)
- Operational efficiency can be quantified (throughput, cycle time, error rate)
- Adoption can be measured (user counts, usage frequency, completion rates)

**Use qualitative criteria when:**

- Strategic objectives are achieved (market positioning, brand perception)
- Capabilities are enabled (organization can do X, customers can do Y)
- Compliance or standards are met (follows regulation X, meets standard Y)

**Examples:**

- Quantitative: "Reduce average order processing time from 25 minutes to 5 minutes"
- Quantitative: "Achieve 80% student adoption within first semester"
- Quantitative: "Increase customer satisfaction score from 62% to 85%"
- Qualitative: "Enable students to order meals without staff assistance"
- Qualitative: "Provide complete allergen information for all menu items"

**Rationale** (optional)

Explain how this business goal supports the overall vision. Link the specific goal back to the broader change described in the vision.

---

## Value Proposition

The value proposition describes the customer segments and the value that the solution will deliver to each customer segment. A solution may serve multiple customer segments, each with their own value proposition.

### Executive Summary (optional)

Include this section only if you have 4+ customer segments.

Provide a visual overview (e.g., Value Proposition Canvas) and 1-2 paragraphs summarizing all customer segments and their respective value propositions.

**Example:**

```
The solution serves four main customer segments:
- Students: Quick and convenient meal ordering that fits busy schedules
- Cafeteria Staff: Efficient preparation planning and reduced peak-time stress
- Management: Data-driven insights for menu planning and inventory optimization
- University Administration: Cost control and improved student satisfaction metrics
```

### Value Propositions by Customer Segment

Create a subheading for each customer segment and obey the following template.

#### VP-[No] - For [Customer Segment Name]

Create an ID starting with VP (Value Proposition) followed by a dash and a number. Name the customer segment this value proposition addresses.

**Customer Segment**

Describe who this customer segment is, their key characteristics, and size (if relevant).

Examples:

- "Undergraduate and graduate students (approximately 5,000 students)"
- "Cafeteria kitchen staff (12 full-time employees, 8 part-time)"
- "Cafeteria management and university administration (5 persons)"

**Value**

Describe the value this customer segment receives from the solution. Focus on benefits and outcomes, not features.

Use bullet points to list 3-7 key benefits:

- What problems does the solution solve for them?
- What improvements will they experience?
- What new capabilities will they gain?

**Optional:** For complex solutions with multiple interdependent value propositions and business goals, you may reference goal IDs inline to clarify which benefits support which business objectives.

** Existing Alternatives and Benefits of our solution (optional) **

In competitive contexts, you can detail alternatives and discuss the benefits of your soluition.

*Current Alternatives*

Describe how this customer segment currently addresses their needs without the solution.

Examples:

- "Standing in line at cafeteria during lunch rush (20-30 minute wait)"
- "Manual order aggregation using paper forms and phone calls"
- "Limited visibility into daily operations, monthly reports only"

*Why Our Solution is Better*

Explain why the proposed solution provides better value than current alternatives.

Focus on concrete improvements:

- Time savings (quantify if possible)
- Convenience gains
- Quality improvements
- Cost reductions
- New capabilities not available before

---

## Value Creation Architecture

The value creation architecture describes the structure of elements that work together to deliver the value proposition to customers and other stakeholders.

### Executive Summary

**Visual Representation:**

Include or reference a Value Creation Architecture diagram that shows:

- Customers who receive value
- Organizations (internal and external) involved in value creation
- Digital elements that enable value creation
- Key relationships and interactions between elements

**Narrative Description:**

Provide 1-2 paragraphs describing the overall value creation structure. Explain:

- Who the main stakeholder groups are
- What role digital elements play
- How value flows through the architecture

**Example:**

```
The value creation involves three main stakeholder groups: students who order and receive meals, cafeteria staff who prepare and manage operations, and university administration who oversee the service. Digital elements (mobile app, backend system, kitchen displays) connect these stakeholders and enable seamless meal ordering, preparation coordination, and business insights. External partners (payment gateway, authentication system) provide specialized capabilities that would be costly to build in-house.
```

### Value Creation Elements

Value creation elements can be customers, organizations, or digital elements. Describe each element that plays a significant role in creating and delivering value.

Create a subheading for each value creation element and obey the following template.

#### VCA-[No] - Name

Create an ID starting with VCA (Value Creation Architecture) followed by a dash and a number. Define a human readable name for the element.

**Type**: Specify the type of element

- Customer (receives value)
- Organization - Internal (part of client organization)
- Organization - External (partner, supplier, external entity)
- Digital Element (software, platform, system)

**Description**

Describe this element and its role in value creation (2-3 sentences).

For Customers: Who they are, what they want to achieve For Organizations: What they do, their responsibilities For Digital Elements: What capability they provide

**Note on Granularity for Digital Elements:**

For simple solutions, you may describe the entire technical system as one digital element (e.g., "The System", "The Platform", "The Application"). This is appropriate when the technical decomposition is not relevant to business stakeholders.

For complex solutions or multi-system architectures, break down into separate digital elements where the distinction is business-relevant (e.g., "Student Portal" vs. "Course Management System").

The System Design Concept will provide the detailed technical decomposition into Software Elements regardless of how many Digital Elements are defined here.

**Role in Value Creation**

Describe what this element does to create or deliver value:

- For Customers: How they interact with the solution, what value they receive
- For Organizations: What activities they perform, what they contribute
- For Digital Elements: What functionality they provide, what they enable

**Interacts With**

List other value creation elements this element interacts with (VCA-IDs).

For Digital Elements, also reference:

- Which software elements implement this (SE-IDs from System Design, if known)
- Which organizations or customers use this element

**Value Received** (for Customers) or **Value Provided** (for Organizations/Digital Elements)

For Customers: Summarize the value they receive (reference VP-IDs) For Organizations: What value they contribute to the overall solution For Digital Elements: What value they enable or facilitate

**Implemented As** (optional, for Digital Elements only)

For traceability to System Design, you may reference which Software Elements implement this digital element. This is particularly helpful for complex solutions with multiple digital elements.

For simple solutions where the entire system is one digital element, you may simply state: "The complete System described in System Design Concept"

Examples:

- Simple solution: "The complete System described in System Design Concept"
- Complex solution: "SE-01 (Student Portal Frontend), SE-02 (Student Portal Backend)"

---

## Information Architecture

The information architecture describes the business information structure of the digital solution in terms of business entities. Business entities capture attributes and relationships that are relevant for achieving the value proposition and executing business processes.

### Executive Summary

**Visual Representation:**

Include or reference a visual representation of the information architecture at the business level showing:

- Main business entities
- Relationships between entities
- Key attributes (high-level, not exhaustive)

**Narrative Description:**

Provide 1-2 paragraphs describing the core business information managed by the solution.

**Example:**

```
The solution manages four core types of business information: Customer Information identifies who can order meals (students and staff) along with their preferences and dietary restrictions. The Meal Catalog describes available meals with pricing, ingredients, allergens, and nutritional information. Orders capture meal selections with pickup details and payment status. Operational Data supports kitchen planning, inventory management, and business reporting. These information types flow between students, cafeteria staff, and management to enable efficient meal ordering and preparation.
```

### Business Entities

Business entities represent the key information concepts in the business domain. Describe each significant business entity.

Create a subheading for each business entity and obey the following template.

#### BE-[No] - Name

Create an ID starting with BE (Business Entity) followed by a dash and a number. Define a human readable name for the business entity.

**Description**

Describe what this business entity represents in the business domain (1-2 sentences).

Examples:

- "A student or staff member who can order meals from the cafeteria"
- "An available meal option with pricing, ingredients, and allergen information"
- "A meal order placed by a customer with selected items and pickup details"

**Key Information**

List the main categories of information this entity contains. Focus on business-relevant attributes, not technical implementation details.

Use bullet points for 5-10 key information elements:

- Name and descriptive attributes
- Identifiers and references
- Business-relevant properties
- Status or state information
- Timestamps or lifecycle information

**Example for Customer entity:**

- Name and contact information (email, phone)
- Student/staff ID number
- Dietary restrictions and allergen information
- Saved payment methods
- Order history and preferences

**Relationships**

Describe how this entity relates to other business entities.

Format: "Relationship description (BE-ID)"

Examples:

- "Places multiple Orders (BE-03)"
- "Contains multiple Meal Items (BE-02)"
- "Belongs to one Customer (BE-01)"

**Implemented As** (optional)

If technical entities are defined in Element Design Concepts, reference where this business entity is implemented.

Format: "[Element Name]: E-[No] ([Entity Name])"

Examples:

- "Backend Server: E-02 (User)"
- "Student Mobile App: E-01 (User Profile) - cached copy"

**Note**: This mapping helps trace business information to technical implementation but is optional if technical design is not yet complete.

---

## Business Processes

Business processes describe the main processes necessary for delivering value to customers. Focus on essential business activities that stakeholders need to understand.

### Executive Summary

**Visual Representation:**

Include or reference a visual respresentation showing all main business processes and their relationships.

**Narrative Description:**

Provide 1 paragraph listing and briefly describing all main business processes.

**Example:**

```
The solution supports five main business processes:
1. Meal Ordering - Students browse and order meals for future pickup
2. Meal Preparation - Kitchen staff prepare ordered meals according to schedule
3. Order Fulfillment - Students pick up completed orders at cafeteria counter
4. Menu Planning - Management plans weekly menus based on popularity and inventory
5. Reporting & Analytics - Management reviews operational performance and trends

Each process is described in detail below with involved parties, information used, 
and step-by-step flows.
```

### Business Process Specifications

Create a subheading for each business process and obey the following template.

#### BP-[No] - Name

Create an ID starting with BP (Business Process) followed by a dash and a number. Define a human readable name for the business process.

##### Summary

Provide a brief 2-3 sentence summary of this business process for stakeholders:

- What happens in this process
- Who is involved
- What is achieved
- Typical duration or frequency (if relevant)

**Example:**

```
Students browse available meals, select items, choose pickup time, and complete payment. 
The process typically takes 2-3 minutes and can be done from anywhere on campus using 
the mobile app. Orders are confirmed immediately with a unique pickup code.
```

##### Process Details

Depending on its complexity, the business process should be described in sufficient detail to define the interaction between the digital system and the customers/users. 

**Involved Parties**

List the value creation elements that participate in this process (VCA-IDs).

Include:

- Customers who initiate or participate
- Organizations that execute activities
- Digital elements that support the process
- External partners (if involved)

**Business Goals**

Reference which business goals this process supports (BG-IDs).

This shows how the process contributes to achieving business objectives.

**Creates/Updates**

List the business entities that this process creates, modifies, or uses (BE-IDs).

Format: "Action: Entity (BE-ID)"

Examples:

- "Creates: New Order (BE-03)"
- "Updates: Meal Availability quantities (BE-02)"
- "Uses: Customer information (BE-01)"

**Process Steps**

Describe the business process as a sequence of steps. Each step should describe:

- What activity is performed
- Who performs it (reference VCA-IDs)
- What business information is involved (reference BE-IDs)
- What business rules or conditions apply

**Possible Formats for steps:**


* Simple narative step *
```
Describe the process with simple steps, refer to actors, business entitiy, and value creation elements where necessary.

1. The Student opens the Mobile App and browses available meal options for current or future dates
2. The Student selects desired meals, specifies the pickup date and time slot, and adds items to cart
3. The Student proceeds to checkout and completes payment through the Payment Provider
4. The Mobile App generates a unique order code and confirms the order to the Student
5. The Kitchen Planning System receives the order and updates meal demand forecasts

```

* Complex process step *

```
1. [Step Name]: [Description of what happens]
   - Performed by: [VCA-ID]
   - Uses/Creates: [BE-IDs]
   - Business Rules: [Key rules or conditions]
```

**Guidelines:**

- Use business language, not technical implementation details
- Focus on what happens and why, not how it's technically implemented
- Include business rules and decision points
- Keep steps at business activity level (not technical function calls)
- Typical processes have 5-15 steps

**Alternative Flows**

Describe major alternative paths through the process:

- What happens when errors occur
- Alternative user choices that change the flow
- Exception handling from a business perspective

Keep alternative flows high-level. Detailed error handling belongs in technical specifications.

**Realized by System Scenario** (optional)

If a system scenario realizes this business process, you may reference it here. This is particularly helpful for complex solutions where understanding the technical realization provides valuable context.

Example: "Realized by SS-01 (Student Places Meal Order)"

**Process Diagram** (optional)

Include or reference a process diagram (BPMN, flowchart, or similar) that visualizes the process flow.

Diagrams help stakeholders understand complex processes more easily than text alone.

---

## Quality Requirements

Quality requirements define the expected quality of the business solution from a stakeholder perspective. These are business-level quality expectations that must be met for the solution to be considered successful.

Create a subheading for each quality requirement and obey the following template.

### BQR-[No] - Name

Create an ID starting with BQR (Business Quality Requirement) followed by a dash and a number. Define a human readable name for the quality requirement.

**Category**

Specify the category of this quality requirement:

- **Business Performance**: Revenue, cost, efficiency, productivity metrics
- **Customer Satisfaction**: User satisfaction, NPS, retention, adoption
- **Service Quality**: Availability, reliability, accuracy from business perspective
- **Operational Excellence**: Process quality, staff efficiency, resource utilization
- **Compliance**: Regulatory requirements, industry standards, policies
- **Sustainability**: Environmental impact, long-term viability, scalability

**Description**

Add a brief textual description of the quality requirement (2-3 sentences). Explain what aspect of business quality is being specified and why it matters to stakeholders.

**Applies To**

List which business elements this requirement primarily affects:

- Business Processes: BP-[No]
- Value Propositions: VP-[No]
- Value Creation Elements: VCA-[No]
- Overall business solution

**Acceptance Criteria**

Define specific acceptance criteria for this requirement. Criteria should be clear, testable, and verifiable from a business perspective.

**Guidelines for Acceptance Criteria:**

**Use quantitative (measurable) criteria when:**

- Business metrics can be measured (revenue, cost savings, time savings)
- Customer satisfaction can be tracked (survey scores, NPS, retention rate)
- Performance can be quantified (throughput, turnaround time, accuracy rate)
- Adoption can be measured (user counts, usage frequency, feature adoption)
- Service levels can be defined (availability during business hours, response time)

**Use qualitative criteria when:**

- Subjective assessment is required (stakeholder satisfaction, ease of use)
- Binary compliance is needed (meets regulation X: yes/no)
- Standards without numerical metrics apply (follows best practice Y)
- Capability requirements (business can do X under conditions Y)

**Format:**

- For quantitative: Include specific numbers, percentages, time values, or ranges
- For qualitative: Use clear pass/fail conditions, compliance statements, or capability descriptions

**Examples of quantitative criteria:**

- "Achieve student satisfaction score ≥ 85% in quarterly surveys"
- "Reduce average meal ordering time from 25 minutes to under 5 minutes"
- "Achieve 70% student adoption within first semester of operation"
- "Less than 5% of orders result in customer complaints"
- "Service available during all cafeteria operating hours (6 AM - 8 PM weekdays)"

**Examples of qualitative criteria:**

- "Students can complete meal ordering without staff assistance"
- "All dietary restrictions and allergens clearly communicated to customers"
- "Kitchen staff find preparation planning intuitive and helpful"
- "Management has access to real-time operational insights"

**Implemented by System Quality Requirements** (optional)

If specific system-level quality requirements are critical for achieving this business goal, you may reference them here. This is particularly helpful for complex solutions where the relationship between business quality and technical implementation is not obvious.

Example: "Implemented by SQR-02 (Response Time), SQR-05 (Availability)"

**Note**: Not all business quality requirements have explicit system-level requirements - some are achieved through overall solution design rather than specific technical quality attributes.

---

## Constraints

Constraints are non-negotiable requirements that limit design and implementation choices for the business solution. Constraints come from external sources such as laws, regulations, budgets, timelines, or organizational policies.

Create a subheading for each constraint and obey the following template.

### BC-[No] - Name

Create an ID starting with BC (Business Constraint) followed by a dash and a number. Define a human readable name for the constraint.

**Category**

Specify the category of this constraint:

- **Legal/Regulatory**: Laws, regulations, compliance requirements (GDPR, health codes, etc.)
- **Business**: Budget limits, timeline requirements, organizational policies
- **Organizational**: Existing processes, structures, or capabilities that must be accommodated
- **Market**: Competitive pressures, customer expectations, industry norms
- **Resource**: Available staff, skills, infrastructure limitations

**Description**

Add a brief textual description of the constraint (2-3 sentences). Explain what the constraint requires or restricts and why it exists from a business perspective.

**Source** (optional)

Reference the source of this constraint where relevant:

- Legal: Specific law or regulation with reference
- Business: Business decision, policy document, budget approval
- Organizational: Organizational policy or requirement
- Market: Market analysis, competitive requirement
- External: Partner requirement, industry standard

**Applies To**

List which business elements are affected by this constraint:

- Business Processes: BP-[No]
- Value Propositions: VP-[No]
- Value Creation Elements: VCA-[No]
- Overall business solution

**Acceptance Criteria**

Define specific acceptance criteria that demonstrate compliance with this constraint from a business perspective.

**Guidelines for Acceptance Criteria:**

**Use quantitative (measurable) criteria when:**

- Budget constraints have specific amounts (total cost, operating cost, ROI targets)
- Timeline constraints have specific dates or durations
- Numerical compliance requirements exist (data retention periods, response times)
- Resource limits can be quantified (available staff, training budget)

**Use qualitative criteria when:**

- Compliance is binary (follows regulation X: yes/no, uses approved vendor: yes/no)
- Organizational requirements are specified (uses existing process Y)
- Legal requirements need specific implementations (privacy policy exists, consent obtained)
- Strategic decisions mandate approaches (must support institutional systems)

**Format:**

- For quantitative: Include specific numbers, dates, amounts, or limits
- For qualitative: Use clear compliance statements, requirements, or mandates

**Examples of quantitative criteria:**

- "Total project budget not to exceed $150,000"
- "Solution operational by start of Fall semester (August 15, 2025)"
- "Annual operating costs under $50,000"
- "Return on investment achieved within 18 months"
- "Personal data retained for maximum 24 months"

**Examples of qualitative criteria:**

- "Complies with GDPR requirements for personal data handling"
- "Uses existing university authentication system (no new login required)"
- "Supports existing cafeteria operational procedures"
- "Compatible with institutional payment processing systems"
- "No increase to student meal prices required"

**Implemented by System Constraints** (optional)

If specific system-level constraints are critical for satisfying this business constraint, you may reference them here.

Example: "Implemented by SC-08 (Personal Data Encryption), SC-11 (Secure Transmission)"

**Note**: Not all business constraints translate to specific system constraints - some are satisfied through overall solution approach or process design.

---

## Notes

**Document Purpose:**

The Solution Design Concept bridges business strategy and technical implementation:

- Translates business vision into structured requirements
- Provides context for System Design and Element Design
- Serves as agreement point between business stakeholders and technical team
- Guides prioritization and decision-making throughout the project

**Relationship to Other Documents:**

- **Business Case / Project Charter**: Provides business justification and approval
- **Solution Design Concept**: Describes WHAT the solution does from business perspective (this document)
- **System Design Concept**: Describes HOW the solution works from technical architecture perspective
- **Element Design Concepts**: Provide detailed specifications for each technical component

**Traceability:**

IDs enable traceability across documentation levels:

- Business Goals (BG) → System Goals (SG) → Element Goals (G)
- Value Propositions (VP) → System Elements (SE) → Use Cases (UC)
- Business Entities (BE) → Technical Entities (E)
- Business Processes (BP) → System Scenarios (SSc) → Use Cases (UC)
- Business Quality Requirements (BQR) → System Quality Requirements (SQR) → Element Quality Requirements (QR)
- Business Constraints (BC) → System Constraints (SC) → Element Constraints (C)

**Iterative Development:**

This document can be developed iteratively:

1. Start with Vision and Executive Summaries for initial stakeholder alignment
2. Generate headings and outlines for structured sections
3. Detail high-priority elements first based on stakeholder feedback
4. Refine and expand as project progresses
5. Keep synchronized with evolving System and Element Designs

**Stakeholder Communication:**

Primary audience: Business stakeholders, clients, project sponsors

- Executive Summaries provide quick overview for busy stakeholders
- Detailed specifications support thorough review and approval
- Visual diagrams (recommended throughout) enhance understanding
- Business language (not technical jargon) maintains accessibility

Secondary audience: Digital designers and developers

- Structured specifications provide design foundation
- IDs enable traceability to technical specifications
- Business context helps technical team make informed decisions
- Detailed processes and entities guide technical implementation

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | YYYY-MM-DD | [Name] | Initial draft |

---

## Appendix

Use this section for supplementary material that supports but does not belong in the main document body. Typical content includes: extended design rationale, records of discarded alternatives, results from technical spikes or prototypes, and input from domain experts or external reviews.

**Note on handover**: When this document is transferred to the development team and migrated to a wiki or similar tool, each artifact gets its own version history in the target system. The Document Control table above becomes obsolete at that point and does not need to be maintained further.