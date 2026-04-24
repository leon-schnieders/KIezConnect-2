# Element Design Concept - Name_of_Element
This template describes the structure of an element design concept. The element design concept describes the non-technical design of an element of a digital solution. An element can for example be a smartphone app, or web app, a server element or even a complicated system.
The element is described in a way that is detailed enough for implementing the element.

## Guidance: Which Sections Apply to Your Element Type

Not all sections of this template are relevant for every element type. Use the following as orientation:

**User-Facing Frontend** (web app, mobile app, kiosk):
All sections apply. User Interfaces (UI) and Use Cases are the core. Technical Interfaces describe inbound calls from users and outbound calls to backend services. Technical Functions cover rendering logic, validation, and local state management.

**Backend Service / API** (application server, microservice):
Goals, Use Cases, Technical Interfaces (Inbound and Outbound), Technical Functions, and Entities are the core. User Interfaces typically do not apply. Quality Requirements and Constraints are particularly important for backend elements.

**Integration / Middleware** (adapter, message broker, API gateway):
Technical Interfaces (Inbound and Outbound) are the core. Use Cases may be limited or absent. Focus on data transformation, routing logic (Technical Functions), and error handling. Entities describe the data structures being passed through.

**Hardware-Bound Element** (embedded device, display terminal, sensor gateway):
Goals and Constraints are central. Technical Interfaces describe physical protocols and data formats. Use Cases cover operational modes and interactions. User Interfaces apply if the device has a local UI. Technical Functions cover device-specific logic (firmware triggers, signal processing).

**When in doubt**: Start with Goals and Use Cases to establish what the element must achieve, then add only the sections where you have meaningful content to specify. An empty section is less useful than a focused, well-populated set of relevant sections.

---

## Goals
This section describes the goals that the element shall achieve. Goals provide the rationale for the element's existence and guide design decisions.

Use cases and technical functions reference these goals to show how they contribute to achieving them.

Create a subheading for each goal and obey the following template.

### G-[No] - Name
Create an ID starting with G followed by a dash and a number. Define a human readable name for the goal.

**Description**
Add a brief textual description of the goal. Explain what the element should achieve and why this is important.

**Rationale** (optional)
If this goal supports a higher-level goal from the System Design Concept, reference it here.

Format: Supports System Goal G-[No] ([System Goal Name])

**Success Criteria** (optional)
Describe measurable criteria that indicate when this goal is achieved. Be specific where possible.

Examples:
- "Users can order meals within 3 taps"
- "Orders are processed within 10 seconds"
- "95% of users successfully complete checkout on first attempt"


## Use Cases
This section lists the use cases that the element can perform. A use case represents a functionality provided by an element of a system to a user. Create a subheading for each use case and obey the following template.

### UC-[No] - Name
Create an ID starting with UC followed by a dash and a number. Define a human readable name for the use case.

**Goal**
Create a reference to the goals (ID and Name) that this use case shall achieve.

**Part of System Scenario** (optional) 
If this use case participates in a system scenario, you may reference it here for context. This is particularly helpful for complex solutions where understanding the broader scenario helps clarify the use case's role. 

Example: "Part of SSc-01 (Student Places Meal Order)"

**Prerequisites**
Add a list of prerequisites for this use case. A prerequisite can be an event or another use case. In case you refer to another use case as prerequisite, present the name followed by the ID of the use case.

**Actors**
Name the actors that are active in this use case. An actor must be an element of the system architecture from the system design concept. Create a bullet point for each actor, name the actor and add the ID of the actor from the system design concept.

**Main Scenario**
Describe the main scenario for this use case. Follow the rules presented below.

**Alternative scenarios**
Describe the alternative scenarios for this use case. Follow the rules presented below.

A use case is described by exactly one main scenario and a number of optional alternative scenarios. A scenario is described by a sequence of steps. You must obey the following rules for defining a step:

1) A step can be one of four things:
   a) A user interaction with a user interface
   b) A call to a technical function
   c) A technical interaction with another element (via outbound interface)
   d) An activity of the element (internal processing)

2) **User interaction** requires a user interface:
   - Clearly name the user interface (UI-ID and Name)
   - Describe the data that is entered by the user or shown to the user
   - Example: "User enters username and password in UI-01 (Login Screen)"

3) **Technical function call** invokes internal logic:
   - Clearly name the technical function (TF-ID and Name)
   - Describe the input provided to the function
   - Describe what is done with the output
   - Example: "Call TF-02 (Authenticate with Backend) with username and password. Store returned token."
   - Note: The TF itself will handle any calls to outbound interfaces (TO), retry logic, and error handling

4) **Technical interaction** with another element via outbound interface:
   - Only use this if the interaction is directly in the use case flow (rare)
   - Normally, technical interactions happen inside Technical Functions (TF), not directly in use cases
   - If needed, clearly name the outbound interface (TO-ID and Name)
   - Example: "Call Backend Server via TO-01 (Request Authentication)" - but prefer calling via TF instead

5) **Activity** describes internal element processing:
   - Describe what the element does internally
   - Example: "Calculate total price from selected meals"

6) **Error handling**:
   - In case a step can fail, add an alternative scenario that describes the alternative behavior
   - Reference the step and add a letter starting with 'a'
   - Example: 3a refers to an alternative step for step 3
   - For multi-step alternatives, keep the letter: 3a, 4a, 5a
   - When a TF is called, errors from that TF (including TO errors) are handled in the TF specification

*Guidelines for using TF vs. TO in Use Cases:*
- **Prefer TF calls**: Most business logic, including calls to external interfaces, should be encapsulated in Technical Functions
- **Direct TO calls**: Only use if the interaction is so simple that creating a TF would be unnecessary overhead (rare)
- **Clarity**: If you're unsure, use a TF - it provides better separation of concerns and makes the use case more readable


## User Interfaces
This section lists the user interfaces of a particular element. A user interface gives a user access to the functionalities of a system. The focus is on what is visible, what data is displayed, and what actions are available - not on the detailed implementation of those actions.

Create a subheading for each user interface and obey the following template.

### UI-[No] - Name
Create an ID starting with UI followed by a dash and a number. Define a human readable name for the user interface.

**Description**
Add a brief textual description of the user interface and explain its purpose. Name the particular user type that may use this user interface.

**Visible Data**
Describe the data that is presented to the user. For each piece of visible data, specify:
- Attribute name (data type): Description of what is displayed
- Source: Name the entity (E-ID.AttributeID) or technical function (TF-ID) that provides this data
- Conditions (if applicable): When this data is visible or how it changes based on state

**Actions**
Describe the available actions that a user can perform on this user interface. For each action, specify:
- Action name: Brief description of what the action represents (e.g., button press, link click, selection)
- Related use cases: Reference the use case(s) (UC-ID and Name) where this action and its behavior are described in detail
- Related technical functions (alternative): Reference TF-ID if the action is simple and doesn't warrant a full use case
- Conditions (if applicable): When this action is available (e.g., "enabled only when fields are filled")

**Quick guideline**: Reference UC for user-facing multi-step actions with feedback; reference TF for instant data operations. See "Guidelines: When to Use UC vs TF" document for detailed decision framework.

**Note**: The detailed behavior of actions (which functions are called, how data is processed, how errors are handled, what happens next) is documented in the referenced use cases and technical functions, not in this UI specification.

**Input Fields** (if applicable)
Describe input fields where users can enter data. For each input field, specify:
- Field name (data type): Description of what the user enters
- Validation rules: Basic UI-level validation (required, format, length constraints)
- Related use cases: Reference UC-IDs where this input is used

**Navigation** (if applicable)
Describe possible navigation paths from this UI to other UIs. For each navigation target, specify:
- Target UI (UI-ID and Name): Brief description of when navigation occurs
- Related use cases: Reference UC-IDs that describe the detailed navigation flow and 

## Technical Functions
This section lists the technical functions that the element can perform. A technical function represents an internal functionality that an element of a system can perform.

Create a subheading for each technical function and obey the following template.

### TF-[No] - Name
Create an ID starting with TF followed by a dash and a number. Define a human readable name for the technical function.

**Goal (optional)**
Create a reference to the goals (ID and Name) that this function shall achieve.

*TF should reference Goal when:*
- TF is central to the fullfilment of  goal 
- TF implements important business logic 
- The TF is a critical performance factor for a goal

*TF should NOT reference Goal if:*
- The TF is a utility function (sort, filter, format)
- The TF is only called by UCs that already reference Goal
- The TF is purely technical with no direct business relevance

**Input**
Describe the parameters that are required as input for this technical function.
- Parameter name (data type): Brief description

**Output**
Describe the output of this function in terms of attributes:
- Output name (data type): Brief description

**Main functional flow**
Describe the main functional flow of this technical function.

**Alternative functional flows**
Describe the alternative flows for this technical function. Obey the rules presented below.

The template consists of an input section, an output section, a main functional flow, and optional alternative functional flows. The functional flow description consists of steps. You must obey the following rules for defining a technical function:

1) A step can be one of four things:
   a) An operation on known data
   b) Access to an entity (read or write)
   c) A call to another technical function
   d) A call to an external element via an outbound interface (TO)

2) **Data operation** describes the manipulation of data:
   - The manipulated data must either come from the input, from an entity, or from another function call
   - Example: "Calculate totalPrice = sum of all meal prices"

3) **Entity access** reads from or writes to stored data:
   - Clearly name the entity (E-ID and Name) and the specific attributes (E-ID.AttributeID)
   - Example: "Read username from Entity E-02 (User) attribute E-02.3 (username)"
   - Example: "Write token to Entity E-06 (Session) attributes E-06.1 (token), E-06.2 (expiresAt)"

4) **Technical function call** invokes another internal function:
   - Clearly name the function (TF-ID and Name)
   - Describe the input passed to the function
   - Describe what is done with the output
   - Example: "Call Technical Function TF-03 (Store Token Securely) with token value"

5) **Outbound interface call** interacts with external elements:
   - Clearly name the outbound interface (TO-ID and Name)
   - Describe the input parameters provided
   - Describe expected output
   - **Specify call behavior**: timeout, retry logic, error handling
   - Example: "Call Backend Server via TO-01 (Request Authentication) with username, password, deviceId. Set timeout to 5 seconds."

6) **Call behavior for TO** - when calling an outbound interface, specify:
   - **Timeout**: How long to wait for response
   - **Retry logic**: Number of attempts, delays, which errors trigger retry
   - **Error handling**: What to do for each error case (reference TO error cases)
   - **Other behavior**: Caching, rate limiting, correlation (for async)
   
7) The functional description must explain how the output is created.

8) In case a step can fail, add an alternative functional flow that describes the alternative behavior:
   - Reference the step and add a letter starting with 'a'
   - Example: 3a refers to an alternative step for step 3
   - For multi-step alternatives: 3a, 4a, 5a
   - When calling TO, create alternative flows for each relevant error case from the TO specification

*Guidelines for TO calls in Technical Functions:*
- Always reference the TO by ID and Name
- Always specify timeout (for synchronous calls) or callback handling (for asynchronous calls)
- Always specify retry logic (how many attempts, delays, which errors trigger retry)
- Create alternative flows for each error case that requires different handling
- Group similar error handling where appropriate (e.g., "For 500 errors or timeouts...")

## Technical Interfaces (Inbound)
This section lists the technical interfaces that this element **provides** to allow other elements to access its data or functionality. An inbound technical interface receives calls from other elements.

Create a subheading for each inbound technical interface and obey the following template.

### TI-[No] - Name
Create an ID starting with TI followed by a dash and a number. Define a human readable name for the technical interface.

**Description**
Add a brief textual description of the technical interface and explain its purpose.

**Calling Elements**
List the elements that may call this technical interface. For each element, reference the corresponding outbound interface (TO-ID) if documented.
Format: [Element Name] ([TO-ID] [TO Name])

**Call Type**
Specify whether this interface operates synchronously or asynchronously:
- **Synchronous**: The calling element waits for an immediate response. The interface processes the request and returns a result before the call completes. Specify typical response time if relevant.
- **Asynchronous**: The calling element does not wait for an immediate response. The interface may process the request later and notify the caller through a callback, event, or separate interface call. Specify expected processing time range and notification mechanism.

**Input**
Describe the input parameters that the technical interface expects. For each parameter, specify:
- Parameter name (data type, required/optional): Brief description

**Output**
Describe the output that the technical interface returns to the calling element. For each output value, specify:
- Output name (data type): Brief description
- Conditions under which this output is returned (for conditional outputs or error cases)

**Action**
Describe the action that the technical interface performs at a high level.

*For simple interfaces:*
Reference the Technical Function that implements the logic (e.g., "Calls TF-05 (Authenticate User) with provided credentials and returns the result").

*For complex interfaces or when no single function exists:*
Provide a high-level description of the processing steps:
- What data is accessed (which entities, e.g., E-03)
- What major processing steps occur (e.g., validation, calculation, storage)
- What determines the output
- Reference relevant Technical Functions for key processing steps

*Avoid:* Low-level implementation details such as specific attribute IDs, exact algorithms, or detailed conditional logic. These belong in Technical Functions.

*Call Type Specific Details:*

*For Synchronous Interfaces:*
- State that the response is returned immediately after processing
- Specify expected response time if relevant (e.g., "typically <500ms")

*For Asynchronous Interfaces:*
- Describe what happens immediately upon receiving the call (e.g., "Request is validated and queued, acknowledgment returned within 100ms")
- Describe the background processing (e.g., "Background processing via TF-15 occurs within 30-300 seconds")
- Specify how the result is delivered to the caller (e.g., "Result delivered via callback to provided callbackUrl" or "Notification sent via TI-12")
- Specify expected processing time range

**Error Cases**
Describe potential error scenarios:
- Error code/type: Description of when this error occurs
- For immediate errors (validation, authentication)
- For processing errors (asynchronous interfaces may report these via callback)

## Technical Interfaces (Outbound)
This section lists the technical interfaces that this element **uses** to access functionality from partner elements that are part of the system context (e.g. payment provider or other external services). 

Detailed behavior such as timeouts, retry logic, and error handling are specified in the Technical Functions that call these interfaces.

Create a subheading for each outbound technical interface and obey the following template.

### TO-[No] - Name
Create an ID starting with TO followed by a dash and a number. Define a human readable name that describes what this element does with this partner interface.

**Description**
Add a brief textual description of:
- What this interface does (from consumer perspective)
- Which partner element is called
- Why this element uses this interface

Format: "This interface [what it does] by calling [Partner Element] ([PE-ID] [PE Name]). Used for [purpose in this element]."

**Input**
List all input parameters that this element must provide when calling this interface:
- Parameter name (data type, required/optional): Brief description

**Output**
List all output values that this element receives from this interface:
- Output name (data type): Brief description

**Error Cases**
List all possible error cases that this element must be prepared to handle:
- Error code/type: Description of what this error means

**Note**: This is a [synchronous/asynchronous] interface. For the complete and authoritative specification, see [Provider Element] Element Design, [TI-ID]. Detailed call behavior (timeout, retry logic, error handling) is specified in the Technical Functions listed above.

## Entities
This section lists the entities that the element stores. An entity represents a set of attributes that describe the information that an element stores.

Provide a visual represenation of the entities (e.g. a UML class diagramm) for complex data structures.

Create a subheading for each entity and obey the following template.

### E-[No] - Name

Create an ID starting with E followed by a dash and a number. Define a human readable name for the entity.

**Description**

Describe what this entity represents and what data it stores (1-2 sentences). Explain the purpose of this entity in the context of this element.

**Business Entity** (optional)

For traceability to Solution Design, you may reference which Business Entity from the Information Architecture this technical entity implements.

This is particularly helpful for:

- Maintaining alignment between business and technical data models
- Complex solutions with many entities
- Entities that extend business concepts with technical metadata

Examples:

- "Technical implementation of BE-01 (Customer) from Solution Design"
- "Technical implementation of BE-03 (Order) from Solution Design"
- "Technical implementation of BE-02 (Meal) with caching and performance metadata"

**Attributes**

List all attributes (fields/properties) of this entity in the following table format:

| ID | Attribut | Type | Required | Description |
|----|----------|----------|---------|--------------|
| E-[No].1 | attributeName | dataType | required/optional | Description of what this attribute stores |
| E-[No].2 | attributeName | dataType | required/optional | Description of what this attribute stores |

Where:

- E-[No] is the entity ID
- AttrNo is a sequential number for the attribute (1, 2, 3, ...)
- attributeName is the technical name of the attribute
- dataType is the data type (string, integer, decimal, boolean, datetime, array, object, etc.)
- required/optional indicates if the attribute is mandatory
- Description explains what this attribute stores

**Guidelines for Attributes:**

**Naming:** Use camelCase for attribute names (userId, createdAt, orderTotal)

**Data Types:** Be specific about data types:

- Primitives: string, integer, decimal, boolean, datetime, date, time
- Collections: array, object
- Special: enum, uuid, url, email, phoneNumber
- References: Reference to Entity (E-ID)

**Required vs Optional:**

- required: Must have a value, cannot be null/empty
- optional: Can be null/empty

**Descriptions:**

- Explain what the attribute stores
- Include constraints if relevant (min/max length, range, format)
- Note references to other entities
- Indicate if derived/calculated
## Quality Requirements
This section lists the quality requirements (non-functional requirements) that the element must satisfy. Quality requirements define how well the element performs its functions, covering aspects like performance, security, usability, and reliability.

Create a subheading for each quality requirement and obey the following template.

### QR-[No] - Name
Create an ID starting with QR followed by a dash and a number. Define a human readable name for the quality requirement.

**Category**
Specify the category of this quality requirement. Use one of the following standard categories:
- **Performance**: Response times, throughput, resource usage
- **Scalability**: Ability to handle growing workload
- **Availability**: Uptime, reliability, fault tolerance
- **Security**: Authentication, authorization, data protection, encryption
- **Usability**: Ease of use, learnability, accessibility
- **Maintainability**: Code quality, documentation, testability
- **Compatibility**: Platform support, browser support, integration
- **Data Integrity**: Data consistency, accuracy, validation
- **Compliance**: Regulatory requirements, standards adherence

**Description**
Add a brief textual description of the quality requirement. Explain what aspect of quality is being specified and why it matters.

**Acceptance Criteria**
Define specific acceptance criteria for this requirement. 

*Guidelines for Acceptance Criteria:*

*Use quantitative (measurable) criteria when:*
- Performance metrics can be measured (response time, throughput, latency)
- Availability can be tracked (uptime percentage, MTBF)
- Scalability can be tested (number of users, requests per second)
- Security can be verified objectively (encryption strength, password complexity)
- Compliance with numerical standards (WCAG 2.1 Level AA)

*Use qualitative criteria when:*
- Subjective assessment is required (user satisfaction, ease of use)
- Binary compliance is needed (supports feature X: yes/no)
- Standards without numerical metrics apply (follows design pattern Y)
- Best practices are required (code follows style guide)

*Format:*
- For quantitative: Include specific numbers, percentages, or time values
- For qualitative: Use clear pass/fail conditions or compliance statements

**Applies To** (optional)

List the specific parts of the element design that this quality requirement applies to:

Format:

- User Interfaces: UI-[No], UI-[No]
- Use Cases: UC-[No], UC-[No]
- Technical Functions: TF-[No], TF-[No]
- Technical Interfaces (Inbound): TI-[No], TI-[No]
- Technical Interfaces (Outbound): TO-[No], TO-[No]
- Entities: E-[No], E-[No]
- Overall architecture

*Supports System Quality Requirement* (optional) 

If this element quality requirement helps achieve a system-level quality requirement, reference it here. This shows how element-level quality contributes to overall system quality. Not all element quality requirements support system-level requirements - some are element-specific technical quality goals. 

Example: "Supports SQR-02 (System Response Time < 2s)"
## Constraints
This section lists constraints that limit design and implementation choices for the element. Constraints are non-negotiable requirements that come from external sources such as laws, standards, existing infrastructure, or business decisions.

Create a subheading for each constraint and obey the following template.

### C-[No] - Name
Create an ID starting with C followed by a dash and a number. Define a human readable name for the constraint.

**Category**
Specify the category of this constraint:
- **Legal/Regulatory**: Laws, regulations, compliance requirements (e.g., GDPR, HIPAA, PCI DSS)
- **Technical**: Technology choices, platform limitations, existing infrastructure
- **Business**: Budget, timeline, organizational policies
- **Integration**: Requirements from partner systems or existing elements
- **Standards**: Industry standards, company standards that must be followed

**Description**
Add a brief textual description of the constraint. Explain what the constraint requires or restricts and why it exists.

**Source** (optional)
Reference the source of this constraint where relevant:
- Legal: Specific law or regulation with reference
- Standard: Specific standard document with reference (e.g., "ISO 27001:2013")
- Business: Business decision or policy
- Technical: Existing infrastructure or system
- Integration: Partner system requirement

**Acceptance Criteria**
Define specific acceptance criteria that demonstrate compliance with this constraint.

*Guidelines for Acceptance Criteria:*

*Use quantitative (measurable) criteria when:*
- Technical specifications have concrete numbers (minimum versions, maximum sizes)
- Performance constraints can be measured (bandwidth limits, storage limits)
- Compliance has numerical requirements (data retention periods)
- Compliance is binary (follows standard X: yes/no)
- Budget constraints have specific amounts

*Use qualitative criteria when:*
- Technology choices are specified (must use platform Y)
- Legal requirements need documentation (privacy policy must exist)
- Integration requirements specify protocols or interfaces

*Format:*
- For quantitative: Include specific numbers, versions, or limits
- For qualitative: Use clear compliance statements or requirements

**Applies To**

List the specific parts of the element design that this contraint applies to:

Format:

- User Interfaces: UI-[No], UI-[No]
- Use Cases: UC-[No], UC-[No]
- Technical Functions: TF-[No], TF-[No]
- Technical Interfaces (Inbound): TI-[No], TI-[No]
- Technical Interfaces (Outbound): TO-[No], TO-[No]
- Entities: E-[No], E-[No]
- Overall architecture

**Implements System Constraint** (optional) 

If this element constraint implements or contributes to a system-level constraint, reference it here. 

Example: "Implements SC-08 (Data Encryption Requirements)" 

**Note**: Some element constraints are purely technical (implementation choices, library versions) and may not relate to system constraints.

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | YYYY-MM-DD | [Name] | Initial draft |

---

## Appendix

Use this section for supplementary material that supports but does not belong in the main document body. Typical content includes: extended design rationale, records of discarded alternatives, results from technical spikes or prototypes, and input from domain experts or external reviews.

**Note on handover**: When this document is transferred to the development team and migrated to a wiki or similar tool, each artifact gets its own version history in the target system. The Document Control table above becomes obsolete at that point and does not need to be maintained further.