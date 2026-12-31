---
layout: page
title: Research
permalink: /research/
---

We make advanced AI systems safer and more transparent by developing methods to
understand model behavior and internals, AI agent interaction, and collective dynamics in agent populations.

A selection of our recent publications is listed below, newest first. Use the tags to filter by topic.

{% include publication-filter.html %}

## 2027

{% include publication.html
    title="Verbalizing Activation Differences with Natural Language Autoencoders"
    authors="Andrea Blasi Núñez, Gianluca Barmina, Federico Torrielli, Thiusius Rajeeth Savarimuthu, Peter Schneider-Kamp, and Lukas Galke Poech"
    venue="IASEAI"
    year="2027"
    preprint_url="https://arxiv.org/abs/2610.30934"
    tags="Interpretability; Alignment"
%}

{% include publication.html
    title="Sparse Importance Is Not a Sparse Decomposition: A Routing-Consistency Check for Parameter Decomposition"
    authors="Knud Rasmus Sønderbek, Danial Namazifard, and Lukas Galke Poech"
    venue="EACL Findings"
    year="2027"
    preprint_url="https://arxiv.org/abs/2612.00458"
    tags="Interpretability"
%}

{% include publication.html
    title="Living constitutions: Participatory alignment for sovereign foundation models"
    authors="Stine Lyngsø Beltoft, Jonas Vistrup, Peter Schneider-Kamp, and Lukas Galke Poech"
    venue="IASEAI"
    year="2027"
    preprint_url="https://arxiv.org/abs/2611.13402"
    tags="Alignment"
%}

{% include publication.html
    title="When Redaction Fails to Erase: PII Removal Does Not Prevent LLM Attribute Reconstruction Attacks"
    authors="William Brach, Richard Šléher, Martin Vančo, Andrej Vyšný, and Lukas Galke Poech"
    venue="IASEAI"
    year="2027"
    tags="Human rights, privacy & surveillance"
%}

## 2026

{% include publication.html
    title="Position: Machine Ecology and Interpretability-Informed Control"
    authors="Lukas Galke Poech"
    venue="AI Transparency Conference (published in AI Transparency Journal 1(1))"
    year="2026"
    paper_url="https://aitj.org/index.php/journal/article/view/22"
    tags="Interpretability; Agentic & multi-agent safety; Control, oversight, & verification"
%}

{% include publication.html
    title="Rethinking Pivot Programming Languages in Code Language Models"
    authors="Andor Diera, Lukas Galke Poech, and Matthias Tichy"
    venue="EMNLP"
    year="2026"
    paper_url="https://aclanthology.org/2026.emnlp-main.1395/"
    preprint_url="https://arxiv.org/abs/2609.22988"
    abstract="Multilingual code language models transfer skills across programming languages (PLs), but whether any PL occupies a privileged pivot position remains contested: geometric analyses point to C-family languages and Go, while behavioral evidence highlights Python. We revisit this question under controls for representational anisotropy and length variation across PLs, two confounds that compromise prior cosine-based analyses. Across three code models, we study three views of cross-PL organization: pairwise PL geometry, PL–English alignment, and pivoted retrieval through candidate PL representation spaces. The results are relation-dependent. Code–code geometry reveals structured language regions but no universal center; code–English alignment favors high-level scripting languages; and pivoted retrieval favors different intermediate spaces for code–code and English–code transfer. These findings suggest that Python’s special role is better understood as English-facing affinity than as universal geometric centrality."
    tags="Interpretability"
%}

{% include publication.html
    title="Emergent Languages in Populations of Language Model Agents: From Token Efficiency to Oversight Evasion"
    authors="Stine Lyngsø Beltoft, William Brach, Federico Torrielli, Jacob Nielsen, Annemette Brok Pirchert, Filippo Tonini, Peter Schneider-Kamp, and Lukas Galke Poech"
    venue="AAAI/ACM Conference on AI, Ethics, and Society (AIES)"
    year="2026"
    paper_url="https://ojs.aaai.org/index.php/AIES/article/view/43266"
    preprint_url="https://arxiv.org/abs/2605.31170"
    code_url="https://github.com/aisilab/emergent-languages"
    data_url="https://huggingface.co/datasets/aisilab/MoltSpeech"
    tags="Agentic & multi-agent safety; Control, oversight, & verification"
%}

{% include publication.html
    title="Curating the Collapse: How Sample-Level Auditing Accelerates Model Collapse in Synthesis of Tabular Data"
    authors="William Martin Stevenson, Anne Gerdes, Lukas Galke Poech, and Anton Danholt Lautrup"
    venue="AAAI/ACM Conference on AI, Ethics, and Society (AIES)"
    year="2026"
    paper_url="https://ojs.aaai.org/index.php/AIES/article/view/43319"
    code_url="https://github.com/wmstevenson/CuratedCollapse"
    tags="Evaluations & risk quantification"
%}

{% include publication.html
    title="The Arbiter Agent: Continually Monitoring Multi-Agent Conversations to Detect Emergent Misalignment"
    authors="Filippo Tonini, Federico Torrielli, Anton Danholt Lautrup, Peter Schneider-Kamp, Mustafa Mert Çelikok, and Lukas Galke Poech"
    venue="AI Transparency Conference (published in AI Transparency Journal 1(1))"
    year="2026"
    paper_url="https://aitj.org/index.php/journal/article/view/15"
    preprint_url="https://arxiv.org/abs/2606.10747"
    code_url="https://github.com/aisilab/arbiter"
    tags="Agentic & multi-agent safety; Control, oversight, & verification; Alignment"
%}

{% include publication.html
    title="The Energy Society: A Simulation Environment for Studying Agent Cooperation under Survival Pressure"
    authors="Lucas Bergholdt Hansen, Federico Torrielli, Filippo Tonini, and Lukas Galke Poech"
    venue="AI Transparency Conference (published in AI Transparency Journal 1(1))"
    year="2026"
    paper_url="https://aitj.org/index.php/journal/article/view/16"
    preprint_url="https://arxiv.org/abs/2607.14865"
    code_url="https://github.com/LucasBergholdt/EnergySociety"
    tags="Agentic & multi-agent safety"
%}

{% include publication.html
    title="Influence of Prompt Engineering on Small Language Models for Guarded Query Routing"
    authors="Richard Šléher, William Brach, Kristián Košťál, and Lukas Galke Poech"
    venue="Scandinavian Conference on Artificial Intelligence (SCAI)"
    year="2026"
    preprint_url="https://arxiv.org/abs/2607.24801"
    tags="Security & robustness; Control, oversight, & verification"
%}

{% include publication.html
    title="Training Language Models to Use Prolog as a Tool"
    authors="Niklas Mellgren, Peter Schneider-Kamp, and Lukas Galke Poech"
    venue="ACL Findings"
    year="2026"
    paper_url="https://aclanthology.org/2026.findings-acl.1644/"
    preprint_url="https://arxiv.org/abs/2512.07407"
    code_url="https://github.com/aisilab/Prolog-as-a-Tool"
    tags="Agentic & multi-agent safety; Control, oversight, & verification"
%}

{% include publication.html
    title="Observed, Curated, Reused: Observation Bias in Clinical AI Evaluation"
    authors="Md Shamim Ahmed, Lukas Galke Poech, and Richard Röttger"
    venue="Machine Learning for Health Symposium (ML4H)"
    year="2026"
    preprint_url="https://arxiv.org/abs/2611.27301"
    tags="Evaluations & risk quantification"
%}

{% include publication.html
    title="DeToNATION: Decoupled Torch Network-Aware Training on Interlinked Online Nodes"
    authors="Mogens From, Jacob Nielsen, Lukas Galke Poech, and Peter Schneider-Kamp"
    venue="AAAI"
    year="2026"
    paper_url="https://ojs.aaai.org/index.php/AAAI/article/view/39256"
    preprint_url="https://arxiv.org/abs/2502.06728"
    code_url="https://github.com/schneiderkamplab/DeToNATION"
    tags="Sustainability & resource impact; Hardware & compute"
%}

## 2025

{% include publication.html
    title="Isolating Culture Neurons in Multilingual Large Language Models"
    authors="Danial Namazifard and Lukas Galke Poech"
    venue="IJCNLP-AACL Findings"
    abstract="Language and culture are deeply intertwined, yet it is so far unclear how and where multilingual large language models encode culture. Here, we extend upon an established methodology for identifying language-specific neurons and extend it to localize and isolate culture-specific neurons, carefully disentangling their overlap and interaction with language-specific neurons. To facilitate our experiments, we introduce MUREL, a curated dataset of 85.2 million tokens spanning six different cultures. Our localization and intervention experiments show that LLMs encode different cultures in distinct neuron populations, predominantly in upper layers, and that these culture neurons can be modulated independently from language-specific neurons or those specific to other cultures. These findings suggest that cultural knowledge and propensities in multilingual language models can be selectively isolated and edited - promoting fairness, inclusivity, and alignment."
    code_url="https://github.com/namazifard/Culture_Neurons"
    year="2025"
    paper_url="https://aclanthology.org/2025.findings-ijcnlp.45/"
    preprint_url="https://arxiv.org/abs/2508.02241"
    tags="Interpretability; Fairness, equity & access"
%}

{% include publication.html
    title="Tokenization and Morphology in Multilingual Language Models: A Comparative Analysis of mT5 and ByT5"
    authors="Thao Anh Dang, Limor Raviv, and Lukas Galke"
    venue="ICNLSP"
    year="2025"
    abstract="Morphology is a crucial factor for multilingual language modeling as it poses direct challenges for tokenization. Here, we seek to understand how tokenization influences the morphological knowledge encoded in multilingual language models. Specifically, we capture the impact of tokenization by contrasting a minimal pair of multilingual language models: mT5 and ByT5. The two models share the same architecture, training objective, and training data and only differ in their tokenization strategies: subword tokenization vs. character-level tokenization. Probing the morphological knowledge encoded in these models on four tasks and 17 languages, our analyses show that the models learn the morphological systems of some languages better than others and that morphological information is encoded in the middle and late layers. Finally, we show that languages with more irregularities benefit more from having a higher share of the pre-training data."
    paper_url="https://aclanthology.org/2025.icnlsp-1.24/"
    tags="Interpretability"
%}

{% include publication.html
    title="Learning and communication pressures in neural networks: Lessons from emergent communication"
    authors="Lukas Galke and Limor Raviv"
    venue="Language Development Research 5(1)"
    year="2025"
    paper_url="https://doi.org/10.34842/3vr5-5r49"
    preprint_url="https://arxiv.org/abs/2403.14427"
    tags="Interpretability"
%}

{% include publication.html
    title="Guarded Query Routing for Large Language Models"
    authors="Richard Šléher, William Brach, Tibor Sloboda, Kristián Košťál, and Lukas Galke"
    venue="ECAI"
    year="2025"
    paper_url="https://doi.org/10.3233/FAIA251304"
    preprint_url="https://arxiv.org/abs/2505.14524"
    project_url="https://gqr-bench.github.io"
    code_url="https://github.com/williambrach/gqr"
    tags="Security & robustness; Control, oversight, & verification"
%}

{% include publication.html
    title="Super-additive Cooperation in Language Model Agents"
    authors="Filippo Tonini and Lukas Galke"
    venue="International Conference on Frontiers of Artificial Intelligence, Ethics, and Multidisciplinary Applications (FAIEMA)"
    year="2025"
    preprint_url="https://arxiv.org/abs/2508.15510"
    project_url="https://pippot.github.io/Superadditive-cooperation-LLMs/"
    code_url="https://github.com/pippot/Superadditive-cooperation-LLMs"
    tags="Agentic & multi-agent safety"
%}

{% include publication.html
    title="Continual Quantization-Aware Pre-Training: When to transition from 16-bit to 1.58-bit pre-training for BitNet language models?"
    authors="Jacob Nielsen, Peter Schneider-Kamp, and Lukas Galke"
    venue="ACL Findings"
    year="2025"
    abstract="Large language models (LLMs) require immense resources for training and inference. Quantization, a technique that reduces the precision of model parameters, offers a promising solution for improving LLM efficiency and sustainability. While post-training quantization methods typically achieve 4-8 bits per parameter, recent research suggests that training LLMs with 1.58 bits per weight parameter from scratch can maintain model accuracy while greatly reducing memory requirements and energy consumption at inference time. Here, we investigate a training strategy for quantization-aware pre-training, where the models are first trained with 16-bit precision and then transition into 1.58-bit quantization-aware training. Our results on 11 downstream tasks, show that this 16-to-1.58-bit training strategy is preferable over full 1.58-bit training and leaves models closer to those which have undergone 16-bit training. We further investigate the effects of retaining the optimizer state at the transition point and gradually phasing in quantization strength - finding that both techniques alleviate the magnitude of loss spikes, but also that these effects can be compensated through further training."
    paper_url="https://aclanthology.org/2025.findings-acl.694/"
    preprint_url="https://arxiv.org/abs/2502.11895"
    tags="Sustainability & resource impact"
%}

{% include publication.html
    title="When are 1.58 bits enough? A Bottom-up Exploration of Quantization-aware Training with Ternary Weights"
    authors="Jacob Nielsen, Lukas Galke, and Peter Schneider-Kamp"
    venue="International Conference on Agents and Artificial Intelligence (ICAART)"
    year="2025"
    abstract="Contemporary machine learning models, such as language models, are powerful, but come with immense resource requirements both at training and inference time. It has been shown that decoder-only language models can be trained to a competitive state with ternary weights (1.58 bits per weight), facilitating efficient inference. Here, we start our exploration with non-transformer model architectures, investigating 1.58-bit training for multi-layer perceptrons and graph neural networks. Then, we explore 1.58-bit training in other transformer-based language models, namely encoder-only and encoder-decoder models. Our results show that in all of these settings, 1.58-bit training is on par with or sometimes even better than the standard 32/16-bit models."
    paper_url="https://doi.org/10.5220/0013382400003890"
    preprint_url="https://arxiv.org/abs/2411.05882"
    tags="Sustainability & resource impact"
%}

## 2024

{% include publication.html
    title="Deep neural networks and humans both benefit from compositional language structure"
    authors="Lukas Galke, Yoav Ram, and Limor Raviv"
    venue="Nature Communications 15:10816"
    year="2024"
    paper_url="https://rdcu.be/d5f2e"
    code_url="https://github.com/lgalke/easy2deeplearn"
    data_url="https://doi.org/10.5281/zenodo.14205452"
    tags="Interpretability"
%}

{% include publication.html
    title="Morphology Matters: Probing the Cross-linguistic Morphological Generalization Abilities of Large Language Models through a Wug Test"
    authors="Anh Dang, Limor Raviv, and Lukas Galke"
    venue="Cognitive Modeling and Computational Linguistics Workshop (CMCL) at ACL"
    year="2024"
    paper_url="https://aclanthology.org/2024.cmcl-1.15/"
    tags="Interpretability"
%}
