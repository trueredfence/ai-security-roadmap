# Glossary
### Every term in plain language. Keep this open.

Terms are grouped by where you meet them. Within each group they are roughly in the order you will encounter them.

---

## The basics

**Artificial Intelligence (AI)** Any system doing something we would call intelligent if a person did it. The outer box, includes rule-based systems with no learning.

**Machine Learning (ML)** The machine works out the rules from examples instead of a human writing them.

**Deep Learning** Machine learning using neural networks with many layers. "Deep" means many layers, nothing more.

**Model** The thing that makes predictions. In practice, a large collection of numbers plus the code to use them.

**Parameters / weights** The adjustable numbers inside a model. A "7B model" has 7 billion of them.

**Training** Setting the parameters using data. Expensive, done once.

**Inference** Using a trained model to get an answer. Cheap, done constantly.

**Feature** One measurable property used as input. A column in your data.

**Label / ground truth** The correct answer, for training.

**Supervised learning** Learning from labelled examples.

**Unsupervised learning** Finding structure in data with no labels.

**Self-supervised learning** Labels generated from the data itself, such as hiding a word and predicting it. How language models are pretrained.

**Reinforcement learning** Learning from rewards and penalties by acting.

---

## Evaluation

**Training / validation / test set** Data for learning, for tuning, and for the one honest final measurement.

**Confusion matrix** The four boxes: true positive, false positive, true negative, false negative.

**Precision** Of what you flagged, how much was real. Low precision causes alert fatigue.

**Recall / detection rate** Of what was real, how much you caught. Low recall means missed breaches.

**F1 score** Harmonic mean of precision and recall. One number, hides the tradeoff.

**ROC AUC** Overall separability. Flattering and misleading when positives are rare.

**PR curve** Precision against recall. The honest view for rare events like attacks.

**Base rate** How common the positive class actually is. The question to ask about any accuracy claim.

**Overfitting** Memorising training data instead of learning the pattern. Good on training, bad on new data.

**Underfitting** Model too simple to capture the pattern. Bad at everything.

**Cross validation** Rotating which slice is held out, to get a stable estimate without burning the test set.

**Data leakage** Information from the answer or the future sneaking into features. Makes results look excellent and production fail.

**Drift** The data or the relationship changing over time. In security it includes an adversary deliberately causing it.

---

## Classical ML

**Decision tree** A learned flowchart of yes/no questions.

**Random forest** Many trees on random subsets, voting. Errors cancel out.

**Gradient boosting (XGBoost, LightGBM)** Trees built in sequence, each correcting the previous ones' mistakes. Usually the best choice for tabular data.

**Logistic regression** A weighted sum pushed through an S-curve. The baseline you should always build first.

**Isolation Forest** Anomaly detection. Anomalies need fewer random splits to isolate.

**Feature engineering** Turning raw data into columns that carry signal. The highest-value skill in applied ML.

**SHAP** A method that explains how much each feature contributed to one specific prediction.

**Class imbalance** When one class is far rarer than another. Normal in security, breaks naive metrics.

---

## Neural networks

**Neuron** Weighted sum of inputs, plus a bias, pushed through an activation function.

**Activation function** The non-linear squash. ReLU, sigmoid, softmax, GELU. Without it, depth is pointless.

**Layer** A row of neurons. Networks are stacked layers.

**Forward pass** Running input through the network to get a prediction.

**Loss function** How wrong the prediction was, as a number.

**Backpropagation** Working out how much each weight contributed to the error. Blame assignment.

**Gradient** The slope. Which direction and how steeply the error changes if you nudge a weight.

**Gradient descent** Repeatedly nudging weights downhill to reduce error.

**Learning rate** How big each nudge is. The most important number to get right.

**Epoch** One full pass through the training data.

**Batch** How many samples processed before a weight update.

**Optimizer** The rule for applying updates. Adam is the usual default.

**Dropout** Randomly switching off neurons during training to prevent memorisation.

**Early stopping** Stopping when validation loss starts rising.

**Embedding** Representing something (word, log line, user) as a list of numbers where similar things end up close together.

**Autoencoder** A network that compresses then rebuilds its input. High rebuild error means the input is unusual.

---

## Language models

**Token** A chunk of text, roughly 3 to 4 characters. What models actually see.

**Tokenizer** The thing that splits text into tokens.

**Context window** Maximum tokens the model can consider at once. Prompt plus history plus retrieved documents plus output.

**Transformer** The architecture behind modern language models. Built on attention.

**Attention** Each token looks at every other token and decides how much to care. Query, key, value.

**Query, key, value** In attention: what I am looking for, what I offer, what I contribute.

**Multi-head attention** Running attention several times in parallel with different learned patterns.

**KV cache** Stored keys and values from earlier tokens so they are not recomputed. Fast, memory-hungry.

**Base model** After pretraining. Knowledgeable, not helpful.

**Instruct / chat model** After instruction tuning and preference tuning. Use this one.

**Pretraining** Training on trillions of tokens to predict the next one. Costs millions.

**Supervised fine-tuning (SFT)** Training on instruction and response pairs to make it helpful.

**Temperature** How random the token choice is. 0 is deterministic and correct for classification work.

**Top-p / nucleus sampling** Only consider tokens making up the top p of probability mass.

**Greedy decoding** Always take the highest probability token. Same as temperature 0.

**Hallucination** Confidently producing something false. Structural, not a bug with a patch.

**Lost in the middle** Models use the start and end of a long context well and the middle badly.

**Emergent capability** An ability that appears at scale and was not present in smaller models.

---

## Customisation

**Prompt engineering** Getting better results by asking better. Always try this first.

**Few-shot prompting** Putting examples in the prompt. The model copies the pattern.

**Zero-shot** No examples, just the instruction.

**Chain of thought** Asking the model to reason step by step before answering.

**Fine-tuning** Continuing training on your data to change behaviour.

**LoRA** Freezing the model and training small added matrices instead. Makes fine-tuning affordable.

**QLoRA** LoRA plus a 4-bit quantized frozen base. Fits a 7B model on a free Colab GPU.

**Rank (r)** The size of the LoRA adapter. Higher means more capacity and more overfitting risk.

**Adapter** The small trained LoRA file. 50 to 200 MB, swappable.

**Catastrophic forgetting** The model loses general ability after narrow fine-tuning.

**Quantization** Storing weights in fewer bits. Q4_K_M is the practical default for local serving.

**GGUF** The file format Ollama and llama.cpp use.

**safetensors** A model file format that cannot execute code on load. Use it instead of pickle.

**Distillation** Training a small model to imitate a large one.

---

## RAG

**RAG** Retrieval Augmented Generation. Fetch relevant documents and put them in the prompt before answering.

**Chunking** Splitting documents into pieces small enough to embed. The decision that most affects RAG quality.

**Vector database** Stores embeddings and finds the nearest ones. Chroma, Qdrant, FAISS, pgvector.

**Semantic search** Finding by meaning rather than keyword match.

**Hybrid search** Combining keyword (BM25) and vector search. Security data needs both because of exact identifiers.

**Reranking** Re-scoring retrieved candidates with a more careful model. Usually the biggest quality win available.

**Grounding** Constraining the model to answer only from supplied documents.

**Faithfulness** Whether every claim in the answer is supported by the retrieved text.

---

## Agents

**Agent** Model plus tools plus a loop plus memory plus a goal.

**Tool / function calling** The model says which function it wants called. Your code decides whether to call it.

**ReAct** The Reason, Act, Observe loop.

**MCP (Model Context Protocol)** A standard for connecting models to tools. Creates a supply chain you must inventory.

**Multi-agent** Several agents with different roles. Usually unnecessary, always more failure modes.

**Working / episodic / semantic / procedural memory** Current conversation, past sessions, facts, and how-to.

**Least agency** The agent version of least privilege. Minimum capability for the job.

**Human in the loop** A person approves consequential actions.

---

## Reinforcement learning

**Agent, environment, state, action, reward** The five pieces of the RL loop.

**Policy** The strategy mapping state to action. The thing being learned.

**Episode** One complete run from start to termination.

**Return** Total reward over an episode.

**Discount factor (gamma)** How much future reward counts now. Low means short-sighted.

**Exploration vs exploitation** Trying new things versus using what works. Why RL cannot learn in production.

**Epsilon-greedy** Act randomly with probability epsilon, otherwise take the best known action.

**Q-value** Expected total reward from taking an action in a state.

**Q-learning** Learning Q-values in a table.

**DQN** Q-learning with a neural network, plus experience replay and a target network.

**Policy gradient** Learning the policy directly instead of via values.

**Actor-critic** Two networks: one picks actions, one estimates state value.

**PPO** The stable, default policy gradient method. Also what trains language models with RLHF.

**Reward hacking** The agent optimises the measure rather than the intent. Goodhart's law for machines.

**Reward shaping** Adding intermediate rewards to guide learning. Also where reward hacking comes from.

**Sparse reward** Feedback only at the end. Makes credit assignment very hard.

**Credit assignment** Working out which of many actions caused the eventual outcome.

**RLHF** Reinforcement Learning from Human Feedback. Rank responses, train a reward model, optimise against it.

**DPO** Direct Preference Optimization. Same goal as RLHF, no separate reward model.

**Offline RL** Learning a policy from logged data without acting in the environment. The version that could work in production security.

**Sim-to-real gap** The difference between your simulator and reality. Where trained policies fail.

---

## AI security

**Prompt injection** Instructions in the input override intended behaviour. OWASP LLM01. Not fully solvable at the model layer.

**Direct injection** The user types the malicious instruction.

**Indirect injection** The instruction arrives in content the model processes: a ticket, a document, a web page, a log line.

**Jailbreak** Getting a model to bypass its safety training.

**Data poisoning** Contaminating training data to change behaviour.

**Backdoor** A poisoned model that behaves normally except on a specific trigger.

**Model extraction** Querying enough to train a copy.

**Membership inference** Determining whether a specific record was in the training data.

**Model inversion** Reconstructing training data from the model.

**Embedding inversion** Reconstructing text from its vector. Why vector stores inherit source classification.

**Adversarial example** An input crafted to fool the model while looking normal.

**Excessive agency** The agent can do more than its job needs. OWASP LLM03.

**Improper output handling** Treating model output as trusted. Leads to XSS, SQLi, RCE. OWASP LLM10.

**Unbounded consumption** Cheap requests causing expensive computation. OWASP LLM06.

**Tool poisoning** A malicious tool description manipulating the model's choices. OWASP MCP03.

**Spotlighting** Marking untrusted content with delimiters and telling the model it is data. Helps, insufficient alone.

**Dual-LLM pattern** A privileged model that never sees untrusted data, and a quarantined model with no tools that does.

**Confused deputy** A privileged component tricked into acting for someone who lacks the privilege. What an agent using one service account becomes.

**OWASP LLM Top 10** The main list for LLM application risks. 2026 edition current.

**OWASP Agentic Top 10 (ASI)** The companion list for agents with tools and memory.

**OWASP MCP Top 10** Risks specific to Model Context Protocol deployments.

**MITRE ATLAS** ATT&CK for AI systems. Tactics, techniques, case studies.

**NIST AI RMF** Governance framework. Govern, Map, Measure, Manage.

**Red teaming (AI)** Systematically attacking an AI system to find failures before someone else does.

**Guardrails** Controls around the model: input filters, output validators, tool allowlists, limits.

**Model card** Documentation of what a model is for, how it was built, how it performs, and what it must not be used for.
