# EU AI Act Compliance Kit

Interactive compliance checklist and risk calculator for EU AI Act (August 2, 2025 deadline). Documentation templates included.

## ⚖️ EU AI Act Overview

The **EU AI Act** is the world's first comprehensive AI regulation, with enforcement beginning **August 2, 2025**.

**Penalties:**
- Up to **€35 million** or **7% of global annual turnover** (whichever is higher)

**Who it affects:**
- ✅ Companies using AI systems in the EU (even if based outside EU)
- ✅ SaaS platforms with AI features (ChatGPT/Claude integrations, recommendation engines, etc.)
- ✅ AI model providers (OpenAI, Anthropic, Cohere, etc.)

## 🎯 What This Kit Provides

1. **Interactive Compliance Checklist** - Step-by-step assessment
2. **Risk Calculator** - Classify your AI system's risk level
3. **Documentation Templates** - Required compliance docs
4. **Technical Controls** - Implementation guidelines

## 🚀 Quick Start

### 1. Assess Your AI System

Answer these questions:

```
Q1: Does your AI system make decisions about people?
    (e.g., hiring, credit scoring, insurance, healthcare)
    → YES = High Risk | NO = Continue

Q2: Does your AI system interact with users as a chatbot/assistant?
    → YES = Limited Risk (transparency required) | NO = Continue

Q3: Does your AI system process personal data?
    → YES = GDPR + AI Act | NO = AI Act only

Q4: Is your AI system used for critical infrastructure?
    (e.g., water, electricity, transport)
    → YES = High Risk | NO = Minimal Risk
```

**Risk Levels:**
- **Unacceptable Risk** (BANNED): Social scoring, real-time biometric ID in public
- **High Risk**: Hiring, credit scoring, law enforcement, healthcare
- **Limited Risk**: Chatbots, deepfakes
- **Minimal Risk**: Spam filters, video games

### 2. Check Compliance Requirements

#### High-Risk AI Systems

**Must have:**
- [ ] Risk management system
- [ ] Data governance (quality, bias testing)
- [ ] Technical documentation
- [ ] Record-keeping (logs of decisions)
- [ ] Transparency (inform users it's AI)
- [ ] Human oversight (human-in-the-loop)
- [ ] Accuracy, robustness, cybersecurity measures

#### Limited-Risk AI Systems (e.g., Chatbots)

**Must have:**
- [ ] Transparency notice ("You are interacting with AI")
- [ ] Deepfake labeling (if generating images/video)

#### Minimal-Risk AI Systems

**No special requirements** (but GDPR still applies if processing personal data)

### 3. Use Documentation Templates

See `/templates` folder:
- `risk-assessment-template.md` - Risk classification
- `technical-documentation-template.md` - System architecture, data sources
- `transparency-notice-template.md` - User-facing AI disclosures
- `incident-response-template.md` - AI failure handling

## 📋 Compliance Checklist

### Phase 1: Classification (Week 1)

- [ ] Identify all AI systems in your product
- [ ] Classify each system's risk level (use `/calculator/risk-calculator.html`)
- [ ] Document classification rationale

### Phase 2: Risk Management (Week 2-3)

- [ ] Conduct bias testing (test with diverse datasets)
- [ ] Implement logging (record all AI decisions with timestamps)
- [ ] Add human oversight (allow users to appeal AI decisions)
- [ ] Document risks and mitigation strategies

### Phase 3: Transparency (Week 4)

- [ ] Add "You are chatting with AI" notices to chatbots
- [ ] Update Privacy Policy with AI processing details
- [ ] Create user-facing AI explainability (how decisions are made)

### Phase 4: Technical Documentation (Week 5)

- [ ] Architecture diagrams (how AI system works)
- [ ] Data sources and training data (if custom model)
- [ ] Performance metrics (accuracy, false positive rate)
- [ ] Security measures (prompt injection prevention, access controls)

### Phase 5: Monitoring & Compliance (Ongoing)

- [ ] Set up monitoring dashboard (track AI accuracy, bias metrics)
- [ ] Create incident response plan (what to do if AI makes harmful decision)
- [ ] Schedule quarterly compliance reviews
- [ ] Stay updated on EU AI Act guidance (regulation evolves)

## 🧮 Risk Calculator

**Interactive Tool:** `/calculator/risk-calculator.html`

**Usage:**
```bash
# Open in browser
open calculator/risk-calculator.html
```

**How it works:**
1. Answer 10 questions about your AI system
2. Algorithm calculates risk score (0-100)
3. Provides risk level + specific compliance requirements

## 📄 Documentation Templates

### 1. Risk Assessment Template

**File:** `/templates/risk-assessment-template.md`

**Sections:**
- AI System Description
- Intended Purpose
- Risk Level Classification
- Identified Risks (bias, security, accuracy)
- Mitigation Measures
- Testing Results

### 2. Technical Documentation

**File:** `/templates/technical-documentation-template.md`

**Required for High-Risk Systems:**
- System architecture diagram
- Data sources (training data, APIs)
- Model details (if custom: architecture, training process)
- Performance metrics (accuracy, precision, recall)
- Security controls (access, encryption, prompt injection defense)
- Human oversight mechanisms

### 3. Transparency Notice

**File:** `/templates/transparency-notice-template.md`

**Example (Chatbot):**
```
⚙️ AI Notice

You are interacting with an AI assistant powered by OpenAI GPT-4.

This AI:
- Provides general information only
- May make mistakes or provide inaccurate information
- Does not replace professional advice
- Your messages are processed by OpenAI's API

You can request human support at any time: contact@yourcompany.com
```

### 4. Incident Response Template

**File:** `/templates/incident-response-template.md`

**Use when:**
- AI makes harmful/biased decision
- AI leaks sensitive data
- AI is exploited (prompt injection)

**Steps:**
1. Document incident (what happened, when, impact)
2. Contain issue (disable AI system if needed)
3. Notify affected users
4. Investigate root cause
5. Implement fix
6. Report to authorities (if required)

## 🛡️ Technical Controls (Implementation)

### 1. Prompt Injection Prevention

```typescript
// Use our prompt-injection-defense library
import { promptInjectionDefense } from 'prompt-injection-defense';

app.post('/api/chat', promptInjectionDefense(), async (req, res) => {
  // Input is now sanitized
  const response = await openai.chat.completions.create({...});
  res.json(response);
});
```

**See:** https://github.com/Serathill/prompt-injection-defense

### 2. Logging & Audit Trail

```typescript
// Log all AI decisions to Supabase
await supabase.from('ai_decisions').insert({
  user_id: userId,
  prompt: sanitizedInput,
  response: aiResponse,
  model: 'gpt-4',
  timestamp: new Date().toISOString(),
  risk_score: detection.riskScore
});
```

### 3. Human-in-the-Loop

```typescript
// Allow users to appeal AI decisions
if (aiDecision === 'rejected') {
  return {
    decision: 'rejected',
    reason: aiReasoning,
    appeal_url: '/appeal-decision',
    human_review_available: true
  };
}
```

### 4. Transparency Notice (Frontend)

```tsx
// Add to chatbot UI
<div className="ai-notice">
  <AlertCircle className="icon" />
  <p>You are chatting with an AI assistant.
     <a href="/ai-transparency">Learn more</a>
  </p>
</div>
```

## 📅 Compliance Timeline

### Now - July 2025 (Preparation)

- [ ] Complete risk assessment
- [ ] Implement technical controls
- [ ] Create compliance documentation
- [ ] Train staff on AI Act requirements

### August 2, 2025 (Enforcement Begins)

- [ ] All high-risk systems must be compliant
- [ ] Transparency notices must be live
- [ ] Documentation must be ready for audits

### Ongoing (Post-Compliance)

- [ ] Quarterly compliance reviews
- [ ] Update documentation as systems change
- [ ] Monitor for new EU AI Act guidance

## 🔗 Resources

**Official EU AI Act:**
- [Full Text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206)
- [EU AI Office](https://digital-strategy.ec.europa.eu/en/policies/ai-act)

**DeviDevs Resources:**
- [EU AI Act Guide for SaaS Companies](https://devidevs.com/blog/compliance/eu-ai-act) (Blog)
- [OWASP AI Security Top 10](https://devidevs.com/blog/ai-security/owasp-ai-top-10) (Blog)
- [Compliance Assessment Service](https://devidevs.com/services/ai-security) (Paid)

## ❓ FAQs

**Q: I use OpenAI's API. Do I need to comply?**
A: YES. Even if you use third-party AI (OpenAI, Claude), you are still the "deployer" under EU AI Act and must ensure compliance.

**Q: My AI is low-risk. Do I need documentation?**
A: Minimal-risk systems have no special AI Act requirements, but GDPR still applies if you process personal data.

**Q: Can I self-certify compliance?**
A: For high-risk systems, you need third-party conformity assessment. For limited/minimal-risk, self-assessment is OK.

**Q: What if I'm not EU-based?**
A: If you serve EU customers or use AI that affects EU residents, the EU AI Act applies to you.

**Q: Is this kit legal advice?**
A: NO. This is educational guidance. Consult a lawyer for legal advice on EU AI Act compliance.

## 🤝 Contributing

Found an error or have a compliance template to add? PRs welcome!

## 📄 License

MIT License - Templates and code are free to use.

## 🏢 About DeviDevs

We help European SaaS companies secure their AI integrations and achieve EU AI Act compliance.

**Services:**
- EU AI Act compliance assessments
- AI Security audits
- Documentation support
- Staff training on AI regulations

**Contact:** [devidevs.com](https://devidevs.com) | compliance@devidevs.com

---

⭐ **Star this repo** if it helps your compliance journey!

⚖️ **Compliance deadline: August 2, 2025** - Start preparing now.
