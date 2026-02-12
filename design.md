# Design Document: BenefitGuard

## Overview

BenefitGuard is a multi-agent AI system designed to prevent welfare benefit loss through proactive monitoring, risk prediction, and user guidance. The system employs five specialized agents that coordinate through a shared state management layer and event-driven architecture.

The core design philosophy is **prevention over reaction**: rather than helping users apply for benefits they've already lost, BenefitGuard detects risk signals early and guides users through preventive actions before benefits are terminated.

### Key Design Principles

1. **Agent Specialization**: Each agent has a single, well-defined responsibility
2. **Event-Driven Coordination**: Agents communicate through events rather than direct calls
3. **Graceful Degradation**: System continues operating even if individual agents fail
4. **Accessibility First**: All outputs pass through accessibility layer before reaching users
5. **Data Minimization**: Store only essential user data, encrypt everything
6. **Scalable Architecture**: Horizontal scaling through stateless agent instances

### Technology Stack

- **Agent Framework**: LangGraph or CrewAI for agent orchestration
- **LLM**: Amazon Bedrock (Claude 3.5 Sonnet for reasoning, Titan for embeddings)
- **Data Store**: PostgreSQL for structured data, S3 for documents
- **Message Queue**: Amazon SQS for event distribution
- **Caching**: Redis for policy data and risk scores
- **API Gateway**: FastAPI for REST endpoints
- **Monitoring**: CloudWatch for metrics and alerts
- **Language Support**: AWS Translate + custom fine-tuned models for Indian languages

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph External
        GP[Government Portals]
        User[User Interface]
    end
    
    subgraph BenefitGuard System
        API[API Gateway]
        EventBus[Event Bus - SQS]
        
        subgraph Agents
            PMA[Policy Monitoring Agent]
            USA[User State Agent]
            RPA[Risk Prediction Agent]
            AA[Action Agent]
            ACA[Accessibility Agent]
        end
        
        subgraph Data Layer
            DB[(PostgreSQL)]
            Cache[(Redis Cache)]
            Docs[S3 Documents]
        end
        
        Scheduler[Task Scheduler]
    end
    
    GP -->|Scrape/API| PMA
    User -->|Requests| API
    API --> EventBus
    
    EventBus --> PMA
    EventBus --> USA
    EventBus --> RPA
    EventBus --> AA
    EventBus --> ACA
    
    PMA --> EventBus
    USA --> EventBus
    RPA --> EventBus
    AA --> EventBus
    ACA --> User
    
    PMA --> DB
    USA --> DB
    RPA --> Cache
    AA --> DB
    
    USA --> Docs
    
    Scheduler -->|Trigger| PMA
    Scheduler -->|Trigger| RPA
```

### Agent Interaction Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant PMA as Policy Monitoring Agent
    participant USA as User State Agent
    participant RPA as Risk Prediction Agent
    participant AA as Action Agent
    participant ACA as Accessibility Agent
    participant User
    
    Scheduler->>PMA: Daily policy check
    PMA->>PMA: Scrape government portals
    PMA->>EventBus: PolicyChangeEvent
    
    EventBus->>USA: Notify policy change
    USA->>USA: Identify affected users
    USA->>EventBus: UserProfileUpdated events
    
    EventBus->>RPA: Recalculate risk
    RPA->>RPA: Compute risk scores
    RPA->>EventBus: HighRiskDetected event
    
    EventBus->>AA: Generate actions
    AA->>AA: Create checklist & instructions
    AA->>EventBus: ActionItemsCreated event
    
    EventBus->>ACA: Format for user
    ACA->>ACA: Translate & simplify
    ACA->>User: Deliver notification
```

## Components and Interfaces

### 1. Policy Monitoring Agent

**Responsibility**: Track government policy changes, deadlines, and eligibility rule updates.

**Core Functions**:
- `scan_government_portals()`: Scrapes configured government websites
- `extract_policy_changes(document)`: Uses LLM to extract structured changes from policy documents
- `detect_deadline_changes(old_policy, new_policy)`: Identifies modified deadlines
- `publish_policy_event(change)`: Emits PolicyChangeEvent to event bus

**Data Sources**:
- India: DBT Bharat portal, state welfare websites, Aadhaar updates
- US: Benefits.gov, SSA, state SNAP/Medicaid portals
- EU: National welfare portals (configurable)

**Implementation Approach**:
- Scheduled scraping (daily for high-priority schemes, weekly for others)
- HTML parsing with BeautifulSoup + Playwright for dynamic content
- PDF extraction using PyPDF2 + LLM for structure extraction
- Change detection via content hashing and semantic diff
- LLM prompt: "Extract eligibility changes, deadline modifications, and new requirements from this policy document"

**Interface**:
```python
class PolicyMonitoringAgent:
    def scan_portals(self, portal_configs: List[PortalConfig]) -> List[PolicyChange]
    def extract_changes(self, document: Document) -> PolicyChange
    def compare_policies(self, old: Policy, new: Policy) -> List[PolicyDiff]
    def publish_event(self, change: PolicyChange) -> None
```

### 2. User State Agent

**Responsibility**: Maintain user profiles, document timelines, and eligibility status.

**Core Functions**:
- `create_user_profile(user_data)`: Initialize new user with benefits and documents
- `update_document_status(user_id, document)`: Record document uploads/expirations
- `calculate_eligibility(user_id, scheme)`: Check if user meets current criteria
- `get_expiring_documents(user_id, days)`: Find documents expiring within N days
- `apply_policy_change(user_id, policy_change)`: Update eligibility based on new rules

**Data Model**:
- User profile: demographics, income, family status, location
- Document registry: ID cards, certificates, proof of income (with expiry dates)
- Benefit enrollments: active schemes, enrollment dates, renewal dates
- Timeline: historical changes to user status

**Implementation Approach**:
- PostgreSQL for structured user data
- S3 for document storage (encrypted)
- Event-driven updates: listens for PolicyChangeEvent, DocumentUploadEvent
- Eligibility calculation: rule engine comparing user attributes to scheme criteria
- Timeline tracking: append-only log of all state changes

**Interface**:
```python
class UserStateAgent:
    def create_profile(self, user: UserData) -> UserProfile
    def update_profile(self, user_id: str, updates: Dict) -> UserProfile
    def get_expiring_items(self, user_id: str, days: int) -> List[ExpiringItem]
    def check_eligibility(self, user_id: str, scheme_id: str) -> EligibilityResult
    def get_timeline(self, user_id: str) -> List[TimelineEvent]
```

### 3. Risk Prediction Agent

**Responsibility**: Calculate risk scores and prioritize users for intervention.

**Core Functions**:
- `calculate_risk_score(user_profile)`: Compute 0-100 risk score
- `classify_risk_level(score)`: Map score to Critical/High/Medium/Low
- `prioritize_users(user_list)`: Sort users by urgency
- `predict_benefit_loss(user_id, scheme_id)`: Estimate days until loss

**Risk Scoring Model**:
```
Risk Score = weighted sum of:
- Days until nearest deadline (40% weight)
- Number of expiring documents (20% weight)
- Recent policy changes affecting user (15% weight)
- Historical compliance (10% weight)
- Document completeness (10% weight)
- Income volatility (5% weight)
```

**Risk Levels**:
- Critical: Score 80-100 (action needed within 7 days)
- High: Score 60-79 (action needed within 30 days)
- Medium: Score 40-59 (action needed within 60 days)
- Low: Score 0-39 (monitoring only)

**Implementation Approach**:
- Lightweight ML model (gradient boosting) trained on historical drop-off data
- Feature engineering: time-based features, policy change indicators, user behavior
- Real-time scoring: cached in Redis, recalculated on events
- Batch scoring: nightly recalculation for all users
- Model retraining: monthly with new drop-off data

**Interface**:
```python
class RiskPredictionAgent:
    def calculate_risk(self, user_id: str) -> RiskScore
    def classify_level(self, score: float) -> RiskLevel
    def get_high_risk_users(self, limit: int) -> List[UserRisk]
    def predict_loss_date(self, user_id: str, scheme_id: str) -> datetime
```

### 4. Action Agent

**Responsibility**: Generate actionable instructions, checklists, and reminders.

**Core Functions**:
- `generate_action_plan(user_id, risk_assessment)`: Create prioritized checklist
- `create_reminder_schedule(deadline)`: Set up reminder cadence
- `draft_renewal_form(user_profile, scheme)`: Pre-fill form with user data
- `explain_requirement(requirement)`: Simplify bureaucratic language
- `track_completion(user_id, action_id)`: Mark actions as done

**Action Item Structure**:
```
Action Item:
- Title: "Renew Ration Card"
- Deadline: "March 15, 2025"
- Urgency: "High"
- Steps:
  1. Gather documents: Aadhaar, address proof, income certificate
  2. Visit ration office or use online portal
  3. Submit form with documents
  4. Collect acknowledgment receipt
- Documents needed: [list with expiry check]
- Estimated time: "30 minutes"
- Help available: [contact info, office hours]
```

**Implementation Approach**:
- LLM-based instruction generation: "Convert this bureaucratic requirement into simple steps"
- Template library for common actions (renewal, document upload, appeal)
- Form pre-filling: map user profile fields to form fields
- Reminder scheduling: SQS delayed messages or EventBridge scheduled rules
- Completion tracking: user confirms via app, or system detects document upload

**Interface**:
```python
class ActionAgent:
    def generate_plan(self, user_id: str, risk: RiskAssessment) -> ActionPlan
    def create_checklist(self, requirements: List[Requirement]) -> Checklist
    def draft_form(self, user_id: str, form_template: FormTemplate) -> FilledForm
    def schedule_reminders(self, action: ActionItem) -> List[Reminder]
    def mark_complete(self, user_id: str, action_id: str) -> None
```

### 5. Accessibility Agent

**Responsibility**: Translate, simplify, and format content for diverse users.

**Core Functions**:
- `translate(text, target_language)`: Convert to user's preferred language
- `simplify_text(text, reading_level)`: Reduce complexity for low literacy
- `generate_voice_output(text)`: Text-to-speech for audio delivery
- `add_visual_indicators(content)`: Icons, colors for urgency
- `format_for_display(content, user_preferences)`: Apply accessibility settings

**Language Support**:
- Primary: English, Hindi, Tamil, Telugu, Bengali, Marathi
- Translation: AWS Translate + custom fine-tuning for welfare terminology
- Simplification: LLM prompt with reading level constraint
- Voice: Amazon Polly with regional accents

**Low Literacy Mode**:
- 6th grade reading level or below
- Short sentences (max 15 words)
- Active voice only
- Visual icons for key concepts
- Voice narration for all critical info
- Minimal text on screen

**Implementation Approach**:
- Translation pipeline: detect language → translate → validate
- Simplification: LLM with prompt "Rewrite at 6th grade level, use simple words"
- Voice generation: cache common phrases, generate on-demand for dynamic content
- Visual design: color coding (red=urgent, yellow=soon, green=ok), emoji/icons
- User preferences: stored in profile, applied to all content

**Interface**:
```python
class AccessibilityAgent:
    def translate(self, text: str, language: str) -> str
    def simplify(self, text: str, level: ReadingLevel) -> str
    def to_speech(self, text: str, language: str) -> AudioFile
    def format_content(self, content: Content, prefs: UserPreferences) -> FormattedContent
    def add_visual_cues(self, content: Content, urgency: UrgencyLevel) -> Content
```

### Event Bus and Coordination

**Event Types**:
- `PolicyChangeEvent`: New policy detected
- `UserProfileUpdatedEvent`: User data changed
- `DocumentExpiringEvent`: Document expiring soon
- `HighRiskDetectedEvent`: Risk score crossed threshold
- `ActionItemsCreatedEvent`: New actions for user
- `ActionCompletedEvent`: User finished a task
- `ReminderDueEvent`: Time to send reminder

**Event Flow**:
1. Policy Monitoring Agent detects change → PolicyChangeEvent
2. User State Agent receives event → updates affected users → UserProfileUpdatedEvent
3. Risk Prediction Agent receives event → recalculates risk → HighRiskDetectedEvent (if threshold crossed)
4. Action Agent receives event → generates plan → ActionItemsCreatedEvent
5. Accessibility Agent receives event → formats content → delivers to user

**Implementation**:
- Amazon SQS for event queue (FIFO for ordering guarantees)
- Dead letter queue for failed events
- Event schema validation with JSON Schema
- Idempotency: event IDs to prevent duplicate processing
- Retry logic: exponential backoff for transient failures

## Data Models

### User Profile
```python
@dataclass
class UserProfile:
    user_id: str
    name: str
    date_of_birth: date
    location: Location
    income: Income
    family_status: FamilyStatus
    language_preference: str
    accessibility_settings: AccessibilitySettings
    enrolled_schemes: List[SchemeEnrollment]
    documents: List[Document]
    created_at: datetime
    updated_at: datetime
```

### Document
```python
@dataclass
class Document:
    document_id: str
    user_id: str
    document_type: DocumentType  # AADHAAR, PAN, RATION_CARD, etc.
    issue_date: date
    expiry_date: Optional[date]
    storage_url: str  # S3 path
    verified: bool
    created_at: datetime
```

### Benefit Scheme
```python
@dataclass
class BenefitScheme:
    scheme_id: str
    name: str
    jurisdiction: str  # India, US-California, EU-Germany, etc.
    scheme_type: SchemeType  # SCHOLARSHIP, HEALTHCARE, FOOD, PENSION
    eligibility_criteria: List[EligibilityCriterion]
    required_documents: List[DocumentType]
    renewal_frequency: timedelta
    source_url: str
    last_updated: datetime
```

### Policy Change
```python
@dataclass
class PolicyChange:
    change_id: str
    scheme_id: str
    change_type: ChangeType  # ELIGIBILITY, DEADLINE, DOCUMENT, PROCESS
    description: str
    effective_date: date
    affected_criteria: List[str]
    detected_at: datetime
    source_document: str
```

### Risk Assessment
```python
@dataclass
class RiskAssessment:
    user_id: str
    scheme_id: str
    risk_score: float  # 0-100
    risk_level: RiskLevel  # CRITICAL, HIGH, MEDIUM, LOW
    contributing_factors: List[RiskFactor]
    predicted_loss_date: Optional[date]
    calculated_at: datetime
```

### Action Item
```python
@dataclass
class ActionItem:
    action_id: str
    user_id: str
    scheme_id: str
    title: str
    description: str
    steps: List[ActionStep]
    deadline: date
    urgency: UrgencyLevel
    required_documents: List[DocumentType]
    estimated_time_minutes: int
    status: ActionStatus  # PENDING, IN_PROGRESS, COMPLETED, EXPIRED
    created_at: datetime
    completed_at: Optional[datetime]
```

### Action Step
```python
@dataclass
class ActionStep:
    step_number: int
    instruction: str
    required_documents: List[DocumentType]
    estimated_time_minutes: int
    help_text: Optional[str]
    completed: bool
```

### Event Schema
```python
@dataclass
class Event:
    event_id: str
    event_type: EventType
    timestamp: datetime
    source_agent: str
    payload: Dict[str, Any]
    correlation_id: Optional[str]  # For tracing related events
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Policy Monitoring Properties

**Property 1: Policy change detection timeliness**
*For any* government portal update containing policy changes, the Policy_Monitoring_Agent should detect and extract the changes within 24 hours of publication.
**Validates: Requirements 1.1, 1.2**

**Property 2: Deadline recording completeness**
*For any* policy document containing deadline information, the extracted PolicyChange should include the deadline date and all associated requirements.
**Validates: Requirements 1.3**

**Property 3: Policy change consolidation**
*For any* set of PolicyChangeEvents affecting the same Benefit_Scheme within a 24-hour window, the consolidated update should contain all individual changes without duplication or loss.
**Validates: Requirements 1.4**

**Property 4: Silent policy change detection**
*For any* two versions of a policy document, if eligibility criteria differ between versions, the Policy_Monitoring_Agent should detect the change even without explicit announcement.
**Validates: Requirements 8.1**

**Property 5: Document extraction accuracy**
*For any* policy document (PDF or web page), the extraction accuracy should be at least 95%, or the document should be flagged for manual review.
**Validates: Requirements 7.6**

### User State Management Properties

**Property 6: Profile creation completeness**
*For any* user enrollment data, the created UserProfile should contain all provided benefit enrollments and documents with no missing fields.
**Validates: Requirements 2.1**

**Property 7: Document expiry tracking and flagging**
*For any* document with an expiration date, the User_State_Agent should correctly calculate days until expiration, and flag it as requiring attention if expiry is within 60 days.
**Validates: Requirements 2.2, 2.5**

**Property 8: Profile update triggers eligibility recalculation**
*For any* user profile update (income, age, family status), the system should recalculate eligibility for all enrolled schemes and update the risk score.
**Validates: Requirements 2.3, 4.5**

**Property 9: Timeline completeness and ordering**
*For any* sequence of user events (document uploads, status changes, renewals), the timeline should contain all events in chronological order with no gaps or duplicates.
**Validates: Requirements 2.4**

**Property 10: Missing document detection**
*For any* UserProfile and BenefitScheme combination, if required documents are missing from the profile, the User_State_Agent should flag them as potential silent failure points.
**Validates: Requirements 8.3**

### Risk Prediction Properties

**Property 11: Risk score calculation and bounds**
*For any* UserProfile, the calculated Risk_Score should be a value between 0 and 100, and should increase as deadlines approach or documents expire.
**Validates: Requirements 3.1, 3.3**

**Property 12: Risk level classification boundaries**
*For any* Risk_Score, the classification should be: Critical if loss within 7 days, High if 8-30 days, Medium if 31-60 days, Low if 60+ days.
**Validates: Requirements 3.4**

**Property 13: Risk prioritization ordering**
*For any* set of users with multiple risks, the prioritization should order them by urgency (Critical > High > Medium > Low) and then by impact (number of benefits at risk).
**Validates: Requirements 3.2**

**Property 14: Risk threshold event triggering**
*For any* user whose Risk_Score transitions from Low/Medium to High/Critical, a HighRiskDetectedEvent should be triggered immediately.
**Validates: Requirements 3.5**

**Property 15: Proactive ineligibility detection**
*For any* user circumstance change that makes them newly ineligible for a benefit, the Risk_Prediction_Agent should detect this before the benefit termination date.
**Validates: Requirements 8.2**

### Action Generation Properties

**Property 16: High-risk action plan generation**
*For any* user with High or Critical risk level, the Action_Agent should generate a prioritized ActionPlan containing at least one ActionItem for each at-risk benefit.
**Validates: Requirements 4.1**

**Property 17: Action item completeness**
*For any* generated ActionItem, it should include a deadline, list of required documents, step-by-step instructions, and urgency level.
**Validates: Requirements 4.2**

**Property 18: Form pre-filling accuracy**
*For any* renewal form and UserProfile, the pre-filled form should correctly map all available user data to the corresponding form fields.
**Validates: Requirements 4.3**

**Property 19: Reminder scheduling intervals**
*For any* ActionItem with a deadline, reminders should be scheduled at exactly 60, 30, 14, and 7 days before the deadline.
**Validates: Requirements 4.4**

**Property 20: Bureaucratic failure pattern detection**
*For any* submission with known failure patterns (missing signatures, incorrect forms, wrong channels), the system should identify and flag the pattern before submission.
**Validates: Requirements 8.4**

**Property 21: Rejection analysis and guidance**
*For any* benefit renewal rejection, the system should analyze the rejection reason and generate corrective ActionItems addressing the specific failure.
**Validates: Requirements 8.5**

### Accessibility Properties

**Property 22: Translation completeness**
*For any* instruction or notification and any supported language, the Accessibility_Agent should translate all text content into the target language.
**Validates: Requirements 5.1**

**Property 23: Low literacy simplification**
*For any* text content in Low_Literacy_Mode, the simplified output should have a reading level at or below 6th grade, with sentences under 15 words.
**Validates: Requirements 5.3**

**Property 24: Voice output generation**
*For any* critical instruction in Low_Literacy_Mode, the Accessibility_Agent should generate voice output in the user's preferred language.
**Validates: Requirements 5.4**

**Property 25: Visual urgency indicators**
*For any* content with an urgency level, the formatted output should include the correct color coding (red for Critical, yellow for High, green for Low) and corresponding icons.
**Validates: Requirements 5.5**

**Property 26: Form field highlighting**
*For any* form and UserProfile, the highlighted fields should be exactly those that are required and not yet completed by the user.
**Validates: Requirements 5.6**

### Agent Coordination Properties

**Property 27: Event-driven agent coordination**
*For any* PolicyChangeEvent, the system should notify User_State_Agent and Risk_Prediction_Agent; for any HighRiskDetectedEvent, the system should invoke Action_Agent; for any ActionItemsCreatedEvent, the system should route through Accessibility_Agent.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

**Property 28: Shared state consistency**
*For any* sequence of concurrent agent operations on the same user data, the final state should be consistent and reflect all operations without data loss or corruption.
**Validates: Requirements 6.5**

**Property 29: Graceful degradation on agent failure**
*For any* agent failure or timeout, the system should log the error, continue operating with remaining agents, and not propagate the failure to users.
**Validates: Requirements 6.6**

### Data Management Properties

**Property 30: Data freshness validation**
*For any* access to government data sources, if the data timestamp is older than 48 hours, the system should flag it as potentially stale.
**Validates: Requirements 7.2**

**Property 31: Fallback to cached data**
*For any* government data source unavailability, the system should use cached data and include a staleness notification in all affected user communications.
**Validates: Requirements 7.4**

**Property 32: Data deletion completeness**
*For any* user data deletion request, all personal information should be removed from all data stores within 30 days, with only anonymized aggregate statistics retained.
**Validates: Requirements 9.4**

**Property 33: Privacy dashboard completeness**
*For any* user, the privacy dashboard should display all stored personal data, all enrolled benefits, all documents, and all data usage purposes.
**Validates: Requirements 9.6**

### Monitoring and Reporting Properties

**Property 34: Intervention tracking accuracy**
*For any* user who maintains benefit access after receiving BenefitGuard alerts, the system should correctly attribute the success to the intervention and increment the success counter.
**Validates: Requirements 11.1**

**Property 35: Report data accuracy and anonymization**
*For any* generated report (weekly, monthly, or custom), the aggregated statistics should accurately reflect the underlying data, and all user identifiers should be anonymized.
**Validates: Requirements 11.2, 11.5**

**Property 36: Failure logging completeness**
*For any* user who loses benefit access despite BenefitGuard alerts, the system should log the failure with the specific reason, timeline of alerts sent, and user actions taken.
**Validates: Requirements 11.3**

**Property 37: Dashboard metric accuracy**
*For any* dashboard displaying policy change frequency, failure patterns, or engagement metrics, the displayed values should match the actual computed statistics from the data store.
**Validates: Requirements 11.4**

## Error Handling

### Error Categories and Strategies

**1. External Service Failures**
- Government portal unavailable or timing out
- Strategy: Use cached data, flag staleness, retry with exponential backoff
- Fallback: Manual review queue for critical updates

**2. Data Extraction Errors**
- Policy document parsing fails or produces low-confidence results
- Strategy: Flag for manual review if confidence < 95%
- Fallback: Use previous version of policy until verified

**3. Agent Failures**
- Individual agent crashes or times out
- Strategy: Log error, continue with other agents, alert operations team
- Graceful degradation: System continues with reduced functionality

**4. Data Inconsistency**
- Concurrent updates cause state conflicts
- Strategy: Use optimistic locking with retry
- Fallback: Last-write-wins with conflict logging

**5. User Input Errors**
- Invalid or incomplete user data
- Strategy: Validate at input, provide clear error messages
- Guidance: Suggest corrections based on validation rules

**6. Translation/Accessibility Failures**
- Translation service unavailable or produces poor results
- Strategy: Fall back to English with apology message
- Fallback: Use cached translations for common phrases

**7. Risk Prediction Errors**
- Model produces invalid scores or fails to calculate
- Strategy: Use rule-based fallback (days to deadline only)
- Alert: Flag for model retraining if error rate exceeds threshold

### Error Recovery Patterns

**Retry with Exponential Backoff**
```python
max_retries = 3
base_delay = 1  # second
for attempt in range(max_retries):
    try:
        result = operation()
        return result
    except TransientError:
        if attempt < max_retries - 1:
            delay = base_delay * (2 ** attempt)
            time.sleep(delay)
        else:
            log_error_and_fallback()
```

**Circuit Breaker**
```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, operation):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitOpenError()
        
        try:
            result = operation()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise
```

**Dead Letter Queue**
- Failed events go to DLQ after max retries
- Operations team reviews and manually processes
- System learns from DLQ patterns to improve error handling

### Monitoring and Alerts

**Critical Alerts** (immediate notification):
- Any agent down for > 5 minutes
- Risk calculation failing for > 10% of users
- Government portal unreachable for > 1 hour
- Data store connection lost

**Warning Alerts** (review within 1 hour):
- Policy extraction confidence < 95% for > 5 documents
- Translation service degraded performance
- Cache hit rate < 80%
- Event processing lag > 5 minutes

**Info Alerts** (daily digest):
- Number of manual review items queued
- DLQ message count
- Agent performance metrics
- User engagement statistics

## Testing Strategy

### Dual Testing Approach

BenefitGuard requires both unit testing and property-based testing for comprehensive coverage. Unit tests validate specific examples and edge cases, while property tests verify universal correctness across all inputs.

### Property-Based Testing

**Framework**: Use `hypothesis` (Python) or `fast-check` (TypeScript) for property-based testing.

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with: `Feature: benefit-guard, Property {N}: {property_text}`
- Seed-based reproducibility for failed test cases

**Test Data Generators**:
```python
# Example generators for property tests
@st.composite
def user_profile_strategy(draw):
    return UserProfile(
        user_id=draw(st.uuids()),
        name=draw(st.text(min_size=1, max_size=100)),
        date_of_birth=draw(st.dates(min_value=date(1940, 1, 1), max_value=date(2010, 1, 1))),
        income=draw(st.integers(min_value=0, max_value=1000000)),
        language_preference=draw(st.sampled_from(['en', 'hi', 'ta', 'te', 'bn', 'mr'])),
        # ... other fields
    )

@st.composite
def policy_change_strategy(draw):
    return PolicyChange(
        change_id=draw(st.uuids()),
        scheme_id=draw(st.uuids()),
        change_type=draw(st.sampled_from(ChangeType)),
        description=draw(st.text(min_size=10, max_size=500)),
        effective_date=draw(st.dates(min_value=date.today())),
        # ... other fields
    )
```

**Example Property Test**:
```python
# Feature: benefit-guard, Property 11: Risk score calculation and bounds
@given(user_profile=user_profile_strategy())
@settings(max_examples=100)
def test_risk_score_bounds(user_profile):
    """For any UserProfile, risk score should be between 0 and 100"""
    risk_agent = RiskPredictionAgent()
    risk_assessment = risk_agent.calculate_risk(user_profile.user_id)
    
    assert 0 <= risk_assessment.risk_score <= 100
    assert risk_assessment.risk_level in [RiskLevel.CRITICAL, RiskLevel.HIGH, 
                                           RiskLevel.MEDIUM, RiskLevel.LOW]
```

### Unit Testing

**Focus Areas**:
- Specific edge cases (empty documents, expired credentials)
- Error conditions (network failures, invalid data)
- Integration points (event bus, database, external APIs)
- Boundary conditions (exactly 60 days to expiry, score = 80)

**Example Unit Tests**:
```python
def test_document_expiry_exactly_60_days():
    """Edge case: document expiring in exactly 60 days should be flagged"""
    expiry_date = date.today() + timedelta(days=60)
    document = Document(document_type=DocumentType.AADHAAR, expiry_date=expiry_date)
    user_state_agent = UserStateAgent()
    
    expiring_items = user_state_agent.get_expiring_items(user_id, days=60)
    assert document.document_id in [item.document_id for item in expiring_items]

def test_policy_monitoring_handles_network_timeout():
    """Error condition: network timeout should trigger retry and fallback"""
    with patch('requests.get', side_effect=Timeout):
        policy_agent = PolicyMonitoringAgent()
        result = policy_agent.scan_portals([test_portal_config])
        
        assert result.used_cache == True
        assert result.staleness_warning == True
```

### Integration Testing

**Test Scenarios**:
1. End-to-end flow: Policy change → User notification
2. Multi-agent coordination: Risk detection → Action generation → Accessibility formatting
3. Failure recovery: Agent failure → Graceful degradation
4. Data consistency: Concurrent profile updates

**Example Integration Test**:
```python
@pytest.mark.integration
def test_policy_change_to_user_notification_flow():
    """Test complete flow from policy change detection to user notification"""
    # Setup: Create user enrolled in scheme
    user = create_test_user(enrolled_schemes=[test_scheme_id])
    
    # Trigger: Simulate policy change
    policy_change = PolicyChange(
        scheme_id=test_scheme_id,
        change_type=ChangeType.ELIGIBILITY,
        description="Income limit reduced to $30,000"
    )
    policy_agent.publish_event(policy_change)
    
    # Wait for event propagation
    time.sleep(2)
    
    # Verify: User should receive notification
    notifications = get_user_notifications(user.user_id)
    assert len(notifications) > 0
    assert test_scheme_id in notifications[0].content
    assert notifications[0].language == user.language_preference
```

### Accessibility Testing

**Manual Testing Requirements**:
- Test with actual low-literacy users (6th grade reading level or below)
- Test voice output with native speakers of each supported language
- Test visual indicators with color-blind users
- Test form highlighting with users unfamiliar with government forms

**Automated Accessibility Tests**:
```python
def test_low_literacy_reading_level():
    """Verify simplified text meets reading level requirement"""
    original_text = "Beneficiaries must submit documentary evidence of income..."
    accessibility_agent = AccessibilityAgent()
    
    simplified = accessibility_agent.simplify(original_text, ReadingLevel.GRADE_6)
    reading_level = calculate_flesch_kincaid_grade(simplified)
    
    assert reading_level <= 6.0

def test_color_coding_for_urgency():
    """Verify correct color assignment for urgency levels"""
    test_cases = [
        (UrgencyLevel.CRITICAL, "#FF0000"),  # Red
        (UrgencyLevel.HIGH, "#FFA500"),      # Yellow/Orange
        (UrgencyLevel.LOW, "#00FF00"),       # Green
    ]
    
    for urgency, expected_color in test_cases:
        content = Content(urgency=urgency, text="Test")
        formatted = accessibility_agent.format_content(content, default_prefs)
        assert formatted.color == expected_color
```

### Performance Testing

**Load Testing Scenarios**:
- 1 million user profiles with daily risk recalculation
- 10,000 concurrent policy change events
- 100,000 simultaneous user requests

**Performance Benchmarks**:
- Risk score calculation: < 100ms per user
- Policy change impact analysis: < 1 hour for 1M users
- Critical alert delivery: < 5 minutes
- API response time: < 500ms (p95)

### Test Coverage Goals

- Unit test coverage: > 80% of code
- Property test coverage: 100% of correctness properties
- Integration test coverage: All agent interaction paths
- Accessibility test coverage: All supported languages and modes

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every PR
- Run integration tests nightly
- Run performance tests weekly
- Run accessibility tests before each release

## Implementation Notes

### Hackathon Scope Considerations

For the AI for Bharat hackathon, prioritize:

1. **Core Agent Implementation** (Must Have):
   - Policy Monitoring Agent with at least one government portal integration
   - User State Agent with basic profile management
   - Risk Prediction Agent with rule-based scoring
   - Action Agent with template-based instruction generation
   - Accessibility Agent with Hindi translation

2. **Demo Scenarios** (Must Have):
   - Synthetic user profiles representing diverse demographics
   - Sample policy changes from real government schemes
   - End-to-end flow demonstration: policy change → risk detection → user notification

3. **Deferred for Post-Hackathon** (Nice to Have):
   - ML-based risk prediction (use rule-based for hackathon)
   - Multiple jurisdiction support (focus on India)
   - Full language support (start with English + Hindi)
   - Production-grade error handling and monitoring
   - Comprehensive security implementation

### Technology Choices for Hackathon

**Recommended Stack**:
- Python 3.11+ (rapid development, good AI library support)
- LangGraph for agent orchestration (simpler than CrewAI for hackathon)
- Amazon Bedrock with Claude 3.5 Sonnet (available in hackathon environment)
- SQLite for data store (simpler than PostgreSQL for demo)
- FastAPI for REST API (fast to build, good documentation)
- Streamlit for demo UI (rapid prototyping)

**Simplified Architecture for Hackathon**:
- In-memory event bus instead of SQS (simpler, sufficient for demo)
- Local file storage instead of S3 (easier setup)
- No caching layer (not critical for demo scale)
- Synchronous agent calls instead of async (simpler debugging)

### Development Phases

**Phase 1: Core Infrastructure** (Day 1)
- Set up project structure
- Implement basic agent framework
- Create data models
- Set up event bus

**Phase 2: Agent Implementation** (Day 1-2)
- Implement Policy Monitoring Agent (with one portal)
- Implement User State Agent
- Implement Risk Prediction Agent (rule-based)
- Implement Action Agent (template-based)
- Implement Accessibility Agent (basic translation)

**Phase 3: Integration** (Day 2)
- Wire agents together via event bus
- Implement end-to-end flows
- Add error handling

**Phase 4: Demo Preparation** (Day 2-3)
- Create synthetic test data
- Build Streamlit demo UI
- Prepare demo scenarios
- Test and debug

**Phase 5: Documentation** (Day 3)
- Write README with setup instructions
- Document API endpoints
- Create demo script
- Prepare presentation

### Success Metrics for Hackathon

- Successfully detect policy changes from at least one government portal
- Correctly calculate risk scores for diverse user profiles
- Generate actionable instructions in English and Hindi
- Demonstrate end-to-end flow with < 5 second latency
- Show graceful degradation when one agent fails
- Impress judges with proactive prevention approach vs reactive assistance
