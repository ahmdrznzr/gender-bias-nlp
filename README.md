# Testing how reliable NLP methods are for detecting gendered representation in literature

![19th century literature](images/vintage-books-aligned-in-a-row-showing-worn-covers..jpg)

This project investigates how male and female characters are represented in three nineteenth-century English novels using Natural Language Processing (NLP). The goal is not to “prove” gender bias automatically, but to test what computational methods can reveal, where they fail, and how their results should be interpreted in literary analysis.

## Corpus

The corpus contains three canonical English novels:

- *Pride and Prejudice* - Jane Austen
- *Jane Eyre* - Charlotte Brontë
- *Great Expectations* - Charles Dickens

These books were selected because they contain rich character systems, strong gender dynamics, and different narrative styles. This makes them useful for comparing both literary patterns and methodological behavior across texts.

## Research Question

**How are male and female characters represented in *Pride and Prejudice*, *Jane Eyre*, and *Great Expectations*, and to what extent can NLP methods capture these differences?**

The project asks whether gendered representation appears in:

- frequency of male/female references;
- adjectives and verbs near gendered references;
- emotional tone of gendered sentences;
- semantic spaces created by transformer embeddings;
- clusters of similar narrative contexts.

## Methodology Overview

```mermaid
flowchart TD
    A[Novels] --> B[Text Cleaning and Sentence Segmentation]
    B --> C[Gender Reference Detection]
    C --> D[Pronoun-Based Analysis]
    C --> E[Character-Name-Based Analysis]
    D --> F[Lexical Analysis]
    E --> F
    F --> G[Frequency, Normalization, Distinctive Words]
    C --> H[Sentiment Analysis]
    C --> I[Embedding Analysis]
    I --> J[MiniLM Sentence Embeddings]
    I --> K[BERT Mean-Pooled Embeddings]
    J --> L[Original vs Neutralized Sentences]
    K --> L
    L --> M[PCA, Centroid Similarity, K-Means Clustering]
    G --> N[Interpretation]
    H --> N
    M --> N
    N --> O[Methodological Reflection]
```

The analysis is conducted mostly **per book**, rather than only on the aggregated corpus, because the novels differ in authorial style, narrative perspective, and character distribution. Aggregated results are treated only as broad overviews.

## Part 1 — Lexical and Statistical Analysis

The first phase uses gendered pronouns and character names to identify male- and female-associated sentences. Male pronouns include **he**, **him**, and **his**; female pronouns include **she**, **her**, and **hers**. Character-name detection is treated as a separate layer because names capture explicit identity, while pronouns capture local narrative reference.

![Male vs female pronoun mentions](images/mal_vs_female_pronoun.png)

![Sentence counts by gender mention](images/Sentence_counts_by_gender.png)

### Frequency and Normalized Frequency

Adjectives and verbs occurring near gendered references were extracted. Raw frequency counts were then normalized per book so that one gender or one novel would not dominate the results.

The normalized results showed substantial overlap. Words such as **little**, **good**, **great**, **look**, **ask**, **tell**, and **speak** appear frequently across both male and female contexts. This means simple frequency counts alone do not provide strong evidence of gendered representation.

However, some tendencies appeared:

- In *Pride and Prejudice*, female-associated verbs such as **feel**, **cry**, and **talk** suggest emotional and social response.
- In *Jane Eyre*, female-associated adjectives such as **pale**, **mad**, and **cold** suggest bodily or emotional vulnerability, while male-associated adjectives such as **strong**, **large**, and **certain** suggest physical presence or firmness.
- In *Great Expectations*, male-associated verbs are especially physical and action-oriented, while female-associated adjectives include appearance-related terms such as **beautiful**, **pretty**, and **poor**.

These findings are suggestive, but not conclusive, because proximity does not guarantee that a word directly describes or belongs to a character.

### Distinctive Words

Distinctive-word analysis compares which terms are proportionally more associated with one gender than the other. This produced clearer patterns than raw frequency.

Across the corpus, male-associated terms tended to relate to: **agency**, **authority**, **social position**, **physical action** and **public conduct**.

Female-associated terms tended to relate to: **emotion**, **appearance**, **vulnerability**, **relational roles** and **domestic or embodied experience**.

Examples include male-distinctive words such as **stern**, **firm**, **resolute**, **claim**, **threaten**, and **pursue** in *Jane Eyre*, and female-distinctive words such as **pale**, **thin**, **grateful**, **consent**, and **embrace**. In *Great Expectations*, male-associated verbs such as **wipe**, **smoke**, **rub**, and **cut** point toward bodily action and material detail, while female-associated words such as **pretty**, **bridal**, **beautiful**, **adopt**, and **love** suggest appearance, relationality, and emotional framing.

These results remain exploratory because ratio-based distinctiveness can exaggerate rare words and preprocessing noise.

## Sentiment Analysis

Sentiment analysis was applied to sentences containing male or female references. The results showed only small differences between male- and female-associated sentences. The larger difference was between novels rather than between genders: *Pride and Prejudice* had more positive average sentiment than *Jane Eyre*.

This suggests that sentiment is not the strongest tool for detecting literary gender representation. Gendered representation often appears through roles, agency, description, and narrative context rather than simple positive/negative tone.

## Part 2 — Embedding-Based Semantic Analysis

The second phase moves beyond word frequencies. Sentences tagged as exclusively **male** or **female** were embedded as vectors and compared in semantic space. Sentences tagged as **none** or **both** were excluded from the main binary embedding comparison because they could not be assigned unambiguously to one gender category.

Two embedding approaches were used:

1. **MiniLM sentence-transformer**: `all-MiniLM-L6-v2`, optimized for sentence-level semantic similarity.
2. **BERT**: `bert-base-uncased`, using mean pooling over token embeddings.

This comparison is important because different transformer models encode sentence meaning differently.

## MiniLM Findings

### Original MiniLM Embeddings

The first MiniLM PCA plot showed an unusually strong separation between male- and female-associated sentences.

![MiniLM original PCA: male/female separation](images/pride_and_prejudice_minilm_original_embedding_gender.png)

At first, this looked like evidence that male and female references occupied different semantic regions. However, the separation was suspiciously clean. This suggested that the model might be responding not to deeper literary meaning, but to explicit gender markers such as **he**, **she**, **him**, and **her**.

### Neutralized MiniLM Embeddings

To test this, gendered pronouns were replaced with the neutral token `PERSON`. After this neutralization, the male/female separation in PCA largely disappeared.

![MiniLM neutralized PCA](images/pride_and_prejudice_minilm_neutralized_embedding_gender.png)

This became one of the most important findings of the project. It shows that the original separation was largely driven by explicit lexical gender markers, not necessarily by deeper semantic differences.

Centroid similarity supported this interpretation. After neutralization, male and female centroids became very close, with similarities around **0.96–0.97**. This means that once direct gender words were removed, male- and female-associated sentence contexts became highly similar on average.

### MiniLM Clustering

K-means clustering was then applied. The original embeddings produced more gender-separated clusters, but these were treated as diagnostic rather than conclusive because they still contained explicit gender markers.

For neutralized MiniLM embeddings, the elbow method did not give a clear cluster number, so silhouette score and interpretability were used. A value of **k = 4** was selected for neutralized clusters.

The neutralized clusters no longer showed clean gender separation. Instead, they were organized more by narrative function, such as:

1- dialogue and reported speech;
2- social interaction;
3- movement and physical action;
4- emotional or moral evaluation;
5 - domestic or family contexts.

For example, in *Pride and Prejudice*, neutralized clusters were relatively balanced, suggesting shared social and conversational contexts. In *Jane Eyre*, some clusters remained male-skewed around authority, explanation, and bodily presence. In *Great Expectations*, most clusters remained male-dominated, probably because the selected sentences themselves were strongly male-centered due to the novel’s narrative focus on Pip and male social networks.

Representative examples from neutralized clustering include:

> “Elizabeth began to like them herself, when she saw how much affection and solicitude they shewed for Jane.”  
> *Pride and Prejudice* — female-associated, social/emotional context

> “He had spoken so sensibly and feelingly of my weakness that I wanted to know something about his strength.”  
> *Great Expectations* — male-associated, reflective/evaluative context

These examples show that clusters are meaningful as narrative groupings, but not as direct proof of gender bias.

## BERT Findings

BERT behaved differently from MiniLM. The BERT PCA visualizations were generally less sharply separated by gender, even for original sentences. This makes sense because standard BERT is not optimized for sentence similarity in the same way as MiniLM; the sentence vectors were produced by averaging token embeddings.

### Original BERT Embeddings

With original sentences, BERT clusters were less cleanly gender-separated than MiniLM. They often seemed organized by sentence form, dialogue, narration, and syntactic structure.

In *Pride and Prejudice*, one male-skewed cluster contained sentences about Darcy, social status, marriage, and reputation. A female-skewed cluster contained examples involving Jane, Elizabeth, Lady Catherine, social observation, and emotional response.

In *Jane Eyre*, the most interpretable contrast appeared between male-associated clusters involving physical presence and action, and female-associated clusters involving atmosphere, appearance, and emotional description. For example:

> “He had a dark face, with stern features and a heavy brow...”  
> *Jane Eyre* — male-associated, physical description

> “Anything more exquisite than her appearance... can scarcely be imagined...”  
> *Jane Eyre* — female-associated, appearance/atmosphere

In *Great Expectations*, all BERT original clusters were male-dominated, reflecting the male-centered structure of the selected dataset rather than a clean gender contrast.

### Neutralized BERT Embeddings

Neutralized BERT clusters became even less gender-based. They were organized mainly by discourse and narrative function.

In *Pride and Prejudice*, clusters were relatively balanced and centered on social interaction, dialogue, emotional interpretation, and moral judgment.

In *Jane Eyre*, some clusters remained male-skewed around authority, explanation, bodily presence, and direct interpersonal intensity, but the separation was much weaker than in original MiniLM.

In *Great Expectations*, all clusters remained male-dominated, again suggesting that the dataset and novel structure are themselves skewed toward male-associated narrative contexts.

Representative examples from BERT neutralized clustering include:

> “Charlotte did not stay much longer, and Elizabeth was then left to reflect on what she had heard.”  
> *Pride and Prejudice* — female-associated, reflection/social interpretation

> “He laughed sardonically, hastily took my hand, and as hastily threw it from him.”  
> *Jane Eyre* — male-associated, bodily action/interpersonal tension

> “Estella told me we were both to go in, so I took Joe by the coat-cuff...”  
> *Great Expectations* — male-associated, movement/social interaction

## MiniLM vs BERT Comparison

MiniLM, because it is trained for sentence similarity, produced clearer semantic structures. However, it also produced a visually strong gender separation in the original PCA plot, which disappeared after pronoun neutralization. This shows that sentence-transformer models can be very sensitive to explicit gender markers and therefore, can be misleading.

BERT produced less dramatic separation. Its clusters often reflected dialogue, sentence structure, narration, and syntactic form more than clear gendered semantic roles. This suggests that BERT’s mean-pooled embeddings may be less directly useful for sentence-level literary semantic clustering, but they are valuable as a comparison because they show that model choice changes the result.

Overall:

| Model | Original Sentences | Neutralized Sentences | Main Insight |
|---|---|---|---|
| MiniLM | Strong gender separation in PCA | Separation largely disappears | Original separation was strongly driven by gender markers |
| BERT | Less sharp separation | Mostly discourse/narrative clusters | BERT clusters are more influenced by sentence form and discourse structure |

## Clustering Interpretation

K-means clustering was used as an exploratory tool, not as a definitive classification method. Different values of **k** were tested. For original embeddings, larger values such as **k = 8** sometimes produced more detailed groups. For neutralized embeddings, the elbow method was unclear, so silhouette score and qualitative interpretability were used, leading to **k = 4** in the main neutralized analysis.

The clusters should not be interpreted as objective literary categories. They are groups of vectors that require close reading. Their main value is that they reveal what kinds of narrative situations the models group together.

The main clustering result is:

> After removing explicit gender markers, clusters become less gender-separated and more organized around narrative function.

This means that gender representation in the corpus is not captured by a simple male/female semantic split. Instead, gender appears as a weaker distributional tendency inside broader narrative contexts.

## Main Findings

1. **Frequency-based methods are useful but limited.**  
   They reveal recurring vocabulary, but many frequent words are general narrative terms. There is no evidence of gender-biased language in the books using frequency based methods. It is useful for exploration and inspection.

2. **Distinctive words produce stronger lexical signals.**  
   This analysis had the most concrete results. Male-associated contexts tend to involve agency, authority, physical action, and social position. Female-associated contexts tend to involve emotion, appearance, vulnerability, and relationality. Although it is not enough to make conclusion and it needs more inspection and analysis.

3. **Sentiment analysis is weak for this task.**  
   It did not reveal strong gender differences and is limited for nineteenth-century literary prose. The "nltk" sentiment analysis module is not adequate for literature and it needs other methods to explore.

4. **MiniLM original embeddings produced a striking gender separation.**  
   But the separation largely disappeared after replacing gendered pronouns with `PERSON`. This finding shows how much Mini-LM model is affected by pronouns and explicit gender mentions.

5. **Neutralization became a key control experiment.**  
   It showed that visually persuasive embedding plots can be driven by explicit lexical cues rather than deeper semantic structure. Neutralization produced completely different results, at least in the case of Mini-LM. The difference in the Bert was far less than the Mini-LM.

6. **BERT and MiniLM behave differently.**  
   MiniLM gives clearer sentence-level semantic structure, while BERT produces more diffuse clusters shaped by dialogue, narration, and sentence form. The more technical comparison between models, will show different aspects of these models. In this study, the goal was to see how they create semantic space.

7. **Clustering is meaningful only with qualitative inspection.**  
   The clusters reflect narrative functions more than direct gender categories. 

## Limitations

This project has several important limitations:

- Pronouns do not capture all character references.
- Pronouns do not distinguish subject from object, so they capture presence rather than agency.
- Character-name detection has lower coverage and depends on manually selected names.
- Frequency and proximity do not guarantee grammatical relation.
- Sentiment tools are not designed for nineteenth-century literary style.
- PCA is only a two-dimensional projection and can exaggerate apparent separation.
- Clusters depend on model choice, number of clusters, and qualitative interpretation.
- Surrounding sentences were not included; each sentence was embedded independently.

The last point is especially important. Literary meaning often depends on surrounding dialogue and narrative context. This project did not include context-window embeddings, so the semantic analysis represents isolated sentences rather than full scenes.

## Conclusion

The project shows that NLP can support literary analysis by revealing patterns in vocabulary, sentiment, and semantic structure. However, it also shows that computational results can be misleading without careful controls.

The strongest finding is methodological: the apparent separation between male and female semantic spaces in MiniLM embeddings was largely caused by explicit gender markers. Once those markers were neutralized, the separation disappeared and centroid similarities became very high. This suggests that embedding-based gender analysis must be interpreted cautiously.

Rather than proving gender bias automatically, the project demonstrates how NLP methods can function as exploratory tools. They help generate questions, identify patterns, and expose methodological problems, but they do not replace close reading or critical interpretation.
