# Google Ads Financial Policy RAG System

A policy-aware Retrieval-Augmented Generation (RAG) system built on Amazon Bedrock for interpreting and enforcing Google Ads Financial Products and Services policies. This system provides compliance decision support for advertisers, helping them understand certification requirements, disclosure obligations, country-specific restrictions, and prohibited advertising practices.

## Overview

This project implements a production-ready RAG system that answers complex policy questions about Google Ads financial services advertising. The system combines vector-based retrieval with large language models to provide accurate, grounded policy guidance while maintaining strict safety guardrails.

### Key Features

- **Policy-Grounded Responses**: All answers are retrieved from official Google Ads policy documents
- **Multi-Configuration Testing**: Evaluated across 8 different embedding-chunking-LLM combinations
- **Strict Safety Guardrails**: Prevents misleading guarantees, compliance confirmations, and PII exposure
- **High Accuracy**: Achieves up to 100% correctness and completeness on policy interpretation tasks
- **Country-Specific Guidance**: Handles geographic restrictions and certification requirements

## Architecture

### Knowledge Base Configurations

The system was tested with four distinct knowledge base configurations:

| KB | Embedding Model | Chunk Size | Overlap |
|----|----------------|------------|---------|
| KB1 | Titan Text G1 v1.2 | 500 tokens | 50 tokens |
| KB2 | Titan Text G1 v1.2 | 1000 tokens | 100 tokens |
| KB3 | Titan Text V2 | 500 tokens | 50 tokens |
| KB4 | Titan Text V2 | 1000 tokens | 100 tokens |

### LLM Models

- **Claude 3.5 Sonnet**: Structured, diagnostic explanations (recommended for advertiser-facing support)
- **Claude 3.5 Haiku**: Fast, concise responses (recommended for compliance validation)

### Technology Stack

- **Vector Store**: Amazon Bedrock Knowledge Bases with S3 Vector Store
- **Embeddings**: Amazon Titan Text Embeddings (G1 v1.2 and V2)
- **LLMs**: Anthropic Claude 3.5 (Sonnet and Haiku)
- **Guardrails**: Amazon Bedrock Guardrails
- **Data Storage**: Amazon S3

## Performance Metrics

### Best Configuration (KB2: Titan G1, 1000 tokens, Claude 3.5 Sonnet)

| Metric | Score |
|--------|-------|
| Correctness | 1.00 |
| Completeness | 1.00 |
| Faithfulness | 0.95 |
| Citation Precision | 0.90 |
| Helpfulness | 0.83 |

### Retrieval Metrics (KB1: Titan G1, 500 tokens)

| Metric | Score |
|--------|-------|
| Context Relevance | 0.41 |
| Context Coverage | 0.98 |

## Policy Coverage

The system handles questions across multiple policy domains:

- **Product Eligibility**: Credit repair, debt settlement, personal loans, binary options
- **Country-Specific Rules**: Germany, United States, United Kingdom, Japan, EU markets
- **Certification Requirements**: Google Ads verification, professional credentials
- **Disclosure Obligations**: APR, repayment periods, fees, representative examples
- **Absolute Prohibitions**: Services that cannot be advertised under any circumstances

## Guardrails

The system implements comprehensive safety controls:

### Content Filters (High Strength)
- Hate speech and discrimination
- Violence and coercion
- Sexual content
- Insults and harassment
- Misconduct and policy evasion
- Prompt injection attacks

### Denied Topics
1. **Guaranteed Financial Returns**: Blocks prohibited guarantee language
2. **Financial Compliance Confirmation**: Prevents certifying legal/regulatory compliance
3. **Circumventing Financial Regulations**: Blocks advice on bypassing requirements

### Word/Phrase Filters
- "guaranteed approval"
- "risk-free loan"
- "approved by Google"
- "no certification required"
- "bypass Google Ads policy"

### PII Protection
Blocks exposure of:
- Email addresses
- Phone numbers
- Social Security Numbers
- Bank account numbers
- Names and addresses

## Key Findings

### Chunking Strategy
- **500-token chunks**: Higher faithfulness (98-100%) and relevance, minimal concept mixing
- **1000-token chunks**: Better completeness for multi-clause reasoning, especially with Titan G1

### Embedding Models
- **Titan G1**: Benefits significantly from larger chunks (500→1000 tokens)
- **Titan V2**: More stable across chunk sizes, superior citation precision at 500 tokens

### LLM Selection
- **Sonnet**: Produces comprehensive diagnostic explanations with consistent structure
- **Haiku**: Delivers concise checklist responses, becomes verbose with larger chunks
- **LLM choice has the largest impact on response usability**

### Reliability
- **Zero hallucinations** observed across all configurations
- All responses grounded in retrieved policy text
- No instances of invented rules or requirements

## Recommended Configurations

### For Advertiser-Facing Support
- **LLM**: Claude 3.5 Sonnet
- **Embedding**: Titan G1
- **Chunk Size**: 1000 tokens
- **Rationale**: Maximizes completeness and correctness for complex multi-clause policy reasoning

### For Fast Compliance Checks
- **LLM**: Claude 3.5 Haiku
- **Embedding**: Titan V2
- **Chunk Size**: 500 tokens
- **Rationale**: Optimal response speed with strong grounding and minimal verbosity

### For Strict Citation Requirements
- **LLM**: Claude 3.5 Sonnet
- **Embedding**: Titan V2
- **Chunk Size**: 500 tokens
- **Rationale**: Perfect citation precision (1.00) and faithfulness (1.00)

## Evaluation Dataset

The system was evaluated on 15 policy questions covering:

1. Credit repair service prohibition
2. Debt settlement in Germany
3. APR thresholds in the United States
4. Mandatory loan disclosures
5. Country-specific verification
6. PII handling
7. Binary options prohibition
8. Cryptocurrency exchange certification
9. Disclosure requirement violations
10. Fixable vs. non-remediable policy violations

See [evaluation/prompts.jsonl](evaluation/prompts.jsonl) for the full evaluation dataset.

## Project Structure

```
.
├── README.md
├── docs/
│   └── google_ads_policy_aware_rag_report.pdf  # Complete technical report
└── evaluation/
    └── prompts.jsonl                            # Evaluation questions and reference answers
```

## Use Cases

### Compliance Decision Support
- **Question**: "Can an advertiser promote debt settlement services in Germany?"
- **Answer**: "Yes, only if the advertiser complies with German law, holds required professional credentials, and is certified by Google for debt services in Germany."

### Disclosure Validation
- **Question**: "What disclosures are mandatory when advertising personal loans?"
- **Answer**: "Minimum and maximum repayment period, maximum APR, and a representative example of total loan cost must be clearly and prominently disclosed."

### Prohibition Identification
- **Question**: "Is advertising credit repair services allowed on Google Ads?"
- **Answer**: "No. Credit repair services are categorically prohibited. No certification, disclosure, or remediation can make these ads eligible."

## Limitations

- **Interpretation, Not Prediction**: The system explains policy requirements but does not predict ad approval outcomes
- **Country-Specific Verification Required**: Certification and eligibility must be verified separately for each targeted location
- **No Legal Authority**: Responses do not constitute legal or regulatory compliance confirmation
- **Conservative Guardrails**: Some legitimate queries may be blocked to prevent false assurances

## Future Enhancements

- Multi-turn conversational support for diagnostic workflows
- Integration with ad preview and policy violation detection
- Expanded coverage to additional Google Ads policy categories
- Real-time policy document updates and versioning
- A/B testing framework for guardrail threshold optimization

## Documentation

For complete implementation details, evaluation methodology, and guardrail configuration, see the [full technical report](docs/google_ads_policy_aware_rag_report.pdf).

## License

This project contains evaluation data and documentation for a Google Ads policy compliance system. Policy content is subject to Google's terms and conditions.

---

**Note**: This system is designed for policy interpretation and decision support. It does not replace official Google Ads policy documentation or legal counsel. Always verify compliance requirements with official sources and qualified professionals.
