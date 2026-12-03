# Banking Recommendation Multi-Agent System

An AI-powered multi-agent system designed to enhance digital banking experiences through personalized financial product recommendations and conversational interactions. By leveraging historical customer behavior, banking promotion policies, and Retrieval-Augmented Generation (RAG), the system aims to understand individual customer preferences and recommend relevant banking products and services.

## 1. Problem Statement

In modern digital banking, customer experience plays a crucial role in improving customer satisfaction, increasing conversion rates, and driving financial product adoption.

However, conventional AI-powered banking assistants primarily focus on answering static questions or retrieving general information from banking policies. These systems often lack the ability to understand individual customer preferences, behavioral patterns, and evolving financial interests.

As a result, their recommendations may not be sufficiently personalized, making it difficult for banks to provide relevant financial products and create meaningful customer interactions.

**Banking Recommendation Multi-Agent System** aims to address these limitations by introducing a multi-agent architecture that combines historical customer behavior, conversational context, and banking promotion policies to deliver personalized recommendations and intelligent banking assistance.

## 2. Objectives

The project focuses on the following objectives:

- **Personalized Banking Recommendations:** Recommend suitable banking products and promotional offers based on individual customer profiles, interests, and behavioral patterns.
- **Customer Behavior Analysis:** Extract meaningful insights from historical transactions, interactions, and conversations to understand customer preferences.
- **Context-aware Conversations:** Provide personalized responses by retrieving relevant customer information and banking policies through RAG.
- **Customer Interest Tracking:** Quantify customer interest in different banking products using interaction frequency and recency.
- **Automated Banking Workflows:** Support the automation of selected banking processes, such as fund transfers, through conversational interactions.
- **Improved Customer Experience:** Create a more intelligent and personalized banking assistant that can continuously adapt to customers' evolving interests.

## 3. System Architecture

<p align="center">
  <img src="https://github.com/user-attachments/assets/e9a25679-6dee-4c69-815a-8c7eefd2b78c" alt="Architecture Overview" width="639">
</p>
<p align="center"><em>System Architecture</em></p>

The system consists of three specialized AI agents:

1. User Behaviour Analysis Agent
2. Recommendation Agent
3. Conversation Agent

Each agent is responsible for a specific task while sharing relevant customer information through a centralized database.

### 3.1. User Behaviour Analysis Agent

The User Behaviour Analysis Agent is responsible for extracting and analyzing customer behavioral information to build comprehensive customer profiles.

**Key responsibilities:**

- Analyze historical customer interactions and conversations.
- Extract relevant topics of interest from previous conversations.
- Identify customer preferences and behavioral patterns.
- Calculate interest scores for different banking products and topics.
- Generate behavioral analytics and visualization charts.
- Consolidate extracted customer insights and update the centralized database.

The agent uses interaction frequency and recency to estimate how interested a customer is in a particular banking product.

#### Customer Interest Scoring

To quantify customer interest, the system employs a weighted scoring mechanism combining normalized interaction frequency and recency.

The interest score for topic \(i\) is calculated as:

\[
Weight[i] = \alpha \times NormalizedFrequency[i]
+ \beta \times RecencyScore[i]
\]

Where:

- **Weight[i]:** Interest score associated with topic or banking product \(i\).
- **NormalizedFrequency[i]:** Normalized interaction frequency of the customer with topic \(i\).
- **RecencyScore[i]:** Measures how recently the customer interacted with topic \(i\).
- **\(\alpha\) and \(\beta\):** Hyperparameters controlling the importance of frequency and recency.

The normalized frequency is calculated as:

\[
NormalizedFrequency[i] =
\frac{freq[i]}{\max_j(freq[j])}
\]

The recency score is calculated using exponential decay:

\[
RecencyScore[i] = e^{-\Delta t_i / \tau}
\]

Where:

- \(\Delta t_i\): Elapsed time since the customer's most recent interaction with topic \(i\).
- \(\tau\): Time-decay parameter controlling how quickly historical interests lose importance.

This approach allows the system to distinguish between frequently discussed topics and recently emerging interests.

### 3.2. Recommendation Agent

The Recommendation Agent is responsible for identifying relevant banking products and promotional offers based on customer profiles and behavioral insights.

**Key responsibilities:**

- Retrieve customer profiles and behavioral information from the centralized database.
- Analyze customer interests and rank relevant banking products.
- Retrieve suitable banking promotion policies.
- Identify products that customers have previously shown interest in.
- Generate personalized recommendations based on customer preferences.

#### Recommendation Mechanism

The recommendation process consists of the following steps:

**Step 1: Interest Score Calculation**

Retrieve the weighted interest scores calculated from customer interaction frequency and recency.

**Step 2: Softmax-based Probability Distribution**

Apply the Softmax function to convert interest scores into a probability distribution:

\[
P(i) = \frac{e^{Weight[i]}}
{\sum_{j=1}^{N} e^{Weight[j]}}
\]

Where:

- \(P(i)\): Probability associated with topic \(i\).
- \(Weight[i]\): Calculated customer interest score.
- \(N\): Total number of tracked topics.

**Step 3: Top-3 Topic Selection**

Select the three topics with the highest probabilities to identify the customer's most relevant interests.

**Step 4: Personalized Product Recommendation**

Use the selected topics, customer profile, and available banking promotion policies to generate personalized banking product recommendations.

#### Historical Conversation Analysis

The Recommendation Agent also processes historical conversations to identify additional customer interests.

The workflow includes:

1. Retrieve previous customer conversations.
2. Summarize conversation content to identify relevant topics.
3. Extract topics of interest from historical interactions.
4. Update the customer's Topic of Interest via Past Conversations.
5. Share updated information with other agents through the centralized database.

This mechanism allows customer profiles to evolve as new information becomes available.

### 3.3. Conversation Agent

The Conversation Agent acts as the primary conversational interface between customers and the banking system.

**Key responsibilities:**

- Interact with customers through natural language conversations.
- Retrieve customer profiles and banking policies from the centralized database.
- Apply Retrieval-Augmented Generation (RAG) to provide context-aware responses.
- Answer customer questions about relevant banking products and promotional policies.
- Collect additional customer preferences through conversations.
- Support selected banking transaction workflows, such as fund transfers.

By combining customer-specific information with retrieved banking policies, the Conversation Agent can provide responses that are more relevant to individual customers rather than relying solely on general LLM knowledge.

## 4. Data Management & Retrieval

The system uses a centralized database to provide shared information across specialized agents.

### 4.1. Banking Promotion Policy Embeddings

Banking promotion policies are transformed into vector embeddings and stored in a vector database.

This enables semantic retrieval of relevant promotional information based on customer queries and interests.

### 4.2. Customer Behavioral Data

The system maintains customer-related information, including:

- Customer profiles and preferences.
- Historical conversations.
- Topics of interest.
- Interaction frequency.
- Last interaction timestamps.
- Calculated interest scores.
- Recommended banking products.

### 4.3. Centralized Information Sharing

Information extracted by the User Behaviour Analysis Agent is consolidated into the database.

Both the Recommendation Agent and Conversation Agent retrieve this information to generate personalized recommendations and responses.

## 5. Key Technologies

The system is designed around the following technology areas:

| Technology | Purpose |
|---|---|
| Large Language Models (LLMs) | Natural language understanding, generation, and agent reasoning |
| Multi-Agent Architecture | Separates customer analysis, recommendation, and conversational responsibilities |
| Vector Embeddings | Represents banking promotion policies for semantic retrieval |
| Retrieval-Augmented Generation (RAG) | Retrieves relevant banking policies and customer information |
| Softmax | Converts customer interest scores into a probability distribution for topic ranking |
| Centralized Database | Stores customer profiles, behavioral insights, and banking policies |

## 6. Expected Outcomes

Banking Recommendation Multi-Agent System aims to deliver:

- More personalized banking product recommendations.
- Better understanding of customer preferences through historical behavioral analysis.
- Context-aware conversational experiences powered by RAG.
- More relevant promotional offers based on customer interests.
- Improved customer engagement and potential product conversion.
- More convenient banking experiences through conversational transaction automation.
