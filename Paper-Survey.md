## Information Bottleneck
- [The information bottleneck method](https://arxiv.org/pdf/physics/0004057.pdf)
- [Multivariate Information Bottleneck](https://arxiv.org/pdf/1301.2270.pdf)
- [Agglomerative Information Bottleneck](https://papers.nips.cc/paper/1651-agglomerative-information-bottleneck.pdf)
- [Agglomerative Multivariate Information Bottleneck](https://papers.nips.cc/paper/1952-agglomerative-multivariate-information-bottleneck.pdf)
- [Nonlinear Information Bottleneck](https://arxiv.org/pdf/1705.02436.pdf)
Interesting point: upper bound with empirical distribution in the training data.
- [ON THE INFORMATION BOTTLENECK THEORY OF DEEP LEARNING](https://openreview.net/pdf?id=ry_WPG-A-)
- [The Information Bottleneck Problem and Its Applications in Machine Learning](https://arxiv.org/pdf/2004.14941.pdf)
- [Information Bottleneck Co-clustering](https://cs.gmu.edu/~carlotta/publications/IBCC_TMW_final.pdf)

## Feature Interactions
- [Rationalizing Text Matching: Learning Sparse Alignments via Optimal Transport](https://arxiv.org/pdf/2005.13111.pdf)
- [Interpreting Hierarchical Linguistic Interactions in DNNs](https://arxiv.org/pdf/2007.04298.pdf)
- [Explaining Explanations: Axiomatic Feature Interactions for Deep Networks](https://arxiv.org/pdf/2002.04138.pdf)
- [Perturbed Masking: Parameter-free Probing for Analyzing and Interpreting BERT](https://arxiv.org/pdf/2004.14786.pdf)
- [The Shapley Taylor Interaction Index](https://proceedings.icml.cc/static/paper_files/icml/2020/625-Paper.pdf)
- [FEATURE INTERACTION INTERPRETABILITY: A CASE FOR EXPLAINING AD-RECOMMENDATION SYSTEMS VIA NEURAL INTERACTION DETECTION](https://arxiv.org/pdf/2006.10966.pdf) 
Gradient-based method + LIME.
- [DETECTING STATISTICAL INTERACTIONS FROM NEURAL NETWORK WEIGHTS](https://arxiv.org/pdf/1705.04977.pdf)
Analyze feedforward neural networks.
- [How does this interaction affect me? Interpretable attribution for feature interactions](https://arxiv.org/pdf/2006.10965.pdf)
- [Attentional Factorization Machines: Learning the Weight of Feature Interactions via Attention Networks](https://www.ijcai.org/Proceedings/2017/0435.pdf)
- [Self-Attention Attribution: Interpreting Information Interactions Inside Transformer](https://arxiv.org/pdf/2004.11207.pdf)        

## Influence Functions
Find supporting training examples as explanations
- [Explaining Black Box Predictions and Unveiling Data Artifacts through Influence Functions](https://arxiv.org/pdf/2005.06676.pdf)
- [On Second-Order Group Influence Functions for Black-Box Predictions](https://proceedings.icml.cc/static/paper_files/icml/2020/4261-Paper.pdf)

## Interpretation for analyzing tasks
- [Designing and Interpreting Probes with Control Tasks](https://arxiv.org/pdf/1909.03368.pdf)
Explore whether the ELMo representations really encode the linguistic structure for down-stream tasks (e.g POS tagging)
- [Information-Theoretic Probing for Linguistic Structure](https://arxiv.org/pdf/2004.03061.pdf)
Discuss the structure of the encoded information in BERT
- [Interpretations are Useful: Penalizing Explanations to Align Neural Networks with Prior Knowledge](https://proceedings.icml.cc/static/paper_files/icml/2020/992-Paper.pdf)

## Explainability Evaluation
- [Explainability Fact Sheets: A Framework for Systematic Assessment of Explainable Approaches](https://arxiv.org/pdf/1912.05100.pdf)
An overview of explainable AI
- [Evaluating Explainable AI: Which Algorithmic Explanations Help Users Predict Model Behavior?](https://arxiv.org/pdf/2005.01831.pdf)
Explore whether explanations can help user judgements. Proposed a way to generate counterfactual examples.
- [Aligning Faithful Interpretations with their Social Attribution](https://arxiv.org/pdf/2006.01067.pdf)
Faithfulness of interpretations. Criticize existing explanation methods in terms of faithfulness evaluation.
- [When Explanations Lie: Why Many Modified BP Attributions Fail](https://proceedings.icml.cc/static/paper_files/icml/2020/1105-Paper.pdf)
The saliency map is only determined by first layers.

## Interpretation Methods
- [Interpretable Neural Predictions with Differentiable Binary Variables](https://arxiv.org/pdf/1905.08160.pdf)
Very similar to our previous idea of using Beta distribution with reparameterization. Test on both SST and NLI, but word-pair level (attention) did not work well.
- [Explaining Groups of Points in Low-Dimensional Representations](https://proceedings.icml.cc/static/paper_files/icml/2020/2264-Paper.pdf)
Leverage the model that learned the low-dimensional representation to help identify the key differences between the groups. Define Global Counterfactual Explanations.
- [Concept Bottleneck Models](https://proceedings.icml.cc/static/paper_files/icml/2020/6530-Paper.pdf)
Utilize human-annotated concepts to guide model training.
- [Cost-Effective Interactive Attention Learning with Neural Attention Processes](https://proceedings.icml.cc/static/paper_files/icml/2020/579-Paper.pdf)
Interactive learning framework with human annotators.

## Meta-learning for Few-Shot Text Classification
- [FEW-SHOT TEXT CLASSIFICATION WITH DISTRIBUTIONAL SIGNATURES](https://arxiv.org/pdf/1908.06039.pdf)
Another application of integrating an additional layer to learn word importance during training.
- [Diverse Few-Shot Text Classification with Multiple Metrics](https://arxiv.org/pdf/1805.07513.pdf)
Detect similar tasks, and share encoder.

## Interpretability and Robustness
- [Concise Explanations of Neural Networks using Adversarial Training](https://proceedings.icml.cc/static/paper_files/icml/2020/5160-Paper.pdf)
Make explanations sparse via adversarial training.
- [Proper Network Interpretability Helps Adversarial Robustness in Classification](https://proceedings.icml.cc/static/paper_files/icml/2020/1661-Paper.pdf)
Robust interpretation to adversarial attacks.
- [Fairwashing Explanations with Off-Manifold Detergent](https://proceedings.icml.cc/static/paper_files/icml/2020/3760-Paper.pdf)
Make explanations robust.
- [Informative Dropout for Robust Representation Learning: A Shape-bias Perspective](https://proceedings.icml.cc/static/paper_files/icml/2020/528-Paper.pdf)
Interesting work by utilizing self-information.
- [Robust and Stable Black Box Explanations](https://proceedings.icml.cc/static/paper_files/icml/2020/5945-Paper.pdf)
- [Concise Explanations of Neural Networks using Adversarial Training](https://proceedings.icml.cc/static/paper_files/icml/2020/5160-Paper.pdf)
Robust models have better explanations.

## Shapley Values for Interpretation
- [Interpreting Hierarchical Linguistic Interactions in DNNs](https://arxiv.org/pdf/2007.04298.pdf)
- [The Many Shapley Values for Model Explanation](https://proceedings.icml.cc/static/paper_files/icml/2020/334-Paper.pdf)
- [Problems with Shapley-value-based explanations as feature importance measures](https://proceedings.icml.cc/static/paper_files/icml/2020/4594-Paper.pdf)
- [Efficient nonparametric statistical inference on population feature importance using Shapley values](https://proceedings.icml.cc/static/paper_files/icml/2020/3042-Paper.pdf)
- [The Shapley Taylor Interaction Index](https://proceedings.icml.cc/static/paper_files/icml/2020/625-Paper.pdf)

## Improving Transparency
- [Transparency Promotion with Model-Agnostic Linear Competitors](https://proceedings.icml.cc/static/paper_files/icml/2020/1828-Paper.pdf)
Balance the trade-off between transparency and interpretability. Hybrid framework with NN and linear model. 

## Rationales
- [Invariant Rationalization](https://proceedings.icml.cc/static/paper_files/icml/2020/4158-Paper.pdf)
Removing spuriously correlated rationales.