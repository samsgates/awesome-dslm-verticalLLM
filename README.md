# Awesome DSLM - Vertical LLM

![Awesome DSLM - Vertical LLM: the open knowledge index for domain-specific models, research and engineering](assets/banner.svg)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A community-driven index of domain-specific language models, vertical LLMs, specialist AI models, datasets, evaluation benchmarks and engineering techniques for building reliable industry intelligence.

**168 catalog entries across 36 categories** | Initial edition: December 2026 | [Contribute](#contributing)

The next wave of AI is not only about larger general-purpose language models. It is also about smaller, more specialized systems that understand a domain's vocabulary, procedures, constraints, evidence and tools. This repository brings the relevant open-weight and research ecosystem together in one place.

**Scope:** The term DSLM means *domain-specific language model* here, not necessarily a small model. We include small and large domain-specialized generative models, adapters, research projects and clearly marked supporting specialist models. A vertical LLM may target an industry (insurance, healthcare, telecom) or a horizontal expertise (SQL, coding, math). This is a living discovery index, not an exhaustive census or a performance ranking.

## Contents

- [What is a DSLM?](#what-is-a-dslm)
- [How to read the catalog](#how-to-read-the-catalog)
- [Model catalog](#model-catalog)
  - [Healthcare and clinical medicine](#healthcare-and-clinical-medicine)
  - [Finance and investment](#finance-and-investment)
  - [Banking and lending](#banking-and-lending)
  - [Legal and regulatory](#legal-and-regulatory)
  - [Insurance and reinsurance](#insurance-and-reinsurance)
  - [Cybersecurity](#cybersecurity)
  - [Telecommunications](#telecommunications)
  - [Agriculture and food science](#agriculture-and-food-science)
  - [Education and tutoring](#education-and-tutoring)
  - [Manufacturing and maintenance](#manufacturing-and-maintenance)
  - [Energy oil and gas](#energy-oil-and-gas)
  - [Climate and sustainability](#climate-and-sustainability)
  - [Geoscience and remote sensing](#geoscience-and-remote-sensing)
  - [Construction and civil engineering](#construction-and-civil-engineering)
  - [Supply chain logistics and procurement](#supply-chain-logistics-and-procurement)
  - [Retail and ecommerce](#retail-and-ecommerce)
  - [Travel and hospitality](#travel-and-hospitality)
  - [Media entertainment and events](#media-entertainment-and-events)
  - [Automotive](#automotive)
  - [Real estate and property services](#real-estate-and-property-services)
  - [Customer support marketing and services](#customer-support-marketing-and-services)
  - [Human resources and recruitment](#human-resources-and-recruitment)
  - [Psychology and mental health](#psychology-and-mental-health)
  - [Chemistry pharmaceuticals and molecular science](#chemistry-pharmaceuticals-and-molecular-science)
  - [Biology genomics and proteins](#biology-genomics-and-proteins)
  - [Materials science and mechanics](#materials-science-and-mechanics)
  - [Scientific research and physics](#scientific-research-and-physics)
  - [Astronomy and space](#astronomy-and-space)
  - [Oceanography and marine science](#oceanography-and-marine-science)
  - [Software engineering and programming](#software-engineering-and-programming)
  - [Database engineering and text to SQL](#database-engineering-and-text-to-sql)
  - [Mathematics and quantitative reasoning](#mathematics-and-quantitative-reasoning)
  - [Semiconductor design and electronics](#semiconductor-design-and-electronics)
  - [Patents and intellectual property](#patents-and-intellectual-property)
  - [Indian specialized and multilingual intelligence](#indian-specialized-and-multilingual-intelligence)
  - [Supporting specialist models](#supporting-specialist-models)
- [Multi-domain model ecosystems](#multi-domain-model-ecosystems)
- [How to build a DSLM](#how-to-build-a-dslm)
- [Context limits and domain intelligence systems](#context-limits-and-domain-intelligence-systems)
- [Open-source engineering toolkit](#open-source-engineering-toolkit)
- [Datasets and evaluation benchmarks](#datasets-and-evaluation-benchmarks)
- [Deployment economics and hardware](#deployment-economics-and-hardware)
- [Opportunities and research directions](#opportunities-and-research-directions)
- [Commercial readiness checklist](#commercial-readiness-checklist)
- [Further reading](#further-reading)
- [Contributing](#contributing)

## What is a DSLM?

A DSLM is a language model adapted to the language, knowledge, tasks and constraints of a specific subject. Adaptation can occur in model parameters through domain-specific training, in a retrieval/runtime layer, or both. A retrieval-augmented general-purpose model is a domain-focused *system*, not automatically a domain-trained model.

| Dimension | General-purpose LLM | Domain-specific model / system |
| --- | --- | --- |
| Coverage | Broad across subjects | Focused industry or task scope |
| Adaptation | General pretraining and alignment | Domain corpora, instructions, reasoning and tools |
| Knowledge | Broad learned knowledge | Domain expertise plus governed, current sources |
| Economics | Depends on model and deployment | Small models can reduce costs on suitable tasks |
| Reliability | Varies by task | Can improve in-domain accuracy; must be measured |
| Deployment | Cloud or local | Cloud, private cloud, edge or on-premises |
| Evaluation | General benchmark suites | Domain-specific, task-level, evidence-based testing |

A DSLM can be the right choice when the task distribution is narrow, high-quality domain data exists, repeated inference costs matter, and output quality can be evaluated. It is not intrinsically more accurate than a frontier model, and it may lose capabilities outside its specialization. A larger model with equivalent retrieval and tools is an important comparison baseline.

## How to read the catalog

| Type | Interpretation |
| --- | --- |
| Generative | Model-card or checkpoint link for a text-generation specialist |
| Family / family member | Publisher collection, representative checkpoint or official family catalog; inspect variants individually |
| Multimodal | Model designed for text plus other modalities |
| Encoder | Classification, embedding, retrieval or extraction model, not a conversational DSLM |
| Sequence model | Biological or other non-natural-language foundation model |
| Adapter | Requires a compatible base model or adapter loading |
| Project | Repository, official project or research index; not a guarantee of downloadable model weights |
| Candidate | Community/research discovery lead whose exact artifact, size, license or quality still needs verification |

Sizes are nominal parameter counts or reported model families. For MoE architectures, total and active parameters are different. Links may point to a representative variant rather than all family members. Model descriptions summarize intended research scope, not independently verified capability.

**Licensing:** This is an index of open-weight, open-source and related research resources. Not every listed item meets the Open Source AI Definition, and not every model permits commercial use. Check each current model card, base-model license, redistribution rules, acceptable-use terms and dataset permissions. Gated models may require acceptance. Candidate and project links are deliberately labeled; some links or releases may move. No model has been independently benchmarked as part of this initial catalog.

## Model catalog

Entries are grouped by domain. Each row links to an upstream model card, model collection or project; use that source to inspect downloads, revision history, license and training details.

### Healthcare and clinical medicine

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| MedGemma 1.5 | 4B | Multimodal | [Hugging Face](https://huggingface.co/google/medgemma-1.5-4b-it) | Google medical image and text understanding; useful for research on clinical document and imaging workflows. |
| MedGemma | 27B | Generative | [Hugging Face](https://huggingface.co/google/medgemma-27b-it) | Medical text reasoning and question answering; a larger comparison model. |
| Meditron | 7B, 70B | Family | [Hugging Face](https://huggingface.co/epfl-llm) | Medical knowledge and guideline-oriented language modeling from EPFL and collaborators. |
| MeditronFO | Multiple | Project | [Official site](https://meditron.light-laboratory.org/meditronfo/) | Transparent medical model development and training-data provenance research. |
| BioMistral | 7B | Generative | [Hugging Face](https://huggingface.co/BioMistral/BioMistral-7B) | Mistral adapted to biomedical publications and medical question answering. |
| OpenBioLLM | 8B, 70B | Family | [Hugging Face](https://huggingface.co/aaditya/Llama3-OpenBioLLM-8B) | Llama-based biomedical and clinical reasoning model. |
| Med42 | 8B, 70B | Family | [Hugging Face](https://huggingface.co/m42-health/Llama3-Med42-8B) | Clinical question answering and medical instruction following. |
| Clinical Camel | 70B | Generative | [Hugging Face](https://huggingface.co/wanglab/ClinicalCamel-70B) | Clinical reasoning research using medical instruction tuning. |
| HuatuoGPT-o1 | 7B, 8B, 70B | Family | [Hugging Face](https://huggingface.co/FreedomIntelligence/HuatuoGPT-o1-8B) | Medical reasoning with specialized post-training. |
| HuatuoGPT-II | 7B–34B | Project | [GitHub](https://github.com/FreedomIntelligence/HuatuoGPT-II) | Chinese medical knowledge and dialogue research. |
| PMC-LLaMA | 7B, 13B | Project | [GitHub](https://github.com/chaoyi-wu/PMC-LLaMA) | Medical language models adapted to scientific papers and clinical tasks. |
| MedAlpaca | 7B, 13B | Project | [GitHub](https://github.com/kbressem/medAlpaca) | Medical instruction-tuning models and data for research. |
| BioGPT | 347M, 1.5B | Project | [GitHub](https://github.com/microsoft/BioGPT) | Biomedical text generation and mining of biomedical relations. |
| BioMedLM | 2.7B | Generative | [Hugging Face](https://huggingface.co/stanford-crfm/BioMedLM) | Biomedical language model trained on literature. |
| BioMedGPT-LM | 7B | Generative | [Hugging Face](https://huggingface.co/PharMolix/BioMedGPT-LM-7B) | Biomedical language reasoning and life-science text tasks. |
| GatorTron | Up to 8.9B | Encoder | [Hugging Face](https://huggingface.co/UFNLP/gatortron-base) | Clinical text representation for extraction and classification, not a chat model. |
| AdaptLLM BioMed LLaVA | 8B | Multimodal | [Hugging Face](https://huggingface.co/AdaptLLM/biomed-LLaVA-NeXT-Llama3-8B) | Biomedical visual question answering. |
| AdaptLLM BioMed Qwen2-VL | 2B | Multimodal | [Hugging Face](https://huggingface.co/AdaptLLM/biomed-Qwen2-VL-2B-Instruct) | Compact medical image-text instruction model. |
| Flywheel Healthcare Frontdesk | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/healthcare-frontdesk) | Healthcare administration and front-desk workflows, rather than clinical diagnosis. |

### Finance and investment

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| FinGPT | Multiple | Project / adapters | [GitHub](https://github.com/AI4Finance-Foundation/FinGPT) | Financial language-model framework covering sentiment, news and market tasks. |
| Fin-R1 | 7B | Generative | [Hugging Face](https://huggingface.co/SUFE-AIFLM-Lab/Fin-R1) | Financial calculations, compliance and risk-oriented reasoning. |
| DianJin-R1 | 7B, 32B | Project | [GitHub](https://github.com/aliyun/qwen-dianjin) | Finance-oriented reasoning research in the Qwen ecosystem. |
| Qwen Open Finance R | 8B | Candidate | [Hugging Face](https://huggingface.co/OVHaiLLM/Qwen-Open-Finance-R-8B) | Multilingual financial reasoning candidate. |
| Llama Open Finance | 8B | Candidate | [Hugging Face](https://huggingface.co/OVHaiLLM/Llama-Open-Finance-8B) | Financial and economic language tasks. |
| Fino1 | 8B class | Family | [Hugging Face](https://huggingface.co/TheFinAI) | Financial reasoning research from the TheFinAI ecosystem; consult individual model cards. |
| Palmyra-Fin | 70B | Generative | [Hugging Face](https://huggingface.co/Writer/Palmyra-Fin-70B-32K) | Financial analysis and question answering; inspect access and license restrictions. |
| FinanceParam | 2.9B class | Generative | [Hugging Face](https://huggingface.co/bharatgenai/FinanceParam) | BharatGen specialist for finance in the Indian context. |

### Banking and lending

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Bitext Mistral Banking V2 | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Banking-v2) | Retail banking customer assistance and service intents. |
| Bitext OpenELM Banking | 450M | Generative | [Hugging Face](https://huggingface.co/bitext/OpenELM-450M_Banking) | Small banking customer-support model for lightweight deployment experiments. |
| Bitext Jamba Banking Customer Support | 52B total | Generative | [Hugging Face](https://huggingface.co/bitext/Bitext-Jamba-1.5-Mini-Banking-Customer-Support) | Banking support based on the Jamba architecture; inspect active versus total parameters. |
| Bitext Mistral Mortgage Loans | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Mortgage-Loans) | Mortgage and lending customer-service procedures. |
| Bitext Mistral Wealth Management | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Wealth_Management) | Wealth-management service conversations, not autonomous investment advice. |

### Legal and regulatory

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| SaulLM Instruct | 7B | Generative | [Hugging Face](https://huggingface.co/Equall/Saul-7B-Instruct-v1) | English legal text understanding and instruction following; model card lists MIT. |
| SaulLM Large | 54B, 141B | Family | [Hugging Face](https://huggingface.co/Equall) | Larger legal language models for research and comparison. |
| Lawma | 8B, 70B | Project | [GitHub](https://github.com/socialfoundations/lawma) | US legal classification tasks and evaluation research. |
| DISC-LawLLM | 13B | Project | [GitHub](https://github.com/FudanDISC/DISC-LawLLM) | Chinese legal assistance and legal question answering. |
| ChatLaw | Multiple | Project | [GitHub](https://github.com/PKU-YuanGroup/ChatLaw) | Chinese legal language-model research. |
| LegalBERT | 110M class | Encoder | [Hugging Face](https://huggingface.co/nlpaueb/legal-bert-base-uncased) | Legal document classification and representation. |
| InLegalBERT | 110M class | Encoder | [Hugging Face](https://huggingface.co/law-ai/InLegalBERT) | Indian legal document representation and downstream NLP tasks. |
| LegalParam | 2.9B class | Generative | [Hugging Face](https://huggingface.co/bharatgenai/LegalParam) | Indian legal knowledge specialization. |
| Flywheel Legal Intake | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/legal-intake) | Legal intake and client service workflows. |

### Insurance and reinsurance

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| InsureLLM | 4B reported | Candidate | [Hugging Face](https://huggingface.co/piyushptiwari/InsureLLM-4B) | Community insurance knowledge model targeting claims and underwriting. |
| Open Insurance LLM | 8B reported | Candidate | [Hugging Face](https://huggingface.co/Raj-Maharajwala/Open-Insurance-LLM-Llama3-8B) | Community insurance QA and assistant model. |
| Bitext Mistral Insurance | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Insurance) | Insurance customer assistance and procedure-oriented conversations. |
| Reinsure | 8B reported | Project | [Official site](https://www.reinsured.ai/reinsure-8b) | Reinsurance specialist project; confirm weight availability and license before use. |

### Cybersecurity

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Foundation-Sec | 8B | Generative | [Hugging Face](https://huggingface.co/fdtn-ai/Foundation-Sec-8B) | Cisco Foundation AI model for security-domain language tasks. |
| Foundation-Sec Instruct | 8B | Generative | [Hugging Face](https://huggingface.co/fdtn-ai/Foundation-Sec-8B-Instruct) | Instruction-tuned defensive security assistant. |
| Foundation-Sec Reasoning | 8B | Generative | [Hugging Face](https://huggingface.co/fdtn-ai/Foundation-Sec-8B-Reasoning) | Cybersecurity reasoning and investigation research; custom license. |
| Antares | Varies | Family | [Hugging Face](https://huggingface.co/fdtn-ai) | Cisco vulnerability-analysis model ecosystem; verify specific release scope. |

### Telecommunications

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| OTel-LLM instruction family | 270M–27B | Family | [Official site](https://www.open-telco.ai/models/) | GSMA Open Telco catalog of domain-tuned instruction models across multiple base architectures. |
| OTel-LLM 7B IT | 7B | Family member | [Official site](https://www.open-telco.ai/models/) | OLMo-based telecom instruction-following candidate. |
| OTel-LLM 8.2B IT | 8.2B | Family member | [Official site](https://www.open-telco.ai/models/) | Qwen-based telecom assistant model. |
| OTel-LLM 20B Reasoning | 20B reported | Family member | [Official site](https://www.open-telco.ai/models/) | Telecom reasoning candidate; consult catalog for current checkpoint. |
| OTel-LLM Classification | 8.3B reported | Family member | [Official site](https://www.open-telco.ai/models/) | Specialized telecom classification and incident analysis. |
| AdaptKey Nemotron | 30B total | Adapter | [Official site](https://www.open-telco.ai/models/) | Telecom adaptation for network standards, protocols and operational tasks. |
| Bitext Mistral Telco | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Telco) | Telecommunications customer service and service-related requests. |
| OTel Embeddings | 0.6B, 8B | Encoder | [Official site](https://www.open-telco.ai/models/) | Telecom-specific semantic retrieval components. |

### Agriculture and food science

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Dhenu 2 India | 1B | Generative | [Hugging Face](https://huggingface.co/KissanAI/Dhenu2-In-Llama3.2-1B-Instruct) | Compact agriculture assistant for Indian farming contexts. |
| Dhenu 2 India 8B | 8B | Generative | [Hugging Face](https://huggingface.co/KissanAI/Dhenu2-In-Llama3.1-8B-Instruct) | Agricultural domain instruction following and advisory research. |
| ThinkingDhenu and Dhenu Vision | Varies | Family | [Hugging Face](https://huggingface.co/KissanAI) | Explore agriculture reasoning and crop-image model releases. |
| AgriParam | 2.9B class | Generative | [Hugging Face](https://huggingface.co/bharatgenai/AgriParam) | Indian agriculture and farming knowledge from BharatGen. |
| AdaptLLM Food Qwen2-VL | 2B | Multimodal | [Hugging Face](https://huggingface.co/AdaptLLM/food-Qwen2-VL-2B-Instruct) | Food-focused visual question answering and understanding. |
| AdaptLLM Food Llama Vision | 11B | Multimodal | [Hugging Face](https://huggingface.co/AdaptLLM/food-Llama-3.2-11B-Vision-Instruct) | Visual food-domain instruction following. |

### Education and tutoring

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| TutorRL | 7B | Generative | [Hugging Face](https://huggingface.co/eth-nlped/TutorRL-7B) | Pedagogical dialogue and Socratic tutoring research. |
| TutorRL Think | 7B | Generative | [Hugging Face](https://huggingface.co/eth-nlped/TutorRL-7B-think) | Tutoring with reasoning-oriented post-training. |
| IBL Neural Edu Tutor | 7B | Candidate | [Hugging Face](https://huggingface.co/iblai/ibl-neural-edu-tutor-7B) | Education-oriented conversational tutor. |

### Manufacturing and maintenance

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Manufacturing CPT | 8B reported | Candidate | [Hugging Face](https://huggingface.co/muruganmath/Llama-3.1-8B-Instruct-Manufacturing-CPT) | Community manufacturing domain-adaptation model. |
| IndustryForge | 27B reported | Candidate | [Hugging Face](https://huggingface.co/Nianchen/IndustryForge-27B) | Industrial and CAD-oriented technical understanding. |
| Industrial Maintenance Copilot | 1.5B reported | Candidate | [Hugging Face](https://huggingface.co/AILHERME/industrial-maintenance-copilot) | Small maintenance and shop-floor assistance candidate. |

### Energy oil and gas

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Naija-Petro | 8B reported | Candidate | [Hugging Face](https://huggingface.co/Shinzmann/naija-petro-8b) | Petroleum-engineering domain knowledge. |
| Naija-Petro Large | 32B reported | Candidate | [Hugging Face](https://huggingface.co/Shinzmann/naija-petro) | Larger petroleum and reservoir-engineering model candidate. |
| EnergyGPT | Varies | Project | [GitHub](https://github.com/fitila/energygpt-release) | Energy-domain language-model adaptation research. |
| PowerFM | Varies | Project | [GitHub](https://github.com/Power-Agent/PowerFM) | Power-grid foundation-model research, not necessarily a chat LLM. |

### Climate and sustainability

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| ClimateGPT | 7B, 13B, 70B | Family | [Hugging Face](https://huggingface.co/eci-io) | Climate science and climate-related question answering. |
| ClimateGPT-3 | 8B | Generative | [Hugging Face](https://huggingface.co/Erasmus-AI/climategpt-3-8b) | Climate and planetary-boundary knowledge. |
| ClimateBERT | 82M class | Encoder | [Hugging Face](https://huggingface.co/climatebert) | Climate text classification, disclosures and sustainability NLP. |

### Geoscience and remote sensing

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| GeoGalactica | 30B reported | Candidate | [Hugging Face](https://huggingface.co/geobrain-ai/geogalactica) | Geological and earth-science language modeling. |
| GeoGPT | 70B, 72B | Project | [GitHub](https://github.com/GeoGPT-Research-Project/GeoGPT) | Geoscience research checkpoints and training scripts; project states noncommercial research/education intent. |
| GeoGPT-R1 Preview | 72B | Generative | [Hugging Face](https://huggingface.co/GeoGPT-Research-Project/GeoGPT-R1-Preview) | Geoscience reasoning based on Qwen2.5; inspect custom terms. |
| K2 | 7B | Project | [GitHub](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models) | Geoscience foundation-language-model research, linked through a scientific catalog. |
| GeoChat | 7B | Multimodal project | [GitHub](https://github.com/mbzuai-oryx/GeoChat) | Remote-sensing image interpretation with conversational interfaces. |
| AdaptLLM Remote Sensing Qwen2-VL | 2B | Multimodal | [Hugging Face](https://huggingface.co/AdaptLLM/remote-sensing-Qwen2-VL-2B-Instruct) | Compact remote-sensing visual question answering. |
| AdaptLLM Remote Sensing Llama Vision | 11B | Multimodal | [Hugging Face](https://huggingface.co/AdaptLLM/remote-sensing-Llama-3.2-11B-Vision-Instruct) | Domain-adapted aerial and satellite image understanding. |

### Construction and civil engineering

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| ConstructionAI | 8B class reported | Candidate | [Hugging Face](https://huggingface.co/Aphrodine/constructionai) | Construction estimation and operational workflows candidate. |
| BuildEng V8 | 3B reported | Candidate | [Hugging Face](https://huggingface.co/Irfanuruchi/qwen2.5-3b-buildeng) | Civil and structural engineering assistance research. |
| Spyra | 20B reported | Candidate | [Hugging Face](https://huggingface.co/Kwoya/Spyra-20B-v.1.1) | Architecture-oriented language-model experiment. |
| Flywheel Construction | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/construction) | Construction and contractor business operations. |

### Supply chain logistics and procurement

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Supply Chain Manager SLM | ~1B reported | Candidate | [Hugging Face](https://huggingface.co/sathishphdai/supply-chain-manager-slm-1m) | Community model for procurement, inventory and supplier management. |
| GSCF GPT-OSS | 20B reported | Candidate | [Hugging Face](https://huggingface.co/Supply-Chain-AI-Research/gscf-gpt-oss-finetune) | Supply-chain consulting and process-knowledge candidate. |

### Retail and ecommerce

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Bitext Mistral Retail | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Retail) | Retail support, product and order-related customer requests. |
| Bitext OpenELM Retail | 450M | Generative | [Hugging Face](https://huggingface.co/bitext/OpenELM-450M_Retail) | Lightweight retail service language model. |
| RetailOps Instruct | 9B reported | Candidate | [Hugging Face](https://huggingface.co/kyLELEng/retailops-instruct-qwen3.5-9b) | E-commerce catalog and listing operations candidate. |
| Retail SLM | 33.9M reported | Candidate | [Hugging Face](https://huggingface.co/sathishphdai/retail-slm-1m) | Experimental compact model for retail-related text. |

### Travel and hospitality

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Bitext Mistral Travel | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Travel) | Travel assistance and booking-related service conversations. |
| Bitext Mistral Hospitality | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Hospitality) | Hotel and hospitality customer-service tasks. |
| Bitext Mistral Restaurants | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Restaurants) | Restaurant customer requests and service procedures. |
| Flywheel Restaurant | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/restaurant) | Restaurant business and front-of-house workflow assistance. |

### Media entertainment and events

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Bitext Mistral Media | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Media) | Media-streaming customer-service conversations. |
| Bitext Mistral Events Ticketing | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Events-Ticketing) | Event and ticket-related customer support. |

### Automotive

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Flywheel Automotive | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/automotive) | Automotive business and service-oriented operational assistance. |

### Real estate and property services

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Flywheel Real Estate | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/real-estate) | Real-estate business operations and client interaction. |
| Flywheel Home Services | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/home-services) | Home-service business and customer workflows. |

### Customer support marketing and services

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Bitext Mistral Customer Support | 7B | Generative | [Hugging Face](https://huggingface.co/bitext/Mistral-7B-Customer-Support) | General customer service intent and response specialization. |
| Flywheel Agency Ops | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/agency-ops) | Agency operations and client-facing business tasks. |
| Flywheel Beauty Wellness | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/beauty-wellness) | Beauty and wellness business support. |
| Flywheel Fitness | 35B MoE | Generative | [Hugging Face](https://huggingface.co/flywheel-ai/fitness) | Fitness business operations and client assistance. |

### Human resources and recruitment

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| JobSense | 3B reported | Adapter candidate | [Hugging Face](https://huggingface.co/mantraraval/jobsense) | Job-description and recruitment information extraction; check base-model dependency. |

### Psychology and mental health

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| PsyLLM | Varies | Project | [GitHub](https://github.com/Emo-gml/PsyLLM) | Psychological counseling dialogue research. |
| EmoLLM | 7B class | Project | [GitHub](https://github.com/egret91/emollm) | Emotion understanding and supportive-dialogue research. |
| SQPsychLLM | 8B reported | Candidate | [Hugging Face](https://huggingface.co/AIMH/SQPsychLLM-8b-command) | Synthetic psychotherapy dialogue experiments; not a validated therapist. |

### Chemistry pharmaceuticals and molecular science

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| ChemLLM | 7B | Generative | [Hugging Face](https://huggingface.co/AI4Chem/ChemLLM-7B-Chat) | Chemistry-domain dialogue and molecular knowledge. |
| ChemLLM 1.5 | 7B class | Family | [Hugging Face](https://huggingface.co/AI4Chem) | Chemistry-oriented language-model releases and resources. |
| ChemDFM 1.0 | 13B | Generative | [Hugging Face](https://huggingface.co/OpenDFM/ChemDFM-v1.0-13B) | Chemical and molecular dialogue foundation model. |
| ChemDFM 1.5 | 8B | Generative | [Hugging Face](https://huggingface.co/OpenDFM/ChemDFM-v1.5-8B) | Molecular understanding and chemistry instruction following. |
| ChemDFM 2.0 | 14B | Generative | [Hugging Face](https://huggingface.co/OpenDFM/ChemDFM-v2.0-14B) | Chemical intelligence and complex chemistry tasks. |
| ChemDFM-R | 14B | Generative | [Hugging Face](https://huggingface.co/OpenDFM/ChemDFM-R-14B) | Reasoning-oriented chemical language model. |
| LlaSMol | 7B | Generative | [Hugging Face](https://huggingface.co/osunlp/LlaSMol-Mistral-7B) | Small-molecule tasks integrating text and molecular representations. |
| ChemBERTa | Encoder | Encoder | [Hugging Face](https://huggingface.co/seyonec/ChemBERTa-zinc-base-v1) | SMILES-based molecular representation and downstream chemical-property tasks. |

### Biology genomics and proteins

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| ESM-2 | 8M–15B | Sequence model | [GitHub](https://github.com/facebookresearch/esm) | Protein sequence representations and biological prediction tasks. |
| ProGen2 | 151M–6.4B | Sequence model | [GitHub](https://github.com/salesforce/progen) | Protein sequence generation research. |
| Geneformer | Varies | Sequence model | [Hugging Face](https://huggingface.co/ctheodoris/Geneformer) | Single-cell gene expression representation learning. |
| scGPT | Varies | Sequence model | [GitHub](https://github.com/bowang-lab/scGPT) | Single-cell and multi-omics foundation-model research. |
| DNABERT-2 | 117M class | Sequence model | [Hugging Face](https://huggingface.co/zhihan1996/DNABERT-2-117M) | Genomic sequence understanding and representation. |

### Materials science and mechanics

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| LLaMat-2 | 7B | Generative | [Hugging Face](https://huggingface.co/m3rg-iitd/llamat-2-chat) | Materials-science domain dialogue and knowledge. |
| LLaMat-3 | 8B | Generative | [Hugging Face](https://huggingface.co/m3rg-iitd/llamat-3-chat) | Materials research and technical language tasks. |
| LLaMat CIF | Varies | Family | [Hugging Face](https://huggingface.co/m3rg-iitd) | Materials and crystallographic model releases. |
| MechGPT | 13B, 70B | Family | [Hugging Face](https://huggingface.co/lamm-mit/MeLM) | Mechanics and materials reasoning research. |

### Scientific research and physics

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Intern-S1-mini | 8B language backbone | Multimodal | [Hugging Face](https://huggingface.co/internlm/Intern-S1-mini) | Scientific reasoning across text and other modalities. |
| Intern-S1 | 241B MoE reported | Family | [Hugging Face](https://huggingface.co/internlm) | Large scientific multimodal model ecosystem. |
| Galactica | 125M–120B | Project | [GitHub](https://github.com/paperswithcode/galai) | Scientific literature language-model family; historical research release. |
| SciGLM | 6B, 32B | Project | [GitHub](https://github.com/InternScience/Awesome-Scientific-Datasets-and-LLMs) | Scientific problem-solving models; catalog links to upstream research. |
| SciDFM | 18.2B MoE reported | Project | [GitHub](https://github.com/InternScience/Awesome-Scientific-Datasets-and-LLMs) | Science-domain foundation-model research; see upstream catalog. |

### Astronomy and space

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| AstroLLaMA | 7B, 8B, 70B | Family | [Hugging Face](https://huggingface.co/AstroMLab/models) | Astronomy-specialized language-model collection. |
| AstroSage | 8B | Generative | [Hugging Face](https://huggingface.co/AstroMLab/AstroSage-8B) | Astrophysical knowledge and research assistance. |
| AstroSage Large | 70B | Generative | [Hugging Face](https://huggingface.co/AstroMLab/AstroSage-70B) | Larger astrophysics-oriented reasoning baseline. |

### Oceanography and marine science

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| OceanGPT Basic | 4B–14B | Project | [GitHub](https://github.com/OceanGPT/OceanGPT) | Ocean and marine-science language-model family. |
| OceanGPT-o | 7B | Generative | [Hugging Face](https://huggingface.co/zjunlp/OceanGPT-o-7B) | Ocean-science reasoning research. |
| OceanGPT Coder | Varies | Project | [GitHub](https://github.com/OceanGPT/OceanGPT) | Domain-specific scientific programming within the OceanGPT ecosystem. |
| OceanGPT Thinking | 30B MoE reported | Generative | [Hugging Face](https://huggingface.co/zjunlp/OceanGPT-basic-30B-A3B-Thinking) | Reasoning-oriented ocean science model. |

### Software engineering and programming

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Qwen2.5-Coder | 0.5B–32B | Family | [Hugging Face](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct) | Code generation, repair and programming assistance; linked 7B instruct checkpoint. |
| Qwen3-Coder | Multiple MoE sizes | Project | [GitHub](https://github.com/QwenLM/Qwen3-Coder) | Agentic coding and repository-level software tasks. |
| DeepSeek-Coder V2 | 16B, 236B MoE | Family | [Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-Coder-V2-Instruct) | Code and mathematics reasoning; distinguish active from total parameters. |
| StarCoder2 | 3B, 7B, 15B | Family | [Hugging Face](https://huggingface.co/bigcode/starcoder2-7b) | Code completion and generation across programming languages. |
| Code Llama | 7B–70B | Project | [GitHub](https://github.com/meta-llama/codellama) | Code-specialized Llama variants. |

### Database engineering and text to SQL

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| SQLCoder | 7B | Generative | [Hugging Face](https://huggingface.co/defog/sqlcoder-7b-2) | Natural-language-to-SQL generation with schema context. |
| Arctic Text2SQL R1 | 7B, 14B, 32B | Family | [Hugging Face](https://huggingface.co/Snowflake/Arctic-Text2SQL-R1-7B) | SQL generation and reasoning with database context. |
| XiYanSQL | 3B–32B | Family | [Hugging Face](https://huggingface.co/XGenerationLab) | Text-to-SQL model releases for multiple SQL dialects. |
| OmniSQL | 7B, 14B, 32B | Family | [Hugging Face](https://huggingface.co/seeklhy/OmniSQL-7B) | Database-query generation and schema-aware SQL tasks. |

### Mathematics and quantitative reasoning

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Qwen2.5-Math | 1.5B, 7B, 72B | Family | [Hugging Face](https://huggingface.co/Qwen/Qwen2.5-Math-7B-Instruct) | Mathematical reasoning and problem solving. |
| DeepSeekMath | 7B | Generative | [Hugging Face](https://huggingface.co/deepseek-ai/deepseek-math-7b-instruct) | Math-oriented language modeling and instruction following. |
| NuminaMath TIR | 7B | Generative | [Hugging Face](https://huggingface.co/AI-MO/NuminaMath-7B-TIR) | Tool-integrated mathematical reasoning. |
| OpenMath Nemotron | 7B | Generative | [Hugging Face](https://huggingface.co/nvidia/OpenMath-Nemotron-7B) | NVIDIA mathematics-specialized reasoning model. |

### Semiconductor design and electronics

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| RTLCoder | 7B class | Project | [GitHub](https://github.com/hkust-zhiyao/RTL-Coder) | Register-transfer-level code generation. |
| OriGen | 7B class | Project | [GitHub](https://github.com/pku-liang/OriGen) | Verilog and hardware-description-language generation. |
| VeriCoder | Varies | Project | [GitHub](https://github.com/Anjiang-Wei/VeriCoder) | Hardware-code generation with functional evaluation research. |
| ChatEDA | Varies | Project | [GitHub](https://github.com/wuhy68/ChatEDA) | Language-model agents for electronic design automation. |

### Patents and intellectual property

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| BAAI Patent Model | 7B reported | Candidate | [Hugging Face](https://huggingface.co/patmodels/bpm) | Patent-oriented multilingual translation. |
| KL3M Patent | 170M | Generative | [Hugging Face](https://huggingface.co/alea-institute/kl3m-002-170m-patent) | Small patent-text language model. |
| PAECTER | Encoder | Encoder | [Hugging Face](https://huggingface.co/mpi-inno-comp/paecter) | Patent semantic representation for prior-art retrieval and similarity. |

### Indian specialized and multilingual intelligence

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| AyurParam | 2.9B class | Generative | [Hugging Face](https://huggingface.co/bharatgenai/AyurParam) | Ayurveda-oriented bilingual knowledge research; not a clinical treatment authority. |
| Indian Tax Law SLM | 31.8M reported | Candidate | [Hugging Face](https://huggingface.co/balrampandey/indian-tax-law-slm-base) | Experimental Indian taxation text model. |
| Patram 1.5 | 7B–8B class | Multimodal | [Hugging Face](https://huggingface.co/bharatgenai/Patram1.5-7B) | Indian-language document and image understanding. |

### Supporting specialist models

| Model | Parameters | Type | Model / source link | Description |
| --- | --- | --- | --- | --- |
| Granite Docling | 258M | Multimodal | [Hugging Face](https://huggingface.co/ibm-granite/granite-docling-258M) | Document structure recognition and conversion to machine-readable content. |
| TranslateGemma | 4B | Generative | [Hugging Face](https://huggingface.co/google/translategemma-4b-it) | Translation-specialized model for multilingual pipelines. |
| BioBERT | 110M class | Encoder | [Hugging Face](https://huggingface.co/dmis-lab/biobert-base-cased-v1.2) | Biomedical entity extraction and text representation. |
| FinBERT | 110M class | Encoder | [Hugging Face](https://huggingface.co/ProsusAI/finbert) | Financial sentiment classification. |
| SciBERT | 110M class | Encoder | [Hugging Face](https://huggingface.co/allenai/scibert_scivocab_uncased) | Scientific text classification and extraction. |
| BiomedBERT | 110M class | Encoder | [Hugging Face](https://huggingface.co/microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext) | Biomedical text encoding and downstream NLP. |

## Multi-domain model ecosystems

| Ecosystem | Focus | Resource |
| --- | --- | --- |
| Bitext | Industry-specific customer support, synthetic data and verticalization | [Models](https://huggingface.co/bitext/models) |
| BharatGen | Indic language intelligence for agriculture, law, finance, Ayurveda and documents | [Models](https://huggingface.co/bharatgenai/models) |
| Open Telco AI | Telecom language models, embeddings, rerankers and benchmarks | [Models](https://www.open-telco.ai/models/) |
| Gyld / Flywheel AI | Industry-specific small-business operational assistants | [Models](https://huggingface.co/flywheel-ai/models) |
| AdaptLLM | Domain-adaptive language and multimodal models | [Models](https://huggingface.co/AdaptLLM/models) |
| Cisco Foundation AI | Defensive security models | [Models](https://huggingface.co/fdtn-ai/models) |
| OpenDFM | Scientific and chemistry foundation-model research | [Models](https://huggingface.co/OpenDFM/models) |

## How to build a DSLM

Training an entirely new foundation model is generally unnecessary for a narrow enterprise application. Begin with a licensed pretrained model, establish an evaluation baseline, then choose the least expensive intervention that closes the capability gap.

![DSLM development lifecycle: establish scope and data rights, evaluate the baseline, select a suitable adaptation method, validate, deploy and monitor](assets/dslm-development.svg)

*Figure 1. Evaluation-driven domain specialization. Choose the least expensive method that addresses the measured gap.*

| Technique | What changes | When to use | Limitation |
| --- | --- | --- | --- |
| Prompt engineering | Instructions only | Baseline or simple task adaptation | Limited persistent behavior change |
| RAG | Retrieved context | Current, private or auditable facts | Retrieval misses and source errors |
| LoRA / QLoRA | Low-rank adapters | Low-cost behavioral adaptation | Does not guarantee new factual knowledge |
| Supervised fine-tuning (SFT) | Adapters or weights | Domain formats, tool use and instructions | Requires good examples |
| Continual pretraining (CPT) | Model weights | Large domain terminology or distribution shift | Expensive and may cause forgetting |
| Knowledge distillation | Student model behavior | Transfer teacher skills when rights permit | Teacher errors and information loss |
| DPO / preference optimization | Model preference behavior | Improve response quality and formatting | Preference data quality matters |
| Reinforcement learning with verifiable rewards | Model policy | Tasks with reliable correctness signals | Reward hacking and compute cost |
| Selective unlearning | Weight behavior or access design | Remove undesired behavior or investigate knowledge deletion | No guaranteed deletion from weights; evaluate leakage and collateral damage |
| Weight-space merging | Compatible model parameters or adapters | Experiment with complementary expertise | Requires compatible architecture and rigorous regression testing |
| Quantization | Numeric representation of weights/cache | Lower memory use and deployment expense | Can degrade accuracy or speed in some regimes |

**Practical recipe:** start from a 3B–14B model when latency and cost are important; curate rights-cleared data; build held-out evaluation tasks first; compare a prompted baseline and RAG baseline; fine-tune only the observed weaknesses; use human and deterministic validation; then measure the actual serving performance. Keep rare and changing facts in governed external storage rather than attempting to memorize everything in weights.

## Context limits and domain intelligence systems

A model's native context window is a bound on one inference sequence, not the entire amount of knowledge the application can access. Native long-context scaling and external memory solve different problems.

A domain intelligence system can combine a specialized model with retrieval, persistent task state, domain tools and verification. One optional packaging concept is a **Domain Intelligence Pack (DIP)**: model and tokenizer, domain configuration, retrieval indexes, tool schemas, access policies, evaluation suite and inference runtime. DIP is a proposed design pattern, not an industry standard.

![Reference inference runtime: query planning, authorized retrieval, context assembly, specialist model, task state, verification and bounded retries](assets/domain-intelligence-runtime.svg)

*Figure 2. A reference domain intelligence architecture. Runtime orchestration and governed external knowledge complement the model weights.*

| Technique | Purpose | Reference |
| --- | --- | --- |
| RoPE scaling / YaRN | Extend compatible positional representations | [YaRN paper](https://arxiv.org/abs/2309.00071) |
| LongRoPE | Research on long-context extension | [Paper](https://arxiv.org/abs/2402.13753) |
| Hierarchical retrieval | Retrieve document summaries and source passages at multiple levels | [RAPTOR](https://github.com/parthsarthi03/raptor) |
| Graph retrieval | Retrieve related entities and relationships | [GraphRAG](https://github.com/microsoft/graphrag) |
| Prompt compression | Select or compress low-value context | [LLMLingua](https://github.com/microsoft/LLMLingua) |
| External memory | Store and recover persistent context | [MemGPT paper](https://arxiv.org/abs/2310.08560) |
| Recursive language-model inference | Inspect external input and split long tasks into bounded subtasks | [RLM research](https://arxiv.org/abs/2512.24601) |
| KV-cache optimization | Improve serving memory efficiency and reuse repeated prefixes | [vLLM](https://github.com/vllm-project/vllm) |

![Virtual context: partition a large corpus, process bounded token budgets, preserve findings and verify across calls](assets/virtual-context.svg)

*Figure 3. Illustrative context budgeting and recursive processing. The displayed numbers are an example, not a benchmark or an increase in native attention length.*

For enterprise workflows, protect exact values, policy clauses, units, dates, document identifiers and source references during compression. Apply authorization before retrieval. Keep intermediate evidence structured and use bounded execution, cancellation, timeouts and cost limits. Exhaustive review tasks may require scanning every partition, not merely top-k retrieval. Processing a million-token corpus with many bounded calls is **not** a million-token native attention window.

## Open-source engineering toolkit

The following are engineering resources, not vertical model checkpoints. Verify project-specific licenses and infrastructure compatibility.

| Area | Tools |
| --- | --- |
| Model loading and training | [Transformers](https://github.com/huggingface/transformers), [PyTorch](https://github.com/pytorch/pytorch) |
| Parameter-efficient tuning | [PEFT](https://github.com/huggingface/peft), [Unsloth](https://github.com/unslothai/unsloth), [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) |
| Post-training and distillation | [TRL](https://github.com/huggingface/trl), [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory), [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) |
| Weight merging | [MergeKit](https://github.com/arcee-ai/mergekit) |
| Synthetic data | [Distilabel](https://github.com/argilla-io/distilabel) |
| Document processing | [Docling](https://github.com/docling-project/docling), [Unstructured](https://github.com/Unstructured-IO/unstructured) |
| Embeddings and reranking | [Sentence Transformers](https://github.com/UKPLab/sentence-transformers), [FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) |
| Vector search | [Qdrant](https://github.com/qdrant/qdrant), [Milvus](https://github.com/milvus-io/milvus), [pgvector](https://github.com/pgvector/pgvector) |
| Retrieval and orchestration | [Haystack](https://github.com/deepset-ai/haystack), [LlamaIndex](https://github.com/run-llama/llama_index), [LangGraph](https://github.com/langchain-ai/langgraph), [DSPy](https://github.com/stanfordnlp/dspy) |
| Tool integration | [Model Context Protocol](https://github.com/modelcontextprotocol), [JSON Schema](https://json-schema.org/) |
| Inference and serving | [vLLM](https://github.com/vllm-project/vllm), [SGLang](https://github.com/sgl-project/sglang), [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| Evaluation | [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness), [Ragas](https://github.com/explodinggradients/ragas), [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) |
| Monitoring | [OpenTelemetry](https://opentelemetry.io/), [Phoenix](https://github.com/Arize-ai/phoenix) |
| Authorization and policy | [OpenFGA](https://github.com/openfga/openfga), [Open Policy Agent](https://github.com/open-policy-agent/opa) |

## Datasets and evaluation benchmarks

Benchmarks are discovery resources, not production certification. Respect data licenses, privacy rules, benchmark contamination risks and access restrictions.

| Domain or capability | Benchmark / data | Resource |
| --- | --- | --- |
| Medical QA | MedQA | [Project](https://github.com/jind11/MedQA) |
| Biomedical research QA | PubMedQA | [Project](https://github.com/pubmedqa/pubmedqa) |
| Medical exams | MedMCQA | [Dataset](https://huggingface.co/datasets/openlifescienceai/medmcqa) |
| Financial reasoning | FinQA | [Project](https://github.com/czyssrs/FinQA) |
| Finance language tasks | FinBen | [Project](https://github.com/The-FinAI/PIXIU) |
| Banking conversations | Bitext retail banking | [Dataset](https://huggingface.co/datasets/bitext/Bitext-retail-banking-llm-chatbot-training-dataset) |
| Legal reasoning | LegalBench | [Project](https://github.com/HazyResearch/legalbench) |
| Legal classification | LexGLUE | [Project](https://github.com/coastalcph/lex-glue) |
| Cybersecurity knowledge | CyberSecEval | [Project](https://github.com/meta-llama/PurpleLlama) |
| Telecom | Open Telco benchmarks | [Catalog](https://www.open-telco.ai/models/) |
| Agriculture | KissanAI data and models | [Publisher](https://huggingface.co/KissanAI) |
| Science | GPQA | [Project](https://github.com/idavidrein/gpqa) |
| Scientific literature | SciQ | [Dataset](https://huggingface.co/datasets/allenai/sciq) |
| Mathematical reasoning | MATH | [Project](https://github.com/hendrycks/math) |
| Math word problems | GSM8K | [Project](https://github.com/openai/grade-school-math) |
| Code generation | HumanEval | [Project](https://github.com/openai/human-eval) |
| Software engineering | SWE-bench | [Project](https://github.com/SWE-bench/SWE-bench) |
| SQL | Spider | [Project](https://yale-lily.github.io/spider) |
| SQL | BIRD | [Project](https://bird-bench.github.io/) |
| Long context | RULER | [Project](https://github.com/NVIDIA/RULER) |
| Long context | LongBench v2 | [Project](https://longbench2.github.io/) |
| General reasoning retention | MMLU | [Project](https://github.com/hendrycks/test) |
| Domain adaptation | AdaptLLM datasets | [Publisher](https://huggingface.co/AdaptLLM/datasets) |

Design an evaluation suite around actual workflows. Measure domain accuracy, exact numerical correctness, evidence recall, citation precision, hallucination rate, abstention calibration, safety, JSON/schema validity, latency, token consumption and end-to-end cost. For high-stakes applications, include domain-expert adjudication, out-of-distribution cases, conflicting evidence, adversarial inputs and versioned regulatory sources.

Compare (1) a base model, (2) the same model with RAG, (3) the domain-adapted model, (4) the adapted model plus runtime tools, and (5) a strong general model using equivalent tools and documents. Freeze test data before training, report uncertainty and avoid claims based on a single benchmark.

## Deployment economics and hardware

Small models can reduce memory requirements and serving costs, but parameter count is only one input to total cost. A 7B dense model has approximately 14 GB of raw weight storage at BF16, 7 GB at 8-bit and 3.5 GB at 4-bit (decimal units; ignoring metadata and overhead). Actual VRAM must also cover the KV cache, activations, runtime buffers, quantization metadata and concurrency. Training requires additional memory for gradients and optimizer state; QLoRA reduces the trainable state but does not make arbitrarily long sequences free.

| Build or serving cost | Main drivers |
| --- | --- |
| Data preparation | Rights, corpus size, deduplication, expert annotation, privacy |
| Fine-tuning | Training tokens, sequence lengths, epochs, hardware throughput, GPU-hours |
| Teacher distillation | Teacher input/output tokens, synthetic examples, filtering and validation |
| Evaluation | Number and difficulty of tasks, human review and baseline runs |
| Inference | Prompt and output tokens, model size, batch size, cache reuse, number of recursive calls |
| Runtime | Databases, retrieval indexes, storage, monitoring, tools and integration |

A useful initial budget equation is:

`build cost = GPU-hours × hourly GPU price + teacher token cost + data preparation + evaluation + packaging + contingency`

The best comparison is *cost per successful task*, not cost per token alone. Multiple recursive calls from a cheap model may cost more than a single call to a stronger model. Benchmark on representative workload traces before selecting hardware. Reuse existing specialists where licensing and evaluation permit.

## Opportunities and research directions

The following are hypotheses for community research and product development, not claims that a domain has no existing model or a measured ranking of market demand.

| Opportunity | Example use cases | What makes it technically interesting |
| --- | --- | --- |
| IT service management (ITSM) | Incident classification, root-cause analysis, change management | Event streams, knowledge graphs, permission-aware actions |
| Enterprise ERP | SAP/Oracle business processes, reconciliation | Complex schemas, tools and transaction constraints |
| Insurance operations | Policy review, claims, underwriting, fraud signals | Evidence provenance, exact calculations, human approval |
| Governance, risk and compliance | Control mapping, audit evidence, policy review | Versioned requirements, jurisdiction, traceability |
| Accounting and tax | Invoice matching, reconciliations, regional tax rules | Deterministic arithmetic, effective dates |
| Supply chain and procurement | Supplier risk, demand planning, contract review | Structured data joins, optimization tools |
| Manufacturing and industrial maintenance | Maintenance manuals, quality, production incidents | Multimodal data, equipment-specific evaluation |
| Aviation and maritime | Maintenance documentation, operational support | Safety-critical boundaries and long technical manuals |
| Pharma manufacturing and clinical trials | GMP documentation, protocol review | Regulatory evidence, versioning and expert oversight |
| Public administration | Application processing, policy search | Accessibility, transparency, jurisdictional differences |
| Utilities and energy | Asset maintenance, service requests, regulatory reporting | Operational data, time-series models, safety |
| Human resources and payroll | Employment policy and payroll support | Sensitive data, fairness and country-specific rules |
| Customs and trade | Document checks, tariff classification | Current law, exact codes, exception handling |
| ESG and climate reporting | Emissions calculations and disclosure mapping | Numerical auditability and reporting standards |
| Cloud and data operations | Incident diagnosis, query assistance, data governance | Tool use, permissions and deterministic validation |
| Facilities management | Asset lifecycle, work-order coordination | Spatial and temporal context |
| CRM and BPO operations | Sales operations and case handling | Workflow automation and enterprise integrations |

Promising research includes adaptive domain routing, modular adapters, domain-specific distillation, continual learning without catastrophic forgetting, reliable model unlearning, parameter-efficient long-context post-training, multilingual domain transfer, calibrated abstention, small-model tool use, retrieval-aware training and verifiable domain reasoning. These are areas to investigate and measure, not guarantees of breakthrough performance.

## Commercial readiness checklist

- [ ] Exact model revision, architecture, base model, context limit and weight format recorded.
- [ ] Commercial use, redistribution, derivative works, acceptable-use restrictions and data rights reviewed.
- [ ] Training and evaluation datasets deduplicated and separated; contamination assessed.
- [ ] Domain accuracy, evidence correctness, failure cases and general capability retention evaluated.
- [ ] Real deployment throughput, memory, latency and per-task cost measured.
- [ ] Tenant and document access controls applied before retrieval and tool execution.
- [ ] Sensitive information, prompt injection, data exfiltration and unsafe outputs tested.
- [ ] High-impact decisions require appropriate professional review and approval.
- [ ] Model provenance, checksums, revision history, rollback and monitoring maintained.
- [ ] Domain knowledge refresh and incident-response processes defined.

Models in medical, legal, financial, industrial and other safety-sensitive fields should be treated as research or decision-support components until validated for the specific setting. Never equate a public checkpoint, model card, leaderboard score or license with professional certification.

## Further reading

- [Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition) for terminology and openness criteria.
- [Hugging Face model hub](https://huggingface.co/models) for model discovery and model cards.
- [Awesome Scientific Language Models](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models) for domain-specific scientific models and modalities.
- [Awesome Scientific Datasets and LLMs](https://github.com/InternScience/Awesome-Scientific-Datasets-and-LLMs) for scientific research resources.
- [AdaptLLM paper](https://arxiv.org/abs/2309.09530) for domain adaptation using reading-comprehension-style training.
- [LoRA](https://arxiv.org/abs/2106.09685), [QLoRA](https://arxiv.org/abs/2305.14314) and [DPO](https://arxiv.org/abs/2305.18290) for post-training methods.
- [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) for external knowledge integration.
- [Model cards for model reporting](https://arxiv.org/abs/1810.03993) for transparent documentation.

## Contributing

Contributions are welcome. Submit a pull request with a model or research project in the appropriate domain table. Prefer the original publisher, official checkpoint or paper repository over unofficial mirrors. Use this row format:

```markdown
| Model name | Parameters | Type | [Model / source](https://example.org/model) | A concise factual description of specialization and limitations. |
```

Where possible, include the precise model revision, release date, base architecture, license, supported languages, training method, available checkpoints, native context size and reproducible benchmark references in your pull request. Mark adapters, research-only releases, encoders and unverified candidates explicitly. Do not add closed APIs as downloadable models, unsubstantiated leaderboard claims, duplicate checkpoints without a reason, or promotional descriptions.

Issues reporting broken links, incorrect parameters, license changes and missing domains are especially helpful. This initial edition is a curated starting point; community contributions and periodic source checks are needed to improve coverage and accuracy.

## Disclaimer

This independent knowledge-sharing index provides links to third-party resources, not redistributed model files. All model names and trademarks belong to their respective owners. Each upstream project governs its own licensing and usage. Inclusion is not an endorsement, security assessment, license audit or warranty of model quality. The index does not provide medical, legal, financial or other professional advice.
