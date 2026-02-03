# SwasthyaSakhi - Technical Design Architecture

## 1. System Overview

### 1.1 Architecture Pattern
- **Pattern**: Microservices with Event-Driven Architecture
- **Deployment**: Multi-region AWS with primary in Mumbai (ap-south-1)
- **Scalability**: Horizontal scaling with auto-scaling groups
- **Availability**: 99.9% uptime with multi-AZ deployment

### 1.2 High-Level Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   ASHA Mobile   │    │   API Gateway    │    │   Microservices │
│   React Native  │◄──►│   Rate Limiting  │◄──►│   Lambda/ECS    │
│   Offline-First │    │   Authentication │    │   Auto-scaling  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Local SQLite  │    │   CloudFront CDN │    │   RDS PostgreSQL│
│   7-day cache   │    │   Static Assets  │    │   Multi-AZ      │
│   Auto-sync     │    │   Edge Locations │    │   Read Replicas │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 2. Mobile Application Architecture

### 2.1 React Native Structure
```
src/
├── components/
│   ├── forms/           # RCH/MCH form components
│   ├── voice/           # Voice input interface
│   └── common/          # Reusable UI components
├── services/
│   ├── api/             # API integration layer
│   ├── voice/           # Bhashini ASR integration
│   ├── offline/         # SQLite operations
│   └── sync/            # Data synchronization
├── utils/
│   ├── encryption/      # AES-256 client-side encryption
│   ├── validation/      # Form validation rules
│   └── risk-scoring/    # HRP calculation logic
└── store/
    ├── redux/           # State management
    └── persistence/     # Redux-persist for offline
```

### 2.2 Offline-First Data Layer
```javascript
// SQLite Schema Design
CREATE TABLE asha_forms (
    id TEXT PRIMARY KEY,
    form_type TEXT NOT NULL,
    beneficiary_id TEXT,
    data JSON NOT NULL,
    created_at TIMESTAMP,
    synced BOOLEAN DEFAULT FALSE,
    sync_attempts INTEGER DEFAULT 0
);

CREATE TABLE risk_assessments (
    id TEXT PRIMARY KEY,
    beneficiary_id TEXT,
    risk_factors JSON,
    risk_score INTEGER,
    flagged_at TIMESTAMP,
    resolved BOOLEAN DEFAULT FALSE
);
```

### 2.3 Voice Processing Pipeline
```
Voice Input → Bhashini ASR → Medical NER → Form Mapping → Validation → Storage
     ↓              ↓            ↓           ↓            ↓         ↓
  Raw Audio    Text Output   Entities   Field Values   Errors   SQLite
```

## 3. Backend Microservices Architecture

### 3.1 Service Decomposition

#### 3.1.1 User Management Service
- **Technology**: Node.js + Express on AWS Lambda
- **Database**: RDS PostgreSQL
- **Responsibilities**:
  - ASHA authentication & authorization
  - Role-based access control (ASHA/ANM/MPHW)
  - Session management with JWT tokens

#### 3.1.2 Form Processing Service
- **Technology**: Python + FastAPI on ECS Fargate
- **Database**: RDS PostgreSQL + Redis cache
- **Responsibilities**:
  - RCH/MCH form validation
  - Data transformation for HMIS integration
  - Bulk form processing

#### 3.1.3 Risk Assessment Service
- **Technology**: Python + scikit-learn on Lambda
- **Database**: RDS PostgreSQL
- **Responsibilities**:
  - HRP scoring algorithm
  - Clinical decision support rules
  - Alert generation and routing

#### 3.1.4 Voice Processing Service
- **Technology**: Python + Flask on ECS
- **External APIs**: Bhashini ASR, AWS Comprehend Medical
- **Responsibilities**:
  - Audio file processing
  - Speech-to-text conversion
  - Medical entity extraction

#### 3.1.5 Notification Service
- **Technology**: Node.js on Lambda
- **External APIs**: AWS SNS, SMS gateways
- **Responsibilities**:
  - SMS reminders for immunization
  - Emergency alert routing
  - Push notifications to mobile app

#### 3.1.6 Integration Service
- **Technology**: Java Spring Boot on ECS
- **External APIs**: HMIS, RCH Portal, ANMOL, DigiLocker
- **Responsibilities**:
  - Third-party API orchestration
  - Data format transformation
  - Rate limiting and retry logic

### 3.2 Database Design

#### 3.2.1 Primary Database (PostgreSQL)
```sql
-- Core Tables
CREATE TABLE asha_workers (
    id UUID PRIMARY KEY,
    employee_id VARCHAR(20) UNIQUE,
    name VARCHAR(100),
    phone VARCHAR(15),
    district VARCHAR(50),
    block VARCHAR(50),
    village VARCHAR(50),
    supervisor_id UUID REFERENCES anm_workers(id)
);

CREATE TABLE beneficiaries (
    id UUID PRIMARY KEY,
    asha_id UUID REFERENCES asha_workers(id),
    name VARCHAR(100),
    age INTEGER,
    phone VARCHAR(15),
    address TEXT,
    aadhaar_hash VARCHAR(64), -- Hashed for privacy
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE pregnancies (
    id UUID PRIMARY KEY,
    beneficiary_id UUID REFERENCES beneficiaries(id),
    lmp_date DATE,
    edd_date DATE,
    risk_score INTEGER DEFAULT 0,
    risk_factors JSONB,
    status VARCHAR(20) DEFAULT 'active'
);

CREATE TABLE forms_rch (
    id UUID PRIMARY KEY,
    asha_id UUID REFERENCES asha_workers(id),
    beneficiary_id UUID REFERENCES beneficiaries(id),
    form_data JSONB NOT NULL,
    submitted_at TIMESTAMP DEFAULT NOW(),
    synced_to_hmis BOOLEAN DEFAULT FALSE
);
```

#### 3.2.2 Caching Layer (Redis)
```
Key Patterns:
- user:session:{user_id} → JWT session data
- form:template:{form_type} → Form validation rules
- risk:factors:{pregnancy_id} → Cached risk calculations
- sync:queue:{asha_id} → Pending sync operations
```

## 4. AI/ML Components

### 4.1 Voice Recognition Pipeline
```python
# Bhashini ASR Integration
class VoiceProcessor:
    def __init__(self):
        self.bhashini_client = BhashiniClient(api_key=config.BHASHINI_KEY)
        self.medical_ner = MedicalNER()
    
    async def process_audio(self, audio_file, language='hi'):
        # Step 1: Speech to Text
        transcript = await self.bhashini_client.transcribe(
            audio_file, 
            source_language=language
        )
        
        # Step 2: Medical Entity Recognition
        entities = self.medical_ner.extract_entities(transcript)
        
        # Step 3: Form Field Mapping
        form_data = self.map_to_form_fields(entities)
        
        return {
            'transcript': transcript,
            'entities': entities,
            'form_data': form_data,
            'confidence': self.calculate_confidence(entities)
        }
```

### 4.2 Risk Scoring Algorithm
```python
class HRPRiskScorer:
    def __init__(self):
        self.risk_weights = {
            'age_risk': {'<18': 3, '>35': 2},
            'bp_systolic': {'>=140': 4},
            'bp_diastolic': {'>=90': 4},
            'hemoglobin': {'<7': 5, '<9': 2},
            'previous_csection': 3,
            'multiple_pregnancy': 2,
            'diabetes': 2,
            'hypertension': 3
        }
    
    def calculate_risk_score(self, pregnancy_data):
        total_score = 0
        risk_factors = []
        
        # Age-based risk
        age = pregnancy_data.get('maternal_age', 0)
        if age < 18:
            total_score += self.risk_weights['age_risk']['<18']
            risk_factors.append('maternal_age_low')
        elif age > 35:
            total_score += self.risk_weights['age_risk']['>35']
            risk_factors.append('maternal_age_high')
        
        # Blood pressure risk
        bp_sys = pregnancy_data.get('bp_systolic', 0)
        bp_dia = pregnancy_data.get('bp_diastolic', 0)
        if bp_sys >= 140 or bp_dia >= 90:
            total_score += 4
            risk_factors.append('hypertension')
        
        # Hemoglobin risk
        hb = pregnancy_data.get('hemoglobin', 12)
        if hb < 7:
            total_score += 5
            risk_factors.append('severe_anemia')
        elif hb < 9:
            total_score += 2
            risk_factors.append('moderate_anemia')
        
        return {
            'risk_score': total_score,
            'risk_level': self.get_risk_level(total_score),
            'risk_factors': risk_factors
        }
    
    def get_risk_level(self, score):
        if score >= 8: return 'HIGH'
        elif score >= 4: return 'MODERATE'
        else: return 'LOW'
```

## 5. Integration Architecture

### 5.1 HMIS Integration
```yaml
# API Gateway Configuration
hmis_integration:
  endpoint: https://hmis.mohfw.gov.in/api/v2
  authentication: oauth2
  rate_limit: 1000_requests_per_hour
  retry_policy:
    max_attempts: 3
    backoff: exponential
  data_mapping:
    rch_form: /rch/pregnancy/register
    mch_form: /mch/child/register
    immunization: /uip/immunization/record
```

### 5.2 Real-time Sync Architecture
```javascript
// Event-driven sync using AWS EventBridge
const syncEvents = {
  'form.submitted': {
    source: 'swasthyasakhi.forms',
    targets: ['hmis-sync', 'supervisor-dashboard', 'analytics']
  },
  'risk.detected': {
    source: 'swasthyasakhi.risk',
    targets: ['notification-service', 'emergency-alerts']
  },
  'offline.reconnected': {
    source: 'swasthyasakhi.sync',
    targets: ['bulk-sync-processor']
  }
};
```

## 6. Security Architecture

### 6.1 Data Protection
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client-side   │    │   Transport      │    │   Server-side   │
│   AES-256       │    │   TLS 1.3        │    │   AES-256       │
│   Encryption    │◄──►│   Certificate    │◄──►│   Database      │
│   SQLite        │    │   Pinning        │    │   Encryption    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### 6.2 Authentication Flow
```
ASHA Login → OTP via SMS → JWT Token → API Access → Session Refresh
     ↓            ↓           ↓           ↓            ↓
Phone Number → Verify OTP → Store Token → Validate → Extend Session
```

## 7. Monitoring & Observability

### 7.1 Application Monitoring
```yaml
cloudwatch_metrics:
  - voice_processing_latency
  - form_submission_rate
  - offline_sync_success_rate
  - risk_detection_accuracy
  - api_response_times

cloudwatch_alarms:
  - high_error_rate: >5%
  - slow_response_time: >2s
  - sync_failure_rate: >10%
  - storage_utilization: >80%
```

### 7.2 Health Checks
```javascript
// Comprehensive health check endpoint
app.get('/health', async (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    services: {
      database: await checkDatabase(),
      redis: await checkRedis(),
      bhashini: await checkBhashiniAPI(),
      hmis: await checkHMISConnectivity()
    }
  };
  
  const isHealthy = Object.values(health.services)
    .every(service => service.status === 'up');
  
  res.status(isHealthy ? 200 : 503).json(health);
});
```

## 8. Deployment Architecture

### 8.1 Infrastructure as Code (Terraform)
```hcl
# Auto Scaling Configuration
resource "aws_autoscaling_group" "swasthyasakhi_api" {
  name                = "swasthyasakhi-api-asg"
  vpc_zone_identifier = var.private_subnet_ids
  target_group_arns   = [aws_lb_target_group.api.arn]
  health_check_type   = "ELB"
  
  min_size         = 2
  max_size         = 50
  desired_capacity = 5
  
  tag {
    key                 = "Name"
    value               = "SwasthyaSakhi-API"
    propagate_at_launch = true
  }
}

# Database Configuration
resource "aws_rds_cluster" "main" {
  cluster_identifier      = "swasthyasakhi-db"
  engine                 = "aurora-postgresql"
  engine_version         = "13.7"
  database_name          = "swasthyasakhi"
  master_username        = var.db_username
  master_password        = var.db_password
  
  backup_retention_period = 7
  preferred_backup_window = "03:00-04:00"
  
  storage_encrypted = true
  kms_key_id       = aws_kms_key.rds.arn
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
}
```

### 8.2 CI/CD Pipeline
```yaml
# GitHub Actions Workflow
name: Deploy SwasthyaSakhi
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Tests
        run: |
          npm test
          python -m pytest tests/
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to AWS
        run: |
          terraform plan
          terraform apply -auto-approve
          aws ecs update-service --cluster swasthyasakhi --service api
```

## 9. Performance Optimization

### 9.1 Caching Strategy
```
L1 Cache: Mobile SQLite (7 days)
L2 Cache: Redis (1 hour TTL)
L3 Cache: CloudFront CDN (24 hours)
Database: Read replicas for analytics queries
```

### 9.2 API Rate Limiting
```javascript
const rateLimiter = {
  asha_users: '100 requests/minute',
  supervisor_dashboard: '1000 requests/minute',
  voice_processing: '10 requests/minute',
  bulk_sync: '1 request/second'
};
```

## 10. Disaster Recovery

### 10.1 Backup Strategy
- **Database**: Automated daily backups with 30-day retention
- **Files**: S3 cross-region replication
- **Configuration**: Infrastructure as Code in version control

### 10.2 Recovery Procedures
- **RTO**: 4 hours (Recovery Time Objective)
- **RPO**: 1 hour (Recovery Point Objective)
- **Failover**: Automated DNS failover to secondary region
