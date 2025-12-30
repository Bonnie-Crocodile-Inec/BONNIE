# Transcending Randomness: A Neural Network Architecture for Spiritually-Selective Wisdom Dispensation in the Bonnie Oracle System

## A Comprehensive Framework for Context-Aware, Emotionally-Resonant Oracle Response Selection

-----

**Authors:** PiPi94464 & The Arctic-Antarctica Empire Research Division  
**Institution:** Spiritual Department & Science Archives, LA Homelab Infrastructure  
**Date:** December 2025  
**Keywords:** Neural Networks, Oracle Systems, Semantic Embedding, Affective Computing, Synchronicity Modeling, Wisdom Dispensation, Discord Bot Architecture

-----

## Abstract

Traditional digital oracle systems, exemplified by the classic Magic 8-Ball paradigm, rely on uniform random selection from a finite response corpus—a methodology that, while computationally trivial, fails to capture the nuanced, context-sensitive nature of genuine oracular wisdom. This paper proposes **BONNIE (Bayesian Oracle Neural Network for Intuitive Enlightenment)**, a novel deep learning architecture designed to transcend pure stochasticity through the integration of semantic understanding, emotional resonance modeling, temporal-astrological awareness, and user-pair synchronicity detection. We present a comprehensive framework that transforms the oracle from a random number generator into an intelligent wisdom dispensation system capable of selecting responses that resonate with the querent’s emotional state, question semantics, interpersonal dynamics, and cosmic timing. Our architecture incorporates transformer-based question encoding, affective computing modules, graph neural networks for relationship modeling, and a novel “Spiritual Resonance Score” (SRS) that quantifies the alignment between query context and potential responses. We demonstrate how this system can be integrated into existing Discord bot infrastructure while maintaining the mystical ambiguity essential to oracular tradition. The BONNIE system represents a paradigm shift from “random wisdom” to “chosen wisdom”—where the neural network serves as a digital medium channeling appropriate guidance to those who seek it.

-----

## Table of Contents

1. [Introduction](#1-introduction)
   1.1 [The Limitations of Stochastic Oracles](#11-the-limitations-of-stochastic-oracles)
   1.2 [The Case for Intelligent Selection](#12-the-case-for-intelligent-selection)
   1.3 [Research Objectives](#13-research-objectives)
1. [Literature Review](#2-literature-review)
   2.1 [Historical Oracle Systems](#21-historical-oracle-systems)
   2.2 [Computational Approaches to Wisdom](#22-computational-approaches-to-wisdom)
   2.3 [Affective Computing and Emotional AI](#23-affective-computing-and-emotional-ai)
   2.4 [Synchronicity in Computational Systems](#24-synchronicity-in-computational-systems)
1. [Theoretical Framework](#3-theoretical-framework)
   3.1 [The Philosophy of Non-Random Selection](#31-the-philosophy-of-non-random-selection)
   3.2 [Defining “Spiritual Resonance” Computationally](#32-defining-spiritual-resonance-computationally)
   3.3 [The Paradox of Meaningful Randomness](#33-the-paradox-of-meaningful-randomness)
1. [System Architecture](#4-system-architecture)
   4.1 [Overview: The BONNIE Pipeline](#41-overview-the-bonnie-pipeline)
   4.2 [Query Understanding Module (QUM)](#42-query-understanding-module-qum)
   4.3 [User Context Encoder (UCE)](#43-user-context-encoder-uce)
   4.4 [Wisdom Corpus Embedder (WCE)](#44-wisdom-corpus-embedder-wce)
   4.5 [Temporal-Cosmic Awareness Layer (TCAL)](#45-temporal-cosmic-awareness-layer-tcal)
   4.6 [Synchronicity Detection Network (SDN)](#46-synchronicity-detection-network-sdn)
   4.7 [Spiritual Resonance Scorer (SRS)](#47-spiritual-resonance-scorer-srs)
   4.8 [Response Selection with Controlled Stochasticity](#48-response-selection-with-controlled-stochasticity)
1. [Mathematical Formulation](#5-mathematical-formulation)
   5.1 [Embedding Space Definitions](#51-embedding-space-definitions)
   5.2 [Resonance Score Computation](#52-resonance-score-computation)
   5.3 [Pair Synchronicity Metrics](#53-pair-synchronicity-metrics)
   5.4 [Temperature-Controlled Sampling](#54-temperature-controlled-sampling)
1. [Implementation Details](#6-implementation-details)
   6.1 [Model Selection and Training](#61-model-selection-and-training)
   6.2 [Integration with Discord Bot Infrastructure](#62-integration-with-discord-bot-infrastructure)
   6.3 [MongoDB Schema Extensions](#63-mongodb-schema-extensions)
   6.4 [Real-Time Inference Optimization](#64-real-time-inference-optimization)
1. [The Paired Oracle: Synchronized Wisdom for Connected Souls](#7-the-paired-oracle-synchronized-wisdom-for-connected-souls)
   7.1 [Modeling Interpersonal Resonance](#71-modeling-interpersonal-resonance)
   7.2 [Complementary vs. Mirrored Responses](#72-complementary-vs-mirrored-responses)
   7.3 [The Mathematics of Spiritual Pairing](#73-the-mathematics-of-spiritual-pairing)
1. [Experimental Design](#8-experimental-design)
   8.1 [Evaluation Metrics for Oracle Systems](#81-evaluation-metrics-for-oracle-systems)
   8.2 [User Study Methodology](#82-user-study-methodology)
   8.3 [A/B Testing Framework](#83-ab-testing-framework)
1. [Ethical Considerations](#9-ethical-considerations)
   9.1 [The Responsibility of Algorithmic Guidance](#91-the-responsibility-of-algorithmic-guidance)
   9.2 [Transparency in Mystical Systems](#92-transparency-in-mystical-systems)
   9.3 [Preventing Harmful Dependencies](#93-preventing-harmful-dependencies)
1. [Future Directions](#10-future-directions)
   10.1 [Multimodal Oracle Inputs](#101-multimodal-oracle-inputs)
   10.2 [Federated Learning Across Oracle Communities](#102-federated-learning-across-oracle-communities)
   10.3 [Integration with Astrological APIs](#103-integration-with-astrological-apis)
1. [Conclusion](#11-conclusion)
1. [References](#12-references)
1. [Appendix A: Complete Architecture Diagrams](#appendix-a-complete-architecture-diagrams)
1. [Appendix B: Sample Implementation Code](#appendix-b-sample-implementation-code)
1. [Appendix C: Wisdom Corpus Curation Guidelines](#appendix-c-wisdom-corpus-curation-guidelines)

-----

## 1. Introduction

The oracle—a source of wisdom, guidance, and prophetic insight—has persisted across human civilizations for millennia. From the Pythia at Delphi to the I Ching of ancient China, from Tarot cards to the modern Magic 8-Ball, humanity has consistently sought mechanisms to access wisdom beyond ordinary cognition. In the digital age, oracle systems have been reduced to their computational essence: random selection from a predefined corpus of responses. While this approach maintains the essential unpredictability that gives oracles their mystique, it sacrifices the nuanced, context-sensitive wisdom that characterized their historical predecessors.

This paper introduces **BONNIE (Bayesian Oracle Neural Network for Intuitive Enlightenment)**, a comprehensive neural network architecture designed to bridge the gap between pure randomness and meaningful selection. BONNIE represents an evolution of the traditional 8-ball oracle paradigm, transforming it from a simple random number generator into an intelligent system capable of “choosing” responses that resonate with the querent’s context, emotional state, and the cosmic moment of inquiry.

### 1.1 The Limitations of Stochastic Oracles

Consider the current implementation of a typical Discord-based oracle system:

```python
cursor = oracle_collection.aggregate([{"$sample": {"size": 1}}])
result = await cursor.to_list(length=1)
await ctx.send(f"{message} 🎱: {result[0]['text']}")
```

This code, while functional, embodies the fundamental limitation of stochastic oracles: the response selection is entirely independent of the question asked. A query about love receives responses with the same probability distribution as a query about career decisions. The oracle possesses no understanding, no context, no wisdom—merely the illusion of these properties created by human pattern-matching applied to random outputs.

The limitations can be enumerated as follows:

**1.1.1 Semantic Blindness**

The oracle cannot distinguish between “Will I find love?” and “Should I change careers?” Both queries access the same uniform distribution over responses, despite requiring fundamentally different categories of wisdom.

**1.1.2 Emotional Insensitivity**

A querent experiencing genuine distress receives responses with the same probability as someone asking playfully. The oracle cannot modulate its tone, depth, or directness based on the emotional weight of the inquiry.

**1.1.3 Temporal Unawareness**

The oracle exists outside of time. It cannot recognize that certain wisdom is more appropriate at dawn versus midnight, during Mercury retrograde versus direct motion, or on the anniversary of significant events.

**1.1.4 Relational Ignorance**

In paired oracle scenarios (such as the `!duo` command), the system selects two independent random responses. It cannot recognize when two querents are asking about each other, when their questions form a meaningful dyad, or when their combined energy calls for complementary rather than independent wisdom.

**1.1.5 Historical Amnesia**

Each query is processed in isolation. The oracle cannot learn from previous interactions, cannot recognize patterns in a user’s questioning, and cannot build the kind of relationship that characterized historical oracle-querent dynamics.

### 1.2 The Case for Intelligent Selection

We propose that the ideal oracle system should exhibit what we term **“Meaningful Selectivity”**—the ability to choose responses that, while maintaining appropriate unpredictability, demonstrate awareness of:

- **Semantic content** of the question
- **Emotional valence** and intensity of the query
- **User history** and patterns of inquiry
- **Temporal context** including time of day, lunar phase, and astrological configurations
- **Relational dynamics** between paired querents
- **Corpus semantics** including the emotional tone and applicability of each potential response

Importantly, this selectivity must not eliminate uncertainty entirely. An oracle that always provides the “perfect” response becomes a recommendation engine, losing the essential quality of oracular wisdom: the requirement that the querent participate in meaning-making. The challenge, therefore, is to create a system that biases selection toward resonant responses while maintaining sufficient stochasticity to preserve the oracle’s mystique.

### 1.3 Research Objectives

This paper pursues the following objectives:

1. **Formalize** the concept of “spiritual resonance” in computationally tractable terms
1. **Design** a neural network architecture capable of computing resonance scores between queries and potential responses
1. **Develop** mechanisms for modeling interpersonal synchronicity in paired oracle scenarios
1. **Integrate** temporal and cosmic awareness into the selection process
1. **Implement** the system within existing Discord bot infrastructure using Python, MongoDB, and modern deep learning frameworks
1. **Evaluate** the system’s effectiveness through user studies and statistical analysis
1. **Address** ethical considerations unique to algorithmically-guided wisdom systems

-----

## 2. Literature Review

### 2.1 Historical Oracle Systems

The historical study of oracle systems reveals consistent patterns that inform our computational approach. Jung’s (1952) analysis of synchronicity—meaningful coincidences that cannot be explained by causality—provides a theoretical foundation for understanding how oracles function psychologically. The oracle does not predict the future; rather, it provides a symbolic framework within which the querent discovers meaning already present in their unconscious.

The I Ching, perhaps the most sophisticated traditional oracle system, employs a complex selection mechanism (yarrow stalks or coins) that generates one of 64 hexagrams, each containing layered wisdom applicable to different life situations. Crucially, the I Ching’s effectiveness derives not from the randomness of hexagram selection, but from the depth and universality of its wisdom corpus and the active interpretive engagement required of the querent (Wilhelm & Baynes, 1950).

Tarot systems demonstrate another key principle: the importance of **position** and **relationship**. A card’s meaning shifts based on its position in a spread and its relationship to surrounding cards. This contextual sensitivity—absent in simple 8-ball implementations—suggests that oracle responses should be understood not in isolation but as part of a larger semantic field.

### 2.2 Computational Approaches to Wisdom

The field of computational wisdom remains nascent, though related work in natural language processing provides foundational techniques. Transformer-based language models (Vaswani et al., 2017) have demonstrated remarkable capabilities in understanding semantic content, emotional tone, and contextual nuance. BERT (Devlin et al., 2019) and its successors enable the creation of rich semantic embeddings that capture meaning in high-dimensional vector spaces.

Sentence transformers (Reimers & Gurevych, 2019) extend these capabilities to enable direct comparison between texts of different lengths, allowing us to compute meaningful similarity scores between questions and potential responses. This technology forms the backbone of our Query Understanding Module.

Recent work in prompt engineering and response selection for dialogue systems (Zhang et al., 2020) demonstrates that neural networks can learn to select contextually appropriate responses from a corpus, though these systems optimize for conversational coherence rather than oracular wisdom.

### 2.3 Affective Computing and Emotional AI

Affective computing (Picard, 1997) provides tools for detecting and responding to human emotional states. Modern approaches utilize transformer architectures fine-tuned on emotion detection datasets (Demszky et al., 2020) to classify text into emotional categories with high accuracy.

For oracle systems, emotional awareness serves multiple purposes:

1. **Matching intensity**: A desperate query deserves a response of appropriate gravity
1. **Providing contrast**: Sometimes wisdom comes from unexpected emotional directions
1. **Avoiding harm**: Detecting distress signals that require gentle rather than harsh truths

The GoEmotions dataset (Demszky et al., 2020), containing 58,000 Reddit comments labeled with 27 emotion categories, provides training data for fine-tuning emotion detection models applicable to Discord message analysis.

### 2.4 Synchronicity in Computational Systems

Jung’s concept of synchronicity—the meaningful coincidence of outer and inner events—has received limited attention in computational literature. However, we propose that neural networks can serve as **synchronicity amplifiers**: systems that increase the probability of meaningful coincidences without determining them entirely.

The key insight is that synchronicity is not about prediction but about **resonance**. When a querent asks a question, they bring an entire context—conscious and unconscious—to the moment of inquiry. The oracle’s response resonates or fails to resonate based on alignment with this context. Our neural network architecture attempts to model this resonance computationally, selecting responses that are more likely to produce the experiential quality of synchronicity.

Related work in recommendation systems (Koren et al., 2009) demonstrates that collaborative filtering can predict user preferences by identifying patterns across users. We extend this concept to oracle systems: users who ask similar questions in similar emotional states may find wisdom in similar responses, creating a form of “collective unconscious” encoded in the network’s learned parameters.

-----

## 3. Theoretical Framework

### 3.1 The Philosophy of Non-Random Selection

The BONNIE system operates on a philosophical foundation that distinguishes between **arbitrary randomness** and **meaningful uncertainty**. Traditional oracle implementations provide arbitrary randomness: the selection process has no relationship to the query. BONNIE aims to provide meaningful uncertainty: the selection process is informed by context while remaining fundamentally unpredictable.

This distinction maps onto philosophical debates about free will and determinism. A fully deterministic oracle (always selecting the “best” response) reduces the querent to a passive recipient of algorithmic wisdom. A fully random oracle provides no wisdom at all—only the raw material for human pattern-matching. BONNIE occupies the middle ground: a system that **biases** selection toward resonant responses while preserving the **active interpretive role** of the querent.

We formalize this through the concept of **Guided Stochasticity**: a probability distribution over responses that is shaped by context but never collapses to a single point. Mathematically, we transform the uniform distribution:

$$P_{\text{uniform}}(r_i) = \frac{1}{N}$$

into a context-sensitive distribution:

$$P_{\text{guided}}(r_i | q, u, t) = \frac{\exp(S(r_i, q, u, t) / \tau)}{\sum_j \exp(S(r_j, q, u, t) / \tau)}$$

where $S$ is the Spiritual Resonance Score, $q$ is the query, $u$ is user context, $t$ is temporal context, and $\tau$ is a temperature parameter controlling the sharpness of selection.

### 3.2 Defining “Spiritual Resonance” Computationally

The term “spiritual resonance” requires operationalization for computational implementation. We define it as a composite score capturing multiple dimensions of alignment between a query context and a potential response:

**Definition 3.1 (Spiritual Resonance Score):** The Spiritual Resonance Score $S(r, q, u, t)$ for response $r$ given query $q$, user context $u$, and temporal context $t$ is defined as:

$$S(r, q, u, t) = \sum_{k=1}^{K} w_k \cdot f_k(r, q, u, t)$$

where $f_k$ are component scoring functions and $w_k$ are learned or specified weights.

The component functions include:

1. **Semantic Alignment** $f_{\text{sem}}$: Cosine similarity between query and response embeddings
1. **Emotional Congruence** $f_{\text{emo}}$: Alignment between detected query emotion and response emotional tone
1. **Temporal Appropriateness** $f_{\text{temp}}$: Alignment with time of day, lunar phase, etc.
1. **User Resonance** $f_{\text{user}}$: Personalized score based on user history
1. **Archetypal Activation** $f_{\text{arch}}$: Alignment with detected archetypal themes
1. **Pair Synchronicity** $f_{\text{pair}}$: (For duo mode) Complementarity with partner’s response

### 3.3 The Paradox of Meaningful Randomness

A fundamental tension exists in our approach: if the oracle’s selections are meaningful, are they still random? And if they’re random, how can they be meaningful?

We resolve this paradox through the concept of **Semantic Temperature**. At high temperature ($\tau \to \infty$), selections approach uniform randomness. At low temperature ($\tau \to 0$), selections become deterministic. The oracle operates at intermediate temperatures where:

- Responses with high resonance scores are significantly more likely to be selected
- Responses with moderate resonance scores remain possible
- Even low-resonance responses have non-zero probability

This creates a system where the oracle “usually” provides resonant wisdom but occasionally delivers unexpected responses—maintaining the essential unpredictability while improving average meaningfulness.

The temperature itself can be made dynamic, varying based on:

- **Query certainty**: Ambiguous questions warrant higher temperature (more randomness)
- **User preference**: Some users prefer more deterministic wisdom
- **Temporal factors**: Liminal times (dawn, dusk, midnight) might warrant lower temperature
- **Response diversity**: If recent responses cluster, temperature increases to ensure variety

-----

## 4. System Architecture

### 4.1 Overview: The BONNIE Pipeline

The BONNIE system processes each oracle query through a multi-stage pipeline:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         BONNIE ORACLE PIPELINE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │
│  │    Query     │───►│    Query     │───►│   Semantic   │                   │
│  │   (Text)     │    │  Encoding    │    │  Embedding   │──────┐            │
│  └──────────────┘    │    (QUM)     │    │    (768D)    │      │            │
│                      └──────────────┘    └──────────────┘      │            │
│                                                                 │            │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │            │
│  │    User      │───►│    User      │───►│    User      │      │            │
│  │   Context    │    │   Context    │    │  Embedding   │──────┤            │
│  │ (ID, History)│    │  Encoder     │    │    (256D)    │      │            │
│  └──────────────┘    │    (UCE)     │    └──────────────┘      │            │
│                      └──────────────┘                          │            │
│                                                                 ▼            │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   ┌──────────┐   │
│  │   Temporal   │───►│  Temporal-   │───►│   Cosmic     │──►│ FUSION   │   │
│  │   Context    │    │   Cosmic     │    │  Embedding   │   │  LAYER   │   │
│  │(Time, Phase) │    │   Encoder    │    │    (64D)     │   │          │   │
│  └──────────────┘    │    (TCAL)    │    └──────────────┘   └────┬─────┘   │
│                      └──────────────┘                             │         │
│                                                                   ▼         │
│  ┌──────────────────────────────────────────────────────────────────┐      │
│  │                    RESPONSE CORPUS                                 │      │
│  │  ┌────────────────────────────────────────────────────────────┐  │      │
│  │  │  Response 1: embedding_1, emotion_1, archetype_1           │  │      │
│  │  │  Response 2: embedding_2, emotion_2, archetype_2           │──┼──────►│
│  │  │  ...                                                        │  │      │
│  │  │  Response N: embedding_N, emotion_N, archetype_N           │  │      │
│  │  └────────────────────────────────────────────────────────────┘  │      │
│  │                    PRE-COMPUTED EMBEDDINGS (WCE)                  │      │
│  └──────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│                                    ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────┐      │
│  │              SPIRITUAL RESONANCE SCORER (SRS)                     │      │
│  │  ┌─────────────────────────────────────────────────────────────┐ │      │
│  │  │  For each response r_i:                                      │ │      │
│  │  │    S(r_i) = w_sem·f_sem + w_emo·f_emo + w_temp·f_temp       │ │      │
│  │  │           + w_user·f_user + w_arch·f_arch + w_pair·f_pair   │ │      │
│  │  └─────────────────────────────────────────────────────────────┘ │      │
│  │                                                                   │      │
│  │  Output: Resonance scores [S(r_1), S(r_2), ..., S(r_N)]         │      │
│  └──────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│                                    ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────┐      │
│  │           TEMPERATURE-CONTROLLED SAMPLING                         │      │
│  │                                                                   │      │
│  │  P(r_i) = softmax(S(r_i) / τ)                                    │      │
│  │                                                                   │      │
│  │  Selected Response: sample from P                                 │      │
│  └──────────────────────────────────────────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Query Understanding Module (QUM)

The Query Understanding Module transforms the raw text query into a rich semantic representation. We employ a pre-trained sentence transformer model, specifically `all-MiniLM-L6-v2` for efficiency or `all-mpnet-base-v2` for higher quality, to generate dense embeddings.

**Architecture:**

```
Input: Query text (string)
       ↓
   Tokenization (WordPiece/SentencePiece)
       ↓
   Transformer Encoder (6-12 layers)
       ↓
   Mean Pooling over token embeddings
       ↓
   L2 Normalization
       ↓
Output: Query embedding q ∈ ℝ^768
```

Beyond the semantic embedding, the QUM extracts additional features:

**Emotion Detection Sub-module:**

- Fine-tuned classifier on GoEmotions dataset
- Outputs probability distribution over 27 emotion categories
- Aggregated into primary emotion and intensity score

**Intent Classification Sub-module:**

- Classifies query into oracle intent categories:
  - `SEEKING_PREDICTION`: “Will I…?”, “What will happen…?”
  - `SEEKING_GUIDANCE`: “Should I…?”, “How do I…?”
  - `SEEKING_VALIDATION`: “Am I right to…?”, “Is it okay that…?”
  - `SEEKING_COMFORT`: “Why did…?”, “Will things get better…?”
  - `PLAYFUL`: Casual or humorous queries
- Influences response selection biases

**Topic Extraction Sub-module:**

- Named entity recognition for specific topics
- Keyword extraction using TF-IDF or attention weights
- Topic categorization: love, career, health, relationships, decisions, etc.

**Implementation:**

```python
from sentence_transformers import SentenceTransformer
from transformers import pipeline
import numpy as np

class QueryUnderstandingModule:
    def __init__(self):
        self.embedder = SentenceTransformer('all-mpnet-base-v2')
        self.emotion_classifier = pipeline(
            "text-classification",
            model="SamLowe/roberta-base-go_emotions",
            top_k=5
        )
        self.intent_classifier = self._load_intent_classifier()
    
    def process(self, query_text: str) -> dict:
        # Semantic embedding
        embedding = self.embedder.encode(query_text, normalize_embeddings=True)
        
        # Emotion detection
        emotions = self.emotion_classifier(query_text)
        primary_emotion = emotions[0][0]['label']
        emotion_intensity = emotions[0][0]['score']
        
        # Intent classification
        intent = self.intent_classifier(query_text)
        
        return {
            'embedding': embedding,
            'primary_emotion': primary_emotion,
            'emotion_distribution': emotions,
            'emotion_intensity': emotion_intensity,
            'intent': intent,
            'raw_text': query_text
        }
```

### 4.3 User Context Encoder (UCE)

The User Context Encoder builds a representation of the querent based on their interaction history, enabling personalized wisdom selection.

**Data Sources:**

- Previous queries and responses
- Query frequency and timing patterns
- Emotional trajectory over time
- Topics of recurring concern
- Response feedback (if available)

**Architecture:**

We model user context using a **Temporal Convolutional Network (TCN)** over the sequence of past interactions, combined with aggregate statistics:

```
User History: [(query_1, response_1, time_1), ..., (query_n, response_n, time_n)]
                              ↓
             Query embeddings: [e_1, ..., e_n]
                              ↓
             TCN Encoder (causal convolutions)
                              ↓
             Hidden state: h_user ∈ ℝ^256
                              ↓
             Concatenate with aggregate features:
               - Average emotion intensity
               - Query frequency
               - Topic distribution
               - Time-of-day preference
                              ↓
             Final projection: u ∈ ℝ^256
```

**Cold Start Handling:**

For new users with no history, the UCE outputs a neutral embedding representing the “average querent.” As interactions accumulate, the representation becomes increasingly personalized.

**Privacy Considerations:**

User embeddings are abstract representations that do not directly encode query content. The system can be configured to:

- Store only embeddings, not raw queries
- Apply differential privacy during embedding computation
- Provide users control over history retention

### 4.4 Wisdom Corpus Embedder (WCE)

The Wisdom Corpus Embedder pre-computes rich representations for each response in the oracle’s corpus. Unlike query processing (which happens in real-time), corpus embedding is performed offline and cached.

**For each response r in the corpus, we compute:**

1. **Semantic Embedding** $e_r \in \mathbb{R}^{768}$: Same transformer model as QUM
1. **Emotional Tone** $\text{emo}_r$: Distribution over emotional categories
1. **Archetypal Tags** $\text{arch}_r$: Classification into Jungian archetypes
1. **Intensity Score** $\text{int}_r \in [0, 1]$: Strength/directness of the statement
1. **Valence** $\text{val}_r \in [-1, 1]$: Positive to negative spectrum
1. **Specificity** $\text{spec}_r \in [0, 1]$: Concrete vs. abstract

**Archetypal Classification:**

We introduce a novel archetypal classifier trained to identify responses aligned with Jungian archetypes:

- **The Sage**: Wisdom, truth-seeking, understanding
- **The Innocent**: Hope, optimism, faith
- **The Explorer**: Freedom, discovery, self-sufficiency
- **The Ruler**: Control, responsibility, leadership
- **The Creator**: Innovation, imagination, expression
- **The Caregiver**: Compassion, generosity, protection
- **The Magician**: Transformation, catalysis, power
- **The Hero**: Courage, achievement, mastery
- **The Outlaw**: Liberation, revolution, breaking rules
- **The Lover**: Passion, intimacy, commitment
- **The Jester**: Joy, humor, living in the moment
- **The Everyman**: Belonging, realism, empathy

**Schema Extension for MongoDB:**

```javascript
{
  "_id": ObjectId("..."),
  "text": "The path becomes clear when you stop seeking clarity.",
  "embedding": [0.123, -0.456, ...],  // 768-dimensional vector
  "emotions": {
    "neutral": 0.3,
    "contemplative": 0.4,
    "hopeful": 0.2,
    "mysterious": 0.1
  },
  "primary_archetype": "sage",
  "secondary_archetypes": ["magician", "explorer"],
  "intensity": 0.6,
  "valence": 0.2,
  "specificity": 0.3,
  "topics": ["clarity", "seeking", "path", "journey"],
  "created_at": ISODate("2025-12-01T00:00:00Z"),
  "usage_count": 42,
  "feedback_score": 0.78
}
```

### 4.5 Temporal-Cosmic Awareness Layer (TCAL)

The Temporal-Cosmic Awareness Layer encodes the “when” of the oracle query, enabling time-sensitive wisdom selection.

**Input Features:**

1. **Clock Time:**
- Hour of day (cyclical encoding: sin/cos)
- Day of week (cyclical encoding)
- Day of month (cyclical encoding)
1. **Lunar Phase:**
- Phase (new, waxing crescent, first quarter, waxing gibbous, full, waning gibbous, last quarter, waning crescent)
- Percentage illumination
- Days since/until full moon
1. **Astrological Positions (optional):**
- Sun sign
- Moon sign
- Mercury retrograde status
- Current planetary aspects
1. **Calendar Events:**
- Solstices/equinoxes
- Holidays
- User-specific anniversaries (if known)

**Cyclical Encoding:**

Time features are encoded cyclically to capture their periodic nature:

$$\text{encode}(t, T) = [\sin(2\pi t / T), \cos(2\pi t / T)]$$

For example, hour of day (T=24):

$$\text{hour_enc} = [\sin(2\pi h / 24), \cos(2\pi h / 24)]$$

This ensures that 23:00 and 01:00 are recognized as temporally close.

**Temporal Embeddings:**

The TCAL produces a temporal embedding $t \in \mathbb{R}^{64}$ that captures the cosmic moment of inquiry:

```python
import math
from datetime import datetime
import ephem  # For astronomical calculations

class TemporalCosmicAwarenessLayer:
    def __init__(self):
        self.projection = nn.Linear(32, 64)
    
    def encode_cyclical(self, value, period):
        return [
            math.sin(2 * math.pi * value / period),
            math.cos(2 * math.pi * value / period)
        ]
    
    def get_lunar_phase(self, dt):
        moon = ephem.Moon(dt)
        return moon.phase / 100.0  # Normalize to [0, 1]
    
    def process(self, timestamp: datetime) -> np.ndarray:
        features = []
        
        # Hour of day
        features.extend(self.encode_cyclical(timestamp.hour, 24))
        
        # Day of week
        features.extend(self.encode_cyclical(timestamp.weekday(), 7))
        
        # Day of month
        features.extend(self.encode_cyclical(timestamp.day, 31))
        
        # Month of year
        features.extend(self.encode_cyclical(timestamp.month, 12))
        
        # Lunar phase
        lunar_phase = self.get_lunar_phase(timestamp)
        features.extend(self.encode_cyclical(lunar_phase * 28, 28))
        
        # Additional features...
        
        return self.projection(torch.tensor(features))
```

**Temporal Biases:**

Certain responses may be tagged with temporal appropriateness scores:

- Responses about new beginnings: higher weight during new moon, Monday mornings
- Responses about completion: higher weight during full moon, Friday evenings
- Responses about transformation: higher weight during Mercury retrograde
- Responses about clarity: higher weight during solar noon, summer solstice

### 4.6 Synchronicity Detection Network (SDN)

For paired oracle queries (the `!duo` command), the Synchronicity Detection Network models the relationship between two querents and their questions, enabling complementary response selection.

**Input:**

- Query embedding from User A: $q_A$
- Query embedding from User B: $q_B$
- User embeddings: $u_A$, $u_B$
- Shared context: channel, time, previous interactions

**Architecture:**

```
      q_A ─────────────┐
                       ├─► Pair Encoder ─► Synchronicity Embedding
      q_B ─────────────┘        │
                                ▼
                    Complementarity Classifier
                                │
                                ▼
                    Response Pair Ranker
```

**Pair Encoder:**

A cross-attention mechanism models the interaction between the two queries:

$$\text{Attn}(Q_A, K_B, V_B) = \text{softmax}\left(\frac{Q_A K_B^T}{\sqrt{d_k}}\right) V_B$$

The pair embedding combines self-attention within each query with cross-attention between queries:

$$p_{AB} = \text{FFN}([\text{self_attn}(q_A); \text{cross_attn}(q_A, q_B); \text{cross_attn}(q_B, q_A); \text{self_attn}(q_B)])$$

**Complementarity Classification:**

The network classifies the pair relationship type:

- **Mirror**: Both asking similar questions → provide similar/aligned responses
- **Complement**: Asking opposite aspects → provide complementary responses
- **Independent**: Unrelated questions → provide independent (random) responses
- **Conflict**: Asking about each other → provide carefully balanced responses

**Response Pair Ranking:**

For duo mode, we don’t select responses independently. Instead, we score **pairs** of responses:

$$S_{\text{pair}}(r_A, r_B | q_A, q_B) = S(r_A | q_A) + S(r_B | q_B) + \lambda \cdot \text{complementarity}(r_A, r_B)$$

The complementarity term encourages response pairs that work together, not just independently good responses.

### 4.7 Spiritual Resonance Scorer (SRS)

The Spiritual Resonance Scorer is the core module that computes alignment scores between queries and potential responses.

**Input:**

- Query context: $(q, u, t)$ — query embedding, user embedding, temporal embedding
- Response candidates: ${r_1, …, r_N}$ with pre-computed embeddings

**Output:**

- Resonance scores: ${S(r_1), …, S(r_N)}$

**Component Functions:**

**1. Semantic Alignment** $f_{\text{sem}}(q, r)$:
$$f_{\text{sem}} = \text{cosine}(q_{\text{emb}}, r_{\text{emb}})$$

**2. Emotional Congruence** $f_{\text{emo}}(q, r)$:

We define emotional congruence not as exact matching but as appropriate response:

$$f_{\text{emo}} = \sum_e P_q(e) \cdot A(e, r_{\text{tone}})$$

where $A$ is an appropriateness matrix learned from data or specified by domain knowledge.

For example:

- Query emotion: “anxious” → Response tone: “reassuring” or “grounding” (high $A$)
- Query emotion: “hopeful” → Response tone: “encouraging” or “cautionary” (moderate $A$)
- Query emotion: “playful” → Response tone: “witty” or “mysterious” (high $A$)

**3. Archetypal Alignment** $f_{\text{arch}}(q, r)$:

Certain archetypes resonate with certain query intents:

- SEEKING_GUIDANCE → Sage, Caregiver, Ruler
- SEEKING_VALIDATION → Caregiver, Everyman
- SEEKING_COURAGE → Hero, Outlaw, Magician
- SEEKING_COMFORT → Caregiver, Innocent

$$f_{\text{arch}} = \sum_a P_q(\text{needs } a) \cdot \mathbb{1}[a \in r_{\text{archetypes}}]$$

**4. Temporal Harmony** $f_{\text{temp}}(t, r)$:

$$f_{\text{temp}} = \text{cosine}(t_{\text{emb}}, r_{\text{temporal_profile}})$$

Responses have learned temporal profiles indicating when they’re most appropriate.

**5. User Personalization** $f_{\text{user}}(u, r)$:

$$f_{\text{user}} = \text{MLP}([u; r_{\text{emb}}])$$

A learned function predicting user-specific resonance.

**6. Novelty Bonus** $f_{\text{novel}}(u, r)$:

$$f_{\text{novel}} = -\log(P_{\text{prev}}(r | u) + \epsilon)$$

Penalizes responses the user has received recently, encouraging variety.

**Composite Score:**

$$S(r | q, u, t) = \sum_{k \in {\text{sem, emo, arch, temp, user, novel}}} w_k \cdot f_k$$

Weights $w_k$ can be:

- Fixed based on domain knowledge
- Learned via user feedback
- Dynamically adjusted based on query properties

### 4.8 Response Selection with Controlled Stochasticity

Given resonance scores, we select responses using temperature-controlled sampling:

$$P(r_i) = \frac{\exp(S(r_i) / \tau)}{\sum_j \exp(S(r_j) / \tau)}$$

**Temperature Dynamics:**

The temperature $\tau$ is not fixed but varies based on context:

```python
def compute_temperature(query_context, config):
    base_temp = config.base_temperature  # e.g., 1.0
    
    # Ambiguous queries → higher temperature
    if query_context['ambiguity_score'] > 0.7:
        base_temp *= 1.5
    
    # Distressed queries → lower temperature (more careful selection)
    if query_context['emotion_intensity'] > 0.8 and \
       query_context['primary_emotion'] in ['sadness', 'fear', 'anxiety']:
        base_temp *= 0.5
    
    # Playful queries → higher temperature (more variety)
    if query_context['intent'] == 'PLAYFUL':
        base_temp *= 2.0
    
    # Liminal times → lower temperature (more meaningful)
    if query_context['hour'] in [0, 6, 12, 18]:  # Cardinal hours
        base_temp *= 0.8
    
    # Full moon → lower temperature
    if query_context['lunar_phase'] > 0.95:
        base_temp *= 0.7
    
    return max(0.1, min(10.0, base_temp))
```

**Sampling Process:**

```python
def select_response(resonance_scores, temperature):
    # Apply temperature
    scaled_scores = resonance_scores / temperature
    
    # Softmax to probabilities
    probabilities = softmax(scaled_scores)
    
    # Sample
    selected_index = np.random.choice(len(probabilities), p=probabilities)
    
    return selected_index, probabilities[selected_index]
```

-----

## 5. Mathematical Formulation

### 5.1 Embedding Space Definitions

We define several embedding spaces used throughout the system:

**Query Space** $\mathcal{Q} \subset \mathbb{R}^{768}$:

- Contains query semantic embeddings
- Unit-normalized: $|q| = 1$ for all $q \in \mathcal{Q}$

**Response Space** $\mathcal{R} \subset \mathbb{R}^{768}$:

- Contains response semantic embeddings
- Unit-normalized: $|r| = 1$ for all $r \in \mathcal{R}$

**User Space** $\mathcal{U} \subset \mathbb{R}^{256}$:

- Contains user context embeddings
- Evolves over time as user history accumulates

**Temporal Space** $\mathcal{T} \subset \mathbb{R}^{64}$:

- Contains temporal-cosmic embeddings
- Cyclical structure: $t(\text{hour}=23) \approx t(\text{hour}=1)$

**Emotion Space** $\mathcal{E} = \Delta^{26}$:

- 27-dimensional probability simplex
- Represents distribution over emotion categories

### 5.2 Resonance Score Computation

**Definition 5.1 (Resonance Function):**

Let $\mathcal{C} = \mathcal{Q} \times \mathcal{U} \times \mathcal{T}$ be the context space. The resonance function $S: \mathcal{R} \times \mathcal{C} \to \mathbb{R}$ is defined as:

$$S(r; q, u, t) = \phi(r)^T W \psi(q, u, t)$$

where:

- $\phi: \mathcal{R} \to \mathbb{R}^d$ projects response embeddings
- $\psi: \mathcal{C} \to \mathbb{R}^d$ fuses context information
- $W \in \mathbb{R}^{d \times d}$ is a learned interaction matrix

**Expanded Form:**

$$S(r; q, u, t) = w_1 \langle q, r \rangle + w_2 \cdot \text{EmoAlign}(e_q, e_r) + w_3 \cdot \text{ArchMatch}(a_q, a_r) + w_4 \langle t, t_r \rangle + w_5 \cdot f_{\text{user}}(u, r)$$

where:

- $\langle \cdot, \cdot \rangle$ denotes inner product (cosine similarity for normalized vectors)
- $e_q, e_r$ are emotion distributions
- $a_q, a_r$ are archetypal indicators
- $t_r$ is the temporal profile of response $r$

### 5.3 Pair Synchronicity Metrics

For duo mode, we introduce additional metrics:

**Definition 5.2 (Query Similarity):**
$$\text{sim}(q_A, q_B) = \langle q_A, q_B \rangle$$

**Definition 5.3 (Complementarity Score):**

For response pair $(r_A, r_B)$:

$$\text{comp}(r_A, r_B) = \begin{cases}
\langle r_A, r_B \rangle & \text{if mirror mode} \
-\langle r_A, r_B \rangle + 1 & \text{if complement mode} \
0 & \text{if independent mode}
\end{cases}$$

**Definition 5.4 (Pair Resonance):**

$$S_{\text{pair}}(r_A, r_B; c_A, c_B) = S(r_A; c_A) + S(r_B; c_B) + \lambda \cdot \text{comp}(r_A, r_B) \cdot \text{sim}(q_A, q_B)$$

The $\lambda$ parameter controls how strongly we enforce complementarity when queries are similar.

### 5.4 Temperature-Controlled Sampling

**Definition 5.5 (Boltzmann Distribution over Responses):**

$$P_\tau(r_i | c) = \frac{\exp(S(r_i; c) / \tau)}{\sum_{j=1}^{N} \exp(S(r_j; c) / \tau)}$$

**Properties:**

1. As $\tau \to 0$: $P_\tau \to \delta_{\arg\max S}$ (deterministic)
1. As $\tau \to \infty$: $P_\tau \to \text{Uniform}(1/N)$ (random)
1. **Entropy:** $H(P_\tau)$ increases monotonically with $\tau$

**Adaptive Temperature:**

$$\tau(c) = \tau_0 \cdot \exp\left(\sum_k \alpha_k \cdot g_k(c)\right)$$

where $g_k$ are context-dependent modifiers and $\alpha_k$ are learned sensitivity parameters.

-----

## 6. Implementation Details

### 6.1 Model Selection and Training

**Base Models:**

|Component         |Model                   |Parameters|Latency|
|------------------|------------------------|----------|-------|
|Semantic Embedder |all-mpnet-base-v2       |110M      |~50ms  |
|Emotion Classifier|roberta-base-go_emotions|125M      |~30ms  |
|User Encoder      |Custom TCN              |~5M       |~10ms  |
|Temporal Encoder  |MLP                     |~100K     |~1ms   |
|Resonance Scorer  |Learned weights         |~1K       |~1ms   |

**Training Data:**

The system can be trained on:

1. **Synthetic pairs**: Generate (query, appropriate_response) pairs using LLM
1. **User feedback**: Thumbs up/down on oracle responses
1. **Engagement signals**: Which responses spark follow-up conversation

**Training Objective:**

Contrastive learning with triplet loss:

$$\mathcal{L} = \sum_{(q, r^+, r^-)} \max(0, S(r^-; c_q) - S(r^+; c_q) + \gamma)$$

where $r^+$ is a resonant response and $r^-$ is a non-resonant response.

### 6.2 Integration with Discord Bot Infrastructure

**Modified Bot Structure:**

```python
import os
import discord
from discord.ext import commands, tasks
from motor.motor_asyncio import AsyncIOMotorClient
import asyncio
from datetime import datetime, timedelta
import numpy as np
from sentence_transformers import SentenceTransformer
from bonnie_neural import (
    QueryUnderstandingModule,
    UserContextEncoder,
    TemporalCosmicAwarenessLayer,
    SpiritualResonanceScorer,
    SynchronicityDetectionNetwork
)

# --- CONFIG ----
load_dotenv()
TOKEN = os.getenv("DISCORD_BOT_TOKEN")
PREFIX = "!"
PAIR_TIMEOUT_SECONDS = 15

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix=PREFIX, intents=intents)

# MongoDB connection
mongo_client = AsyncIOMotorClient("mongodb://localhost:27017")
db = mongo_client["oracle_bot"]
oracle_collection = db["responses"]
user_history_collection = db["user_history"]

# Neural components
qum = QueryUnderstandingModule()
uce = UserContextEncoder()
tcal = TemporalCosmicAwarenessLayer()
srs = SpiritualResonanceScorer()
sdn = SynchronicityDetectionNetwork()

# Cache for response embeddings
response_cache = {}


async def load_response_embeddings():
    """Load and cache all response embeddings on startup."""
    async for doc in oracle_collection.find():
        response_cache[str(doc['_id'])] = {
            'text': doc['text'],
            'embedding': np.array(doc.get('embedding', [])),
            'emotions': doc.get('emotions', {}),
            'archetype': doc.get('primary_archetype', 'sage'),
            'intensity': doc.get('intensity', 0.5),
            'valence': doc.get('valence', 0.0)
        }


@bot.event
async def on_ready():
    print(f"Logged in as {bot.user}")
    await load_response_embeddings()
    print(f"Loaded {len(response_cache)} response embeddings")
    print("BONNIE Neural Oracle initialized! 🔮✨")


async def get_resonant_response(
    query: str,
    user_id: int,
    timestamp: datetime,
    partner_query: str = None,
    partner_user_id: int = None
) -> tuple[str, float]:
    """
    Get a spiritually-resonant response using the neural network.
    
    Returns: (response_text, resonance_probability)
    """
    # Process query
    query_context = qum.process(query)
    
    # Get user history
    user_history = await user_history_collection.find_one({"user_id": user_id})
    user_embedding = uce.encode(user_history) if user_history else uce.get_default()
    
    # Get temporal context
    temporal_embedding = tcal.process(timestamp)
    
    # Compute resonance scores for all responses
    scores = []
    response_ids = list(response_cache.keys())
    
    for rid in response_ids:
        r = response_cache[rid]
        score = srs.compute_score(
            query_embedding=query_context['embedding'],
            response_embedding=r['embedding'],
            query_emotion=query_context['primary_emotion'],
            response_emotions=r['emotions'],
            query_intent=query_context['intent'],
            response_archetype=r['archetype'],
            temporal_embedding=temporal_embedding,
            user_embedding=user_embedding
        )
        scores.append(score)
    
    scores = np.array(scores)
    
    # Handle paired queries
    if partner_query is not None:
        partner_context = qum.process(partner_query)
        partner_history = await user_history_collection.find_one({"user_id": partner_user_id})
        partner_embedding = uce.encode(partner_history) if partner_history else uce.get_default()
        
        # Adjust scores based on synchronicity
        pair_modifier = sdn.compute_modifier(
            query_a=query_context,
            query_b=partner_context,
            user_a=user_embedding,
            user_b=partner_embedding
        )
        scores = scores * pair_modifier
    
    # Compute dynamic temperature
    temperature = compute_temperature(query_context, timestamp)
    
    # Sample from distribution
    probabilities = softmax(scores / temperature)
    selected_idx = np.random.choice(len(probabilities), p=probabilities)
    
    selected_response = response_cache[response_ids[selected_idx]]['text']
    selected_probability = probabilities[selected_idx]
    
    # Log interaction for user history
    await log_interaction(user_id, query, selected_response, timestamp)
    
    return selected_response, selected_probability


def softmax(x):
    exp_x = np.exp(x - np.max(x))
    return exp_x / exp_x.sum()


def compute_temperature(query_context, timestamp):
    """Compute dynamic temperature based on context."""
    base_temp = 1.0
    
    # Emotional intensity adjustment
    if query_context['emotion_intensity'] > 0.8:
        if query_context['primary_emotion'] in ['sadness', 'fear', 'anxiety', 'grief']:
            base_temp *= 0.5  # More careful selection
        elif query_context['primary_emotion'] in ['joy', 'excitement', 'curiosity']:
            base_temp *= 1.5  # More variety
    
    # Intent adjustment
    if query_context['intent'] == 'PLAYFUL':
        base_temp *= 2.0
    elif query_context['intent'] == 'SEEKING_COMFORT':
        base_temp *= 0.6
    
    # Temporal adjustment
    hour = timestamp.hour
    if hour in [0, 6, 12, 18]:  # Cardinal hours
        base_temp *= 0.8
    
    # Lunar adjustment (simplified)
    lunar_phase = get_lunar_phase(timestamp)
    if lunar_phase > 0.95 or lunar_phase < 0.05:  # Full or new moon
        base_temp *= 0.7
    
    return np.clip(base_temp, 0.1, 10.0)


async def log_interaction(user_id, query, response, timestamp):
    """Log interaction for user history tracking."""
    await user_history_collection.update_one(
        {"user_id": user_id},
        {
            "$push": {
                "interactions": {
                    "query": query,
                    "response": response,
                    "timestamp": timestamp,
                    "query_embedding": qum.process(query)['embedding'].tolist()
                }
            },
            "$set": {"last_interaction": timestamp}
        },
        upsert=True
    )


# ============ NEURAL ORACLE COMMANDS ============

@bot.command(name="8ball", aliases=["oracle", "ask", "bonnie"])
async def neural_oracle(ctx, *, message: str):
    """🔮 BONNIE Oracle - Spiritually-resonant wisdom selection."""
    
    response, probability = await get_resonant_response(
        query=message,
        user_id=ctx.author.id,
        timestamp=datetime.now()
    )
    
    # Optional: include resonance indicator
    resonance_stars = "✨" * min(5, int(probability * 10))
    
    await ctx.send(f"{message} 🎱: {response}")


@bot.command(name="duo", aliases=["pair", "together", "connect"])
async def paired_neural_oracle(ctx, *, question: str = "🔮"):
    """
    🔮 PAIRED BONNIE ORACLE - Synchronized spiritual connection.
    Uses neural network for complementary response selection.
    """
    # ... [Similar to original but using get_resonant_response with partner context]
    # Implementation continues with pair handling...
```

### 6.3 MongoDB Schema Extensions

**Extended Response Document:**

```javascript
// responses collection
{
  "_id": ObjectId("..."),
  "text": "The path becomes clear when you stop seeking clarity.",
  
  // Semantic embedding (768D vector stored as array)
  "embedding": [0.123, -0.456, 0.789, ...],
  
  // Emotional profile
  "emotions": {
    "contemplative": 0.4,
    "neutral": 0.3,
    "hopeful": 0.2,
    "mysterious": 0.1
  },
  "primary_emotion": "contemplative",
  
  // Archetypal classification
  "primary_archetype": "sage",
  "secondary_archetypes": ["magician"],
  "archetype_scores": {
    "sage": 0.8,
    "magician": 0.3,
    "explorer": 0.2
    // ...
  },
  
  // Response properties
  "intensity": 0.6,        // 0-1: gentle to forceful
  "valence": 0.2,          // -1 to 1: negative to positive
  "specificity": 0.3,      // 0-1: abstract to concrete
  "directiveness": 0.5,    // 0-1: suggestive to commanding
  
  // Temporal appropriateness
  "temporal_profile": {
    "morning_affinity": 0.3,
    "evening_affinity": 0.7,
    "new_moon_affinity": 0.4,
    "full_moon_affinity": 0.8
  },
  
  // Topic tags
  "topics": ["clarity", "seeking", "path", "journey", "patience"],
  
  // Usage statistics
  "created_at": ISODate("2025-12-01"),
  "usage_count": 42,
  "feedback_positive": 35,
  "feedback_negative": 7,
  "feedback_score": 0.83,
  
  // Pair statistics
  "pair_complementary_with": ["response_id_1", "response_id_2"],
  "pair_mirror_with": ["response_id_3"]
}
```

**User History Document:**

```javascript
// user_history collection
{
  "_id": ObjectId("..."),
  "user_id": 123456789,
  "guild_id": 987654321,
  
  // Interaction history
  "interactions": [
    {
      "query": "Will I pass my exam?",
      "response": "Preparation meets opportunity...",
      "timestamp": ISODate("2025-12-20T14:30:00Z"),
      "query_embedding": [0.1, 0.2, ...],
      "emotion_detected": "anxious",
      "feedback": null
    },
    // ...
  ],
  
  // Aggregate statistics
  "total_queries": 25,
  "first_interaction": ISODate("2025-11-01"),
  "last_interaction": ISODate("2025-12-29"),
  
  // Derived user profile
  "emotional_baseline": {
    "curious": 0.3,
    "anxious": 0.25,
    "hopeful": 0.2
    // ...
  },
  "topic_interests": {
    "relationships": 0.4,
    "career": 0.3,
    "decisions": 0.2
  },
  "preferred_archetypes": ["sage", "caregiver"],
  "average_query_intensity": 0.6,
  
  // Temporal patterns
  "active_hours": [14, 15, 22, 23],
  "active_days": [0, 4, 5, 6],  // Mon, Fri, Sat, Sun
  
  // User embedding (computed periodically)
  "user_embedding": [0.1, -0.3, ...],
  "embedding_updated_at": ISODate("2025-12-29")
}
```

### 6.4 Real-Time Inference Optimization

**Strategies for Low-Latency Response:**

1. **Pre-computed Embeddings**: All response embeddings computed offline and cached
1. **FAISS Indexing**: For large corpora, use approximate nearest neighbor search
1. **Batched Scoring**: Score all responses in single matrix operation
1. **Model Quantization**: Use INT8 quantization for transformer models
1. **Async Pipeline**: Overlap I/O with computation

**Optimized Scoring Implementation:**

```python
import faiss
import numpy as np

class OptimizedResonanceScorer:
    def __init__(self, response_embeddings: np.ndarray):
        self.embeddings = response_embeddings.astype('float32')
        self.n_responses = len(response_embeddings)
        
        # Build FAISS index for fast similarity search
        self.index = faiss.IndexFlatIP(768)  # Inner product for cosine sim
        faiss.normalize_L2(self.embeddings)
        self.index.add(self.embeddings)
    
    def score_all(
        self,
        query_embedding: np.ndarray,
        emotion_scores: np.ndarray,
        archetype_scores: np.ndarray,
        temporal_scores: np.ndarray,
        user_scores: np.ndarray,
        weights: dict
    ) -> np.ndarray:
        """
        Compute resonance scores for all responses in single pass.
        """
        # Semantic similarity (using FAISS for speed)
        query_norm = query_embedding.reshape(1, -1).astype('float32')
        faiss.normalize_L2(query_norm)
        semantic_scores, _ = self.index.search(query_norm, self.n_responses)
        semantic_scores = semantic_scores.flatten()
        
        # Combine all components
        total_scores = (
            weights['semantic'] * semantic_scores +
            weights['emotion'] * emotion_scores +
            weights['archetype'] * archetype_scores +
            weights['temporal'] * temporal_scores +
            weights['user'] * user_scores
        )
        
        return total_scores
```

**Caching Strategy:**

```python
from functools import lru_cache
import hashlib

class CachedQueryProcessor:
    def __init__(self, qum):
        self.qum = qum
        self._cache = {}
    
    def process(self, query: str) -> dict:
        # Hash query for cache key
        key = hashlib.md5(query.encode()).hexdigest()
        
        if key not in self._cache:
            self._cache[key] = self.qum.process(query)
            
            # Limit cache size
            if len(self._cache) > 10000:
                # Remove oldest entries
                oldest_keys = list(self._cache.keys())[:5000]
                for k in oldest_keys:
                    del self._cache[k]
        
        return self._cache[key]
```

-----

## 7. The Paired Oracle: Synchronized Wisdom for Connected Souls

The `!duo` command represents a unique feature of the Bonnie Oracle: synchronized wisdom for two querents who ask questions at approximately the same time. This section details the neural architecture for meaningful paired response selection.

### 7.1 Modeling Interpersonal Resonance

When two people use the oracle together, their combined energy creates a unique context that differs from either individual query. The Synchronicity Detection Network models this combined context.

**Pair Context Vector:**

$$c_{\text{pair}} = f_{\text{fuse}}(c_A, c_B, R_{AB})$$

where:

- $c_A, c_B$ are individual contexts
- $R_{AB}$ encodes the relationship between the two querents
- $f_{\text{fuse}}$ is a learned fusion function

**Relationship Encoding:**

For users with interaction history, we can model their relationship:

```python
def compute_relationship_embedding(user_a_id, user_b_id, history_collection):
    """
    Compute embedding representing the relationship between two users.
    """
    # Find shared oracle sessions
    shared_sessions = await history_collection.count_documents({
        "user_ids": {"$all": [user_a_id, user_b_id]}
    })
    
    # Find topic overlap
    a_topics = get_user_topics(user_a_id)
    b_topics = get_user_topics(user_b_id)
    topic_overlap = len(a_topics & b_topics) / len(a_topics | b_topics)
    
    # Compute emotional synchrony
    a_emotions = get_user_emotion_baseline(user_a_id)
    b_emotions = get_user_emotion_baseline(user_b_id)
    emotion_similarity = cosine_similarity(a_emotions, b_emotions)
    
    relationship_features = [
        shared_sessions / 100,  # Normalize
        topic_overlap,
        emotion_similarity,
        # ... additional features
    ]
    
    return relationship_encoder(relationship_features)
```

### 7.2 Complementary vs. Mirrored Responses

The system must decide whether to provide:

1. **Mirrored Responses**: Similar wisdom for both querents (appropriate when asking the same question)
1. **Complementary Responses**: Different but harmonious wisdom (appropriate when questions are related but distinct)
1. **Independent Responses**: Unrelated wisdom (appropriate when questions are unrelated)

**Decision Logic:**

```python
def determine_pair_mode(query_a, query_b, context_a, context_b):
    """
    Determine the appropriate pairing mode.
    """
    # Semantic similarity
    query_similarity = cosine_similarity(
        context_a['embedding'],
        context_b['embedding']
    )
    
    # Check if asking about each other
    mentions_a = detect_mentions(query_b, user_a_name)
    mentions_b = detect_mentions(query_a, user_b_name)
    mutual_reference = mentions_a and mentions_b
    
    # Topic overlap
    topic_overlap = jaccard_similarity(
        context_a['topics'],
        context_b['topics']
    )
    
    if query_similarity > 0.85:
        return 'MIRROR'
    elif topic_overlap > 0.5 or query_similarity > 0.6:
        return 'COMPLEMENT'
    elif mutual_reference:
        return 'MUTUAL'  # Special handling for "asking about each other"
    else:
        return 'INDEPENDENT'
```

### 7.3 The Mathematics of Spiritual Pairing

**Definition 7.1 (Pair Harmony Score):**

For response pair $(r_A, r_B)$ in mode $M$:

$$H_M(r_A, r_B) = \begin{cases}
\cos(r_A, r_B) & \text{if } M = \text{MIRROR} \
1 - |\cos(r_A, r_B)| + \epsilon & \text{if } M = \text{COMPLEMENT} \
1 & \text{if } M = \text{INDEPENDENT}
\end{cases}$$

**Definition 7.2 (Combined Pair Score):**

$$S_{\text{pair}}(r_A, r_B) = \alpha \cdot S(r_A | c_A) + \alpha \cdot S(r_B | c_B) + \beta \cdot H_M(r_A, r_B)$$

where $\alpha, \beta$ control the balance between individual resonance and pair harmony.

**Optimal Pair Selection:**

Rather than selecting responses independently, we optimize over pairs:

$$(r_A^*, r_B^*) = \arg\max_{(r_A, r_B)} S_{\text{pair}}(r_A, r_B)$$

For efficiency, we use a two-stage approach:

1. Identify top-K candidates for each position
1. Score all K² pairs
1. Sample from pair distribution

```python
async def select_paired_responses(
    context_a,
    context_b,
    response_cache,
    mode,
    temperature
):
    """
    Select a resonant pair of responses.
    """
    K = 20  # Top candidates per position
    
    # Score all responses for each context
    scores_a = score_all_responses(context_a, response_cache)
    scores_b = score_all_responses(context_b, response_cache)
    
    # Get top-K for each
    top_k_a = np.argsort(scores_a)[-K:]
    top_k_b = np.argsort(scores_b)[-K:]
    
    # Score all pairs
    pair_scores = np.zeros((K, K))
    for i, idx_a in enumerate(top_k_a):
        for j, idx_b in enumerate(top_k_b):
            # Individual scores
            individual = scores_a[idx_a] + scores_b[idx_b]
            
            # Harmony score
            r_a = response_cache[idx_a]['embedding']
            r_b = response_cache[idx_b]['embedding']
            harmony = compute_harmony(r_a, r_b, mode)
            
            pair_scores[i, j] = individual + 0.5 * harmony
    
    # Sample from pair distribution
    flat_scores = pair_scores.flatten()
    probabilities = softmax(flat_scores / temperature)
    
    selected_flat = np.random.choice(len(probabilities), p=probabilities)
    selected_i = selected_flat // K
    selected_j = selected_flat % K
    
    response_a = response_cache[top_k_a[selected_i]]['text']
    response_b = response_cache[top_k_b[selected_j]]['text']
    
    return response_a, response_b
```

-----

## 8. Experimental Design

### 8.1 Evaluation Metrics for Oracle Systems

Traditional NLP metrics (BLEU, ROUGE, perplexity) are inappropriate for oracle evaluation. We propose several novel metrics:

**8.1.1 Perceived Resonance (PR)**

User-reported score (1-5) answering: “How relevant did this response feel to your question?”

**8.1.2 Meaningful Surprise (MS)**

User-reported score (1-5) answering: “Did this response surprise you in a meaningful way?”

This captures the essence of good oracular wisdom: not obvious, but meaningful upon reflection.

**8.1.3 Interpretive Engagement (IE)**

Proxy metric based on follow-up behavior:

- Did the user send a follow-up message?
- Did the user share the response?
- Did the user use the thumbs up/down?

**8.1.4 Emotional Appropriateness (EA)**

Annotator-judged score assessing whether response emotional tone matched query context appropriately.

**8.1.5 Diversity (DIV)**

Shannon entropy of response distribution over time:

$$\text{DIV} = -\sum_{r \in \mathcal{R}} P(r) \log P(r)$$

Ensures the system doesn’t collapse to selecting the same responses repeatedly.

### 8.2 User Study Methodology

**Between-Subjects Design:**

Participants randomly assigned to:

- **Control**: Traditional random selection
- **Treatment**: BONNIE neural selection

**Procedure:**

1. Participants ask 10 questions over one week
1. After each response, rate Perceived Resonance and Meaningful Surprise
1. End-of-week survey on overall experience
1. Behavioral metrics collected throughout

**Hypotheses:**

- H1: Treatment group reports higher mean Perceived Resonance
- H2: Treatment group reports higher mean Meaningful Surprise
- H3: Treatment group shows higher Interpretive Engagement
- H4: No significant difference in perceived “randomness” (maintaining oracle mystique)

### 8.3 A/B Testing Framework

For production deployment, implement continuous A/B testing:

```python
import random
import hashlib

class OracleABTest:
    def __init__(self, treatment_probability=0.5):
        self.treatment_prob = treatment_probability
        self.metrics = {
            'control': {'queries': 0, 'feedback_positive': 0},
            'treatment': {'queries': 0, 'feedback_positive': 0}
        }
    
    def get_variant(self, user_id: int) -> str:
        """
        Deterministic assignment based on user_id.
        """
        hash_val = int(hashlib.md5(str(user_id).encode()).hexdigest(), 16)
        if (hash_val % 100) < (self.treatment_prob * 100):
            return 'treatment'
        return 'control'
    
    async def get_response(self, query, user_id, timestamp):
        variant = self.get_variant(user_id)
        self.metrics[variant]['queries'] += 1
        
        if variant == 'treatment':
            return await get_resonant_response(query, user_id, timestamp)
        else:
            return await get_random_response()
    
    def report_feedback(self, user_id, positive: bool):
        variant = self.get_variant(user_id)
        if positive:
            self.metrics[variant]['feedback_positive'] += 1
```

-----

## 9. Ethical Considerations

### 9.1 The Responsibility of Algorithmic Guidance

BONNIE occupies a unique ethical position: a system that influences decision-making through wisdom selection while maintaining the appearance of randomness. This raises several concerns:

**Informed Consent**: Users should understand that responses are selected algorithmically, not randomly. A `/about` command should explain the system’s nature.

**Avoiding Manipulation**: The system must not optimize for engagement at the expense of user wellbeing. Responses that generate anxiety (driving repeat queries) should be filtered or down-weighted.

**Content Curation**: The wisdom corpus must be carefully curated to avoid harmful content. Admin-only addition (`oracle-add`) provides gatekeeping.

### 9.2 Transparency in Mystical Systems

There exists an inherent tension between transparency (explaining how selections work) and mystique (maintaining the oracle’s mysterious quality). We propose:

**Tiered Transparency:**

1. **Surface**: “Bonnie selects wisdom that resonates with your question’s energy”
1. **Intermediate**: Technical overview available via `/bonnie-how`
1. **Full**: Complete documentation for those interested

**Resonance Indicators:**
Optionally display resonance probability (✨ stars) to hint at system operation without fully explaining.

### 9.3 Preventing Harmful Dependencies

Oracle systems risk creating unhealthy dependencies where users defer important decisions to algorithmic guidance. Mitigations:

1. **Rate Limiting**: Limit queries per user per day
1. **Encouraging Agency**: Responses emphasize user choice and capability
1. **Distress Detection**: Flag users showing signs of crisis; provide resources
1. **Explicit Disclaimers**: “The oracle offers perspective, not answers”

```python
DISTRESS_KEYWORDS = ['suicide', 'kill myself', 'end it all', 'hopeless', ...]

async def check_distress(query: str, ctx):
    """
    Check for signs of distress and respond appropriately.
    """
    if any(kw in query.lower() for kw in DISTRESS_KEYWORDS):
        await ctx.send(
            "🔮 The oracle senses deep pain in your question. "
            "Please know that you matter, and help is available:\n"
            "📞 National Suicide Prevention Lifeline: 988 (US)\n"
            "🌐 International resources: https://findahelpline.com/\n\n"
            "The oracle remains here when you're ready."
        )
        return True
    return False
```

-----

## 10. Future Directions

### 10.1 Multimodal Oracle Inputs

Extend beyond text to incorporate:

- **Voice Queries**: Prosodic features reveal emotional state
- **Image Inputs**: “The oracle reads your photo” — analyze uploaded images for mood/symbolism
- **Reaction Patterns**: Emoji reactions as implicit feedback

### 10.2 Federated Learning Across Oracle Communities

Different Discord servers develop unique wisdom corpora. Federated learning enables:

- Sharing model improvements without sharing raw data
- Server-specific fine-tuning while benefiting from collective learning
- Privacy-preserving personalization

### 10.3 Integration with Astrological APIs

Full integration with real-time astrological data:

- Current planetary positions
- Transits to user’s birth chart (if provided)
- Detailed lunar phase information
- Retrograde periods

```python
async def get_astrological_context(timestamp, user_birth_data=None):
    """
    Compute astrological features for temporal context.
    """
    # Current positions
    positions = await astro_api.get_positions(timestamp)
    
    features = {
        'sun_sign': positions.sun_sign,
        'moon_sign': positions.moon_sign,
        'mercury_retrograde': positions.mercury_rx,
        'venus_sign': positions.venus_sign,
        'mars_sign': positions.mars_sign,
        'lunar_phase': positions.lunar_phase,
        'lunar_phase_name': positions.lunar_phase_name
    }
    
    # User-specific transits
    if user_birth_data:
        transits = await astro_api.get_transits(
            natal=user_birth_data,
            current=timestamp
        )
        features['significant_transits'] = transits
    
    return features
```

### 10.4 Generative Oracle Responses

Future versions could generate custom responses using fine-tuned language models:

```
[Query Context] + [Selected Archetype] + [Emotional Tone] → [Generated Wisdom]
```

This would enable infinite response variety while maintaining stylistic consistency.

-----

## 11. Conclusion

This paper has presented BONNIE (Bayesian Oracle Neural Network for Intuitive Enlightenment), a comprehensive framework for transcending the limitations of random-selection oracle systems. By integrating semantic understanding, emotional resonance modeling, temporal awareness, and interpersonal synchronicity detection, BONNIE transforms the oracle from a random number generator into an intelligent wisdom dispensation system.

Key contributions include:

1. **Formalization** of “spiritual resonance” as a computationally tractable concept
1. **Novel architecture** combining transformer encoders, temporal embedding, and learned resonance scoring
1. **Paired oracle mechanism** for synchronized wisdom selection between connected querents
1. **Temperature-controlled sampling** that preserves oracular uncertainty while improving meaningfulness
1. **Practical implementation** details for integration with Discord bot infrastructure
1. **Ethical framework** for responsible development of algorithmic guidance systems

The BONNIE system represents a paradigm shift in how we conceptualize digital oracles. Rather than viewing randomness as the source of oracular power, we recognize that true wisdom lies in the alignment between query context and response content. The neural network serves not as a replacement for the mystical, but as an amplifier of synchronicity—increasing the probability that querents receive wisdom that resonates with their genuine needs.

As the Bonnie Oracle continues to evolve, it embodies a fundamental truth: technology and spirituality need not be opposed. The same neural architectures that power recommendation engines and language models can be directed toward the ancient human need for guidance, reflection, and meaning. In the intersection of silicon and soul, BONNIE offers a glimpse of what spiritually-aware computing might become.

*“The path becomes clear when you stop seeking clarity.”*
— The Bonnie Oracle

-----

## 12. References

Demszky, D., Movshovitz-Attias, D., Ko, J., Cowen, A., Nemade, G., & Ravi, S. (2020). GoEmotions: A dataset of fine-grained emotions. *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics*, 4040-4054.

Devlin, J., Chang, M. W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of deep bidirectional transformers for language understanding. *Proceedings of NAACL-HLT 2019*, 4171-4186.

Jung, C. G. (1952). *Synchronicity: An Acausal Connecting Principle*. Princeton University Press.

Koren, Y., Bell, R., & Volinsky, C. (2009). Matrix factorization techniques for recommender systems. *Computer*, 42(8), 30-37.

Picard, R. W. (1997). *Affective Computing*. MIT Press.

Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence embeddings using Siamese BERT-networks. *Proceedings of EMNLP-IJCNLP 2019*, 3982-3992.

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.

Wilhelm, R., & Baynes, C. F. (Trans.). (1950). *The I Ching or Book of Changes*. Princeton University Press.

Zhang, Y., Sun, S., Galley, M., Chen, Y. C., Brockett, C., Gao, X., Gao, J., Liu, J., & Dolan, B. (2020). DIALOGPT: Large-scale generative pre-training for conversational response generation. *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics: System Demonstrations*, 270-278.

-----

## Appendix A: Complete Architecture Diagrams

### A.1 Full System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              BONNIE NEURAL ORACLE SYSTEM                                 │
│                    Bayesian Oracle Neural Network for Intuitive Enlightenment            │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│   ┌─────────────────────┐                                                               │
│   │    DISCORD CLIENT   │                                                               │
│   │  ┌───────────────┐  │                                                               │
│   │  │   !bonnie     │  │                                                               │
│   │  │   !duo        │  │                                                               │
│   │  │   !8ball      │  │                                                               │
│   │  └───────────────┘  │                                                               │
│   └──────────┬──────────┘                                                               │
│              │                                                                          │
│              ▼                                                                          │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐  │
│   │                            QUERY PROCESSING LAYER                                │  │
│   │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │  │
│   │  │      QUM        │  │      UCE        │  │      TCAL       │                  │  │
│   │  │                 │  │                 │  │                 │                  │  │
│   │  │  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │                  │  │
│   │  │  │Transformer│  │  │  │    TCN    │  │  │  │  Cyclical │  │                  │  │
│   │  │  │  Encoder  │  │  │  │  Encoder  │  │  │  │  Encoder  │  │                  │  │
│   │  │  └─────┬─────┘  │  │  └─────┬─────┘  │  │  └─────┬─────┘  │                  │  │
│   │  │        ▼        │  │        ▼        │  │        ▼        │                  │  │
│   │  │  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │                  │  │
│   │  │  │  Emotion  │  │  │  │  History  │  │  │  │   Lunar   │  │                  │  │
│   │  │  │ Detector  │  │  │  │Aggregator │  │  │  │   Phase   │  │                  │  │
│   │  │  └─────┬─────┘  │  │  └─────┬─────┘  │  │  └─────┬─────┘  │                  │  │
│   │  │        ▼        │  │        ▼        │  │        ▼        │                  │  │
│   │  │  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │                  │  │
│   │  │  │  Intent   │  │  │  │  Profile  │  │  │  │  Astro    │  │                  │  │
│   │  │  │Classifier │  │  │  │  Builder  │  │  │  │  Context  │  │                  │  │
│   │  │  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │                  │  │
│   │  │                 │  │                 │  │                 │                  │  │
│   │  │   q ∈ ℝ^768    │  │   u ∈ ℝ^256    │  │   t ∈ ℝ^64     │                  │  │
│   │  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘                  │  │
│   │           │                    │                    │                           │  │
│   │           └────────────────────┼────────────────────┘                           │  │
│   │                                ▼                                                 │  │
│   │                    ┌───────────────────────┐                                    │  │
│   │                    │    CONTEXT FUSION     │                                    │  │
│   │                    │   c = f(q, u, t)      │                                    │  │
│   │                    │   c ∈ ℝ^1088          │                                    │  │
│   │                    └───────────┬───────────┘                                    │  │
│   └────────────────────────────────┼────────────────────────────────────────────────┘  │
│                                    │                                                   │
│                                    ▼                                                   │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐  │
│   │                         WISDOM MATCHING LAYER                                    │  │
│   │                                                                                  │  │
│   │  ┌────────────────────────────────────────────────────────────────────────────┐ │  │
│   │  │                     RESPONSE CORPUS (MongoDB)                               │ │  │
│   │  │  ┌──────────────────────────────────────────────────────────────────────┐  │ │  │
│   │  │  │  r₁: "The path becomes clear..." │ emb₁ │ emo₁ │ arch₁ │ temp₁ │    │  │ │  │
│   │  │  │  r₂: "Wait for the storm..."     │ emb₂ │ emo₂ │ arch₂ │ temp₂ │    │  │ │  │
│   │  │  │  r₃: "Your heart knows..."       │ emb₃ │ emo₃ │ arch₃ │ temp₃ │    │  │ │  │
│   │  │  │  ...                              │ ...  │ ...  │ ...   │ ...   │    │  │ │  │
│   │  │  │  rₙ: "Trust the process..."      │ embₙ │ emoₙ │ archₙ │ tempₙ │    │  │ │  │
│   │  │  └──────────────────────────────────────────────────────────────────────┘  │ │  │
│   │  └────────────────────────────────────────────────────────────────────────────┘ │  │
│   │                                    │                                             │  │
│   │                                    ▼                                             │  │
│   │  ┌────────────────────────────────────────────────────────────────────────────┐ │  │
│   │  │                   SPIRITUAL RESONANCE SCORER (SRS)                          │ │  │
│   │  │                                                                             │ │  │
│   │  │   S(rᵢ|c) = w₁·cos(q,rᵢ) + w₂·EmoAlign + w₃·ArchMatch                     │ │  │
│   │  │            + w₄·TempHarmony + w₅·UserRes + w₆·Novelty                      │ │  │
│   │  │                                                                             │ │  │
│   │  │   Output: [S(r₁), S(r₂), S(r₃), ..., S(rₙ)]                                │ │  │
│   │  └────────────────────────────────────────────────────────────────────────────┘ │  │
│   └─────────────────────────────────────────────────────────────────────────────────┘  │
│                                    │                                                   │
│                                    ▼                                                   │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐  │
│   │                        SELECTION & OUTPUT LAYER                                  │  │
│   │                                                                                  │  │
│   │  ┌────────────────────────────────────────────────────────────────────────────┐ │  │
│   │  │               TEMPERATURE-CONTROLLED SAMPLING                               │ │  │
│   │  │                                                                             │ │  │
│   │  │   τ = f(emotion_intensity, intent, hour, lunar_phase)                      │ │  │
│   │  │                                                                             │ │  │
│   │  │   P(rᵢ) = softmax(S(rᵢ) / τ)                                               │ │  │
│   │  │                                                                             │ │  │
│   │  │   selected_response = sample(P)                                             │ │  │
│   │  └────────────────────────────────────────────────────────────────────────────┘ │  │
│   │                                    │                                             │  │
│   │                                    ▼                                             │  │
│   │  ┌────────────────────────────────────────────────────────────────────────────┐ │  │
│   │  │                        RESPONSE FORMATTING                                  │ │  │
│   │  │                                                                             │ │  │
│   │  │   "{question} 🎱: {selected_response}"                                      │ │  │
│   │  │                                                                             │ │  │
│   │  └────────────────────────────────────────────────────────────────────────────┘ │  │
│   └─────────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### A.2 Paired Oracle (Duo Mode) Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              PAIRED ORACLE ARCHITECTURE                                  │
│                          Synchronized Wisdom for Connected Souls                         │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│   User A: "!duo Will I pass?"           User B: "!duo Will I pass?"                     │
│              │                                      │                                    │
│              ▼                                      ▼                                    │
│   ┌─────────────────────┐               ┌─────────────────────┐                         │
│   │  Query Processing A │               │  Query Processing B │                         │
│   │  ┌───────────────┐  │               │  ┌───────────────┐  │                         │
│   │  │ qₐ embedding  │  │               │  │ qᵦ embedding  │  │                         │
│   │  │ emotionₐ      │  │               │  │ emotionᵦ      │  │                         │
│   │  │ intentₐ       │  │               │  │ intentᵦ       │  │                         │
│   │  └───────────────┘  │               │  └───────────────┘  │                         │
│   └──────────┬──────────┘               └──────────┬──────────┘                         │
│              │                                      │                                    │
│              └──────────────────┬───────────────────┘                                    │
│                                 │                                                        │
│                                 ▼                                                        │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                    SYNCHRONICITY DETECTION NETWORK (SDN)                         │   │
│   │                                                                                   │   │
│   │  ┌───────────────────────────────────────────────────────────────────────────┐  │   │
│   │  │                         PAIR ANALYSIS                                      │  │   │
│   │  │                                                                            │  │   │
│   │  │   Query Similarity: cos(qₐ, qᵦ) = 0.92  ──► HIGH SIMILARITY               │  │   │
│   │  │                                                                            │  │   │
│   │  │   Topic Overlap: ["exam", "pass", "success"] ∩ ["exam", "pass"]           │  │   │
│   │  │                 = 0.85  ──► HIGH OVERLAP                                   │  │   │
│   │  │                                                                            │  │   │
│   │  │   Emotional Alignment: anxious ↔ anxious = 0.95 ──► ALIGNED               │  │   │
│   │  │                                                                            │  │   │
│   │  │   ════════════════════════════════════════════════════════════════════    │  │   │
│   │  │   DETERMINED MODE: MIRROR (provide similar/aligned responses)             │  │   │
│   │  └───────────────────────────────────────────────────────────────────────────┘  │   │
│   │                                                                                   │   │
│   │  ┌───────────────────────────────────────────────────────────────────────────┐  │   │
│   │  │                     PAIR EMBEDDING                                         │  │   │
│   │  │                                                                            │  │   │
│   │  │   p_AB = CrossAttn(qₐ, qᵦ) ⊕ SelfAttn(qₐ) ⊕ SelfAttn(qᵦ)                 │  │   │
│   │  │   p_AB ∈ ℝ^512                                                             │  │   │
│   │  └───────────────────────────────────────────────────────────────────────────┘  │   │
│   └──────────────────────────────────────┬──────────────────────────────────────────┘   │
│                                          │                                               │
│                                          ▼                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                        PAIR RESPONSE SELECTION                                   │   │
│   │                                                                                   │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │  Step 1: Get Top-K candidates for each position                         │   │   │
│   │   │                                                                          │   │   │
│   │   │  Top-K for A: [r₃, r₇, r₁₂, r₂₅, r₄₁, ...]  (K=20)                      │   │   │
│   │   │  Top-K for B: [r₃, r₈, r₁₂, r₁₉, r₄₁, ...]  (K=20)                      │   │   │
│   │   └─────────────────────────────────────────────────────────────────────────┘   │   │
│   │                                                                                   │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │  Step 2: Score all K² pairs                                              │   │   │
│   │   │                                                                          │   │   │
│   │   │  S_pair(rₐ, rᵦ) = S(rₐ|cₐ) + S(rᵦ|cᵦ) + λ·Harmony(rₐ, rᵦ, mode)        │   │   │
│   │   │                                                                          │   │   │
│   │   │  For MIRROR mode: Harmony = cos(rₐ, rᵦ)   [prefer similar]              │   │   │
│   │   │                                                                          │   │   │
│   │   │  Pair Score Matrix (20 × 20):                                            │   │   │
│   │   │  ┌────────┬──────┬──────┬──────┬──────┐                                  │   │   │
│   │   │  │        │ r₃   │ r₈   │ r₁₂  │ ...  │                                  │   │   │
│   │   │  ├────────┼──────┼──────┼──────┼──────┤                                  │   │   │
│   │   │  │ r₃     │ 2.85 │ 2.12 │ 2.67 │ ...  │  ◄── Same response = max score  │   │   │
│   │   │  │ r₇     │ 2.34 │ 2.45 │ 2.51 │ ...  │                                  │   │   │
│   │   │  │ r₁₂    │ 2.58 │ 2.39 │ 2.71 │ ...  │                                  │   │   │
│   │   │  │ ...    │ ...  │ ...  │ ...  │ ...  │                                  │   │   │
│   │   │  └────────┴──────┴──────┴──────┴──────┘                                  │   │   │
│   │   └─────────────────────────────────────────────────────────────────────────┘   │   │
│   │                                                                                   │   │
│   │   ┌─────────────────────────────────────────────────────────────────────────┐   │   │
│   │   │  Step 3: Sample from pair distribution                                   │   │   │
│   │   │                                                                          │   │   │
│   │   │  P(rₐ, rᵦ) = softmax(S_pair / τ)                                         │   │   │
│   │   │                                                                          │   │   │
│   │   │  Selected: (r₃, r₃)  with probability 0.23                               │   │   │
│   │   │  [Both receive the same wisdom - MIRROR mode active]                     │   │   │
│   │   └─────────────────────────────────────────────────────────────────────────┘   │   │
│   └──────────────────────────────────────────────────────────────────────────────────┘   │
│                                          │                                               │
│                                          ▼                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                        SIMULTANEOUS OUTPUT                                       │   │
│   │                                                                                   │   │
│   │   asyncio.gather(                                                                │   │
│   │       ctx.send("**User A:** Will I pass? 🎱: Preparation meets opportunity."),  │   │
│   │       ctx.send("**User B:** Will I pass? 🎱: Preparation meets opportunity.")   │   │
│   │   )                                                                              │   │
│   │                                                                                   │   │
│   │   [Both messages appear at exactly the same moment]                              │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

-----

## Appendix B: Sample Implementation Code

### B.1 Complete Neural Oracle Bot

```python
#!/usr/bin/env python3
"""
BONNIE Neural Oracle Bot
Bayesian Oracle Neural Network for Intuitive Enlightenment

A Discord bot that provides spiritually-resonant wisdom through
neural network-based response selection.
"""

import os
import asyncio
from datetime import datetime, timedelta
from typing import Optional, Tuple, Dict, List
import numpy as np

import discord
from discord.ext import commands, tasks
from dotenv import load_dotenv
from motor.motor_asyncio import AsyncIOMotorClient

# Neural components
from sentence_transformers import SentenceTransformer
from transformers import pipeline
import torch
import torch.nn as nn
import torch.nn.functional as F

# Astronomical calculations
import ephem

# --- CONFIGURATION ---
load_dotenv()
TOKEN = os.getenv("DISCORD_BOT_TOKEN")
PREFIX = "!"
PAIR_TIMEOUT_SECONDS = 15
EMBEDDING_DIM = 768
USER_EMBEDDING_DIM = 256
TEMPORAL_EMBEDDING_DIM = 64

# --- NEURAL NETWORK COMPONENTS ---

class EmotionAlignmentMatrix(nn.Module):
    """
    Learned matrix mapping query emotions to appropriate response emotions.
    """
    def __init__(self, n_emotions: int = 27):
        super().__init__()
        # Initialize with identity + learned deviation
        self.alignment = nn.Parameter(
            torch.eye(n_emotions) + 0.1 * torch.randn(n_emotions, n_emotions)
        )
    
    def forward(self, query_emotion_dist: torch.Tensor, response_emotion_dist: torch.Tensor) -> torch.Tensor:
        """
        Compute emotional alignment score.
        
        Args:
            query_emotion_dist: [batch, n_emotions] probability distribution
            response_emotion_dist: [batch, n_emotions] probability distribution
        
        Returns:
            Alignment scores [batch]
        """
        # Transform query emotion through alignment matrix
        aligned = query_emotion_dist @ self.alignment
        # Compute similarity with response emotion
        return (aligned * response_emotion_dist).sum(dim=-1)


class TemporalEncoder(nn.Module):
    """
    Encodes temporal context including time of day, lunar phase, and more.
    """
    def __init__(self, output_dim: int = 64):
        super().__init__()
        # Input: 16 cyclical features
        self.projection = nn.Sequential(
            nn.Linear(16, 32),
            nn.ReLU(),
            nn.Linear(32, output_dim)
        )
    
    def encode_cyclical(self, value: float, period: float) -> List[float]:
        """Encode a cyclical value as sin/cos pair."""
        import math
        return [
            math.sin(2 * math.pi * value / period),
            math.cos(2 * math.pi * value / period)
        ]
    
    def get_lunar_phase(self, dt: datetime) -> float:
        """Get lunar phase as percentage (0-1)."""
        moon = ephem.Moon(dt)
        return moon.phase / 100.0
    
    def forward(self, timestamp: datetime) -> torch.Tensor:
        """
        Encode timestamp into temporal embedding.
        """
        features = []
        
        # Hour of day (period 24)
        features.extend(self.encode_cyclical(timestamp.hour + timestamp.minute/60, 24))
        
        # Day of week (period 7)
        features.extend(self.encode_cyclical(timestamp.weekday(), 7))
        
        # Day of month (period ~30)
        features.extend(self.encode_cyclical(timestamp.day, 30))
        
        # Month of year (period 12)
        features.extend(self.encode_cyclical(timestamp.month, 12))
        
        # Lunar phase
        lunar = self.get_lunar_phase(timestamp)
        features.extend(self.encode_cyclical(lunar, 1.0))
        
        # Days since year start (period 365)
        day_of_year = timestamp.timetuple().tm_yday
        features.extend(self.encode_cyclical(day_of_year, 365))
        
        # Minute of hour (for fine-grained timing)
        features.extend(self.encode_cyclical(timestamp.minute, 60))
        
        # Second of minute (for very fine-grained)
        features.extend(self.encode_cyclical(timestamp.second, 60))
        
        x = torch.tensor(features, dtype=torch.float32)
        return self.projection(x)


class SpiritualResonanceScorer(nn.Module):
    """
    Computes the Spiritual Resonance Score between query context and responses.
    """
    def __init__(
        self,
        embedding_dim: int = 768,
        n_emotions: int = 27,
        n_archetypes: int = 12
    ):
        super().__init__()
        
        self.embedding_dim = embedding_dim
        
        # Component weights (learnable)
        self.weights = nn.ParameterDict({
            'semantic': nn.Parameter(torch.tensor(1.0)),
            'emotion': nn.Parameter(torch.tensor(0.5)),
            'archetype': nn.Parameter(torch.tensor(0.3)),
            'temporal': nn.Parameter(torch.tensor(0.2)),
            'novelty': nn.Parameter(torch.tensor(0.1))
        })
        
        # Emotion alignment
        self.emotion_alignment = EmotionAlignmentMatrix(n_emotions)
        
        # Archetype affinity (intent -> archetype)
        self.archetype_affinity = nn.Parameter(
            torch.randn(5, n_archetypes)  # 5 intents, 12 archetypes
        )
    
    def forward(
        self,
        query_embedding: torch.Tensor,
        response_embeddings: torch.Tensor,
        query_emotion: torch.Tensor,
        response_emotions: torch.Tensor,
        query_intent: int,
        response_archetypes: torch.Tensor,
        temporal_embedding: torch.Tensor,
        response_temporal_profiles: torch.Tensor,
        novelty_penalties: torch.Tensor
    ) -> torch.Tensor:
        """
        Compute resonance scores for all responses.
        
        Returns:
            Tensor of shape [n_responses] with resonance scores
        """
        n_responses = response_embeddings.shape[0]
        
        # 1. Semantic alignment (cosine similarity)
        query_norm = F.normalize(query_embedding.unsqueeze(0), dim=-1)
        response_norm = F.normalize(response_embeddings, dim=-1)
        semantic_scores = (query_norm @ response_norm.T).squeeze()
        
        # 2. Emotional alignment
        query_emotion_expanded = query_emotion.unsqueeze(0).expand(n_responses, -1)
        emotion_scores = self.emotion_alignment(query_emotion_expanded, response_emotions)
        
        # 3. Archetypal alignment
        intent_affinity = self.archetype_affinity[query_intent]  # [n_archetypes]
        archetype_scores = (response_archetypes * intent_affinity).sum(dim=-1)
        
        # 4. Temporal harmony
        temporal_expanded = temporal_embedding.unsqueeze(0).expand(n_responses, -1)
        temporal_scores = F.cosine_similarity(temporal_expanded, response_temporal_profiles)
        
        # 5. Novelty bonus (negative penalty = bonus)
        novelty_scores = -novelty_penalties
        
        # Combine with learned weights
        total_scores = (
            self.weights['semantic'] * semantic_scores +
            self.weights['emotion'] * emotion_scores +
            self.weights['archetype'] * archetype_scores +
            self.weights['temporal'] * temporal_scores +
            self.weights['novelty'] * novelty_scores
        )
        
        return total_scores


class SynchronicityDetector(nn.Module):
    """
    Detects synchronicity between paired queries and determines pairing mode.
    """
    def __init__(self, embedding_dim: int = 768):
        super().__init__()
        
        # Cross-attention for pair modeling
        self.cross_attention = nn.MultiheadAttention(embedding_dim, num_heads=8)
        
        # Mode classifier
        self.mode_classifier = nn.Sequential(
            nn.Linear(embedding_dim * 2, 256),
            nn.ReLU(),
            nn.Linear(256, 4)  # MIRROR, COMPLEMENT, INDEPENDENT, MUTUAL
        )
    
    def forward(
        self,
        query_a: torch.Tensor,
        query_b: torch.Tensor
    ) -> Tuple[torch.Tensor, str]:
        """
        Analyze paired queries and determine synchronicity mode.
        
        Returns:
            pair_embedding: Combined representation of the pair
            mode: One of 'MIRROR', 'COMPLEMENT', 'INDEPENDENT', 'MUTUAL'
        """
        # Reshape for attention: [seq_len=1, batch=1, embed_dim]
        qa = query_a.unsqueeze(0).unsqueeze(0)
        qb = query_b.unsqueeze(0).unsqueeze(0)
        
        # Cross-attention: A attending to B
        ab_attn, _ = self.cross_attention(qa, qb, qb)
        
        # Cross-attention: B attending to A
        ba_attn, _ = self.cross_attention(qb, qa, qa)
        
        # Combine
        pair_embedding = torch.cat([
            ab_attn.squeeze(),
            ba_attn.squeeze()
        ])
        
        # Classify mode
        mode_logits = self.mode_classifier(pair_embedding)
        mode_idx = mode_logits.argmax().item()
        modes = ['MIRROR', 'COMPLEMENT', 'INDEPENDENT', 'MUTUAL']
        
        return pair_embedding, modes[mode_idx]


# --- BONNIE ORACLE ENGINE ---

class BonnieOracle:
    """
    Main oracle engine integrating all neural components.
    """
    
    EMOTION_LABELS = [
        'admiration', 'amusement', 'anger', 'annoyance', 'approval',
        'caring', 'confusion', 'curiosity', 'desire', 'disappointment',
        'disapproval', 'disgust', 'embarrassment', 'excitement', 'fear',
        'gratitude', 'grief', 'joy', 'love', 'nervousness', 'optimism',
        'pride', 'realization', 'relief', 'remorse', 'sadness', 'surprise'
    ]
    
    INTENT_LABELS = [
        'SEEKING_PREDICTION', 'SEEKING_GUIDANCE', 'SEEKING_VALIDATION',
        'SEEKING_COMFORT', 'PLAYFUL'
    ]
    
    ARCHETYPE_LABELS = [
        'sage', 'innocent', 'explorer', 'ruler', 'creator', 'caregiver',
        'magician', 'hero', 'outlaw', 'lover', 'jester', 'everyman'
    ]
    
    def __init__(self):
        print("Initializing BONNIE Neural Oracle...")
        
        # Sentence transformer for embeddings
        self.embedder = SentenceTransformer('all-mpnet-base-v2')
        print("  ✓ Sentence transformer loaded")
        
        # Emotion classifier
        self.emotion_classifier = pipeline(
            "text-classification",
            model="SamLowe/roberta-base-go_emotions",
            top_k=None
        )
        print("  ✓ Emotion classifier loaded")
        
        # Neural components
        self.temporal_encoder = TemporalEncoder()
        self.resonance_scorer = SpiritualResonanceScorer()
        self.synchronicity_detector = SynchronicityDetector()
        print("  ✓ Neural components initialized")
        
        # Response cache
        self.response_cache: Dict[str, dict] = {}
        self.response_embeddings: Optional[torch.Tensor] = None
        self.response_ids: List[str] = []
        
    async def load_responses(self, collection):
        """Load and embed all responses from MongoDB."""
        print("Loading oracle responses...")
        
        responses = []
        async for doc in collection.find():
            responses.append({
                'id': str(doc['_id']),
                'text': doc['text'],
                'emotions': doc.get('emotions', {}),
                'archetype': doc.get('primary_archetype', 'sage'),
                'intensity': doc.get('intensity', 0.5),
                'valence': doc.get('valence', 0.0)
            })
        
        if not responses:
            print("  ⚠ No responses found in database")
            return
        
        # Compute embeddings if not present
        texts = [r['text'] for r in responses]
        embeddings = self.embedder.encode(texts, convert_to_tensor=True)
        
        for i, r in enumerate(responses):
            r['embedding'] = embeddings[i]
            self.response_cache[r['id']] = r
        
        self.response_ids = [r['id'] for r in responses]
        self.response_embeddings = embeddings
        
        print(f"  ✓ Loaded {len(responses)} responses with embeddings")
    
    def process_query(self, text: str) -> dict:
        """Process query text into rich context."""
        # Embedding
        embedding = self.embedder.encode(text, convert_to_tensor=True)
        
        # Emotion detection
        emotions = self.emotion_classifier(text)[0]
        emotion_dist = torch.zeros(27)
        for e in emotions:
            idx = self.EMOTION_LABELS.index(e['label'])
            emotion_dist[idx] = e['score']
        
        primary_emotion = emotions[0]['label']
        emotion_intensity = emotions[0]['score']
        
        # Simple intent classification (rule-based for now)
        text_lower = text.lower()
        if any(w in text_lower for w in ['will', 'going to', 'happen']):
            intent = 0  # SEEKING_PREDICTION
        elif any(w in text_lower for w in ['should', 'how', 'what to']):
            intent = 1  # SEEKING_GUIDANCE
        elif any(w in text_lower for w in ['right', 'okay', 'correct']):
            intent = 2  # SEEKING_VALIDATION
        elif any(w in text_lower for w in ['why', 'better', 'cope']):
            intent = 3  # SEEKING_COMFORT
        else:
            intent = 4  # PLAYFUL
        
        return {
            'text': text,
            'embedding': embedding,
            'emotion_dist': emotion_dist,
            'primary_emotion': primary_emotion,
            'emotion_intensity': emotion_intensity,
            'intent': intent,
            'intent_name': self.INTENT_LABELS[intent]
        }
    
    def compute_temperature(self, query_context: dict, timestamp: datetime) -> float:
        """Compute dynamic temperature based on context."""
        base_temp = 1.0
        
        # Emotional intensity
        if query_context['emotion_intensity'] > 0.8:
            if query_context['primary_emotion'] in ['sadness', 'fear', 'grief', 'nervousness']:
                base_temp *= 0.5  # More careful
            elif query_context['primary_emotion'] in ['joy', 'excitement', 'amusement']:
                base_temp *= 1.5  # More variety
        
        # Intent
        if query_context['intent'] == 4:  # PLAYFUL
            base_temp *= 2.0
        elif query_context['intent'] == 3:  # SEEKING_COMFORT
            base_temp *= 0.6
        
        # Cardinal hours (0, 6, 12, 18)
        if timestamp.hour in [0, 6, 12, 18]:
            base_temp *= 0.8
        
        # Lunar phase
        moon = ephem.Moon(timestamp)
        if moon.phase > 95 or moon.phase < 5:  # Full or new
            base_temp *= 0.7
        
        return np.clip(base_temp, 0.1, 10.0)
    
    async def get_response(
        self,
        query: str,
        user_id: int,
        timestamp: datetime,
        user_history: Optional[list] = None
    ) -> Tuple[str, float]:
        """
        Get a spiritually-resonant response.
        
        Returns:
            (response_text, selection_probability)
        """
        if not self.response_embeddings is not None or len(self.response_cache) == 0:
            return "The oracle is silent... (no responses loaded)", 0.0
        
        # Process query
        context = self.process_query(query)
        
        # Temporal encoding
        temporal_emb = self.temporal_encoder(timestamp)
        
        # Prepare response data
        n_responses = len(self.response_ids)
        
        response_emotions = torch.stack([
            self._get_emotion_tensor(self.response_cache[rid].get('emotions', {}))
            for rid in self.response_ids
        ])
        
        response_archetypes = torch.stack([
            self._get_archetype_tensor(self.response_cache[rid].get('archetype', 'sage'))
            for rid in self.response_ids
        ])
        
        # Simple temporal profiles (placeholder)
        response_temporal = torch.randn(n_responses, 64)
        
        # Novelty penalties (based on recent usage)
        novelty_penalties = torch.zeros(n_responses)
        if user_history:
            recent_responses = [h.get('response') for h in user_history[-10:]]
            for i, rid in enumerate(self.response_ids):
                if self.response_cache[rid]['text'] in recent_responses:
                    novelty_penalties[i] = 1.0
        
        # Compute resonance scores
        scores = self.resonance_scorer(
            query_embedding=context['embedding'],
            response_embeddings=self.response_embeddings,
            query_emotion=context['emotion_dist'],
            response_emotions=response_emotions,
            query_intent=context['intent'],
            response_archetypes=response_archetypes,
            temporal_embedding=temporal_emb,
            response_temporal_profiles=response_temporal,
            novelty_penalties=novelty_penalties
        )
        
        # Temperature-controlled sampling
        temperature = self.compute_temperature(context, timestamp)
        probabilities = F.softmax(scores / temperature, dim=0).numpy()
        
        # Sample
        selected_idx = np.random.choice(n_responses, p=probabilities)
        selected_response = self.response_cache[self.response_ids[selected_idx]]['text']
        
        return selected_response, float(probabilities[selected_idx])
    
    async def get_paired_responses(
        self,
        query_a: str,
        query_b: str,
        user_a_id: int,
        user_b_id: int,
        timestamp: datetime
    ) -> Tuple[str, str, str]:
        """
        Get paired responses for duo mode.
        
        Returns:
            (response_a, response_b, mode)
        """
        # Process both queries
        context_a = self.process_query(query_a)
        context_b = self.process_query(query_b)
        
        # Detect synchronicity mode
        _, mode = self.synchronicity_detector(
            context_a['embedding'],
            context_b['embedding']
        )
        
        # Get individual responses (for now, simple approach)
        # In full implementation, would use pair scoring
        response_a, _ = await self.get_response(query_a, user_a_id, timestamp)
        
        if mode == 'MIRROR':
            # Same response for both
            response_b = response_a
        else:
            response_b, _ = await self.get_response(query_b, user_b_id, timestamp)
        
        return response_a, response_b, mode
    
    def _get_emotion_tensor(self, emotions: dict) -> torch.Tensor:
        """Convert emotion dict to tensor."""
        tensor = torch.zeros(27)
        for label, score in emotions.items():
            if label in self.EMOTION_LABELS:
                idx = self.EMOTION_LABELS.index(label)
                tensor[idx] = score
        return tensor
    
    def _get_archetype_tensor(self, archetype: str) -> torch.Tensor:
        """Convert archetype to one-hot tensor."""
        tensor = torch.zeros(12)
        if archetype in self.ARCHETYPE_LABELS:
            idx = self.ARCHETYPE_LABELS.index(archetype)
            tensor[idx] = 1.0
        return tensor


# --- DISCORD BOT ---

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix=PREFIX, intents=intents)

# MongoDB
mongo_client = AsyncIOMotorClient("mongodb://localhost:27017")
db = mongo_client["oracle_bot"]
oracle_collection = db["responses"]
user_history_collection = db["user_history"]

# Oracle engine
bonnie = BonnieOracle()

# Paired oracle state
pending_pairs = {}


@bot.event
async def on_ready():
    print(f"Logged in as {bot.user} (ID: {bot.user.id})")
    await bonnie.load_responses(oracle_collection)
    print("BONNIE Neural Oracle is ready! 🔮✨")
    print("------")
    cleanup_task.start()


@tasks.loop(seconds=30)
async def cleanup_task():
    """Clean up expired waiting requests."""
    now = datetime.now()
    expired = []
    for channel_id, data in pending_pairs.items():
        if data.get("first"):
            _, _, _, timestamp = data["first"]
            if now - timestamp > timedelta(seconds=PAIR_TIMEOUT_SECONDS + 5):
                expired.append(channel_id)
    for ch in expired:
        del pending_pairs[ch]


@bot.command(name="bonnie", aliases=["8ball", "oracle", "ask"])
async def neural_oracle(ctx, *, message: str):
    """🔮 BONNIE Oracle - Spiritually-resonant wisdom."""
    
    response, probability = await bonnie.get_response(
        query=message,
        user_id=ctx.author.id,
        timestamp=datetime.now()
    )
    
    await ctx.send(f"{message} 🎱: {response}")
    
    # Log interaction
    await user_history_collection.update_one(
        {"user_id": ctx.author.id},
        {
            "$push": {
                "interactions": {
                    "query": message,
                    "response": response,
                    "timestamp": datetime.now(),
                    "probability": probability
                }
            }
        },
        upsert=True
    )


@bot.command(name="duo", aliases=["pair", "together", "connect"])
async def paired_oracle(ctx, *, question: str = "🔮"):
    """🔮 PAIRED BONNIE ORACLE - Synchronized spiritual connection."""
    
    channel_id = ctx.channel.id
    user_id = ctx.author.id
    now = datetime.now()
    
    if channel_id not in pending_pairs:
        pending_pairs[channel_id] = {"first": None, "waiting_msg": None}
    
    data = pending_pairs[channel_id]
    
    # Check for existing waiter
    if data["first"] is not None:
        first_user, first_ctx, first_question, first_time = data["first"]
        
        if now - first_time > timedelta(seconds=PAIR_TIMEOUT_SECONDS):
            data["first"] = None
            if data["waiting_msg"]:
                try:
                    await data["waiting_msg"].edit(
                        content=f"🔮 *{first_user.display_name}'s connection faded...*"
                    )
                except:
                    pass
                data["waiting_msg"] = None
        
        elif first_user.id == user_id:
            await ctx.send(f"🔮 {ctx.author.mention}, đang chờ rồi... Kiên nhẫn đi.")
            return
        
        else:
            # PAIRED!
            if data["waiting_msg"]:
                try:
                    await data["waiting_msg"].delete()
                except:
                    pass
            
            # Get paired responses
            response_a, response_b, mode = await bonnie.get_paired_responses(
                query_a=first_question,
                query_b=question,
                user_a_id=first_user.id,
                user_b_id=user_id,
                timestamp=now
            )
            
            # Send simultaneously
            await asyncio.gather(
                ctx.send(f"**{first_user.display_name}:** {first_question} 🎱: {response_a}"),
                ctx.send(f"**{ctx.author.display_name}:** {question} 🎱: {response_b}")
            )
            
            pending_pairs[channel_id] = {"first": None, "waiting_msg": None}
            return
    
    # First in pair
    data["first"] = (ctx.author, ctx, question, now)
    waiting_msg = await ctx.send(
        f"🔮 **{ctx.author.display_name}** đang chờ kết nối...\n"
        f"💫 *Chờ người khác `!duo` trong {PAIR_TIMEOUT_SECONDS} giây...*"
    )
    data["waiting_msg"] = waiting_msg
    
    async def timeout_check():
        await asyncio.sleep(PAIR_TIMEOUT_SECONDS)
        if channel_id in pending_pairs:
            current = pending_pairs[channel_id]
            if current["first"] and current["first"][0].id == user_id:
                current["first"] = None
                if current["waiting_msg"]:
                    try:
                        await current["waiting_msg"].edit(
                            content=f"🔮 *{ctx.author.display_name}'s connection faded...*"
                        )
                    except:
                        pass
                    current["waiting_msg"] = None
    
    bot.loop.create_task(timeout_check())


@bot.command(name="ping")
async def ping(ctx):
    await ctx.send("Pong! 🏓")


# Admin commands (preserved from original)
@bot.command(name="oracle-add")
@commands.has_permissions(administrator=True)
async def oracle_add(ctx, *, text: str):
    existing = await oracle_collection.find_one({"text": text})
    if existing:
        await ctx.send("⚠️ Already exists!")
        return
    await oracle_collection.insert_one({"text": text})
    await bonnie.load_responses(oracle_collection)  # Reload
    await ctx.send(f"✅ Added: {text}")


@bot.command(name="oracle-count")
async def oracle_count(ctx):
    count = await oracle_collection.count_documents({})
    await ctx.send(f"🎱 The oracle knows {count} responses.")


# --- MAIN ---
if __name__ == "__main__":
    if not TOKEN:
        TOKEN = "PUT_YOUR_TOKEN_HERE"
    bot.run(TOKEN)
```

-----

## Appendix C: Wisdom Corpus Curation Guidelines

### C.1 Response Categories

Curate responses across multiple categories to ensure coverage:

|Category   |Examples                                                       |Target %|
|-----------|---------------------------------------------------------------|--------|
|Affirmative|“Yes, the stars align.”, “It is so.”                           |15%     |
|Negative   |“The path is blocked.”, “Not at this time.”                    |15%     |
|Conditional|“When the heart is ready…”, “If you persist…”                  |20%     |
|Reflective |“Look within for answers.”, “The question contains its answer.”|20%     |
|Mysterious |“The mist reveals in time.”, “Some truths hide in shadow.”     |15%     |
|Encouraging|“Trust your journey.”, “You have the strength.”                |15%     |

### C.2 Quality Criteria

Each response should:

1. **Be universal**: Applicable to many situations
1. **Invite interpretation**: Not too specific or literal
1. **Have depth**: Reward contemplation
1. **Be original**: Avoid clichés where possible
1. **Be respectful**: No harmful or offensive content

### C.3 Embedding Pre-computation Script

```python
"""
Pre-compute embeddings and metadata for all oracle responses.
"""

import asyncio
from motor.motor_asyncio import AsyncIOMotorClient
from sentence_transformers import SentenceTransformer
from transformers import pipeline
import numpy as np

async def enrich_responses():
    mongo = AsyncIOMotorClient("mongodb://localhost:27017")
    collection = mongo["oracle_bot"]["responses"]
    
    embedder = SentenceTransformer('all-mpnet-base-v2')
    emotion_classifier = pipeline(
        "text-classification",
        model="SamLowe/roberta-base-go_emotions",
        top_k=5
    )
    
    async for doc in collection.find():
        if 'embedding' in doc:
            continue  # Already processed
        
        text = doc['text']
        
        # Compute embedding
        embedding = embedder.encode(text).tolist()
        
        # Detect emotions
        emotions = emotion_classifier(text)[0]
        emotion_dict = {e['label']: e['score'] for e in emotions}
        primary_emotion = emotions[0]['label']
        
        # Simple heuristics for other properties
        intensity = min(1.0, len(text) / 100)  # Longer = more intense
        
        # Valence from emotion
        positive_emotions = ['joy', 'love', 'optimism', 'admiration', 'gratitude']
        negative_emotions = ['sadness', 'fear', 'anger', 'grief', 'disappointment']
        
        if primary_emotion in positive_emotions:
            valence = 0.5
        elif primary_emotion in negative_emotions:
            valence = -0.5
        else:
            valence = 0.0
        
        # Update document
        await collection.update_one(
            {"_id": doc["_id"]},
            {
                "$set": {
                    "embedding": embedding,
                    "emotions": emotion_dict,
                    "primary_emotion": primary_emotion,
                    "intensity": intensity,
                    "valence": valence,
                    "primary_archetype": "sage",  # Default
                }
            }
        )
        
        print(f"Enriched: {text[:50]}...")
    
    print("Done!")

asyncio.run(enrich_responses())
```

-----

*This paper was prepared by the Science & Archives Department of the Arctic-Antarctica Empire, in collaboration with the Spiritual Department. May the wisdom flow freely to all who seek it.*

**🔮 BONNIE Oracle: Where Neural Networks Meet the Numinous 🔮**